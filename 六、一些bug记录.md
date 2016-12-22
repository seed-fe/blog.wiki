这里记录一些我斗争过的bug

## 后端

* **'user is not defined'**,一开始照着原始项目做的时候遇到了一个'user is not defined'，由于那个时候对后端MVC理解的还不透彻，所以不明白为什么代码都照着教程敲了还是出不来结果，后来才知道是渲染ejs模板的时候user这个变量没有传进去，类似的'xxx' is not defined都是这个问题。其实这个bug现在看来好简单，但是一开始自己不理解，只是照着敲代码的时候真的觉得很可怕，弄了几天都没解决。所以学习别人项目的时候有条件还是要把思路搞懂，不能只局限于看懂代码啊。

  这个bug也让我更加理解了MVC框架，MVC中的'M'生成数据传给'C'操作，'C'再把数据传给'V'中相应的页面模板去渲染，从而得到页面。

* **'Type error: cannot read property slice of null'**,部署上线后，昨天晚上试着用手机打开项目网页，打开文章页准备发表评论，结果出现了application error，肯定是项目有bug了，早上起来回到本地运行项目，发现打开文章页的时候报错：'Type error: cannot read property slice of null'。好像以前也遇到过，到原项目repo的issues版块看到类似的问题，但是没有很好的解答，又Google了一下，在一篇博文里找到了答案：[https://github.com/nswbmw/N-blog/wiki/ 遇到的坑](http://m.blog.csdn.net/article/details?id=50677060)。

  错误信息定位到post.js的158、159行和markdown.js的1556行，内容分别如下：
  
  post.js
  
  ```
  doc.comments.forEach(function(comment) {
    comment.content = markdown.toHTML(comment.content);								
  ```

  markdown.js

  ```
  var jsonml = tree.slice( 0 );
  ```

  根据博文的提示，这里应该是comment.content为空，而slice方法要操作的数组为空的时候就会报这个错。为了确认这个错误，我在post.js 140行`if (doc) {`后面加上`console.log(doc.comments);`看comments对象中的content是否为null，后来发现果然为null。因为数据库部分部署到了mLab上，所以这个在mLab上相应的documents也能看到。为了进一步验证错误是这个原因，我修改了post.js 157~163行：

  ```
  if (doc.comments) {
    doc.comments.forEach(function(comment) {
      if (comment.content) {
        comment.content = markdown.toHTML(comment.content);								
      }
    });
  }	
  ```
  
  这样只有content不为null才执行，再打开文章页就不报错了。那么content为什么会为null呢，我仔细检查代码，在index.js的329行可以看到：`content: req.body.content`，所以这个content是从表单发送的post请求得来的，接着我又看comment.ejs模板文件中发表评论部分的表单，原来是评论内容的那个textarea的name属性写成了post，这应该是在用bootstrap改造的过程中把发表文章的表单复制过来修改过程中的疏忽，应该把name属性的值改为content，之前是对的，怪不得之前没有遇到这个bug。

  在mLab上可以把之前错误的空评论给删掉，还是很方便的，如果是在本地开发阶段，数据库放在本地，也可以用robomongo这个mongodb可视化管理工具操作。

* **'Cannot read property 'tag' of undefined'**，增加面包屑导航时，在tag.ejs文章页面，要把tag值作为变量传进去，根据错误信息定位到index.js的242行，发现传tag变量的时候`req.params.tag`写成了`req.parems.tag`，所以'tag'就'undefined'啦，所以一些可以复制的代码就不要重复手敲，可以避免一些打字错误。
  
## 前端

前端部分主要是css样式的调试，暂时没有大的问题，有了再来记录吧。