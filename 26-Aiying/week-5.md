# 11.30-12.1

## 总结

试着学习了一下web架构 但貌似学偏了 做了两天ppt? 搞了一堆超链接？老感觉方向偏了 

# 12.2

## 互联网的工作原理

> ### 客户端和服务器
>
> > - 客户端是指典型的网络用户连接到互联网的**设备**（例如，连接到 Wi-Fi 的计算机或连接到移动网络的手机）以及这些设备上可用的**网络访问软件**（通常是 Firefox 或 Chrome 等网络浏览器）。
> > - 服务器是存储网页、网站或应用程序的**计算机**。当客户端想要访问某个网页时，网页代码的副本会从服务器下载到客户端计算机上，然后由浏览器渲染并显示给用户。
>
> ### 网络数据传输条件
>
> > 互联网
> >
> > **TCP/IP**：TCP--三次握手，负责端到端的可靠传输；IP--寻址+路由，负责把包从A主机送到B主机。
> >
> > ```
> > 应用层：HTTP
> > 传输层：TCP（端口）
> > 网络层：IP（IP地址）
> > 链路层：MAC（网卡地址）
> > ```
> >
> > **DNS**（域名系统）：网站的地址簿。当您在浏览器中输入网址时，浏览器会先查询 DNS 以找到网站的 IP 地址（即服务器的实际地址），然后才能访问该网站=
> >
> > **HTTP**：超文本传输协议(HTTP) 是一种应用层[协议](https://developer.mozilla.org/en-US/docs/Glossary/Protocol)，它定义了一种供客户端和服务器相互通信的语言，详细见下。
> >
> > 文件：主要分两类.
> >
> > ```
> > 代码：网站主要由 HTML、CSS 和 JavaScript 构建而成——这些是网站编写所使用的不同编程语言，浏览器会解释这些语言并将其组装成网页以显示给用户。
> > 资源：这是网站上显示的所有其他项目（例如图像、音乐、视频、Word 文档和 PDF）的统称，这些项目不是浏览器解释的代码。
> > ```
>
> ### 具体过程
>
> > 在浏览器中输入网址（严格来说是**URL**的一部分）
> > |
> > 浏览器向**DNS服务器**查询，找到网站所在服务器的真实地址
> > |
> > 浏览器向服务器发送**HTTP**请求消息，要求服务器将网站副本发送给客户端
> > （此消息以及客户端和服务器之间发送的所有其他数据都通过**TCP/IP协议**经由你的互联网连接发送）
> > |
> > 服务器批准客户端的请求，向客户端发送“200 OK”消息，然后开始将网站文件作为一系列称为数据包的小块发送到浏览器。
> > |
> > 浏览器将这些小块数据组装成完整的网页并显示给你 
>
> ### HTTP基础知识
>
> > 1.定义
> >
> > **HTTP** 是一种用作获取诸如 HTML 文档这类资源的[协议](https://developer.mozilla.org/zh-CN/docs/Glossary/Protocol)。
> >
> > 2.常见HTTP方法
> >
> > | 方法     | 作用     | 例子             |
> > | -------- | -------- | ---------------- |
> > | **GET**  | 查询数据 | 获取记录列表     |
> > | **POST** | 新建数据 | 创建一条记录     |
> > | PUT      | 整体替换 | 完整更新一条记录 |
> > | PATCH    | 局部修改 | 修改记录状态     |
> > | DELETE   | 删除数据 | 删除一条记录     |
> >
> > 状态码
> >
> > 2xx  成功；  3xx  重定向或缓存；  4xx  客户端请求有问题；  5xx服务器处理出错
> >
> > 302 临时重定向
> >
> > 
>
> ###         URL
>
> > 1.定义
> >
> > URL （统一资源定位符）是互联网上唯一资源的地址。它是[浏览器](https://developer.mozilla.org/en-US/docs/Glossary/Browser)用来检索已发布资源（例如HTML页面、CSS文档、图像等）的**关键机制之一。**
> >
> > 2.URL的结构
> >
> > ```
> > http://www.example.com:80 /path/to/myfile.html?key1=value1&key2=value2#SomewhereInTheDocument
> > ```
> >
> > 这么长一串 很不好搞是不是 依旧拆分一下
> >
> > + 协议
> >
> >   ```
> >   http
> >   ```
> >
> >   URL 的第一部分是**协议**,通常，网站的协议是 HTTPS 或 HTTP（其不安全的版本）
> >
> > + 主机名
> >
> >   ```
> >   www.example.com:80
> >   ```
> >
> >   接下来是*授权信息*，它与协议方案之间用字符模式分隔`://`。授权信息包含*域名*（例如，`www.example.com`）和*端口*（`80`），两者之间用冒号分隔`:`。
> >
> >   域名指示正在请求哪个 Web 服务器
> >
> >   端口号表示用于访问 Web 服务器资源的技术“入口”。如果 Web 服务器使用 HTTP 协议的标准端口（**HTTP 使用 80 端口，HTTPS 使用 443 端口**）来授予对其资源的访问权限，则通常省略端口号。否则，端口号是必需的。
> >
> >   **注意：** 协议和授权机构之间的分隔符是冒号`://`。冒号将协议与 URL 的下一部分分隔开，而`//`表示 URL 的下一部分是授权机构。
> >
> > + 资源路径
> >
> >   ```
> >   /path/to/myfile.html
> >   ```
> >
> >   指向 Web 服务器上资源的路径
> >
> > + 查询参数
> >
> >   ```
> >   ?key1=value1&key2=value2
> >   ```
> >
> >   不同参数之间用`&`分隔
> >
> > + 锚
> >
> >   ```
> >   #SomewhereInTheDocument
> >   ```
> >
> >   `#SomewhereInTheDocument` 指向资源内部的某个位置，类似“书签”、
> >
> >   值得注意的是，**#**后面的部分（也称为**片段标识符**）永远不会随请求一起发送到服务器。

## CSS

> 界面外观

## React

> 1.what
>
> React 最根本的两个想法：**组件化**和**声明式**。页面被拆成一个个可复用的组件，像搭积木一样组成一棵树
>
> 2.function
>
> React 就是用函数把「数据」映射成「界面」，数据变了界面自动重算；配合 CSS，组件负责结构，CSS 负责长相，两者互不干扰。
>
> 

# 12.3

~~好破防啊 看了那么久文章 读取的信息还没ai讲的形象具体易懂~~

## web架构

> 借用一下ai给的图哈   
>
> <svg viewBox="0 0 680 336" width="100%" role="img" xmlns="http://www.w3.org/2000/svg">
> <title>Web 应用内部的分层：接口层、业务层、数据层</title>
> <desc>接口层包含路由、控制器和渲染器，负责处理 HTTP；业务层是服务，承载业务规则；数据层包含模型和数据库，负责存取。</desc>
> <defs>
> <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
> <path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
> </marker>
> </defs>
> <rect x="40" y="40" width="600" height="76" rx="12" fill="#2C2C2A" stroke="#888780" stroke-width="0.5"/>
> <text x="56" y="66" dominant-baseline="central" font-family="var(--font-sans)" font-size="14" font-weight="500" fill="#D3D1C7">接口层</text>
> <text x="56" y="88" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">处理 HTTP</text>
> <rect x="190" y="58" width="130" height="40" rx="8" fill="#0C447C" stroke="#85B7EB" stroke-width="0.5"/>
> <text x="255" y="78" text-anchor="middle" dominant-baseline="central" font-family="var(--font-sans)" font-size="13" fill="#B5D4F4">路由 Router</text>
> <rect x="335" y="58" width="130" height="40" rx="8" fill="#0C447C" stroke="#85B7EB" stroke-width="0.5"/>
> <text x="400" y="78" text-anchor="middle" dominant-baseline="central" font-family="var(--font-sans)" font-size="13" fill="#B5D4F4">控制器 Controller</text>
> <rect x="480" y="58" width="130" height="40" rx="8" fill="#0C447C" stroke="#85B7EB" stroke-width="0.5"/>
> <text x="545" y="78" text-anchor="middle" dominant-baseline="central" font-family="var(--font-sans)" font-size="13" fill="#B5D4F4">渲染器 Renderer</text>
> <path d="M340 116 L340 136" fill="none" stroke="#888780" stroke-width="1.5" marker-end="url(#arrow)"/>
> <text x="352" y="126" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">调用</text>
> <rect x="40" y="140" width="600" height="76" rx="12" fill="#2C2C2A" stroke="#888780" stroke-width="0.5"/>
> <text x="56" y="166" dominant-baseline="central" font-family="var(--font-sans)" font-size="14" font-weight="500" fill="#D3D1C7">业务层</text>
> <text x="56" y="188" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">规则与用例</text>
> <rect x="190" y="158" width="130" height="40" rx="8" fill="#3C3489" stroke="#AFA9EC" stroke-width="0.5"/>
> <text x="255" y="178" text-anchor="middle" dominant-baseline="central" font-family="var(--font-sans)" font-size="13" fill="#CECBF6">服务 Service</text>
> <text x="335" y="178" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">与 HTTP 无关，可被命令行、定时任务复用</text>
> <path d="M340 216 L340 236" fill="none" stroke="#888780" stroke-width="1.5" marker-end="url(#arrow)"/>
> <text x="352" y="226" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">读写</text>
> <rect x="40" y="240" width="600" height="76" rx="12" fill="#2C2C2A" stroke="#888780" stroke-width="0.5"/>
> <text x="56" y="266" dominant-baseline="central" font-family="var(--font-sans)" font-size="14" font-weight="500" fill="#D3D1C7">数据层</text>
> <text x="56" y="288" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">存取与持久化</text>
> <rect x="190" y="258" width="130" height="40" rx="8" fill="#444441" stroke="#B4B2A9" stroke-width="0.5"/>
> <text x="255" y="278" text-anchor="middle" dominant-baseline="central" font-family="var(--font-sans)" font-size="13" fill="#D3D1C7">模型 Model</text>
> <rect x="335" y="258" width="130" height="40" rx="8" fill="#444441" stroke="#B4B2A9" stroke-width="0.5"/>
> <text x="400" y="278" text-anchor="middle" dominant-baseline="central" font-family="var(--font-sans)" font-size="13" fill="#D3D1C7">数据库</text>
> <text x="480" y="278" dominant-baseline="central" font-family="var(--font-sans)" font-size="12" fill="#B4B2A9">依赖方向单向向下</text>
> </svg>
>
>
> | 角色                  | 职责                             | 不该出现的东西               |
> | :-------------------- | :------------------------------- | :--------------------------- |
> | **路由 Router**       | 按 URL + 方法查表，决定交给谁    | 任何业务判断                 |
> | **控制器 Controller** | 取参数、鉴权、调服务、选返回格式 | 业务规则、复杂计算           |
> | **服务 Service**      | 业务逻辑：规则、事务、多模型协作 | `req` / `res`、HTTP 状态码   |
> | **模型 Model**        | 数据结构、字段约束、存取查询     | 「是否允许下单」这类业务规则 |
> | **渲染器 Renderer**   | 把数据对象变成 HTML / JSON       | 修改数据、写库               |
>
> **中间件**：
>
> > HTTP 请求
> > → 日志记录
> > → 身份验证
> > → 权限检查
> > → 参数校验
> > → 限流检查
> > → 路由
> > → 控制器
> > → 服务
> > → 返回响应

