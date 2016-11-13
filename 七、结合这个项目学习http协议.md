结合这个项目可以学习一些http协议的基本知识。
## 用firebug查看http请求和响应信息

项目已经部署到了heroku，在Firefox浏览器中打开firebug，在地址栏中输入：[http://demo-bootstrap-blog.herokuapp.com/](http://demo-bootstrap-blog.herokuapp.com/)，就打开了主页，在firebug的网络面板，可以看到如下：

![firebug网络面板显示http请求](https://github.com/seed-fe/blog/blob/final/public/images/N_blog_http_firebug.png)

这里可以看到页面加载完成之前所有的http请求基本信息，包括请求内容，响应状态，所请求的域，以及每个请求所消耗的时间等。时间线部分的信息有助于性能优化，可以看到每个请求的耗时，从而判断哪些请求耗时过长，需要优化，这里可以看到，由于我自己的style.css和script.js文件都没有进行压缩，体积较大，而且也没有用cdn，所以请求耗时是比较长的。前端更详细的性能优化方面的建议可以通过雅虎的[Yslow](http://yslow.org/)获得。

点击每个http请求还能看到每个请求和响应的详细信息，包括请求头，请求体，响应头，响应体等。

## url基本概念

上面讲到在地址栏中输入[http://demo-bootstrap-blog.herokuapp.com/](http://demo-bootstrap-blog.herokuapp.com/)，这就是一个url

> URL(Uniform Resource Locator) 中文称为统一资源定位符，如同网络上的门牌，用于描述一个网络上的资源

基本格式：`schema://host[:port#]/path/.../[?query-string][#anchor]`

* **scheme 传输协议**： 指定使用的协议(例如：http, https, ftp)，这里就是http或者https，大多数网页浏览器不要求用户输入网页中“http(s)://”的部分，因为绝大多数网页内容是超文本传输协议文件。

* **host 服务器**： HTTP服务器的IP地址或者域名，这里就是`demo-bootstrap-blog.herokuapp.com`，一般人访问网站首页通常只要输入域名部分。

* **port 端口号**： HTTP服务器的默认端口是80，这种情况下端口号可以省略。如果使用了别的端口，必须指明，例如 http://www.cnblogs.com:8080/

* **path 路径**： 访问资源的路径，对应后端路由控制部分代码index.js中定义的路径

* **query-string 查询字符串**： 发送给http服务器的数据，用get请求发送的数据会在这一部分显示，比如我对登录表单用户名部分的表单验证，用ajax发送了http请求验证用户名是否存在：`http://demo-bootstrap-blog.herokuapp.com/validate?name=zzl`后面的？name=zzl部分就是了。以“?”字符为起点，每个参数以“&”隔开，再以“=”分开参数名称与数据.

* **anchor 锚**： 锚，用来定位到页面中的特定地方，比如这个项目页脚部分back to top的链接

## 访问网页和数据交换的完整过程

url可以说是我们访问网页的起点，那从打开浏览器输入上面提到的url到看到网页，整个过程是怎样的呢？

要理解这个过程，首先要简单了解一下互联网的五层模型，人类用手机、电脑等终端设备进行沟通获取信息的过程，实际上是这些终端设备在互联网中通信的过程，这些终端设备在互联网中通信要共同遵守一些规则，这些规则总称为‘互联网协议族’，也是互联网的核心。

互联网的协议建立在互联网的分层模型上，每一层都有自己的协议完成各自的功能，层层递进才有了互联网的完整功能，这里以我理解的五层模型简单总结一下。

1. 我们日常上网可能用的比较多的是浏览器等网络应用程序，有的用来浏览网页获取信息，有的用来社交沟通，有的用来浏览网络中的多媒体内容等。这些网络应用程序就工作在应用层，我们输入的内容变成可以在互联网中传输的数据、从互联网中接收到的数据被解读为我们能理解的形式，都是在应用层完成。所以，

  > **应用层**的功能，就是规定应用程序发送和接收的数据格式，从而实现应用程序的通信。
  
  **互联网中直接面对普通用户的就是应用层**，应用层也是互联网五层模型中最高的一层，应用层的协议包括http、ftp、DHCP和DNS等。

1. 我们使用网络应用程序是为了获取信息或者发送信息与人（或者机器）沟通，**应用层信息的发送和接收需要通过传输来实现**，这就到了传输层。通常，我们都会同时使用多个网络应用程序，比如，我们可能一边在用浏览器打开网页，一边又在用qq等软件和人聊天，当我们使用的终端设备接收到了数据，怎么知道这个数据是给浏览器的html网页还是给qq的聊天消息呢？

  假如把网络传输比作火车行驶，在传输的数据比作火车上的乘客，数据到达你的终端设备就好比乘客到站了，假如很多乘客陆续到同一站下车了，之后要各自去哪呢？我们再把所使用的一些网络应用程序比作接站人，数据（乘客）是对应发送给特定的应用程序的（接站人），通常接站人会手持一个接站牌来和要接的乘客互相识别，在传输层中，数据和对应的应用程序之间的“接站牌”是一个称为“端口（port）”的参数，它其实是在传输层中，每一个网络应用程序的编号，每个数据包都发到主机的特定端口，所以不同的程序就能取到自己所需要的数据。"端口"是0到65535之间的一个整数，正好16个二进制位。0到1023的端口被系统占用，用户只能选用大于1023的端口。不管是浏览网页还是在线聊天，应用程序会随机选用一个端口，然后与服务器的相应端口联系。

  在windows系统中，我们可以通过命令提示符或者power shell查看某个端口的进程占用情况，使用命令`Netstat –ano|findstr “<端口号>”`可以通过端口号查看占用端口进程的PID，使用命令`tasklist|findstr “<PID号>”`可以通过PID查看进程。

  > **传输层**的功能，就是建立"端口到端口"的通信。

  前面应用层生成的数据会作为数据部分放在数据包中，在传输层中，在数据部分的前面还要加上一个标头，标头部分包括传输方的端口号和接收方的端口号，传输层的协议包括TCP和UDP等，http请求和响应就是通过建立tcp连接来发送的。

1. **传输需要建立在一个互联的网络上，要把传输层的数据发送到对应主机的特定应用程序，仅仅知道接收方的端口号还不够，还要知道接收方主机在网络中的地址。**就像送快递（数据），仅仅知道收货人（应用程序）是谁还不够，要先知道收货人的地址（主机地址），再到那个地址去找到特定的收货人，然后把相同地址（主机）的不同快递（数据）给不同的收货人（应用程序）。网络层的主要功能就是给网络中的主机规定地址，进而决定数据在网络中传输的路径。

  网络层最主要的协议是IP协议，它给网络中的主机定义一个IP地址。目前广泛采用的是IPv4，也就是IP协议的第四版，这个版本规定，网络地址由32个二进制位组成。前面在传输层生成的数据加上了包含发送方和接收方应用程序的端口，但是要传到正确的主机，就要再加上IP地址，所以网络层会在传输层数据包的基础上加上一个IP标头，内容主要包括IP协议版本、数据长度、发送主机和接收主机的IP地址等信息。

  > **网络层**的功能，就是建立"主机到主机"的通信。

  前面我们在浏览器地址栏中输入demo-bootstrap-blog.herokuapp.com这个网址来访问部署到heroku的项目，可是我们并不知道部署服务器的IP地址啊。没关系，应用层的DNS协议会帮我们获取IP地址。浏览器会首先向DNS服务器发送一个DNS数据包，包含我们输入的域名，DNS服务器把这个域名解析为对应的IP地址，然后再把这个IP地址发回来，我们的主机就知道了项目的IP地址。

1. **互联网是虚拟的，但是虚拟的互联网是构建在实际的物理设备上的，数据的发送本身还是从网卡到网卡的**，IP地址在网络层标识了发送方和接收方的虚拟地址，那么在网卡这一物理设备层面又如何标识发送方和接收方呢？
  
  数据链路层的以太网协议规定，连入网络的所有设备，都必须具有"网卡"接口。数据包必须是从一块网卡，传送到另一块网卡。网卡的地址，就是数据包的发送地址和接收地址，这叫做MAC地址。

  > **链路层**的功能，就是实现“网卡”到“网卡”的通信

  网络层封装好的数据，在链路层还要加上链路层的标头，内容包括发送方和接收方各自的网卡MAC地址。

1. 最后，**互联网上的设备并不是靠魔法或者凭空连接起来的，实际中是用光缆、电缆、双绞线、无线电波等物理介质或载体来连接设备**，这也是组成物理层的主要部分。前面四层封装好的数据包，本质上就是通过物理层的连接介质来传输的。

  > **物理层**的功能，就是把网络中的设备实际连接起来，并在连接的介质中传输“0”和“1”组成的数字信号

所以，我们在浏览器中输入项目地址，请求网页，首先通过应用层协议（http）转化为可以在网络中传输的格式；为了能被接收方目标应用程序识别，再由传输层协议加上双方应用程序的端口号；接着为了明确发送到哪个主机，又在网络层加上了IP地址；然后为了从物理上明确发送到哪个网卡，又在链路层加上了收发双方的MAC地址，这样层层封装之后的数据包，再满足了物理层规定的电气特性，就能通过光纤、电缆和双绞线等介质传输到项目部署的服务器，接收方再通过封装在数据包标头部分的识别信息，判断是否是发送给我的，如果是的，再通过端口号把数据分配给指定的应用程序，应用程序处理之后再发出响应（项目主页的html文档），经过一个类似的过程又把响应给到了浏览器；最后，浏览器根据html文档中的link和script标签请求并加载样式表和js脚本文件，再经过一个渲染网页的过程，我们就看到了网页。







## http协议的概念

前面讲到了从输入url到看到网页的整个过程，这实际上也是从发送http请求到接收到http响应的过程中在更底层所发生的事，在这么多互联网协议中，我们前端工程师接触最多的就是应用层的浏览器程序和应用层的http协议，所以，对http协议有必要深入学习了解。

http是HyperText Transfer Protocol的缩写，也称为超文本传输协议，最初的版本只能用来传输html文件，现在则可以传输包括文字、图像、视频和二进制文件的所有内容。

> HTTP客户端（这里就是我们的浏览器）发起一个请求，创建一个到服务器指定端口（默认是80端口）的TCP连接。HTTP服务器则在那个端口监听客户端的请求。一旦收到请求，服务器会向客户端返回一个状态，比如"HTTP/1.1 200 OK"，以及返回的内容，如请求的文件、错误消息、或者其它信息。

## http消息的结构

### request消息的结构
```
Method | path to resource | http/version number
-----------------------------------------------
Header name 1: value 
Header name 2: value
  ...
-----------------------------------------------

-----------------------------------------------
request body(optional)
```
可以看到http请求分为三个部分：
* 第一部分是request line，包括请求的方法Method（GET/POST）、请求资源的路径path to resource（对应后端路由部分定义的路径）和http协议的版本号。
* 第二部分是request header请求头
* 第三部分是request body请求体，当使用GET方法发送请求的时候，请求体是空的

### response消息的结构
```
http/version number | status code | message
-----------------------------------------------
Header name 1: value
header name 2: value
...
-----------------------------------------------

-----------------------------------------------
response body(optional)
```
可以看到http响应也分为三个部分：
* 第一部分是response line，包括http协议版本号，响应状态码和响应状态消息
* 第二部分是response header响应头
* 第三部分是响应体

还是以这个项目为实例来看看具体的http请求是怎样的，这里要用到fiddler这个web调试工具，当然firebug也足够了。

打开项目主页，在fiddler的Inspectors tab下以Raw的方式可以看到完整的Request和Response消息：

```
GET http://demo-bootstrap-blog.herokuapp.com/ HTTP/1.1
-----------------------------------------------
Host: demo-bootstrap-blog.herokuapp.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; rv:49.0) Gecko/20100101 Firefox/49.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: zh-CN,zh;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate
Cookie: connect.sid=s%3AjmSn4Kj6_JgGbVHrlzErYY_Z0deJ-vN7.sIoDv8fCqGfOr4O5o7q%2BZrCC0MaPiyX5q%2BPUIGU5Bxs
Connection: keep-alive
Upgrade-Insecure-Requests: 1
Pragma: no-cache
Cache-Control: no-cache
```

这里因为是GET请求，所以只有request line 和request header部分。

```
HTTP/1.1 200 OK
-----------------------------------------------
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Content-Type: text/html; charset=utf-8
Content-Length: 5780
Etag: W/"1694-tmfktg3QbjE3Ve+kl9Epsw"
Date: Mon, 07 Nov 2016 08:00:10 GMT
Via: 1.1 vegur
-----------------------------------------------

-----------------------------------------------
<!DOCTYPE html>
<html lang="zh-cn">
<head>
<meta charset="UTF-8" />
...
</body>
</html>
```
这里响应的状态码是200、状态消息是ok，响应体的内容是页面html（比较长，这里就省略了）。
## GET和POST的区别

GET和POST是我们最常用的两种请求方法，它们有几点不同：

* **GET请求是为了从服务器获取内容**，在需要提交数据的情况下，提交的数据会作为querystring放在URL之后，以?分割URL和querystring，querystring也只是为了获取内容所发送的参数；**POST请求是为了向服务器发送内容**（比如表单），会把提交的数据放在HTTP包的request body中。
* GET提交的数据大小有限制（因为浏览器对URL的长度有限制），而POST方法提交的数据没有限制。
* 在express框架中，对于GET请求的参数'?xxxx=',使用`req.query.xxxxx`方法获得；对于POST请求的参数，使用`req.body.xxxxx`方法获得
* GET方式提交数据，会带来安全问题，比如一个登录页面，通过GET方式提交数据时，用户名和密码将出现在URL上，如果页面可以被缓存或者其他人可以访问这台机器，就可以从历史记录获得该用户的账号和密码。

## http响应状态码
状态码主要用来表示响应的状态，根据状态码可以判断响应是否如预期。

HTTP/1.1中定义了5类状态码， 状态码由三位数字组成，第一个数字定义了响应的类别

1XX 提示信息类 - 表示请求已被成功接收，继续处理

2XX 响应成功类 - 表示请求已被成功接收，理解，接受

3XX 重定向类 - 要完成请求必须进行更进一步的处理

4XX 客户端错误类 - 请求有语法错误或请求无法实现

5XX 服务器端错误类 - 服务器未能实现合法的请求

状态码有很多，不过一开始只需要掌握一些比较常见的：
* **200 ok**：  最常见的就是成功响应状态码200了， 这表明该请求被成功地完成，所请求的资源发送回客户端。上面打开项目主页的实例中就是200
* **304 not modified**：  假如我们打开主页后在浏览器中刷新，就会看到响应的状态码变成了304，这代表之前响应的html文档已经被缓存了，服务器端相同的文档没有变化，可以继续使用缓存的文档，因此304响应没有response body部分
* **302 found**：  重定向，新的URL会在response header中的Location中返回，浏览器将会自动使用新的URL发出新的Request，假如我们在登录页提交登录表单发送一个POST请求进行登录，就会得到一个302响应并且重定向到/index路径下
* **404 not found**:  请求资源不存在（输错了URL，或者服务器端现在没有这个页面了）
* **500 Internal Server Error**：  服务器发生了不可预期的错误，这个一般在会在服务器的程序码出错时发生

## http请求头和响应头详解
request line和response line部分给出的只是请求和响应最最基本的信息，我们还需要了解请求头和响应头部分的内容。

使用Fiddler 能很方便的查看Request（Response） header, 点击Inspectors tab ->Request（Response） tab-> headers可以看到分类整理过的头域。

这里还是介绍一些常用的header，request header和response header中有些域是有对应关系的，就放在一起讲解
### 缓存相关
* **If-Modified-Since和Last-Modified**：If-Modified-Since的值是浏览器端缓存内容的最后修改时间，属于请求头，Last-Modified的值是服务器端资源的最后修改时间，属于响应头，If-Modified-Since的值发送到服务器去，服务器会把这个时间与服务器上实际文件的Last-Modified的值进行对比。如果时间一致，那么返回304，客户端就直接使用本地缓存文件。如果时间不一致，就会返回200和新的文件内容。客户端接到之后，会丢弃旧文件，把新文件缓存起来，并显示在浏览器中。

  例子：If-Modified-Since: Thu, 03 Nov 2016 14:54:11 GMT & Last-Modified: Thu, 03 Nov 2016 14:54:11 GMT
* **If-None-Match和Etag**：Etag是服务器端对于某个资源的某个特定版本的一个标识符，浏览器初次请求某个资源时，服务器http响应头中会添加一个Etag信息，当浏览器再次请求该资源时，会在request header中加入If-None-Match，其值就是之前收到的Etag值，如果服务器验证资源的ETag没有改变（该资源没有更新），将返回一个304状态告诉客户端使用本地缓存文件。否则将返回200状态和新的资源和Etag。

  例子：If-None-Match: W/"162c-1582aaed638" & Etag: W/"162c-1582aaed638"

### 客户端相关
* **Accept**：请求头，规定请求可以接受的媒体类型，例子：Accept: text（大类）/html（子类），代表可以接受的响应内容类型为html
* **Accept-Encoding和Content-Encoding**：Accept-Encoding表示接受的编码方法，通常指定压缩方法，是否支持压缩，支持什么压缩方法，是请求头，Content-Encoding表示WEB服务器表明自己使用了什么压缩方法（gzip，deflate）压缩响应体中的内容，属于响应头。详见[九、使用compression中间件对响应体内容进行压缩](https://github.com/seed-fe/blog/wiki/%E4%B9%9D%E3%80%81%E4%BD%BF%E7%94%A8compression%E4%B8%AD%E9%97%B4%E4%BB%B6%E5%AF%B9%E5%93%8D%E5%BA%94%E4%BD%93%E5%86%85%E5%AE%B9%E8%BF%9B%E8%A1%8C%E5%8E%8B%E7%BC%A9)
  
  例子：Accept-Encoding: gzip, deflate & Content-Encoding: gzip

* **Accept-Language和Content-Language**：请求接受的语言和响应数据的语言，例子：Accept-Language: zh-CN & Content-Language： zh-CN
* **User-Agent**：用户代理，告诉HTTP服务器， 客户端使用的操作系统和浏览器的名称和版本，

  例子：Mozilla/5.0 (Windows NT 10.0; rv:49.0) Gecko/20100101 Firefox/49.0

### Entity头域
* **Content-Type和Content-Length**：只用于响应头或者POST请求的请求头，Content-Type表示请求体或者响应体内容的MIME类型（互联网媒体类型），Content-Length则表示请求体或者响应体内容的长度，以字节为单位，每个字符都是一个字节。

  例子：在这个项目里，输入用户名和密码，提交登录表单会发送一个请求体为用户名和密码的POST请求，服务器返回一个302 found的响应，页面跳转到/index路径下，在fiddler中看请求头和响应头的这两个域分别为:
  ```
  //请求头
  Content-Type: application/x-www-form-urlencoded
  Content-Length: 28
  -----------------------------------------------
  //响应头
  Content-Type: text/html; charset=utf-8
  Content-Length: 56
  ```
  其中请求头Content-Type中application代表POST请求体以二进制发送，x-www-form-urlencoded代表是使用HTTP的POST方法提交的表单。

### Miscellaneous 头域
* **Referer**：请求头，提供了Request的上下文信息的服务器，告诉服务器我是从哪个链接过来的

    例子：比如上面登录后跳转到/index路径的请求头中`Referer: http://demo-bootstrap-blog.herokuapp.com/`。

* **Server**：响应头，源服务器处理请求的软件的信息，例子：Server: Cowboy，Cowboy是Erlang编写的WebServer
* **X-Powered-By**：响应头，表示网站是用什么技术开发的，例子：X-Powered-By: Express

### Location头域
* **Location**：响应头，指定一个url，重定向到这个url，例子：还是以前面的登录跳转的302响应为例，Location: /index

### Cache头域
* **Date**：响应头，此条消息被发送时的日期和时间，例子：Date: Tue, 08 Nov 2016 12:44:35 GMT
* **Expires**：响应头，指定一个日期/时间，超过该时间则认为此回应已经过期，浏览器会在指定过期时间内使用本地缓存

  例子：Expires: Sat, 05 Nov 2016 21:51:32 GMT

### Transport 头域
* **Connection**：连接类型，请求头和响应头中都有。

  Connection: keep-alive   当一个网页打开完成后，客户端和服务器之间用于传输HTTP数据的TCP连接不会关闭，如果客户端再次访问这个服务器上的网页，会继续使用这一条已经建立的连接

  Connection: close  代表一个Request完成后，客户端和服务器之间用于传输HTTP数据的TCP连接会关闭， 当客户端再次发送Request，需要重新建立TCP连接。

* **Host**：请求头，用于指定被请求资源所在服务器的域名(用于虚拟主机 )和端口号，Web上的一台主机可以存在多个域，有了Host这个请求头就避免了多个域名指向同一个IP地址产生的混淆，而且有了这个域名，在request line部分请求资源的路径就可以用相对路径了。

  例子：Host: demo-bootstrap-blog.herokuapp.com，此处使用缺省端口号80

### Cookie相关
这部分打算放到[第八篇](https://github.com/seed-fe/blog/wiki/%E5%85%AB%E3%80%81cookie%E5%9C%A8%E8%BF%99%E4%B8%AA%E9%A1%B9%E7%9B%AE%E4%B8%AD%E7%9A%84%E5%BA%94%E7%94%A8)里讲
***
## 参考资料

1. [统一资源定位符-wiki](https://zh.wikipedia.org/wiki/%E7%BB%9F%E4%B8%80%E8%B5%84%E6%BA%90%E5%AE%9A%E4%BD%8D%E7%AC%A6)
1. [互联网协议入门（二）](http://www.ruanyifeng.com/blog/2012/06/internet_protocol_suite_part_ii.html)
1. [互联网协议入门（一）](http://www.ruanyifeng.com/blog/2012/05/internet_protocol_suite_part_i.html)
1. [HTTP协议详解](http://xiaotank.blog.51cto.com/2461521/1191420)
1. [Windows netstat 查看端口、进程占用](http://ywsm.iteye.com/blog/510670)
1. [OSI模型-wiki](https://zh.wikipedia.org/wiki/OSI%E6%A8%A1%E5%9E%8B)
1. [Fiddler工具使用](http://www.imooc.com/learn/37)
1. [HTTP头字段列表](https://zh.wikipedia.org/wiki/HTTP%E5%A4%B4%E5%AD%97%E6%AE%B5%E5%88%97%E8%A1%A8)
1. [多用途互联网邮件扩展（MIME）](https://zh.wikipedia.org/wiki/%E5%A4%9A%E7%94%A8%E9%80%94%E4%BA%92%E8%81%AF%E7%B6%B2%E9%83%B5%E4%BB%B6%E6%93%B4%E5%B1%95)