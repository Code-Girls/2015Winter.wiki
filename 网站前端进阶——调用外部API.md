之前我们已经把这个写影评的网站做得很完整了，我们可以给每个电影写自己的评价并且评分。但是有没有觉得很单调——每个电影的名字都要自己输入，而且网站也不显示电影的信息。作为处女座的我决定给这个网站再加一个功能——可以搜索当前热门电影并且可以看到电影的信息。

## 增加搜索电影页面

首先我们仿照上一个教程的方法，给页面再加一个小分页，其中要包含一个文字框和搜索按钮。

首先我们打开app/views/layouts/application.html.erb，在“写影评”下面再加一个按钮，并且加上`search-nav-button` class。

```html
<ul class="nav navbar-nav">
  <li class="active comments-nav-button"><a>看影评</a></li>
  <li class="write-nav-button"><a>写影评</a></li>
  <li class="search-nav-button"><a>搜电影</a></li>
</ul>
```

然后回到app/views/posts/index.html.erb，在最下面加上一个新的分页`search-container`。这里用到了[Bootstrap里面带按钮的文字框样例](http://v3.bootcss.com/components/#input-groups-buttons)。

值得注意的是我们下面还加了两个`row` class，一个是用来加入搜索提示语的(`search-results-prompt`)，一个是用来显示搜索电影结果信息的(`search-results-container`)。

```html
<div class="container-fluid search-container">
  <div class="row">
    <div class="col-md-12">
      <div class="input-group">
        <input type="text" class="form-control search-text-input" placeholder="搜什么电影呢...">
        <span class="input-group-btn">
          <button class="btn btn-default search-button" type="button">搜电影</button>
        </span>
      </div><!-- /input-group -->
    </div>
  </div>
  <div class="row">
    <div class="col-md-12">
      <p class="search-results-prompt"></p>
    </div>
  </div>
  <div class="row search-results-container">
  </div>
</div>
```

分页和按钮建立好了以后，我们可以像上次一样给我们app/assets/javascripts/posts.js加上控制分页的代码：

```javascript
// 这里我没有给出“看影评”和“写影评”按钮需要加的东西，但是不要忘了哦！
// 写影评和看影评按钮都需要把这个新的搜索分页隐藏
// 还有把搜电影这个按钮的高亮("active" class)去掉

$(".search-nav-button").click(function(event) {
  $(".write-container").hide();
  $(".comments-container").hide();
  $(".search-container").show();
  $(".write-nav-button").removeClass("active");
  $(".comments-nav-button").removeClass("active");
  $(".search-nav-button").addClass("active");
});
```

做好了之后长这样：

[[images/search_pane.png]]

## 给搜索框和按钮加上JavaScript事件处理

现在页面已经设置好了，我们可以设定当“搜电影”(`search-button`)这个按钮被点击的时候需要发生什么事情：

```javascript
$(".search-button").click(function(event) {
  // 把搜索文本框(search-text-input)的文本存到变量movieName里
  var movieName = $(".search-text-input").val();
  // 把搜索框里的文本显示到搜索提示语(search-results-prompt)里
  $(".search-results-prompt").text("你要搜的电影是：" + movieName);
});
```

[[images/search_prompt.png]]

## 从外部调用电影信息API

## 用JavaScript实时搜索电影信息

## 把信息处理并且显示到网页上

## 把搜索页和写影评页连起来
