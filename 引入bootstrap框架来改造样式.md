*这里引入bootstrap并不是觉得项目原始的样式不好，原始的样式很简洁也有程序员的Geek范儿。*

原始的样式：

![原始样式](https://github.com/seed-fe/blog/blob/final/public/images/N_blog_initial_style.PNG)

之所以引入bootstrap主要是为了学习这个流行的框架，它通过css的media query实现了响应式布局，在这个移动互联网的时代，让你的页面能在除pc外更多不同尺寸的设备上良好显示已经是基本的需求了，像我这样没有系统学习过响应式布局的初学者，能够通过bootstrap这个框架快速实现响应式布局还是很有成就感的。

引入bootstrap后的样式：

![bootstrap样式](https://github.com/seed-fe/blog/blob/final/public/images/N_blog_bootstrap_style.PNG)

## Bootstrap的基本使用
在没有学过LESS和SASS的情况下，我在开发阶段是直接下载编译并压缩后的 CSS、JavaScript文件使用，实际上线用到生产环境中后，为了优化文件加载速度，可以用CDN，关于CDN的概念和优势我总结了一下，放在了慕课网的一篇手记中[CDN——到底用还是不用？](http://www.imooc.com/article/13673)
## Bootstrap基本知识
1. HTML5 文档类型

  Bootstrap 使用到的某些 HTML 元素和 CSS 属性需要将页面设置为 HTML5 文档类型。项目中的每个页面都要参照下面的格式进行设置：
  ```
  <!DOCTYPE html>
  <html lang="zh-CN">
    ...
  </html>
  ```
  这里html标签的lang属性是为了给语音工具和翻译工具帮助，告诉它们应当怎么去发音和翻译。上面的zh代表语言大类是中文，语言分区是大陆，[更详细的语言列表](https://msdn.microsoft.com/en-us/library/ms533052(v=vs.85).aspx)

2. 移动设备优先
  Bootstrap 是移动设备优先的

  需要在 `<head>` 之中添加 viewport 元数据标签：

  `<meta name="viewport" content="width=device-width, initial-scale=1">`
  这个viewport元标签以前没见过，它是干嘛的呢，我google了一下，找到一些资料，还是把自己学到的总结成手记放到了慕课网上：[对viewport元标签的理解](http://www.imooc.com/article/13621)，简单的说，viewport元标签是为了使针对移动设备Ideal viewport而设计的页面在移动浏览器中能够以没有横向滚动条且大小可读的理想形式展现。
1. 布局容器

  Bootstrap 需要为页面内容和栅格系统包裹一个div作为布局容器，提供了两个作此用处的类：

  `.container` 类用于固定宽度并支持响应式布局的容器
  
  ```
  <div class="container">
    ...
  </div>
  ```
  `.container`类的宽度由媒体查询设定为在不同浏览器宽度范围内有几个固定值，且浏览器宽度768px以上的时候会有随浏览器宽度变化的左右margin。

  `.container-fluid`类用于 100% 宽度，占据全部视口（viewport）的容器
  
  ```
  <div class="container-fluid">
    ...
  </div>
  ```
  `.container-fluid`类的宽度为100%浏览器窗口大小，且没有margin。

  两类容器都有左右各15px的内边距，浏览器宽度小鱼768px的时候两者效果是相同的。
  
  这两者的区别我一开始没有深究，这里参考了一些资料：[Bootstrap中container与container-fluid的区别](http://www.jianshu.com/p/a91f4cc4a7cb)、[bootstrap中container类和container-fluid类的区别 ](http://blog.csdn.net/sinat_27088253/article/details/50985432)、[bootstrap中container跟container-fluid的样式是一样的，为什么要分开写？](https://www.zhihu.com/question/31269162)和[演示demo（改变浏览器宽度即可见）](http://zqhong.qiniudn.com/2014/12/15/the-distinguish-between-container-and-container-fluid-in-bootstrap/)

1. 栅格系统

  


