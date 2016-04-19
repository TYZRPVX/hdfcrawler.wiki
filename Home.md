##介绍
[此项目](https://github.com/TYZRPVX/hdfcrawler)是一个具体的爬虫，爬取数据用于学术研究。

##项目结构
项目基于Spring，数据通过 Hibernate 持久化到数据库，完成大规模、周期性爬取医疗数据的任务。

[API参考](http://tyzrpvx.github.io/hdfcrawler/docs/index.html)可了解详细信息。

##待优化问题
* 序列化List是不好的设计，序列化后的文件是不可被直接解析、读取的，换成文本、数据库等持久化方式更合适
* 反射破坏了封装，调整结构可以避免反射
* 基于html文法的解析方式优于正则表达式，所以可逐渐替换成[jsoup](https://jsoup.org/)
* 很有必要设计死链淘汰机制，类似缓存淘汰的结构，可以参考LRUCache的实现

