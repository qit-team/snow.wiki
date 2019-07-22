
## 核心组件目录
github.com/qit-team/snow-core/redis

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
## 注册Redis对象
要求必须先注册再获取，简介的依赖注入的思想。通过将redis实例注册到容器中的一个别名上，后续使用直接通过别名从容器中获取。主要有以下几个好处：  
- 单例模式，复用；
- 将资源松耦合，特别方便后续单测的一些场景；

## 获取Redis对象
```golang

## 第一个参数为依赖注册别名，可选参数，未设置会选择默认的redis
redis := redis.GetRedis(redis.SingletonMain)
```
## 接口说明
函数的方法与Redis-API很接近，使用上问题不大，这里就不做说明了
