# 问答请求服务的地址　
        
支持http和https方式，即    
https://aiserver.yonyoucloud.com/kb/mkb/s    
 http://aiserver.yonyoucloud.com/kb/mkb/s      



# 参数说明  
* q : `必选字段`，表示发送给后台的内容,例如“今天天气”,如果查询全部为*:*
* apiKey : `必选字段`，每一个机器人都有且仅有一个唯一的apiKey
* userid : `非必须字段`，是开发者给自己用户进行分配的唯一标识。开发者可自行按照要求设置userid。只有在一些涉及到上下文的功能场景中需要传入该字段，如某些场景机器人和每一个用户聊天时，会带有不同的情感情绪的。和A用户可能在开玩笑，和B用户在吵架，我们不能把机器人的不同情绪是针对具体某一个用户的。另外、如天气、火车、航班查询，需要多轮对话，每一次对话之间都存在着上下文关联性。
* isObserver : `可选字段`，表示机器人接受到请求到身份，true表示机器人作为一个观察者（第三者）接收到的请求。没有该字段时默认取false。    
［说明］：机器人可以以两种身份来接受请求。      
    第一种，机器人作为聊天请求的直接接受方（对方或第二者），即用户在和机器人聊天。       
    第二种，机器人作为第三者接受请求，机器人并不是这次请求的直接接收方（聊天场景的第三者、或称观察者），即用户在与其他用户聊天，小友作为一个观察者在实时监听。  


             
# 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded 
* application/json 
# 返回值
## 返回值格式
返回值为json对应的字符串，客户端可自行转成json对象以方便使用。     
其格式为：     
    
     {     
     "response": {
        "numFound": 252,
        "start": 0,
        "rows": 10,
        "botResponse": {
            "code": 100000,
            "text": "你想找移动平台吧？",
            "kbid": 0,//取值范围 0或1，0代表基础默认通用的社会知识库，1代表你的专业知识库1
            "intent": {"action": "callphone", "name": "姚磊"}
        },
        "docs": [{...},{...},{...}]
     },
     "responseHeader": {
        "QTime": 0,
        "param": {
            "q": "移动",
            "indent": "on",
            "wt": "json"
        },
        "status": 0
        }
     }

