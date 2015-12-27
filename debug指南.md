如果出错了，Don't Panic!

这个页面集合了大家常犯的一些错误，在叫球子之前可以来这里找debug指南


一。如果网页显示

###无法显示此网页

###ERR_CONNECTION_REFUSED

那么请去小黑窗检查是否正在运行rails s -p 8080，特征就是小黑窗的最下面一行没有**$**这个符号

二。如果错误提示有**nil**或者**empty**，十有八九是名字写错了，或者是尝试用一些migrate文件里面没有定义的内容

比如posts里面没有rating，但是在views里面写了:rating，那么就会报错

比如controller写的是@new_post，但是views里面写了@new_post**s**

三。如果修改了代码但是页面还是长得一样，看看是不是文件没有保存。特征就是文件的tab那里不会有小蓝点

四。使用小黑窗的时候，

    qqq:projectmuse ballballball$ 

注意看是否有你的rails项目的名字，如果你看到的是

    qqq:~ ballballball$ 

那么你需要使用

    cd

进去你的rails项目的文件夹