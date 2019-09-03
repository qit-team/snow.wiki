### 升级
```shell
snow upgrade
```

### 版本
```shell
snow v
```

### 帮助
```shell
snow -h
```

### 新建项目
```shell
snow new {ProjectName} 
```

更多参数请看帮助
```shell
snow new -h
```

### 新建Model
```shell
# dsn获取有优先级，优先取命令行--dsn传入，其次取环境变量SNOW_DSN，最后取默认值root:123456@localhost:3306/test
snow model {ModelName} --dsn "root:123456@tcp(localhost:3306)/test"
# 可以通过指定--db即数据库名，去替换dsn中的数据库名
snow model {ModelName} -db test
```

更多参数请看帮助
```shell
snow model -h
```