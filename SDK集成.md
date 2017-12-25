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
                "simscore": "1.0",
                "qtype": "openApp",
                "dailogid": "91ae3ced-5256-42dd-a062-3564423724e9",
                "text": "{\"appid\":\"summer_component_leave\",\"title\":\"你要请假吗？\",\"text\":\"小友正在为您启动请假服务...\"}",
                "qid": "b3bb6b6f-449b-4035-b1bd-4f30f542dc0a",
                "ktype": "command"
            },
            "docs": [
                {
                    "qtype": "",
                    "createTime": "2017-07-19 09:32:01.0",
                    "updateTime": "2017-07-19 09:32:01.0",
                    "id": "a1839430-1627-42e1-82fa-05554f16ae06",
                    "title": "企业想专属云部署，行不行",
                    "descript": "      我们不推荐客户使用专属云，因为这种方式对客户和用友双方都需要巨大的投入，但是应用的效果和公有云是完全一样的。如果采用专有云，每一次产品的迭代都要专门部属，并在测试环境和生产环境进行严格的验证，而SAAS产品每周都会迭代，因此用友需要专门的总部研发和运维人员持续服务，这些成本是需要客户承担的。同时，客户方也需要培养懂得平台和SAAS运维的人员，并且独立租用阿里云或者其他云平台，这些成本也是很高的。因此我们建议客户按照公有云的方式去使用我们的产品。"
                },
                {
                    "qtype": "",
                    "createTime": "2017-07-19 09:32:07.0",
                    "updateTime": "2017-07-19 09:32:07.0",
                    "id": "1e5bf928-5c68-4c2d-9331-7101aeb50f6b",
                    "title": "我想专有云部署，但是只有XX万预算，行不行",
                    "descript": "      我们不推荐客户使用专署云，因为这种方式对客户和用友双方都需要巨大的投入，但是应用的效果和公有云是完全一样的。如果采用专有云，每一次产品的迭代都要专门部属，并在测试环境和生产环境进行严格的验证。而SAAS产品每周都会迭代，电商方面的任何变动都会与友云采联动，因此用友需要专门的总部研发和运维人员持续服务，这些成本是需要客户承担的。同时，客户方也需要培养懂得平台和SAAS运维的力量，并且独立租用阿里云或者其他云平台，这些成本也是很高的。综合评估（保守）的部属需要客户投入400万以上的一次性初装（不含个性化开发）和未来每年近百万量级的运维和SAAS投入。因此我们建议客户按照公有云的方式去使用我们的产品，基于友云采和企业的采购模式创新构建新生态。"
                },
                {
                    "qtype": "",
                    "createTime": "2017-08-07 16:03:31.0",
                    "updateTime": "2017-08-07 16:03:31.0",
                    "id": "0aa157e4-9b4a-4a74-8d37-04fcf413d911",
                    "title": "核心人力",
                    "descript": "核心人力：英文叫Core HR， 主要指组织管理和人事管理，有时也包含假勤管理和薪酬管理。"
                },
                {
                    "qtype": "",
                    "createTime": "2017-07-19 09:32:00.0",
                    "updateTime": "2017-07-19 09:32:00.0",
                    "id": "24aa7eb2-2ebc-409a-808f-170d353ecc1c",
                    "title": "       是否一定要买开发平台和运维平台",
                    "descript": "      不强制，同时产品是相互解耦的。但是如果并发很高则需要运维平台来提供高可用及弹性伸缩的能力；如果客户想自己逐渐掌握系统的修改二开能力，则需要开发平台。"
                },
                {
                    "descriptImg": "",
                    "createTime": "2017-06-25 15:05:00.0",
                    "author": "",
                    "updateTime": "2017-06-25 15:05:00.0",
                    "id": "3e9f2caf-e41d-4efc-af5a-c84db0866548",
                    "title": "移动开发平台Summer开发指导：Summer工程更换图标和启动图",
                    "descript": "android图标名统一为app.png；启动图名统一为launch.png，建议提供xxx.9.png的图，需要变更默认图片时，请到工程目录的css/themes/default/app/android下替换对应的图片，用户如果想替换android应用图标或者启动图，直接将app.png和launch.png拷贝至css/themes/default/app/android文件夹中。",
                    "url": "http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=2c948d0858947d5c0158b97358f10014.md"
                },
                {
                    "descriptImg": "",
                    "createTime": "2017-06-25 15:05:00.0",
                    "author": "",
                    "updateTime": "2017-06-25 15:05:00.0",
                    "id": "d70b005c-9823-442b-8ef4-49ce0f80a439",
                    "title": "移动开发平台DSL开发指导：更换图标和启动图",
                    "descript": "android图标名统一为app.png；启动图名统一为launch.png，建议提供xxx.9.png的图，需要变更默认图片时，请到工程目录的UI/themes下替换对应主题的图片， drawable为android应用图片文件夹， 用户如果想替换android应用图标或者启动图，直接将app.png和launch.png拷贝至drawable文件夹中。",
                    "url": "http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=%E5%BC%80%E5%8F%91%E6%8C%87%E5%AF%BC-%E5%A6%82%E4%BD%95%E6%9B%B4%E6%94%B9%E5%9B%BE%E6%A0%87%E5%92%8C%E5%90%AF%E5%8A%A8%E5%9B%BE.md"
                },
                {
                    "qtype": "",
                    "createTime": "2017-07-19 09:32:07.0",
                    "updateTime": "2017-07-19 09:32:07.0",
                    "id": "4fd89a26-73e4-407f-86ec-3d4ae4089e63",
                    "title": "作为总经理想做互联网采购，但是担心业务部门会反对，怎么办",
                    "descript": "      XX总，是这样的，我们很多客户在没有应用友云采之前普遍都会反对的，于是拿出了公有云的安全性、专署云部属、需求不匹配等一系列的借口来反对这个事情，个中原因我想您很清楚。从全国来看，原本我们很担心的央企、国企接受起来可能会困难，但事实上他们更希望采购过程更透明、更阳光、更高效，这和国家大的环境以及高层领导的格局分不开。如果确实有困难，可以先从C类物资的集采开始，逐步过渡到更多物资的供应，这样循序渐见也是一种比较好的方法。"
                }
            ],
            "numFound": 7,
            "start": 0
        },
        "responseHeader": {
            "QTime": 0,
            "param": {
                "q": "我想请个假",
                "indent": "on",
                "wt": "json",
                "qid": "ff73b839-865b-4919-aa9c-d2688a2ed17d"
            },
            "status": 0
        }
    }
    
      
## 5. 实现服务唤醒

   代码说明：         
* 消息content的结构是开发者在`小友后台唤醒定制`中定义的，定义入口[点击这里](https://aiserver.yonyoucloud.com/kb/mkb2/login.html),使用自己的账号和密码登陆即可，具体可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。
* 消息content的结构说明可以参见[这里](https://github.com/iuapmobile/mkbRobot/wiki/%E5%B0%8F%E5%8F%8B%E8%AF%AD%E4%B9%89%E5%94%A4%E9%86%92%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)。


