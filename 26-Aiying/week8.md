# 本周总结

1. 做了个 `weekly-cli` 小工具，能统计 Markdown 文件数、行数和字符数
2. 把之前的小程序修好了，还做了词频统计和函数提取
3. 练了 Git 分支、合并和 push，也试了静态页面和 Go 的最小 HTTP 服务

# 下周计划

1. 把 HTTP 收个尾，开始学 MySQL
2. 跟着培养计划继续走

---

# 知识分享

## go语言基础之map

> ### 0.what
>
> `map`是go语言中**键值对集合**，类比“通讯录”和“字典”
>
> ```
> 名字（key）  →  内容（value）
> "username"   →  "Aiying"
> "password"   →  "123456"
> ```
>
> ### 1.定义map
>
> ```
> map[键的类型]值得类型//var userInfo map[string]string
> ```
>
> ### 2.创建并初始化
>
> ```go
> userInfo := map[string]string{
> 	"username": "Aiying",
> 	"password": "123456",
> }
> ```
>
> **最后一个元素后面的逗号不能省略，因为右花括号 `}` 另起了一行**
>
> 还可以使用make进行初始化，写起来有点麻烦
>
> ```
> m := make(map[键的类型]值的类型，[容量])
> m["张三"] = 90//向里面放入键值对，一对一对ide放
> ```
>
> ### 3.常用操作
>
>
> ```go
> package main
> 
> import "fmt"
> 
> func main() {
> 	userInfo := map[string]string{
> 		"username": "Aiying",
> 		"password": "123456",
> 	}
> 
> 	// 取值
> 	fmt.Println(userInfo["username"]) // Aiying
> 
> 	// 新增或修改
> 	userInfo["age"] = "18"
> 	userInfo["password"] = "656555"
> 
> 	// 删除
> 	delete(userInfo, "age")
> 
> 	// 判断是否存在
> 	value, ok := userInfo["username"]
> 	if ok {
> 		fmt.Println("存在", value)
> 	} else {
> 		fmt.Println("不存在")
> 	}
> 
> 	// 遍历
> 	for key, value := range userInfo {
> 		fmt.Println(key, value)
> 	}
> 
> 	// 长度
> 	fmt.Println(len(userInfo)) // 2
> }
> ```
>
> 
>
> 