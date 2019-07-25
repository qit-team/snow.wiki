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

查看new支持的可选参数，n是new的别名
```shell
snow n -h
```

### 新建Model
```shell
# dsn获取有优先级，优先取命令行--dsn传入，其次取环境变量SNOW_DSN，最后取默认值root:123456@localhost:3306/test
snow model {ModelName} --dsn "root:123456@localhost:3306/test"
# 可以通过指定--db即数据库名，去替换dsn中的数据库名
snow model {ModelName} -db test
```

查看model支持的可选参数，m是model的别名
```shell
snow m -h
```