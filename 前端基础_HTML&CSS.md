# HTML 与 CSS 基础

学习网页内容结构、表单与样式，开发时查标签、请求格式和 CSS 规则。

**学习前提与版本：** 不要求框架经验。浏览器负责解析 HTML 和 CSS；标签示例需要放在有效的 HTML 文件中，表单提交还需要实际接收地址。

**示例使用：** 除明确列出全部文件和运行步骤的项目外，代码块是各小节的独立片段。省略号、占位名称需要补齐；标明错误的行用于说明问题。同节替代写法不要合并。

[文档目录](README.md) · [官方参考](https://html.spec.whatwg.org/multipage/)

**内容导航**

- [第一章. HTML 与 CSS](#section-1)
- [1. HTML 元素](#section-2)
- [2. HTML 页面](#section-3)
- [3. 常见元素](#section-4)
- [4. HTTP 请求](#section-5)
- [5. CSS](#section-6)


本篇面向第一次接触网页开发的读者：HTML 定义内容结构，CSS 控制外观，JavaScript 负责交互。先用浏览器打开一个简单 HTML 文件，再逐节增加元素和样式。后续 JavaScript、Vue 和 TypeScript 文档分别讲解其他内容；本文没有包含 React 或 jQuery 的完整教程。

代码片段需要放进 HTML 文件的适当位置。同一小节里的多个标签示例是独立写法，不必全部拼进一页。

<a id="section-1"></a>

## 第一章. HTML 与 CSS

HTML 是什么：即 HyperText Markup language 超文本标记语言，咱们熟知的网页就是用它编写的，HTML 的作用是定义网页的内容和结构。

* HyperText 是指用超链接的方式组织网页，把网页联系起来
* Markup 是指用 `<标签>` 的方式赋予内容不同的功能和含义

CSS 是什么：即 Cascading  Style  Sheets 级联（层叠）样式表，它描述了网页的表现与展示效果


<a id="section-2"></a>

### 1. HTML 元素

HTML 由一系列元素 `elements` 组成，例如

```html
<p>Hello, world!</p>
```

* 整体称之为元素
* `<p>` 和 `</p>` 分别称为起始和结束标签
* 标签包围起来的 Hello, world 称之为内容

* p 是预先定义好的 html 标签，作用是将内容作为一个单独的段落


元素还可以有属性，如

```html
<p id="p1">Hello, world!</p>
```

* 属性一般是预先定义好的，这里的 id 属性是给元素一个唯一的标识


元素之间可以嵌套，如

```html
<p>HTML 是一门非常<b>强大</b>的语言</p>
```

错误嵌套写法：

```html
<p>HTML 是一门非常<b>强大的语言</p></b>
```


不包含内容的元素称之为空元素，如

```html
<img src="1.png">
<img src="1.png"/>
```

* img 作用是用来展示图片
* src 属性用来指明图片路径


<a id="section-3"></a>

### 2. HTML 页面

前面介绍的只是单独的 HTML 元素，它们可以充当一份完整的 HTML 页面的组成部分

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>测试页面</title>
  </head>
  <body>
    <p id="p1">Hello, world!</p>
    <img src="1.png">
  </body>
</html>
```

* `html` 元素囊括了页面中所有其它元素，整个页面只需一个，称为根元素
* `head` 元素包含的是那些不用于展现内容的元素，如 `title`，`link`，`meta` 等
* `body` 元素包含了对用户展现内容的元素，例如后面会学到的用于展示文本、图片、视频、音频的各种元素


<a id="section-4"></a>

### 3. 常见元素

#### 1) 文本

##### Heading

```html
<h1>1号标题</h1>
<h2>2号标题</h2>
<h3>3号标题</h3>
<h4>4号标题</h4>
<h5>5号标题</h5>
<h6>6号标题</h6>
```


##### Paragraph

```html
<p>段落</p>
```


##### List

无序列表 unordered list

```html
<ul>
    <li>列表项1</li>
    <li>列表项2</li>
    <li>列表项3</li>
</ul>
```

有序列表

```html
<ol>
    <li>列表项1</li>
    <li>列表项2</li>
    <li>列表项3</li>
</ol>
```

多级列表

```html
<ul>
    <li>
        北京市
        <ul>
            <li>海淀区</li>
            <li>朝阳区</li>
            <li>昌平区</li>
        </ul>
    </li>
    <li>
        河北省
        <ul>
            <li>石家庄</li>
            <li>保定</li>
        </ul>
    </li>
</ul>
```


##### Anchor

锚，超链接

```html
<a href="网页地址">超链接文本</a>
```


#### 2) 多媒体

##### Image

```html
<img src="文件路径">
```

src 格式有 3 种

* 文件地址

* data URL，格式如下

  ```
  data:媒体类型;base64,数据
  ```

* object URL，需要配合 javascript 使用

##### Video

```html
<video src="文件路径"></video>
```

##### Audio

```html
<audio src="文件路径"></audio>
```


#### 3) 表单

##### 作用与语法

表单的作用：**收集**用户填入的**数据**，并将这些数据**提交给服务器**

表单的语法

```html
<form action="服务器地址" method="请求方式" enctype="数据格式">
    <!-- See note 1 below. -->

    <input type="submit" value="提交按钮">
</form>
```

示例说明：

1. 表单项


* method 请求方式有
  * get （默认）提交时，数据跟在 URL 地址之后
  * post 提交时，数据在请求体内
* enctype 在 post 请求时，指定请求体的数据格式
  * application/x-www-form-urlencoded（默认）
  * multipart/form-data
* 其中表单项提供多种收集数据的方式
  * 普通表单控件通常需要非空 name 才进入提交数据；禁用控件、未选中的复选框或单选框等不会提交。并非每个带 name 的控件都会发送。


##### 常见的表单项

文本框

```html
<input type="text" name="uesrname">
```

密码框

```html
<input type="password" name="password">
```

隐藏框

```html
<input type="hidden" name="id">
```

日期框

```html
<input type="date" name="birthday">
```

单选

```html
<input type="radio" name="sex" value="男" checked>
<input type="radio" name="sex" value="女">
```

多选

```html
<input type="checkbox" name="fav" value="唱歌">
<input type="checkbox" name="fav" value="逛街">
<input type="checkbox" name="fav" value="游戏">
```

文件上传

```html
<input type="file" name="avatar">
```


<a id="section-5"></a>

### 4. HTTP 请求

#### 1) 请求组成

下面展示 HTTP/1.1 请求的文本格式；请求行、请求头和空行之后可有请求体，并非每个请求都包含请求体。HTTP/2、HTTP/3 使用不同的传输帧格式。

1. 请求行
2. 请求头
3. 可选的请求体

可以用 telnet 程序测试

#### 2) 请求方式与数据格式

##### get 请求示例

```
GET /test2?name=%E5%BC%A0&age=20 HTTP/1.1
Host: localhost
```

* %E5%BC%A0 是【张】经过 URL 编码后的结果

##### post 请求示例

```
POST /test2 HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Content-Length: 21

name=%E5%BC%A0&age=18
```

application/x-www-form-urlencoded 格式细节：

* 参数分成名字和值，中间用 = 分隔
* 多个参数使用 & 进行分隔
* 表单编码会把【张】编码为 %E5%BC%A0，并把空格编码为 +；不要仅靠手动拼接 encodeURIComponent() 的结果。优先使用浏览器原生表单或 URLSearchParams 生成 application/x-www-form-urlencoded 数据。[URL 标准](https://url.spec.whatwg.org/#application/x-www-form-urlencoded)。


##### json 请求示例

```
POST /test3 HTTP/1.1
Host: localhost
Content-Type: application/json
Content-Length: 25

{"name":"zhang","age":18}
```


json 对象格式

```
{"属性名":属性值}
```

其中属性值可以是

* 字符串 ""
* 数字
* true, false
* null
* 对象
* 数组

json 数组格式

```
[元素1, 元素2, ...]
```


##### multipart 请求示例

```
POST /test2 HTTP/1.1
Host: localhost
Content-Type: multipart/form-data; boundary=123
Content-Length: 126

--123
Content-Disposition: form-data; name="name"

lisi
--123
Content-Disposition: form-data; name="age"

30
--123--
```

* boundary=123 定义分隔符；上述请求体按 HTTP 的 CRLF 换行计算，包含末尾 --123-- 后的 CRLF，共 126 字节。实际请求让浏览器或 HTTP 库自动生成 boundary 和 Content-Length。
* 起始分隔符是 `--分隔符`
* 结束分隔符是 `--分隔符--`


##### 数据格式小结

客户端发送

* 编码
  * application/x-www-form-urlencoded ：url 编码
  * application/json：utf-8 编码
  * multipart/form-data：每部分编码可以不同
* 原生 HTML 表单支持 application/x-www-form-urlencoded、multipart/form-data 和 text/plain；前两种最常见。要发送 JSON，通常使用 JavaScript 请求。
* 文件上传需要用 multipart/form-data 格式
* js 代码可以支持任意格式发送数据

服务端接收

* 对 application/x-www-form-urlencoded 和 multipart/form-data 格式的数据，Spring 接收方式是统一的，只需要用 java bean 的属性名对应请求参数名即可
* 对于 application/json 格式的数据，Spring 接收需要使用 @RequestBody 注解 + java bean 的方式


#### 3) session 原理

Http 无状态，有会话

* 无状态是指，请求之间相互独立，第一次请求的数据，第二次请求不能重用
* 有会话是指，客户端和服务端都有相应的技术，可以暂存数据，让数据在请求间共享

服务端使用了 session 技术来暂存数据

存

```
GET /s1?name=zhang HTTP/1.1
Host: localhost
```

取

```
GET /s2 HTTP/1.1
Host: localhost
Cookie: JSESSIONID=560FA845D02AE09B176E1BC5D9816A5D
```


session 技术实现身份验证

```mermaid
sequenceDiagram
participant Client
participant L as LoginController
participant i as LoginInterceptor
participant Session
rect rgb(200, 223, 255)
Client ->> +L : 登录请求
L ->> L : 检查用户名，密码，验证通过
L ->> +Session : 存入用户名
Session -->> -L:
L -->> -Client: 登录成功
end
rect rgb(200, 190, 255)
Client ->> +i : 其它请求
i ->> +Session : 获取用户名
Session -->> -i :
i ->> i: 用户名存在，放行
i -->> -Client :
end
```


#### 4) jwt 原理

jwt 技术实现身份验证

```mermaid
sequenceDiagram
participant Client
participant L as LoginController
participant i as LoginInterceptor

rect rgb(200, 223, 255)
Client ->> +L : 登录请求
L ->> L : 检查用户名，密码，验证通过
L -->> -Client : 登录成功，返回token
end

rect rgb(150, 190, 155)
Client ->> +i : 其它请求，携带token
i ->> i : 校验token，校验无误，放行
i -->> -Client :
end
```

生成 token：下面只示意请求结构，接口需实现对应 POST 和 JSON 处理。真实登录及令牌传输必须使用 HTTPS，密码不放在 URL 中；请求体本身并不提供加密。

```
POST /j1 HTTP/1.1
Host: localhost
Content-Type: application/json
Content-Length: 42

{"name":"zhang","pass":"example-password"}
```
校验 token：用实际签发的访问令牌替换 `<access-token>`。Bearer 格式参见 [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)；服务端须验证签名、有效期及适用的签发者、受众等约束，再进行授权。

```
GET /j2 HTTP/1.1
Host: localhost
Authorization: Bearer <access-token>
```


<a id="section-6"></a>

### 5. CSS

即 Cascading  Style  Sheets，它描述了网页的表现与展示效果

#### 1) 选择器

* type 选择器 - 根据标签名进行匹配（元素选择器）
* class 选择器 - 根据元素的 class 属性进行匹配

* id 选择器  - 根据元素的 id 属性进行匹配

#### 2) 属性和值

* background-color : red;
* ...
* display

#### 3) 布局

与布局相关的 html 元素

* div
* template 保存默认不渲染的模板内容，不是可见的布局盒子；需要通过 JavaScript 克隆并插入其内容。页面布局通常使用 div 或 main、section、nav 等语义元素，再由 CSS 控制。[HTML 标准](https://html.spec.whatwg.org/multipage/scripting.html#the-template-element)。
