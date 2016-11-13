在http协议中，可以使用gzip编码方式对response body部分进行压缩编码。http压缩对纯文本可以压缩至原内容的40%, 从而节省了60%的数据传输。
## http压缩的过程
> 1. 浏览器发送Http request 给Web服务器,  request 中有Accept-Encoding: gzip, deflate。 (告诉服务器， 浏览器支持gzip压缩)
2. Web服务器接到request后， 生成原始的Response, 其中有原始的Content-Type和Content-Length。
3. Web服务器通过Gzip，来对Response进行编码， 编码后header中有Content-Type和Content-Length(压缩后的大小)， 并且增加了Content-Encoding:gzip.  然后把Response发送给浏览器。
4. 浏览器接到Response后，根据Content-Encoding:gzip来对Response 进行解码。 获取到原始response后， 然后显示出网页。

## 使用compression中间件对响应体内容进行gzip压缩
这里我使用node.js的compression中间件对响应体进行压缩。

在package.json文件中添加"compression": "1.6.2"，然后在项目路径下打开命令行窗口或者power shell，输入`npm install`，回车，安装compression包，然后在app.js中`var express = require('express');`的前面加上`var compression = require('compression');`，在`app.use(flash());`前面加上`app.use(compression());`，然后在命令行中输入`supervisor app.js`运行项目，在fiddler中可以看到response header中的entity域中有了Content-Encoding: gzip这一项，证明响应体使用了gzip压缩，在响应部分Transformer选项卡中可以看到gzip压缩后的页面大小是2006 bytes，而压缩之前是5878 bytes，压缩了约66%的大小。

***
## 参考资料
1. [HTTP协议 (三) 压缩](http://xiaotank.blog.51cto.com/2461521/1191401)
1. [compression——npm](https://www.npmjs.com/package/compression)