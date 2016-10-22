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

  进一步查看源码bootstrap.css可以看到container和container-fluid类本身没有设置width属性值，也就是默认100%，但是container类还设置了媒体查询：
  
  ```
  @media (min-width: 768px) {
    .container {
      width: 750px;
    }
  }
  @media (min-width: 992px) {
    .container {
      width: 970px;
    }
  }
  @media (min-width: 1200px) {
    .container {
      width: 1170px;
    }
  }
  ```
  也就是说container类在浏览器viewport宽度768~992px区间宽度固定为750px，在992~1200px区间宽度宽度固定为970px，大于1200px的时候宽度固定为1170px，所以container类在viewport大于768px的时候会有变化的左右margin，而container-fluid类没有媒体查询设置，所以始终是100%宽度，没有左右margin。

1. 栅格系统

  有了布局容器后，你的内容就可以放在布局容器中，bootstrap通过栅格系统进行排版布局。

  栅格系统的核心是类似`.col-xs-1`这样的div，也就是列，列放在行中，也就是`.row`这样的div，而行就放在布局容器中，一行最多会分为12列。预定义的列类名中，xs、sm、md和lg表明列的宽度设置分别在超小屏幕、小屏幕、中等屏幕和大屏幕上生效；1~12表示列宽度占行宽度的1/12~12/12。官方文档上写了这些列的参数和在不同尺寸viewport上如何排版布局，但是还是没有讲为什么，这里还是直接看源码bootstrap.css吧。

  栅格预定义列类的代码就在布局容器预定义类部分代码的后面，首先可以看到：

  ```
  .col-xs-1, .col-sm-1, .col-md-1, .col-lg-1, .col-xs-2, .col-sm-2, .col-md-2, .col-lg-2, .col-xs-3, .col-sm-3, .col-md-3, .col-lg-3, .col-xs-4, .col-sm-4, .col-md-4, .col-lg-4, .col-xs-5, .col-sm-5, .col-md-5, .col-lg-5, .col-xs-6, .col-sm-6, .col-md-6, .col-lg-6, .col-xs-7, .col-sm-7, .col-md-7, .col-lg-7, .col-xs-8, .col-sm-8, .col-md-8, .col-lg-8, .col-xs-9, .col-sm-9, .col-md-9, .col-lg-9, .col-xs-10, .col-sm-10, .col-md-10, .col-lg-10, .col-xs-11, .col-sm-11, .col-md-11, .col-lg-11, .col-xs-12, .col-sm-12, .col-md-12, .col-lg-12 {
    position: relative;
    min-height: 1px;
    padding-right: 15px;
    padding-left: 15px;
  }
  ```

  这里所有预定义列类都没有设置width属性，也就是默认行宽度的100%，接着可以看到：

  ```
  .col-xs-1, .col-xs-2, .col-xs-3, .col-xs-4, .col-xs-5, .col-xs-6, .col-xs-7, .col-xs-8, .col-xs-9, .col-xs-10, .col-xs-11, .col-xs-12 {
    float: left;
  }
  .col-xs-12 {
    width: 100%;
  }
  .col-xs-11 {
    width: 91.66666667%;
  }
  .col-xs-10 {
    width: 83.33333333%;
  }
  .col-xs-9 {
    width: 75%;
  }
  .col-xs-8 {
    width: 66.66666667%;
  }
  .col-xs-7 {
    width: 58.33333333%;
  }
  .col-xs-6 {
    width: 50%;
  }
  .col-xs-5 {
    width: 41.66666667%;
  }
  .col-xs-4 {
    width: 33.33333333%;
  }
  .col-xs-3 {
    width: 25%;
  }
  .col-xs-2 {
    width: 16.66666667%;
  }
  .col-xs-1 {
    width: 8.33333333%;
  }
  ```

  上面的代码让所有xs类的列都左浮动，而且从1~12的width属性分别是1/12~12/12，注意这里没有用到媒体查询，所以无论viewport多大，xs类都会在一行内水平排列，且根据1~12占据固定比例。

  在xs类的代码后可以找到sm类的和上面类似的代码，但是有一点不同，就是sm类用了媒体查询：`@media (min-width: 768px)`，也就是说，只有当viewport宽度大于768px时sm类的列才会和xs类一样在一行内水平排列，且根据1~12占据固定比例。而当viewport小于768px的时候就会按默认的100%宽度在竖直方向从上到下排列了。后面的代码也是类似对md类和lg类的列也通过媒体查询设置了`float: left`和宽度比例，只要浏览器viewport小于媒体查询所设置的最小宽度就会100%宽度竖直排列，大于媒体查询所设宽度才会水平按比例排列。

  有的时候为了在不同尺寸的设备上都有合适的布局，可以同时应用不同规格的列类，比如对一个div同时添加`.col-xs-6 .col-md-4`两个类，会如何显示呢？如果是在超小屏幕上（小于768px），就会按`.col-xs-6`的设置显示为行宽的一半，这时`.col-md-4`类的媒体查询设置是失效的，如果是在中等屏幕上（大于等于992px），由于满足了`.col-md-4`类的媒体查询条件，而且这个媒体查询设置的代码是写在`.col-xs-6`类代码的后面，这时`.col-xs-6`类的设置就会失效，就会显示为行宽的1/3。

  从上面栅格系统的部分css源代码可以看出bootstrap利用栅格系统实现响应式布局的核心：

 - 使用float实现流动布局，如果宽度太小，一行中放不下的元素会滚到前面元素的下方，不会在水平方向overflow（溢出），避免了水平滚动条的出现。
 - 使用百分比宽度，让内容宽度平滑渐变。
 - 使用媒体查询，在不同尺寸的设备上应用不同类的预定义列，从而让排版更灵活地适配屏幕尺寸


