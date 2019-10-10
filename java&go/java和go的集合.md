## 从一个异常讲起

### concurrent map writes
同步写异常是比较常遇到的异常，想巧妙的规避，要了解map的底层实现和同步写异常发生的场景

### Go map
#### 不保证并发读写的一致性，从map的结构体定义中也不难看出，没有任何同步机制
```go
// A header for a Go map.
type hmap struct {
	// Note: the format of the hmap is also encoded in cmd/compile/internal/gc/reflect.go.
	// Make sure this stays in sync with the compiler's definition.
	count     int // # live cells == size of map.  Must be first (used by len() builtin)
	flags     uint8
	B         uint8  // log_2 of # of buckets (can hold up to loadFactor * 2^B items)
	noverflow uint16 // approximate number of overflow buckets; see incrnoverflow for details
	hash0     uint32 // hash seed

	buckets    unsafe.Pointer // array of 2^B Buckets. may be nil if count==0.
	oldbuckets unsafe.Pointer // previous bucket array of half the size, non-nil only when growing
	nevacuate  uintptr        // progress counter for evacuation (buckets less than this have been evacuated)

	extra *mapextra // optional fields
}
```
#### 如何实现一个Go map
##### 底层采用什么数据结构
数组+链表，这是最常见的hashtable的实现方式，Go中map的实现也是如此。数组用来做hash映射，链表用来解决hash冲突
#####  Go是怎样使用数组的
把map的key通过hash函数映射到数组上这是常用的方式，特殊的地方是这里并没有使用数组索引，而是用unsafe.Pointer指针来寻址，map源码中很多类似下面的操作：
```go
alg := t.key.alg
hash := alg.hash(key, uintptr(h.hash0))
m := bucketMask(h.B)
b := (*bmap)(add(h.buckets, (hash&m)*uintptr(t.bucketsize)))
```
unsafe.Pointer无所不能，通过计算bucketsize，直接操作指针偏移来进行索引定位，其实参数t在这里就起到了泛型中类型参数的作用，这样该方法就能够适用于不同类型的map。
##### Go是怎样使用链表的
```go
// A bucket for a Go map.
type bmap struct {
	// tophash generally contains the top byte of the hash value
	// for each key in this bucket. If tophash[0] < minTopHash,
	// tophash[0] is a bucket evacuation state instead.
	tophash [bucketCnt]uint8
	// Followed by bucketCnt keys and then bucketCnt values.
	// NOTE: packing all the keys together and then all the values together makes the
	// code a bit more complicated than alternating key/value/key/value/... but it allows
	// us to eliminate padding which would be needed for, e.g., map[int64]int8.
	// Followed by an overflow pointer.
}
```
1. bmap就是链表节点的结构体，其结构是tophash + k,v数组 + next pointer，无论是数组寻址还是next pointer的访问全靠 unsafe.Pointer自己计算地址偏移，例如这样找到下一个链表的节点 ：
```go
*(**bmap)(add(unsafe.Pointer(b), uintptr(t.bucketsize)-sys.PtrSize))
```
2. Go中对链表结构做了优化，众所周知链表是比较浪费存储空间的数据结构，这里将链表和数组结合在一起使用（和redis里的。。。同样的用法）。具体方式就是每个链表节点会存一个<k,v>数组，这样遍历链表时要同时遍历每个节点中的数组，这样在空间和效率上取个折中。
3. 每个节点还有一个tophash，存的是当前key的hash值得高八位，这样如果某个节点的数组中不存在目标元素时可以快速跳过，提高效率。
4. 每个节点的key和value不是在一起存储的，而是将key存在一起，value存在一起，这样可以减少内存对齐而浪费的空间，比如源码注释中得举例：map[int64]int8

##### 如何创建一个map
源码一目了然：
```go
func makemap(t *maptype, hint int, h *hmap) *hmap {
	mem, overflow := math.MulUintptr(uintptr(hint), t.bucket.size)
	if overflow || mem > maxAlloc {
		hint = 0
	}

	// initialize Hmap
	if h == nil {
		h = new(hmap)
	}
	h.hash0 = fastrand()

	// Find the size parameter B which will hold the requested # of elements.
	// For hint < 0 overLoadFactor returns false since hint < bucketCnt.
	B := uint8(0)
	for overLoadFactor(hint, B) {
		B++
	}
	h.B = B

	// allocate initial hash table
	// if B == 0, the buckets field is allocated lazily later (in mapassign)
	// If hint is large zeroing this memory could take a while.
	if h.B != 0 {
		var nextOverflow *bmap
		h.buckets, nextOverflow = makeBucketArray(t, h.B, nil)
		if nextOverflow != nil {
			h.extra = new(mapextra)
			h.extra.nextOverflow = nextOverflow
		}
	}

	return h
}
```
上述代码逻辑比较清楚，其中makeBucketArray方法用来分配hash数组空间，B是数组长度的对数值，如果B>=4，那么在分配数组空间时会多分配1/16的预留溢出空间，而B<4时一般元素个数会由程序员自己来控制，一般不会溢出。另外此方法还可以复用之前已经申请过的废弃的内存空间。

