# 特征说明
  * 具备IM聊天能力的UI界面
  * 通过iframe嵌入
  * 支持元数据定义界面
  * 提供多端协同能力

# 体验地址
   在新页签中同时点开两个体验用户可以体验基于IM的智能推荐及多端协同
   * [体验用户1](https://aiserver.yonyoucloud.com/xy/examples/workbench.html?userId=demo1)
   * [体验用户2](https://aiserver.yonyoucloud.com/xy/examples/workbench.html?userId=demo2)

# 集成步骤
## 1、加载xiaoyou.client.js
   `<script src="https://aiserver.yonyoucloud.com/xy/xiaoyou.client.js"></script>`

   需要修改时可将xiaoyou.client.js在本地加载，[下载地址](https://aiserver.yonyoucloud.com/xy/xiaoyou.client.js.zip)

## 2、装载UI参数
   * ns：xiaoyouClient对象所在的名空间，xiaoyouClient是在xiaoyou.client.js注册的对象，可选
   * userId：做为IM登录用户，传入能标识用户唯一的字符串即可

## 3、通过iframe装载小友
   `<iframe style="width: 800px;height: 533px;border: none" src="https://aiserver.yonyoucloud.com/xy/xiaoyou.html?userId=demo1></iframe>`

## 4、服务唤醒
* 注册wake方法：
    
`/**
 * 开发者代码示例
 * 开发者可以通过注册事件的方式，来响应唤醒
 * wake是小友框架提供的事件，用户可以通过wake事件来做唤醒逻辑，例如实现打开应用
 */
xiaoyouClient.waker.on('wake', function (ret) {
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
})`
    
* 小友在分析到打开应用的操作时会回调wake方法
* 打开应用的操作由开发者在wake中完成
* ret.data是开发者在AI平台中定义的，定义入口[点击这里](https://aiserver.yonyoucloud.com/kb/mkb2/login.html)


