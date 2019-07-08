
## 简介
任务调度基于开源github.com/robfig/cron进行实现。
 
## 文档
https://godoc.org/github.com/robfig/cron
 
## 目录路径
app/console
 
## 注册任务调取示例
```golang
func RegisterSchedule(c *cron.Cron) {
   //c.AddFunc("0 30 * * * *", test)
   //c.AddFunc("@hourly", test)
   c.AddFunc("@every 10s", test)
}
 
func test() {
   fmt.Println("run test")
}
```
