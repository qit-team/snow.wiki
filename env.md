
## 介绍
Snow 框架的所有配置的数据结构定义都保存在config目录。你可随时查看这些文件并熟悉都有哪些配置选项可供你使用。

## 环境配置
对于应用程序运行的环境来说，不同的环境有不同的配置通常是很有用的。 例如，你可能希望在本地使用的缓存驱动不同于生产服务器所使用的缓存驱动。

你的 .env 文件不应该提交到应用程序的源代码控制系统中，因为每个使用你的应用程序的开发人员 / 服务器可能需要有一个不同的环境配置。此外，在入侵者获得你的源代码控制仓库的访问权的情况下，这会成为一个安全隐患，因为任何敏感的凭据都被暴露了。

如果是团队开发，则可能希望应用程序中仍包含 .env.example 文件。因为通过在示例配置文件中放置占位值，团队中的其他开发人员可以清楚地看到哪些环境变量是运行应用程序所必需的。你也可以创建一个 .env.testing 文件，当运行单元测试时，加载此配置文件。

## 文件路径
默认使用根目录的.env配置文件，可以在启动服务时添加命令参数 `-c "{path}"` 传入配置文件的路径

## 配置文件格式
目前基于toml的语义化配置文件格式，更多的样例请参考：[https://github.com/toml-lang/toml](https://github.com/toml-lang/toml)
 
## 常用方法
```
## 获取启动命令配置
config.GetOptions()
 
## 获取全局配置
config.GetConf()
 
## 是否开启调试模式
config.IsDebug()
 
## 当前环境模式
config.GetEnv()
 
## 是否与输入环境模式一致
config.IsEnvEqual(config.ProdEnv)
```
## 示例
```toml
LogHandler = "file" # 日志输出方式 file表示文件输出  stdout表示标准输出
LogDir = "/go/src/github.com/qit-team/snow/logs" # 日志目录
LogLevel = "debug" # 日志等级：只有大于等于此等级的日志才会输出
Debug = true # 调试模式
Env = "local" # local-本地 develop-开发 beta-预发布 production-线上

[Db]
Driver = "mysql" # 数据库驱动

[Db.Option]
MaxConns = 128 # 连接池，最大连接数
MaxIdle = 32 # 最大空闲连接数
IdleTimeout = 180 # 空闲连接回收时间 second
Charset = "utf8mb4" # 字符集
ConnectTimeout = 3 # 连接超时时间 second

[Db.Master]
Host = "127.0.0.1"
Port = 3306
User = "root"
Password = "123456"
DBName = "test"

[[Db.Slaves]] # 从库1 没有从库可不配置
Host = "127.0.0.1"
Port = 3306
User = "root"
Password = "123456"
DBName = "test"
 
[[Db.Slaves]] # 从库2
Host = "127.0.0.1"
Port = 3306
User = "root"
Password = "123456"
DBName = "test"

[Api]
Host = "0.0.0.0" # HTTP服务监听的地址
Port = 8000 # HTTP服务监听的端口

[Cache]
Driver = "redis" # 默认的缓存驱动类型

[Redis.Master]
Host = "127.0.0.1" 
Port = 6379
Password = "" # 密码，没有可配置为空
DB = 0 # 选择几号库 默认为0
 
[[Redis.Slaves]]
Host = "127.0.0.1"
Port = 6379
Password = ""
DB = 0

[Redis.Option]
MaxIdle = 64 # 最大空闲连接数
MaxConns = 256 # 连接池，最大连接数
IdleTimeout = 180 # 空闲连接回收时间 second
ConnectTimeout = 1 # 连接超时时间
ReadTimeout = 1 # 读超时时间
WriteTimeout = 1 # 写超时时间

[AliMns] 
Url =  "" # 实例URL
AccessKeyId = "" # ak 
AccessKeySecret = "" # sk
```
