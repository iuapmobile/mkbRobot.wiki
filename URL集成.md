# 特征说明
  * 提供一体化的交互页面和AI能力
  * 具备智能IM聊天能力，并可适时智能唤醒、推荐
  * 提供url和js sdk的方式供开发者使用
  * 小友UI交互页面支持在线元数据定制
  * 小友本身适配多端并提供多端协同能力
      
# 体验地址
  在新页签中同时点开两个体验用户可以体验基于IM的智能推荐及多端协同
  * [体验用户1](https://aiserver.yonyoucloud.com/xiaoyou/examples/workbench.html?username=demo1)
  * [体验用户2](https://aiserver.yonyoucloud.com/xiaoyou/examples/workbench.html?username=demo2)

# 集成步骤
## 1. 嵌入小友交互页面
小友url地址：    
   `https://aiserver.yonyoucloud.com/xiaoyou/open/www/bs/html/xiaoyou.html?username=demo1&xiaoyouClient=window.xiaoyouClient`
    
## 2. 加载小友js sdk
小友js sdk文件是xiaoyou.client.js，可按如下两种方式引入：    
### 方式1 : 在线引入：    
`<script src="https://aiserver.yonyoucloud.com/xiaoyou/open/libs/xiaoyou.client/1.0.0/js/xiaoyou.client.js"></script>`  
### 方式2 : 本地引入    
可将xiaoyou.client.js下载到本地自行加载，可以[点击这里](https://aiserver.yonyoucloud.com/xiaoyou/open/libs/xiaoyou.client/1.0.0/js/xiaoyou.client.js.zip) 下载
* xiaoyou.client.js支持import方式引入，例如        
`import xiaoyouClient from 'api/xiaoyou.client.js'`      
* script标签引用    
    `<script src="xxx/xxx/xiaoyou.client.js"></script>`     
    说明：可根据需要为xiaoyouClient指定命名空间，避免全局污染。默认xiaoyouClinet对象是window上的全局对象。    
    具体更改命名空间的写法：在xiaoyou.client.js的最外层`立即执行函数`加`命名空间`参数即可。    
    例如要将`xiaoyouClient`指定命名空间`xxx.yyy`变成`xxx.yyy.xiaoyouClient`，其做法的代码如下：       
         
             
        (function(ns){        
	        .....         
        })(xxx.yyy)    
    
    
    
## 3. url参数说明
在嵌入url和引入js后，需要为小友指定必要参数。通过在url后追加key-value形式的参数，实现js与小友url之间的关联。

* 参数`username`：`必选参数`，做为IM登录用户，传入能标识用户在友互通的唯一的字符串
* 参数`app`：`必选参数`，在IM上注册的应用ID
* 参数`etp`：`必选参数`，在IM上注册的企业ID
* 参数`clientId`：`必选参数`，注册应用得到的对应的clientId
* 参数`clientSecret`：`必选参数`，注册应用得到的对应的clientSecret
* 参数`apiKey`：`必选参数`，做为开通小友时给用户分配的唯一Key
* 参数`xiaoyouClient`：`必选参数`，带命名空间的xiaoyouClient对象全称（例如：window.xiaoyouClient或xx.xxx.xiaoyouClient）。    
    xiaoyouClient默认是在全局的，即通过window.xiaoyouClient访问。    
    为避免全局污染，开发者可自行更改window为自己的命名空间。
    
## 4. 实现服务唤醒     
小友js SDK中的xiaoyouClient对象是开发者实现小友功能的js对象。小友通过xiaoyouClient对象提供来事件注册机制，并提供一些事件（例如：wake）供开发者注册回调到自己到方式内。    
示例代码：    
         
    
    xiaoyouClient.wakeuper.on('wakeup', function (ret) {
        //ret.data是用户定义的唤醒命令参数
        var json = JSON.parse(ret.data);
        //title、appid、type都是用户自己在AI平台定义好的属性
        if (json.title) {
            console.log(json.title);
        }

        if (json.type == 'openApp') {
            var aid = json.appid;
            workbenchTools.openApp(aid);
        }
    })
   代码说明：         
* `xiaoyouClient`是小友js sdk中的对象，其中`waker`对象是用来注册唤醒回调函数的。
* `wake`事件是小友对外提供的`唤醒`事件，凡是通过`wake`事件注册的function，都会被小友在响应唤醒时回调。
* 在`回调方法`内开发者可以书写自己的逻辑，例如根据返回值ret.data打开不同的应用。
* `ret.data`的结构是开发者在`小友后台唤醒定制`中定义的，定义入口[点击这里](https://aiserver.yonyoucloud.com/kb/mkb2/login.html),使用自己的账号和密码登陆即可，具体可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。
* `ret.data`的结构说明可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。


