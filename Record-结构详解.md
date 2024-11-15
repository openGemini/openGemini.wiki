```go
type Record struct {
        Schema  Schemas  // 元数据部分，存储列名称，列类型信息
	ColVals []ColVal // 存储每列的数据
}

type Schemas []Field

type Field struct {
	Type int    // 列类型支持: float64, int64, string, bool
	Name string // 列名称
}

type ColVal struct {
	Val          []byte     // 顺序存储的所有行的二进制数据，对于空行 Val 中不记录任何信息
	Offset       []uint32   // 只针对string类型字段有效，由于string类型是变长的，需要记录每行数据在 Val 中的偏移量
	Bitmap       []byte     // 用于处理空行，用一个bit位表示某行数据是否为空，每个字节内部，按小端序计算
	BitMapOffset int        // 通常为0 ， 用于处理 Bitmap 拆分，裁剪等场景，表示前N个bit位无效
	Len          int        // 数据行数
	NilCount     int        // 空行数量
}
```

##### Filed.Type 取值

|字段类型|取值|
|--|--|
|int64|1|
|float64|3|
|string|4|
|boolean|5|
|tag|6|

- tag 为特殊类型，用于指定该列为tag，tag列对应的基本类型为string

##### Record 有效性校验

- Schema中，除了time列外，其他列应该是按字段序排列，time列始终是最后一列
- time 列不能包含空值，即：bitmap 全 1, 且 `ColVal.NilCount == 0`
- 每列的数据行数必须是相等的（空行用bitmap标识）,即 ColVal.Len 都相同
- 对于string和tag 类型的列: `ColVal.Len == len(ColVal.Offset)`

##### 空行举例: 写入三行int64数据，第二行为空

```
// 写入  1 空 2  三个值
type ColVal struct {
	Val          []byte     // 16字节，大端模式：0000 0001 0000 0002
	Offset       []uint32   // 非string，无数据
	Bitmap       []byte     // 1个字节，bit位为：0 0 0 0 0 1 0 1
	BitMapOffset int        // 0
	Len          int        // 3
	NilCount     int        // 1
}
```

##### string 类型举例
```
// 写入  aa bbb cccc  三个值
type ColVal struct {
	Val          []byte     // 9字节： []byte(aabbbccc)
	Offset       []uint32   // 三个值：0,2,5
	Bitmap       []byte     // 1个字节，bit位为：0 0 0 0 0 1 1 1
	BitMapOffset int        // 0
	Len          int        // 3
	NilCount     int        // 0
}
```
