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
## 1. 初始化SDK时传入apiKey
    
    YYIMChat.initSDK({
        app: '', //appId
        etp: '', //etpId
        wsurl: 'im.yonyou.com', //websocket Url
        wsport: 5227, //websocket port 5227/5222/5225
        hbport: 7075, //httpbind  port 7075/7070
        servlet: 'https://im.yonyou.com/', //rest Url
        flash_swf_url: 'xxx/x/Moxie.swf', //flash 上传 swf文件位置
        logEnable: true, //client log
        clientMark: 'web', //client mark 'web' or 'pc'
        apiKey: '' //AI平台生成的apiKey
    });
    
## 2. 获取AI分析开关和热词时间戳

## 3. 获取并注入热词

## 4. 解析处理AI分析结果
    
## 5. 实现服务唤醒

   代码说明：         
* 消息content的结构是开发者在`小友后台唤醒定制`中定义的，定义入口[点击这里](https://aiserver.yonyoucloud.com/kb/mkb2/login.html),使用自己的账号和密码登陆即可，具体可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。
* 消息content的结构说明可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。