##### 如何访问map
1. 如果当前map的flag是`hashWriting`，那么就会抛出一开始提到的 `concurrent map writes`
2. 获取参数key的hash值
3. 根据hash值映射得到数组的索引值，通过unsafe.Pointer进行地址偏移计算得到对应的bucket
4. 得到tophash值（hash值的高八位）
5. 在当前bmap的tophash数组中遍历对比，如果命中，再遍历对比key的值，如果未命中直接跳过当前bmap
6. 上文提到通过bmap的地址偏移可以找到下一个链表节点bmap的地址，如此循环直到找到对应的key然后返回对应的val地址

##### 如何在map中添加元素
1. 如果当前map的flag是`hasWriting`，抛出异常 `concurrent map writes`
2. `h.flags ^= hashWriting`
3. 和访问map一样，遍历找到对应的key，如果存在就返回val地址
4. 如果key不存在，按顺序在hmap中的数组中找到未满的一个（每个hmap最多存储8对kv）
5. 找到key和value的地址，之前提到hmap中的kv存储方式是 kkkkvvvv，所以寻址方式也不同。给对应的tophash赋值，给key赋值，返回val地址
6. 如果hmap中的kv都已经存满了，就重新申请一个hmap，和链表添加新节点一样，然后再执行步骤3
7. `h.flags &^= hashWriting`

##### 如何删除map中的元素
1. 如果当前map的flag是`hasWriting`，抛出异常 `concurrent map writes`
2. `h.flags ^= hashWriting`
3. 同上遍历找到key的地址
4. 将key，val都设置为nil，如果是引用类型将对应地址的内存也清除
5. 将tophash对应的位置的值置为空标识
6. hmap.bucketCnt - 1
7. `h.flags &^= hashWriting`

##### 迭代器
```go
type hiter struct {
	key         unsafe.Pointer // Must be in first position.  Write nil to indicate iteration end (see cmd/internal/gc/range.go).
	value       unsafe.Pointer // Must be in second position (see cmd/internal/gc/range.go).
	t           *maptype
	h           *hmap
	buckets     unsafe.Pointer // bucket ptr at hash_iter initialization time
	bptr        *bmap          // current bucket
	overflow    *[]*bmap       // keeps overflow buckets of hmap.buckets alive
	oldoverflow *[]*bmap       // keeps overflow buckets of hmap.oldbuckets alive
	startBucket uintptr        // bucket iteration started at
	offset      uint8          // intra-bucket offset to start from during iteration (should be big enough to hold bucketCnt-1)
	wrapped     bool           // already wrapped around from end of bucket array to beginning
	B           uint8
	i           uint8
	bucket      uintptr
	checkBucket uintptr
}
```
1. 随机取一个startBucket，所以map的遍历顺序是随机的
2. 如果当前map的flag是`hasWriting`，抛出异常 `concurrent map iteration and map write`
2. 取到当前的bucket的bmap（bptr），遍历bptr中的所有key和value
3. 取当前的bptr的下一个，遍历bptr中的所有key和value，直到bptr为空
4. 取下一个bucket，重复2.3两个步骤，直到遍历完所有bucket

##### 如何判断一个map的负载
* Go map的负载因子值为6.5，当前的元素个数记为count，那么当 count > 6.5 * (1<<B) 表示需要负载过重，需要进行扩容。这里相当于取的是hash冲突的平均值，因此也有可能当前的hash映射冲突非常严重，但并没有触发扩容。
* Go map还有另外一个扩容策略叫tooManyOverflowBuckets，计算公式：noverflow >= uint16(1)<<(B&15) ，noverflow的增长非线性（见下面代码），这个策略的思想就是在map容量很小的时候对hash冲突容忍度低，很容易就要扩容，随着map容量扩容到很大时B>15，之后noverflow越难增长，也就意味着扩容所要求的hash冲突数量就越多。
```go
if h.B < 16 {
	h.noverflow++
	return
}
// Increment with probability 1/(1<<(h.B-15)).
// When we reach 1<<15 - 1, we will have approximately
// as many overflow buckets as buckets.
mask := uint32(1)<<(h.B-15) - 1
// Example: if h.B == 18, then mask == 7,
// and fastrand & 7 == 0 with probability 1/8.
if fastrand()&mask == 0 {
	h.noverflow++
}
```
##### Go map如何做扩容


### 情报

#### uintptr
在go中uintptr是一个build-in类型，底层是一个int类型，源码中描述uintptr是能够表示所有的指针类型，也就是uintptr可以用来表示内存地址，返回值是以字节为单位
#### unsafe.Pointer
在go中unsafe.Pointer可以表示任何类型的指针，源码中给出了四种Pointer的使用方式：
* A pointer value of any type can be converted to a Pointer.
* A Pointer can be converted to a pointer value of any type.
* A uintptr can be converted to a Pointer.
* A Pointer can be converted to a uintptr.
总结来说就是Pointer可以转换为任意类型的指针，也可以直接和内存地址uintptr互转，这也正是为什么包名叫做unsafe，通过代码直接操作内存地址相对更容易出错，所以使用时要小心
#### unsafe.Pointer + uintptr
根据上述两个情报，我们可以像C语言一样直接使用指针自增来访问变量，以下代码简单展示了通过指针自增来遍历数组：
```go
func main()  {
    a := [...]int {1,2,3,4}
    for p := uintptr(unsafe.Pointer(&a[0]));p <= uintptr(unsafe.Pointer(&a[3])); p+=unsafe.Sizeof(a[0]) {
        println(*(*int)(unsafe.Pointer(p)))
    }
}
```
