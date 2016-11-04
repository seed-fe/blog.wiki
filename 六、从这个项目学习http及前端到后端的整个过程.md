结合这个项目可以学习一些http协议的知识。
## 用firebug查看http请求和响应信息

项目已经部署到了heroku，在浏览器地址栏输入：[http://demo-bootstrap-blog.herokuapp.com/](http://demo-bootstrap-blog.herokuapp.com/)，就打开了主页，打开firebug的网络面板，可以看到如下：

![firebug网络面板显示http请求](https://github.com/seed-fe/blog/blob/final/public/images/N_blog_http_firebug.png)

这里可以看到页面加载完成之前所有的http请求基本信息，包括请求内容，响应状态，所请求的域，以及每个请求所消耗的时间等。时间线部分的信息有助于性能优化，可以看到每个请求的耗时，从而判断哪些请求耗时过长，需要优化，这里可以看到，由于我自己的style.css和script.js文件都没有进行压缩，体积较大，而且也没有用cdn，所以请求耗时是比较长的。前端更详细的性能优化方面的建议可以通过雅虎的[Yslow](http://yslow.org/)获得。

## http协议的概念
协议就是互联网中两台计算机通信必须共同遵守的规则，http是HyperText Transfer Protocol的缩写，也称为超文本传输协议，最初的版本只能用来传输html文件，现在则可以传输包括传输文字、图像、视频和二进制文件的所有内容。

> HTTP客户端（这里就是我们的浏览器）发起一个请求，创建一个到服务器指定端口（默认是80端口）的TCP连接。HTTP服务器则在那个端口监听客户端的请求。一旦收到请求，服务器会向客户端返回一个状态，比如"HTTP/1.1 200 OK"，以及返回的内容，如请求的文件、错误消息、或者其它信息。

> "端口"（port）其实是每一个使用网卡的程序的编号。每个数据包都发到主机的特定端口，所以不同的程序就能取到自己所需要的数据。"传输层"的功能，就是建立"端口到端口"的通信。相比之下，"网络层"的功能是建立"主机到主机"的通信。只要确定主机和端口，我们就能实现程序之间的交流。因此，Unix系统就把主机+端口，叫做"套接字"（socket）。有了它，就可以进行网络应用程序开发了。

打开浏览器输入上面提到的url到看到网页，整个过程是怎样的呢？

> 实际上我们输入URL后，我们的浏览器给Web服务器发送了一个Request, Web服务器接到Request后进行处理，生成相应的Response，然后发送给浏览器， 浏览器解析Response中的HTML,这样我们就看到了网页。

我们把浏览器这样的客户端称为用户代理（user agent），把响应请求的web服务器成为源服务器，在用户代理和源服务器中间可能存在多个“中间层”，比如代理服务器、网关或者隧道（tunnel）

> 代理服务器就是网络信息的中转站，有什么功能呢？

> 1. 提高访问速度， 大多数的代理服务器都有缓存功能。

> 2. 突破限制， 也就是翻墙了

> 3. 隐藏身份。

## url基本概念

> URL(Uniform Resource Locator) 地址用于描述一个网络上的资源, 基本格式如下

`schema://host[:port#]/path/.../[?query-string][#anchor]`

scheme 指定低层使用的协议(例如：http, https, ftp)，这里就是http或者https

host HTTP服务器的IP地址或者域名，这里就是`http://demo-bootstrap-blog.herokuapp.com/`

port# HTTP服务器的默认端口是80，这种情况下端口号可以省略。如果使用了别的端口，必须指明，例如 http://www.cnblogs.com:8080/

path 访问资源的路径，对应后端路由控制部分的路径

query-string 发送给http服务器的数据，用get请求发送的数据会在这一部分显示，比如我对登录表单用户名部分的表单验证，用ajax发送了http请求验证用户名是否存在：http://demo-bootstrap-blog.herokuapp.com/validate?name=zzl，后面的？name=zzl部分就是了。

anchor- 锚，用来定位到页面中的特定地方，比如这个项目页脚部分back to top的链接


## http协议无状态、cookie、session