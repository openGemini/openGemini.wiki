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
	Bitmap       []byte     // 用于处理空行，用一个bit位表示某行数据是否为空
	BitMapOffset int        // 通常为0 ， 用于处理 Bitmap 拆分，裁剪等场景，表示前N个bit位无效
	Len          int        // 数据行数
	NilCount     int        // 空行数量
}
```

