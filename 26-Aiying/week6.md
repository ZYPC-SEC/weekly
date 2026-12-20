# 本周总结

1.制作界面原型图

2.继续学习go语言

# go语言基础之流程控制

> 和c会在一些小细节上有点不一样

## if else

> 格式：
>
> ```
> if 表达式1 {
> 分支1
> } else if 表达式2 {
> 分支2
> } else{
> 分支3
> }
> ```
>
> **注意：**
>
> <mark>Go语言规定与`if`匹配的左括号`{`必须与`if和表达式`放在同一行，`{`放在其他位置会触发编译错误。 同理，与`else`匹配的`{`也必须与`else`写在同一行，`else`也必须与上一个`if`或`else if`右边的大括号在同一行。</mark>~~我真心觉得这样很丑 而且看着很费眼睛~~

## for循环结构

> 格式：
>
> ```
> for 初始语句;条件表达式;结束语句{
>  循环体语句
> }
> ```
>
> for循环的初始语句和结束语句都可以省略，例如：
>
> ```
> func forDemo3() {
> 	i := 0
> 	for i < 10 {
> 		fmt.Println(i)
> 		i++
> 	}
> }
> ```

## <mark>for range（键值循环）</mark>

> yangqi

> 使用`for range`遍历数组、切片、字符串、map 及通道（channel）。
>
> ```
> for i := range 5 {
> 	fmt.Println(i)
> }
> 
> for range 2 {
> 	fmt.Println("《Go语言之路》上市啦！")
> }
> ```
>
> 输出
>
> ```
> 0
> 1
> 2
> 3
> 4
> 《Go语言之路》上市啦！
> 《Go语言之路》上市啦！
> ```

## switch case

> ```
> func switchDemo1() {
> 	finger := 3
> 	switch finger {
> 	case 1:
> 		fmt.Println("大拇指")
> 	case 2:
> 		fmt.Println("食指")
> 	case 3:
> 		fmt.Println("中指")
> 	default:
> 		fmt.Println("无效的输入！")
> 	}
> }
> ```
>
> 
>
> 和C语言有差异的地方如下
>
> 1. 一个分支可以有多个值，多个case值中间使用英文逗号分隔。
>
>    ```
>    func testSwitch3() {
>    	switch n := 7; n {
>    	case 1, 3, 5, 7, 9:
>    		fmt.Println("奇数")
>    	case 2, 4, 6, 8:
>    		fmt.Println("偶数")
>    	default:
>    		fmt.Println(n)
>    	}
>    }
>    ```
>
> 2. 分支还可以使用表达式，这时候switch语句后面不需要再跟判断变量
>
> 3. **`fallthrough`**语法可以执行满足条件的case的下一个case，是为了兼容C语言中的case设计的
>
>    C 默认会“穿透”（fall through），不会自动停在下一个 `case` 前面,直到遇到break。
>
>    ```
>    func switchDemo5() {
>    	s := "a"
>    	switch {
>    	case s == "a":
>    		fmt.Println("a")
>    		fallthrough
>    	case s == "b":
>    		fmt.Println("b")
>    	case s == "c":
>    		fmt.Println("c")
>    	default:
>    		fmt.Println("...")
>    	}
>    }
>    ```
>
>    输出：
>
>    ```
>    a
>    b
>    ```

## goto break continue

> 同c语言

# Go语言基础之数组

## 初始化

> 一般情况下我们可以让编译器根据初始值的个数自行推断数组的长度
>
> ```
> func main() {
> 	var testArray [3]int
> 	var numArray = [...]int{1, 2}
> 	var cityArray = [...]string{"北京", "上海", "深圳"}
> 	fmt.Println(testArray)                          //[0 0 0]
> 	fmt.Println(numArray)                           //[1 2]
> 	fmt.Printf("type of numArray:%T\n", numArray)   //type of numArray:[2]int
> 	fmt.Println(cityArray)                          //[北京 上海 深圳]
> 	fmt.Printf("type of cityArray:%T\n", cityArray) //type of cityArray:[3]string
> }
> ```

## 数组的遍历

> ```
> func main() {
> 	var a = [...]string{"北京", "上海", "深圳"}
> 	// 方法1：for循环遍历
> 	for i := 0; i < len(a); i++ {
> 		fmt.Println(a[i])
> 	}
> 
> 	// 方法2：for range遍历
> 	for index, value := range a {
> 		fmt.Println(index, value)
> 	}
> }
> ```
>
> 多维数组的遍历
>
> ```
> func main() {
> 	a := [3][2]string{
> 		{"北京", "上海"},
> 		{"广州", "深圳"},
> 		{"成都", "重庆"},
> 	}
> 	for _, v1 := range a {
> 		for _, v2 := range v1 {
> 			fmt.Printf("%s\t", v2)
> 		}
> 		fmt.Println()
> 	}
> }
> ```

## 数组是值类型

> C语言中的传值调用

> 数组是值类型，赋值和传参会复制整个数组。因此改变副本的值，不会改变本身的值。



# go语言基础之切片

## 基于数组构造切片

> 切片是一个引用类型，它的内部结构包含**`地址`**、`长度`和`容量`
>
> **`a[i:j]` 左闭右开；**`len = j - i`；`cap` 是从起点 i 数到数组末尾的长度；
>
> ```
> func main() {
> 	a := [5]int{1, 2, 3, 4, 5}//切片的声明
> 	s := a[1:3]  // s := a[low:high]，切片表达式
> 	fmt.Printf("s:%v len(s):%v cap(s):%v\n", s, len(s), cap(s))
> }
> ```
>
> 

## 使用make函数构造切片

