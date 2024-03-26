# 安装naiveproxy

***以搬瓦工ubuntu(22.04)系统为例***

***使用root用户进行操作***

## 准备工作

1. ```
    unminimize
    ```

2. ```
    reboot
    ```

3. ```
    apt update
    ```

4. ```
    apt upgrade
    ```

5. ```
    reboot
    ```

    

## 安装

1. ```
    wget https://go.dev/dl/go[version].linux-amd64.tar.gz
    rm -rf /usr/local/go && tar -C /usr/local -xzf go[version].linux-amd64.tar.gz
    nano /etc/profile
    export PATH=$PATH:/usr/local/go/bin
    source /etc/profile
    go version
    reboot
    ```

2. ```
    go install github.com/caddyserver/xcaddy/cmd/xcaddy@latest
    ```

3. ```
    ~/go/bin/xcaddy build --with github.com/caddyserver/forwardproxy@caddy2=github.com/klzgrad/forwardproxy@naive
    ```

    

## 服务端配置文件

1. ```
    touch Caddyfile
    ```

    

2. ```
    nano Caddyfile 
    ```

    

3. 填写如下内容到Caddyfile并保存

   ```
   :443, example.example.com #你的域名
   tls example@example.com #你的邮箱
   route {
           forward_proxy {
                   basic_auth user password #用户名和密码
                   hide_ip
                   hide_via
                   probe_resistance
           }
           reverse_proxy https://demo.cloudreve.org { #伪装网址
                   header_up Host {upstream_hostport}
           }
   }
   ```

4. ```
    ./caddy fmt --overwrite
    ```

    

## 前端运行caddy，验证配置并获取证书

1. ```
    setcap cap_net_bind_service=+ep ./caddy
    ./caddy run
    ```
    
2. 当显示 `certificate obtained successfully` 表示caddy获取证书成功
3. `ctrl + c` 停止caddy

## 后端运行caddy

### 方法一(不推荐)

**操作简单，只是单纯的后台运行，不是守护进程（不会开机自启），服务器每次重启后需要手动执行**

```
./caddy start
```



### 方法二

[caddy配置守护进程（开机自启）](https://github.com/klzgrad/naiveproxy/wiki/Run-Caddy-as-a-daemon)