# LAB6-CACHE

## Part A:Writing a Cache Simulator

### 参数说明
组相连高速缓存的三个主要参数：
- S：组数
- E：每组的行数
- B：2^b,块大小

### 设计思路
- 整个高速缓存的结构可以看做是一个二维数组，每个数组项对应于一个高速缓存行的变长结构体。
- 二维数组的行对应高速缓存的组，列对应高速缓存的每一行的指针。
- 高速缓存行的结构设计：
1. 由于块大小由参数确定，因此该结构体应该是一个变长结构体。
2. 高速缓存的替换算法是LRU，因此结构体内应包含LRU计数位，可以直接用long型变量来表示。
```C
struct cache_entry {
	bool valid;
	*void key;
	long LRU_count;
	char b[0];
}
```