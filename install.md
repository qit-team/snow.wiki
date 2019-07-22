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
snow new {project_name} 
# 可选参数
-d 指定项目的基础目录,最终生成项目的目录：-d指定的目录+project_name
-m 指定项目的ModuleName,可以理解为就是go.mod里面的ModuleName
-o 指定生成项目的所属用户
```