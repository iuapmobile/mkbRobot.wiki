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
调用YYIMChat.getProfile可获取intelligentWordsTime、intelligentable，请自行缓存
* intelligentable：AI分析的开关，发送AI分析消息之前判断开关是否启用
* intelligentWordsTime：热词更新的时间戳，每次登录之后校对热词时间戳，以判断是否更新热词到本地缓存

## 3. 获取并注入热词
首次或者时间戳改变可使用YYIMChat.getAIWords({apiKey:''})获取热词，并通过YYAIAbility.setDictionaries(['热词1','热词2'])设置热词，此时发送文本消息时就会根据的热词对文本消息进行简单过滤

## 4. 解析处理AI分析结果
AI分析结果会以小友说话及透传的方式发送给对应的客户端
* 和小友对话：以小友说话的方式发送给客户端AI分析的结果
* 小友作为旁观者：以透传消息的方式发给客户端AI分析的结果

消息格式：
    
    
    {
        "response": {
            "botResponse": {
                "kbid": "1",
                "code": "100000",
                "qtype": "",
                "dailogid": "b2a49061-6e11-423c-aed8-5ea076d4d8cb",
                "text": "玩事，用一种轻松有趣的玩法，打造扁平、灵动、有温度的赋能组织，帮助组织里的人员形成共同的价值观，使组织逐步形成具有独特竞争力和吸引力的文化。",
                "ktype": "qa"
            },
            "docs": [
                {
                    "qtype": "",
                    "createTime": "2017-08-15 20:28:46.0",
                    "updateTime": "2017-08-15 20:28:46.0",
                    "id": "5580cc43-116a-4193-afbd-d9f9876f8372",
                    "title": "玩事",
                    "descript": "玩事，用一种轻松有趣的玩法，打造扁平、灵动、有温度的赋能组织，帮助组织里的人员形成共同的价值观，使组织逐步形成具有独特竞争力和吸引力的文化。"
                },
                {
                    "qtype": "",
                    "createTime": "2017-07-19 09:32:01.0",
                    "updateTime": "2017-07-19 09:32:01.0",
                    "id": "42108ae8-b15f-4c45-a420-7b896881678d",
                    "title": "      消费记录随手记和报账服务是一回事吧都是介绍报账的两种模式",
                    "descript": "      消费记录随手记只是记录，本次消费结束后即可录入，报账是指将相关数据提交到领导审核或财务审核。换句话说是不同的环节。"
                },
                {
                    "createTime": "2017-09-25 13:37:51.0",
                    "updateTime": "2017-09-25 13:37:51.0",
                    "id": "52421738-f1a6-4ee2-9984-a7abc812ce3b",
                    "title": "怎么拉玩友进群？",
                    "descript": "第1步，请玩友下载玩事app；</br>\n第2步，进入fun页面——右上方“+”——“找玩友”，搜索玩友名称；</br>\n第3步，点击“添加关注”，关注该玩友。</br>\n完成以上3步后，你就可以把他/她拉入您的群里啦。</br>\n<a>点击建群</a>\n"
                },
                {
                    "createTime": "2017-09-22 15:03:11.0",
                    "updateTime": "2017-09-22 15:03:11.0",
                    "id": "d5326df4-90df-40d0-a68b-c44472e81ea1",
                    "title": "momo，你真棒！",
                    "descript": "努力做主人喜欢的事！"
                },
                {
                    "qtype": "",
                    "createTime": "2017-08-05 17:16:30.0",
                    "updateTime": "2017-08-05 17:16:30.0",
                    "id": "6fd4420c-5a9e-413f-9307-9c2b653c0899",
                    "title": "哈哈哈",
                    "descript": "能让您开心是我最愿意看到的事"
                },
                {
                    "descriptImg": "",
                    "createTime": "2017-06-25 15:05:00.0",
                    "author": "",
                    "updateTime": "2017-06-25 15:05:00.0",
                    "id": "22c8143d-8a78-4a5c-85f2-fbbef5f37f3a",
                    "title": "移动开发平台Summer扩展JS框架：AngularJS开发",
                    "descript": "AngularJS是为了克服HTML在构建应用上的不足而设计的。HTML是一门很好的为静态文本展示设计的声明式语言，但要构建WEB应用的话它就显得乏力了。所以我做了一些工作（你也可以觉得是小花招）来让浏览器做我想要的事。\nAngularJS使用了不同的方法，它尝试去补足HTML本身在构建应用方面的缺陷。AngularJS通过使用我们称为标识符(directives)的结构，让浏览器能够识别新的语法",
                    "url": "http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=215.md"
                }
            ],
            "numFound": 6,
            "start": 0
        },
        "responseHeader": {
            "QTime": 0,
            "param": {
                "q": "玩事",
                "indent": "on",
                "wt": "json",
                "qid": "fe33e3fa-b114-4a27-9f87-e51c512ee610"
            },
            "status": 0
        }
    }
    
      
## 5. 实现服务唤醒

   代码说明：         
* 消息content的结构是开发者在`小友后台唤醒定制`中定义的，定义入口[点击这里](https://aiserver.yonyoucloud.com/kb/mkb2/login.html),使用自己的账号和密码登陆即可，具体可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。
* 消息content的结构说明可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。


