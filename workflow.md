Welcome to the node-project-8 wiki!

欢迎阅读node-project-8的开发&构建流程介绍

在这个项目中，我们将对之前的项目进行一些改进，增添缓存机制。具体功能包括：

1. 连接redis服务器并进行相关操作。
2. 缓存图片搜索的结果。
3. 当缓存命中时直接返回缓存信息。
4. 新上传图片后清除对应条目的缓存。

##如何运行或测试应用

启动项目后，可以通过Postman来进行模拟请求，相关的Postman设置可以点击下面链接：
[![Run in Postman](https://run.pstmn.io/button.svg)](https://www.getpostman.com/collections/3886beb19f87c2b64852)

### 知识

本项目假设开发者已经了解以下基础知识，项目开展过程中这些知识不再讲解：

* [NodeJS](https://nodejs.org/)
* [Express](http://expressjs.com/)
* [ES 2015](https://babeljs.io/docs/learn-es2015/)，本项目使用到包括但不限于箭头函数、字符串模板、Generator/Promise

### 云资源

本项目使用到的云资源包括：

1. 腾讯云 [云存储Redis](https://www.qcloud.com/product/crs.html) 服务，创建 1 个实例。
2. （可选）腾讯云[注册域名](https://domains.qcloud.com/)一个，用于部署应用到外网。

## 开发过程

###STEP0.node环境初始化

> 本步骤源代码可以在 [step-0](https://github.com/qcourse/node-project-5/tree/workflow/step-0) 分支上获取

本项目在项目7的基础上进行，修改项目7的`/config/proxyConfig.js`，配置正确的代理ip以及端口，以便能对请求进行正常转发。

> 本项目每个文件开头都有个 `'use strict'` 语句，其作用可以参考 [Strict Mode - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)

修改完成后可以直接在本地启动:
```bash
node server.js
```

此时访问本地地址 http://127.0.0.1:3008 ，应该可以看到页面输出了一句简单的 `"Qcloud node course 8"`。


###STEP1.制定缓存策略

> 本步骤源代码可以在 [step-1](https://github.com/qcourse/node-project-5/tree/workflow/step-1) 分支上获取

Redis是一个开源、支持网络、基于内存、键值对存储数据库，使用ANSI C编写。
Redis的外围由一个键、值映射的字典构成。与其他非关系型数据库主要不同在于：Redis中值的类型不仅限于字符串，还支持如下抽象数据类型：
* 字符串列表
* 无序不重复的字符串集合
* 有序不重复的字符串集合
* 键、值都为字符串的哈希表

值的类型决定了值本身支持的操作。Redis支持不同无序、有序的列表，无序、有序的集合间的交集、并集等高级服务器端原子操作。

我们在之前的项目中通过关键字和起始页码，页大小三个参量获得搜索结果，因此我们可以简单的将这3个信息组合在一起作为key，搜索结果作为对应的value存储在redis服务器中，并且为每一个key设置超时时间，超时key会被自动清除。
当请求到来时，我们可以按照同样的方式将上述3个参量组合key在redis中查找，命中后直接返回缓存内容，避免进行硬盘数据库查找，从而减少请求时间。若缓存未命中则在正常的请求后存储key-value数据到redis作为缓存。

###STEP2.上传图片到万象优图服务器

> 本步骤源代码可以在 [step-2](https://github.com/qcourse/node-project-5/tree/workflow/step-2) 分支上获取

###STEP3.根据文件名获取上传成功的文件信息

> 本步骤源代码可以在 [step-3](https://github.com/qcourse/node-project-5/tree/workflow/step-3) 分支上获取

###STEP4.根据文件名以及指定的宽高对图片进行处理并返回处理后的图片信息

> 本步骤源代码可以在 [step-4](https://github.com/qcourse/node-project-5/tree/workflow/step-4) 分支上获取

###STEP5.根据文件名以及指定的角度参数对图片进行处理并返回处理后的图片信息

> 本步骤源代码可以在 [step-5](https://github.com/qcourse/node-project-5/tree/workflow/step-5) 分支上获取

###STEP6.根据文件名删除图片

> 本步骤源代码可以在 [step-6](https://github.com/qcourse/node-project-5/tree/workflow/step-6) 分支上获取

###STEP7.正式环境部署和后续问题


# 总结

通过腾讯云万象优图SDK构建的图片应用的 Node 服务端开发搭建完毕。大家看看从这个案例都学习到了哪些知识。

* 腾讯云万象优图服务的管理及其 SDK 的使用，包括上传，获取数据和删除
* 使用 `multer` 处理文件上传
* 使用 `co` 来处理异步代码
* 一般的http请求处理方法
