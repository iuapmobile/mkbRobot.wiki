# 特征说明
  * 具备IM聊天能力的UI界面
  * 通过iframe嵌入
  * 支持元数据定义界面

# 体验地址
   * [请点击这里](https://aiserver.yonyoucloud.com/xy/examples/workbench.html)可以体验基于IM的智能推荐及多端协同

# 集成步骤
## 1、加载moli.ichat.js
   示例：
   `<script src="../desktop/moli.ichat.js"></script>`

## 2、通过iframe装载小友
   示例：
   `<iframe style="width: 800px;height: 533px;border: none" src="https://aiserver.yonyoucloud.com/xy/desktop/aiable.html></iframe>`

## 3、装载参数
   * namespace：xyimclient对象所在的名空间
   * username：IM用户
   * token：IM用户Token
   * expiration：Token过期时间

## 4、服务唤醒

`/**
 * 开发者代码示例
 * 开发者可以通过注册事件的方式，来响应唤醒
 * wake是小友框架提供的事件，用户可以通过wake事件来做唤醒逻辑，例如实现打开应用
 */
xyimclient.waker.on('wake', function (ret) {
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
