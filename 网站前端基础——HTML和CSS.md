感谢球子给我们做了一个Ruby on Rails的介绍。接下来的部分，我们会讲解一下网站的前端，也就是用户所能看到的部分。这一个部分涉及的语言语法相对比较多，但是我会给大家一些链接，希望大家在week 0空余时间可以稍微阅读，当然更重要的是希望大家在写网站的时候充分利用这些资源，做到可以当场学习当场融会贯通。

我觉得能够快速阅读技术教程并且能够快速从中学习是程序猿们必备的本领。现在回想在Amazon两年半，从第一天开始我就要系统学习JavaScript, HTML和CSS，与此同时我要高质量完成老板给我布置的任务。之前没有系统学过，零零散散学了一些。头两个星期都是在问同事和泡google度过的。六个月之后，新的project下来要我写iOS。。也是用了大概三天时间把语法学会，然后上路的（大家不要因为看到我是半路出家，然后对Amazon的网站和APP软件质量失去信心哈哈）。甚至到现在每天上班，我的浏览器里面有一大半都是网上搜索当前遇到的编程问题。学会灵活利用网上资源就等于成功了一半。

Anyway, 让我们开始网站前端的基础吧！

（分割线）
***

## 先看下球子写的View

我们首先来看看[球子给我们写的初始View(在app/views/posts/index.html.erb)](https://github.com/Code-Girls/2015Winter/blob/v0.1/app/views/posts/index.html.erb)。这个是posts controller对应的view，当我们进入到这个rails网站的时候，rails就会运行posts controller，并且把这个view呈现给用户。这个view是以HTML为基础并且加上部分Ruby on Rails的注释来组成的模板文件。我们下面来看看哪些部分是HTML哪些部分是Rails。

首先看文件的头几行：

```html
<div class="header">
  <div class="container">
    <h1>Film Blog</h1>
  </div>
</div>
```

这一个部分是纯粹的HTML。我们再来详细看下这里几行到底是什么意思。

### HTML基础

[HTML](http://www.w3school.com.cn/html/html_intro.asp)的全称比较长，而且也没有什么实际意义哈哈。基本上是一种能够标记修饰文本，然后让这段文本能实现更多的功能，比如说提供链接到另一个网页，调整大小等等。想象一下我们手工写黑板报的时候我们可以给文字指定颜色和大小和位置，但是要是我们需要用电脑来写黑板报的话，我们应该怎么样给这些文字进行修饰和调整。HTML可以帮我们实现这样的功能。

首先我们来看呆在最里面的`<h1>`那行。我把那行单独抽出来，放到下面一个可以直接预览的窗口里，大家可以看下：

<iframe width="100%" height="300" src="//jsfiddle.net/lhr0909/8uxrskz7/embedded/html,result" allowfullscreen="allowfullscreen" frameborder="0"></iframe>

## 加上Bootstrap

## 加上头尾，润色网站

## 利用Bootstrap进行排版

## 手动用CSS微调