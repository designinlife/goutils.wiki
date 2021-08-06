# HTTP 客户端使用

```go
package main

import (
    "github.com/designinlife/goutils"
    logger "github.com/sirupsen/logrus"
    "time"
)

func main() {
    httpclient := goutils.NewHttpClient()
    resp, err := httpclient.Post("http://127.0.0.1/api/test/post", &goutils.HttpRequest{
        Timeout: time.Second * 5,
        Text:    "test post body",
    })

    if err != nil {
        logger.Errorf("Post error: %v", err)
        return
    }

    logger.Debugf(resp.String())
}
```