## 返回值说明    
返回值包含两大部分`responseHeader`和`response`。   
### 返回值responseHeader
* responseHeader详细结构说明如下：           
          
    {
         "responseHeader": {
             "QTime": 0,
             "param": {
                 "q": "移动",
                 "indent": "on",
                 "wt": "json"
             },
         "status": 0
     },

* 返回值说明      
`status`,请求状态码，0代表正确返回，非0代表不正确的返回。



### 返回值response
返回值说明     
* response.botResponse代表机器人的回答，很重要！（再次强调，非常重要）其中：
    * `ktype`，`可选`，字符串类型，知识库中知识条目的类型（knowledge type），取值范围为`qa`、`command`、`scene`、`doc`、`url`、`video`等      
    * `text`,字符串类型，机器人回答的内容。其含义由ktype分类。ktype为qa时，text是一个问答的回复。ktype为command时，text是一个由用户自定义的结构         
    * `code`,机器人回复的状态码，取值范围10000|20000，默认没有，代表文本类型的回答，即等价于10000。10000代表本次回复是文本类型的回答，text是回答的内容；20000代表本次回答是一个链接（url）类型的回答，text是显示回答，这时会有一个url字段表示链接地址    
    * `url`，`可选`，一个链接地址，ktype为url时，此时code为20000时，才会出现该字段   
    * `kbid`，`可选`，取值范围非负整数，目前取值为0、1,0表示非用户定义的知识库，1代表用户定义的第一个知识库（后续版本支持用户自定义多个知识库）   
    * `scene`，`条件性返回`，即当`ktype`为`scene`时，才会有该字段。表明这是一个意图场景的回复。`scene`的结构和说明[点击这里查看scene结构说明](https://github.com/iuapmobile/mkbRobot/wiki/api_Query_Return_Scene)        
    * `qtype`，`可选`，当ktype为command时生效。qtype代表用户定义的命令类型，取值范围由用户自定义，可随意定制。例如可以定义为openApp、callPhone等等，用户代码负责解释这些值的具体含义（建议，用户在定义qtype时有统一的含义，避免给编程带来麻烦）。
    * `qtype`，`可选`，当ktype为command时生效。qtype代表用户定义的命令类型，取值范围由用户自定义，可随意定制。例如可以定义为openApp、callPhone等等，用户代码负责解释这些值的具体含义（建议，用户在定义qtype时有统一的含义，避免给编程带来麻烦）。           
* response.docs代表机器人根据问题做出的推荐内容      
* response.numFound代表服务器端总共找到相关结果的数量    
* response.start代表相关性结果开始的索引值    
* response.rows代表返回多少结果数量，如果不指定，默认为10        
 
response详细结构说明如下： 
                       
    
    
     {    
        "botResponse": {
            "code": 100000,
            "text": "你想找移动平台吧？"
        },       
        "docs": [{
            "descriptImg": "",
            "createTime": "2017-06-26 10:40:21.0",
            "author": "田维通",
            "updateTime": "2017-06-26 10:40:21.0",
            "id": "0f5a6f00-816e-4102-b872-4aff34c35f2d",
            "title": "iUAP Mobile 全产品介绍",
            "descript": "介绍关于iUAP Mobile平台架构、功能模块、组件、性能、EMM、MA、开发工具、运维部署、系统安全、高可用高并发、
             服务管理等相关知识和技术。",
            "url": "http://ncc-ys-prod-oss-01.oss-cn-A8%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf"
        },{
            "descriptImg": "http://123.103.9.204:8081/portal/upload/doc/20161025/20161025144451038.jpg",
            "createTime": "2017-06-26 11:25:00.0",
            "author": "",
            "updateTime": "2017-06-26 11:25:00.0",
            "id": "8ed4e79d-594f-4f26-bf04-6361e0e4b4c5",
            "title": "移动平台概述",
            "descript": "用友iuap mobile移动应用平台是涵盖企业移动应用开发、管理、安全、整合等全生命周期的统一平台，是支持WEB、混合
                    式和原生应用程序类型的移动应用平台，支持广泛的开放性、标准化和跨平台能力。由用友的核心研发团队，从2003年起开始，
                    一步步研究、完善而成的。2010年，研发出移动应用运行平台，2012年推出正式的iuap mobile V1.0，至目前的iuap mobile 
                     V3.0。iuap mobile面向的客户群体，也不仅仅是企业开发者，还包括各行业组织，或有移动开发需求的个人开发者。",
            "url": "http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=18.md"
        },{
            "descriptImg": "",
            "createTime": "2017-06-26 10:40:21.0",
            "author": "田维通",
            "updateTime": "2017-06-26 10:40:21.0",
            "id": "73fefba2-4091-4844-8645-e668fda8c5de",
            "title": "EMM产品介绍",
            "descript": "介绍关于EMM平台的安全性、高可用、部署方式、产品定位、应用授权、权限控制、消息推送等特性。",
            "url": "http://ncc-ys-prod-oss-M%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf"
        },{
            "descriptImg": "",
            "createTime": "2017-06-26 10:40:25.0",
            "author": "刘志鹏",
            "updateTime": "2017-06-26 10:40:25.0",
            "id": "f11692df-b115-484b-abe1-bbb8a3222ed1",
            "title": "001_iuap mobile_介绍",
            "descript": "本文档从平台架构和全景介绍了iuap mobile平台，包括开发平台、移动运行支撑平台、企业移动管理平台",
            "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%"
        },{
            "descriptImg": "",
            "createTime": "2017-06-26 10:40:21.0",
            "author": "田维通",
            "updateTime": "2017-06-26 10:40:21.0",
            "id": "2ad5a23f-9fa3-4ea7-b88e-3dad8504a38a",
            "title": "MA介绍",
            "descript": "介绍关于MA的用途、产品定位、平台特性、应用开发方式、技术架构、运维部署、日志管理、多版本管理、应用集成等相
                    关信息。",
            "url": "http://ncc-ys-prod-oss-01.oss-cn-BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/MA%E4%BB%8B%E7%BB%8D.pdf"
        }],
        "numFound": 252,
        "start": 0
    }
    
    
# js示例代码    
        var url = "https://123.103.9.206/kb"       
       if(location.protocal.indexOf("https")==0){       
        var url = "https://123.103.9.206/kb"        
      }      
      $.ajax({    
        type : "post",    
        dataType : "json",       
        url : url + "/mkb/s",//后台请求url    
        data : {      
            "q" : "移动开发平台",//要查询的内容，查询全部写"*:*",          
            "apiKey" : "60f3deba47794a50a04f980046b31158",//每一个租户的apiKey   
            "buserid": "123456"
        },    
        success : function(data) {    
            debugger;  
            var botResponse = data.response.botResponse;//机器人回答内容          
            var doc = data.response.docs;//机器人推荐的内容列表      
                
        },    
        error : function(res) {    
              
        }    
       });    