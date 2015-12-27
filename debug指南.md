如果出错了，Don't Panic!

这个页面集合了大家常犯的一些错误，在叫球子之前可以来这里找debug指南

---------------------------------------

零。每写完一小部分就在浏览器看一下，如果有错误，首先检查刚才写的那一部分有没有：

1）把**圆括号**写成**方括号**写成**花括号**写成**圆括号**

2）把点写成逗号。

名词后面跟.没有空格，比如: @post.title, p.comment，点不代表句号，表示的是一种附属关系。

不同项目、数据之间用逗号，逗号表示分割。

3）单复数，比如一般是@all_post**s**, @new_post

---------------------------------------

一。如果网页显示

**无法显示此网页**

**ERR_CONNECTION_REFUSED**

那么请去小黑窗检查是否正在运行rails s -p 8080，特征就是小黑窗的最下面一行没有**$**这个符号

---------------------------------------

二。如果错误提示有**First argument in form cannot contain nil or be empty**，并且下面高亮出一行代码，如图：

![](https://github.com/sophieball/myfilmblog/blob/master/error1.png)

十有八九是名字写错了，或者是尝试用一些migrate文件里面没有定义的内容。去到Showing那行写的文件，比如这张图里就是

    /Users/ballballball/CodeGirl/2015Winter/code/projectmuse/app/views/papers/index.html.erb

line #4

我这里的错误是@new_post写成了@new_posts

还有别的可能犯的错误，比如posts里面没有rating，但是在views里面写了:rating，那么就会报错

比如controller写的是@new_post，但是views里面写了@new_post**s**

---------------------------------------
三。如果修改了代码但是页面还是长得一样，看看是不是文件没有保存。特征就是文件的tab那里不会有小蓝点

---------------------------------------

四。使用小黑窗的时候，

    qqq:projectmuse ballballball$ 

注意看是否有你的rails项目的名字，如果你看到的是

    qqq:~ ballballball$ 

那么你需要使用

    cd

进去你的rails项目的文件夹

-----------------------------------------

五。如果你看到

###Migrations are pending. To resolve this issue, run: bin/rake db:migrate RAILS_ENV=development

去terminal运行

    rake db:migrate

------------------------------------------