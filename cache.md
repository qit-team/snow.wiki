
## 简介 
snow框架目前提供的缓存驱动，只支持redis，主要是因为公司业务特性，目前基本使用redis作为缓存服务，但是框架本身可支持扩展其他驱动。
 
## 目录
pkg/cache
## 支持驱动
Redis
 
## 缓存接口设计
驱动程序只需要实现如下的缓存接口，即可作为缓存驱动引入。
```golang
type Driver interface {
    Get(ctx context.Context, key string) (interface{}, error)
    GetMulti(ctx context.Context, keys ... string) (map[string]interface{}, error)
    Set(ctx context.Context, key string, value interface{}, ttl int) (bool, error)
    SetMulti(ctx context.Context, items map[string]interface{}, ttl int) (bool, error)
    Delete(ctx context.Context, key string) (bool, error)
    DeleteMulti(ctx context.Context, key ... string) (bool, error)
    Expire(ctx context.Context, key string, ttl int) (bool, error)
}
```
 
## 业务缓存使用规范
每一种业务类型的缓存，新建一个子目录，可以参考框架自带的bannerlistcache，不同的业务统一在app/caches/cache_key.go目录定义缓存前缀的key，这样既可以实现不同业务间不会出现缓存key冲突。
 
## 获取Cache对象
```
## diName表示依赖注入别名；driverType表示驱动类型；prefix表示缓存key的前缀；ttl表示缓存有效时间，单位秒
cache.NewCache(diName, driverType, prefix, ttl)
```
