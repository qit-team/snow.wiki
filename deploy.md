## 简介
Go语言是一门编译型语言，Go包自带编译器功能（支持交叉编译），编译成可执行二进度文件。
 
## 编译
框架自带了一个建议的编译脚本，执行后生成可执行二进制文件，文件默认路径 build/bin/snow
### 自带编译脚本
```shell
sh build/shell/build.sh
```
### 交叉编译
交叉编译，顾名思义，就是在某个系统编译出在另外一个系统架构的可执行二进制文件。
```shell
GOOS={$os} GOARCH={$arch} go build -o {$target} main.go
```
## 服务启动
```
build/bin/snow -a api  #启动Api服务
build/bin/snow -a cron #启动Cron任务调度服务
build/bin/snow -a job  #启动队列调度服务 
```
### 启动参数
```text
-a 启动的应用类型，api表示HTTP服务，job表示队列服务，cron表示Crontab任务调取服务，不传使用默认值api
-v 启动版本号
-c 配置文件路径，默认读取当前所在用户目录下的.env
-p 启动服务的进程号存放目录，注意是目录，如-a传的是api，则进程号的路径是：目录+api.pid
-queue 当-a为job时有用，表示启用消费的topic，多个使用逗号分隔，主要是为了将队列拆分多机部署。
```