> 如果需要动态的创建一个切片，我们就需要使用内置的`make()`函数，格式如下：
>
> ```
> make([]T, size, cap)
> ```
>
> size:切片中元素的数量

## 切片的复制拷贝

> 拷贝前后两个变量共享底层数组，对一个切片的修改会影响另一个切片的内容，这点需要特别注意。
>
> ```
> func main() {
> 	s1 := make([]int, 3) //[0 0 0]
> 	s2 := s1             //将s1直接赋值给s2，s1和s2共用一个底层数组
> 	s2[0] = 100
> 	fmt.Println(s1) //[100 0 0]
> 	fmt.Println(s2) //[100 0 0]
> }
> ```

## 切片的遍历

> 同数组

append()方法为切片添加元素

> ```go
> func main(){
> 	var s []int
> 	s = append(s, 1)        // [1]
> 	s = append(s, 2, 3, 4)  // [1 2 3 4]
> 	s2 := []int{5, 6, 7}  
> 	s = append(s, s2...)    // [1 2 3 4 5 6 7]
> }
> ```

# go语言fmt.Printf等的使用

> 作用相当于printf和scanf的格式化I/O
>
> 主要分为向外输出和获取输入

## 函数

> 把 `fmt` 想象成一个**快递员**
>
> | 函数                          | 类比                             | 操作                                             |
> | ----------------------------- | -------------------------------- | ------------------------------------------------ |
> | fmt.Print(...)                | 直接把内容投到**你家门口的信箱** |                                                  |
> | fmt.Fprint(w, ...)            | 先问你“**这次要投到哪儿？**”     | "F"就是可以自己指定输出目的地，讲目的地填在`w`里 |
> | fmt.Fprintf(w, "...%s...", x) | 投递前先按模板填好 `%s`，再投    | 多了模板参数（%s %d %T)                          |
> | fmt.Fprintln(w, ...)          | 投递完再盖一个“换行”标记         | 末尾加`\n`，个参数之间加空格                     |
>
> ### Fprint
>
> > `Fprint`系列函数会将内容输出到一个`io.Writer`接口类型的变量`w`中，我们通常用这个函数往文件中写入内容。
> >
> > ```
> > func Fprintf(w io.Writer, format string, a ...interface{}) (n int, err error)
> > ```
> >
> > | 部分               | 直白解释                                   |
> > | ------------------ | ------------------------------------------ |
> > | `w io.Writer`      | 目的地，必须给                             |
> > | `format string`    | 模板，比如 `"你好 %s"`                     |
> > | `a ...interface{}` | 要填进模板的值，几个都行、类型随便         |
> > | `n int`            | **成功写进去多少字节**（是字节，不是字数） |
> > | `err error`        | 有没有出错，没出错是 `nil`                 |
> >
> > eg:
> >
> > ```
> > // 向标准输出写入内容
> > fmt.Fprintln(os.Stdout, "向标准输出写入内容")
> > fileObj, err := os.OpenFile("./xx.txt", os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)//创建文件
> > if err != nil {
> > 	fmt.Println("打开文件出错，err:", err)
> > 	return
> > }
> > name := "沙河小王子"
> > // 向打开的文件句柄中写入内容
> > fmt.Fprintf(fileObj, "往文件中写如信息：%s", name)
> > ```
>
> ### Sprint
>
> > **`Sprint`**系列函数会把传入的数据生成并返回一个字符串,内容写入一个 `string` 后返回，屏幕上没有输出(系列类比print系列 用法一致)
>
> ### Errorf
>
> > `Errorf`函数根据format参数生成格式化字符串并返回一个包含该字符串的错误。
> >
> > ```
> > func Errorf(format string, a ...interface{}) error
> > ```
> >
> > 通常使用这种方式来自定义错误类型，例如：
> >
> > ```
> > err := fmt.Errorf("这是一个错误")
> > ```
>
> ### 格式化占位符
>
> > | 占位符 | 说明                               |
> > | ------ | ---------------------------------- |
> > | %v     | 值的默认格式表示                   |
> > | %+v    | 类似%v，但输出结构体时会添加字段名 |
> > | %#v    | 值的Go语法表示                     |
> > | %T     | 打印值的类型                       |
> > | %%     | 百分号                             |
> > | %t     | true或false                        |
> > | %9.2f  | 宽度9，精度2                       |
> >
> > eg:
> >
> > ```go
> > fmt.Printf("%v\n", 100)
> > fmt.Printf("%v\n", false)
> > o := struct{ name string }{"小王子"}
> > fmt.Printf("%v\n", o)
> > fmt.Printf("%#v\n", o)
> > fmt.Printf("%T\n", o)
> > fmt.Printf("100%%\n")
> > ```
> >
> > 输出结果如下：
> >
> > ```bash
> > 100
> > false
> > {小王子}
> > struct { name string }{name:"小王子"}
> > struct { name string }
> > 100%
> > ```
>
> ### Scanf
>
> > 同c语言，用法一致
>
> ### Scanln
>
> > 类似scan遇到换行时才停止扫描。最后一个数据后面必须有换行或者到达结束位置。
> >
> > 类似c语言中的fgets
>
> ### bufio.NewReader
>
> > 有时候我们想完整获取输入的内容，而输入的内容可能包含空格，这种情况下可以使用`bufio`包来实现。
>
> ### Fscan系列
>
> > 这几个函数功能分别类似于`fmt.Scan`、`fmt.Scanf`、`fmt.Scanln`三个函数，只不过它们不是从标准输入中读取数据而是从`io.Reader`中读取数据。
>
> ### Sscan系列
>
> > 这几个函数功能分别类似于`fmt.Scan`、`fmt.Scanf`、`fmt.Scanln`三个函数，只不过它们不是从标准输入中读取数据而是从指定字符串中读取数据。



