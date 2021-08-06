# Path 工具

## 路径格式化

```go
package main

import (
    "github.com/designinlife/goutils"
    "fmt"
)

func main() {
    fmt.Println(goutils.WindowsPathNormalized("C:\\\\tmp\\a\\b\\\\c"))  // 去除多余的分隔符
    fmt.Println(goutils.UnixPathNormalized("/var//lib///tmp"))          // 去除多余的分隔符
    fmt.Println(goutils.PathNormalized("/var//lib///tmp"))              // 去除多余的分隔符 (跟随操作系统)
    fmt.Println(goutils.PathNormalized("C:/tmp//lib//"))                // 去除多余的分隔符 (跟随操作系统)
}
```

## 移除首尾的路径分隔符

```go
package main

import (
    "github.com/designinlife/goutils"
    "fmt"
)

func main() {
    fmt.Println(goutils.RemovePathSeparatorPrefix("/data/tmp"))     // 输出: data/tmp
    fmt.Println(goutils.RemovePathSeparatorSuffix("/data/tmp//"))   // 输出: /data/tmp
}
```
