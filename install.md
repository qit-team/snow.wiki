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
cd $GOPATH/src
# 进入新项目的仓库地址+空间目录
cd my-github/my-space
# 下载源码包，保存为新项目名
git clone git@github.com/qit-team/snow.git my-project
# 进入项目根目录
cd my-project
# 替换为新项目的包命名空间
sh build/shell/replace.sh my-github/my-space/my-project
# 复制样例环境配置为当前环境配置
cp .env.example .env
```

## 编译
```shell
sh build/shell/build.sh
```

## 启动服务

### 本机
```shell
1. build/bin/snow -a api  #启动Api服务
2. build/bin/snow -a cron #启动Cron定时任务服务
3. build/bin/snow -a job  #启动队列调度服务
```

### Docker 
```shell
1. echo "127.0.0.1 api-demo.qd-docker.com >> /etc/hosts"
2. cd build/docker
3. docker-compose up --force-recreate -d # 启动容器,引用了热更新机制
4. docker exec -it go.demeo sh # 进入容器
```

注意事项：
如果使用本项目的GOPATH目录，需要先在Docker管理服务添加/go目录进File Sharing
 
## 新项目
新项目需要使用新的包命名空间，可以通过如下脚本批量修改本项目的包命名空间
```shell
sh build/shell/replace.sh {new_package_name}
```