# SSH/SFTP 使用

## SSH

```go
package main

import (
    "github.com/designinlife/goutils"
    logger "github.com/sirupsen/logrus"
)

func main() {
    client := NewSSHClient("127.0.0.1", 22, "root", "~/.ssh/id_rsa", false, SSHOptionWithTimeout(time.Second*15))

    defer client.Close()

    exitcode, err := client.Run("whoami")

    if err != nil {
        logger.Errorf("Run error: %v", err)
    }

    logger.Infof("exit: %d", exitcode)
}
```

## SSH via Tunnel

```go
package main

import (
    "github.com/designinlife/goutils"
    logger "github.com/sirupsen/logrus"
)

func main() {
    // 通过 Server 连接 Remote 主机 ...
    client := NewSSHClient("127.0.0.1", 0, "root", "~/.ssh/id_rsa", false, SSHOptionWithTunnel(&SSHTunnel{
        Local:  &SSHTunnelEndpoint{Host: "127.0.0.1", Port: 0},
        Remote: &SSHTunnelEndpoint{Host: "10.8.0.2", Port: 22},
        Server: &SSHTunnelEndpoint{Host: "192.168.1.1", Port: 22},
    }))

    defer client.Close()

    exitcode, err := client.Run("whoami")

    if err != nil {
        logger.Errorf("Run error: %v", err)
    }

    logger.Infof("exit: %d", exitcode)
}
```

## SSH via Proxy

```go
package main

import (
    "github.com/designinlife/goutils"
    logger "github.com/sirupsen/logrus"
)

func main() {
    // 通过 Server 连接 Remote 主机 ...
    client := NewSSHClient("127.0.0.1", 0, "root", "~/.ssh/id_rsa", false, SSHOptionWithProxy("socks5://127.0.0.1:1080"))

    defer client.Close()

    exitcode, err := client.Run("whoami")

    if err != nil {
        logger.Errorf("Run error: %v", err)
    }

    logger.Infof("exit: %d", exitcode)
}
```

## SFTP

```go
package main

import (
    "github.com/designinlife/goutils"
    logger "github.com/sirupsen/logrus"
)

func main() {
    client := NewSSHClient("127.0.0.1", 22, "root", "~/.ssh/id_rsa", false, SSHOptionWithTimeout(time.Second*15))

    defer client.Close()

    err := client.Upload("d:/tmp/php-8.0.7.tar.gz", "/root/php-8.0.7.tar.gz")

    if err != nil {
        logger.Errorf("Upload error: %v", err)
    }
}
```
