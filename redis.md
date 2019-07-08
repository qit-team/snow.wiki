
## 目录
pkg/redis

### 代码示例
```golang
## 代码路径pkg/redis/provider.go
func (p *Provider) Register(args ...interface{}) error {
   conf := args[0].(*config.Config)
   //注入redis
   client, err := NewRedisClient(conf.Redis)
   if err != nil {
      return err
   }
   container.App.SetSingleton(SingletonMain, client)
   return nil
}
```
## 注入Redis对象
要求必须先注入再获取，提供资源复用，不要直接调用New去重复实例化资源。
## 获取Redis对象
```golang
## 第一个参数为依赖注册别名，可选参数，未设置会选择默认的redis
redis := redis.GetRedis(redis.SingletonMain)
```
## 接口说明
函数的方法与Redis-API很接近，使用上问题不大，这里就不做说明了
