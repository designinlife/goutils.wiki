# SubProcess 使用

*适用于本机执行 Shell 命令。*

## Usage

```go
package main

import (
    "github.com/designinlife/goutils"
    logger "github.com/sirupsen/logrus"
    "fmt"
    "time"
)

func main() {
    debugMode := true

    subp := goutils.NewSubProcessWithOption(goutils.SubProcessOption{
        Debug:   debugMode,
        Quiet:   true,
        Timeout: time.Minute * 30,
    })

    subp.AddCommand("whoami && hostname")

    exitCode, err := subp.Run()  // 也可以使用 RunWithWriter(w io.Writer) 捕获输出。

    if err != nil {
        subp.PrintCommands()
        logger.Errorf("[%s] Run exited. (code: %d, %v)", name, exitCode, err)
    } else {
        logger.Infof("[%s] Run OK. (duration: %s, #%d)", name, k, time.Since(startTime), exitCode)
    }
}
```
