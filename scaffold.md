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