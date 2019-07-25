## 推荐环境配置(Mac/Linux)
```shell
sudo vim ~/.bash_profile
export GOPATH="/go"
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
export GO111MODULE=on
export GOPROXY=https://goproxy.io
source ~/.bash_profile
```

## 安装
```shell
go get -u github.com/qit-team/snow/tool/snow
cd $GOPATH/src
snow new snow-demo
```

## 编译
```shell
cd snow-demo
sh build/shell/build.sh
```

## 启动
```shell
1. build/bin/snow -a api  #启动Api服务
2. build/bin/snow -a cron #启动Cron定时任务服务
3. build/bin/snow -a job  #启动队列调度服务
4. build/bin/snow -a command -m test  #执行名称为test的脚本任务
```

## 脚手架
### 升级
```shell
snow upgrade
```

### 帮助
```shell
snow -h
```

### 新建项目
```shell
snow new {ProjectName} 
```

```shell
# 查看new支持的可选参数
snow new -h
或者
snow n -h
```

### 新建Model
```shell
snow model {ModelName} --dsn "root:123456@localhost:3306/test?charset=utf8mb4"
# 假如你的数据库账号密码和IP端口与上述一致的化，可以不指定--dsn，直接指定--db即数据库名
snow model {ModelName} -db test
```

```shell
# 查看model支持的可选参数
snow model -h
或者
snow m -h
```
