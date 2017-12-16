# 特征说明
  * 具备IM聊天能力的UI界面
  * 通过iframe嵌入
  * 支持元数据定义界面

# 体验地址
   在新页签中同时点开两个体验用户可以体验基于IM的智能推荐及多端协同
   * [体验用户1](https://aiserver.yonyoucloud.com/xy/examples/workbench.html?userId=demo1)
   * [体验用户2](https://aiserver.yonyoucloud.com/xy/examples/workbench.html?userId=demo2)

# 集成步骤
## 1、加载moli.ichat.client.js
   `<script src="https://aiserver.yonyoucloud.com/xy/desktop/moli.ichat.client.js"></script>`

   需要修改时可将moli.ichat.client.js在本地加载，[下载地址](https://aiserver.yonyoucloud.com/xy/desktop/moli.ichat.client.js.zip)

## 2、装载UI参数
   * ns：xyimclient对象所在的名空间，xyimclient是在moli.ichat.client.js注册的对象，可选
   * userId：做为IM登录用户，一般传入能标识用户唯一的字符串即可

## 3、通过iframe装载小友
   `<iframe style="width: 800px;height: 533px;border: none" src="https://aiserver.yonyoucloud.com/xy/desktop/aiable.html?userId=demo01></iframe>`

## 4、服务唤醒
   * 注册wake方法：
   `xyimclient.waker.on('wake', function (ret) {}`
   * 小友在分析到打开应用的操作时会回调wake方法
   * 打开应用的操作由开发者在wake中完成
   * ret.data是开发者在AI平台中定义的，定义入口[点击这里](https://aiserver.yonyoucloud.com/kb/mkb2/login.html)


