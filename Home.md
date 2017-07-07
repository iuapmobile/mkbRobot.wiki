1. ### 初始问题答案列表(https://github.com/iuapmobile/mkbRobot/wiki/datalist)


### 请求服务的地址　
分为http调用和https调用两大类，分别为：    
http://123.103.9.206:7100/kb/mkb/s    
或    
https://123.103.9.206/kb/mkb/s    


### 参数说明
* q : 必选字段，表示发送给后台的内容,例如“今天天气”,如果查询全部为*:*    
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey    
* buserid : 非必须字段，是开发者给自己用户进行分配的唯一标识。开发者可自行按照要求设置userid。只有在一些涉及到上下文的功能场景中需要传入该字段，如天气、火车、航班查询，需要多轮对话，每一次对话之间都存在着上下文关联性。       
### 返回值
返回值为json对应的字符串        
自行转成json即可，可以使用前端框架辅助进行转化成json，以方便使用     
其格式为：
    
    {     
        "response": {
            "numFound": 252,
            "start": 0,
            "botResponse": {
                "code": 100000,
                "text": "你想找移动平台吧？"
            },
            "docs": [{},{},{}]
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
     其中，    
     response.botResponse代表机器人的回答,text字段为回答的内容    
     docs代表机器人根据问题做出点推荐内容
     
     
详细的response结构说明如下：    
     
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
        "response": {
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
                "descript": "介绍关于iUAP Mobile平台架构、功能模块、组件、性能、EMM、MA、开发工具、运维部署、系统安全、高可用高并发、服务管理等相关知识和技术。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/iUAP%20Mobile%20%E5%85%A8%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:24.0",
                "author": "刘志鹏",
                "updateTime": "2017-06-26 10:40:24.0",
                "id": "275e211c-6faa-400a-b2b4-5bb7bab66cf0",
                "title": "某某机械移动案例",
                "descript": "此文档从项目背景、架构模式、部署模式、\n功能模式、代码等各个方面对整个移动案例进行\n分析",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/%E6%9F%90%E6%9F%90%E6%9C%BA%E6%A2%B0%E7%A7%BB%E5%8A%A8%E6%A1%88%E4%BE%8B.pdf"
            },{
                "descriptImg": "http://123.103.9.204:8081/portal/upload/doc/20161025/20161025144451038.jpg",
                "createTime": "2017-06-26 11:25:00.0",
                "author": "",
                "updateTime": "2017-06-26 11:25:00.0",
                "id": "8ed4e79d-594f-4f26-bf04-6361e0e4b4c5",
                "title": "移动平台概述",
                "descript": "用友iuap mobile移动应用平台是涵盖企业移动应用开发、管理、安全、整合等全生命周期的统一平台，是支持WEB、混合式和原生应用程序类型的移动应用平台，支持广泛的开放性、标准化和跨平台能力。由用友的核心研发团队，从2003年起开始，一步步研究、完善而成的。2010年，研发出移动应用运行平台，2012年推出正式的iuap mobile V1.0，至目前的iuap mobile V3.0。iuap mobile面向的客户群体，也不仅仅是企业开发者，还包括各行业组织，或有移动开发需求的个人开发者。",
                "url": "http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=18.md"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:21.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:21.0",
                "id": "73fefba2-4091-4844-8645-e668fda8c5de",
                "title": "EMM产品介绍",
                "descript": "介绍关于EMM平台的安全性、高可用、部署方式、产品定位、应用授权、权限控制、消息推送等特性。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/EMM%E4%BA%A7%E5%93%81%E4%BB%8B%E7%BB%8D.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:25.0",
                "author": "刘志鹏",
                "updateTime": "2017-06-26 10:40:25.0",
                "id": "f11692df-b115-484b-abe1-bbb8a3222ed1",
                "title": "001_iuap mobile_介绍",
                "descript": "本文档从平台架构和全景介绍了iuap mobile平台，包括开发平台、移动运行支撑平台、企业移动管理平台",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/001_iuap%20mobile_%E4%BB%8B%E7%BB%8D.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:22.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:22.0",
                "id": "fc753d54-2ed3-4c85-ad9c-5ba432a9247b",
                "title": "EMM2.7环境搭建-windows",
                "descript": "介绍关于MA V2.7中间件MA的安装、部署、配置等。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/EMM2.7%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA-windows.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:20.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:20.0",
                "id": "eb40adda-838a-42c3-96c6-ebfed2f7eafd",
                "title": "用友iuap mobileV3.0孵化版发布说明",
                "descript": "介绍iUAP mobile v3.0孵化板的平台的用途、特性、组件以及主要功能。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/%E7%94%A8%E5%8F%8Biuap%20mobileV3.0%E5%AD%B5%E5%8C%96%E7%89%88%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:21.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:21.0",
                "id": "2ad5a23f-9fa3-4ea7-b88e-3dad8504a38a",
                "title": "MA介绍",
                "descript": "介绍关于MA的用途、产品定位、平台特性、应用开发方式、技术架构、运维部署、日志管理、多版本管理、应用集成等相关信息。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/MA%E4%BB%8B%E7%BB%8D.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 11:25:00.0",
                "author": "",
                "updateTime": "2017-06-26 11:25:00.0",
                "id": "d2ed4084-e532-45eb-b300-af7a7d0c3d5b",
                "title": "移动平台小知识问答【第一季】",
                "descript": "Summer框架不支持可视化预览，为什么要通过Chrome进行查看页面？智能代码提示相比很多IDE功能有些弱？请问除了支持打包加原生壳并且有部分现成的UI组件可以通过Cordova跟原生交互外还有什么优势？",
                "url": "http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=2c948d0859ab90d5015aa8b6337b000c.md"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:41.0",
                "author": "王爱熙",
                "updateTime": "2017-06-26 10:40:41.0",
                "id": "24ed266a-cc92-463b-aba9-ee6f0d001527",
                "title": "用友云表单V2.0发布说明",
                "descript": "此文档对用友云表单进行了简单概述，并对版本修订、产品特性、产品范围、产品主要功能进行了简要的描述。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E4%BA%91%E6%9C%8D%E5%8A%A1/%E4%BA%91%E8%A1%A8%E5%8D%95/%E7%94%A8%E5%8F%8B%E4%BA%91%E8%A1%A8%E5%8D%95V2.0%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:42.0",
                "author": "王爱熙",
                "updateTime": "2017-06-26 10:40:42.0",
                "id": "6885e509-272e-47b6-9c5e-f75d0ccec2d1",
                "title": "云表单V2.0",
                "descript": "此文档主要介绍了云表单的版本修订内容、产品特性、产品范围、产品主要功能和在移动端的显示设置。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E4%BA%91%E6%9C%8D%E5%8A%A1/%E4%BA%91%E8%A1%A8%E5%8D%95/%E4%BA%91%E8%A1%A8%E5%8D%95V2.0.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:20.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:20.0",
                "id": "ba903e0e-7001-49f9-97f3-4d510f9b2c8c",
                "title": "iUAP Mobile V2.7 发版说明（企业移动管理）",
                "descript": "介绍iUAP mobile v2.7平台关于EMM Server的用途、特性、组件以及主要功能。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/iUAP%20Mobile%20V2.7%20%E5%8F%91%E7%89%88%E8%AF%B4%E6%98%8E%EF%BC%88%E4%BC%81%E4%B8%9A%E7%A7%BB%E5%8A%A8%E7%AE%A1%E7%90%86%EF%BC%89.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:23.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:23.0",
                "id": "0b7da8e7-54e3-4f08-b12c-4c16df9f0cbb",
                "title": "UAPV6-移动应用平台开发step by step",
                "descript": "介绍关于DSL项目的开发流程、打包流程,相关Api、UI设计规范等。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/UAPV6-%E7%A7%BB%E5%8A%A8%E5%BA%94%E7%94%A8%E5%B9%B3%E5%8F%B0%E5%BC%80%E5%8F%91step%20by%20step.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:21.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:21.0",
                "id": "a26cf666-4069-4a29-ab9a-296f00986e51",
                "title": "iuapMobile平台介绍",
                "descript": "介绍关于iUAP Mobile平台发展趋势以及技术架构、业务集成、可扩展性等相关技术。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/iuapMobile%E5%B9%B3%E5%8F%B0%E4%BB%8B%E7%BB%8D.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:20.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:20.0",
                "id": "3b38166f-51e3-4001-b320-70e4994638e5",
                "title": "iUAP Mobile V2.7 发版说明（移动开发平台 BuildServer）",
                "descript": "介绍iUAP mobile v2.7平台关于Build Server的用途、特性、组件以及主要功能。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/iUAP%20Mobile%20V2.7%20%E5%8F%91%E7%89%88%E8%AF%B4%E6%98%8E%EF%BC%88%E7%A7%BB%E5%8A%A8%E5%BC%80%E5%8F%91%E5%B9%B3%E5%8F%B0%20BuildServer%EF%BC%89.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:20.0",
                "author": "田维通",
                "updateTime": "2017-06-26 10:40:20.0",
                "id": "1d65749c-0c54-4e52-97d6-2d4233d259b9",
                "title": "iUAP_Mobile_V2.7_发版说明（移动开发平台_IDE）",
                "descript": "介绍iUAP mobile v2.7平台关于移动开发工具(iUAP Mobile Studio)的用途、特性、组件以及主要功能。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/iUAP_Mobile_V2.7_%E5%8F%91%E7%89%88%E8%AF%B4%E6%98%8E%EF%BC%88%E7%A7%BB%E5%8A%A8%E5%BC%80%E5%8F%91%E5%B9%B3%E5%8F%B0_IDE%EF%BC%89--.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:42.0",
                "author": "王爱熙",
                "updateTime": "2017-06-26 10:40:42.0",
                "id": "44ebf0c2-36b6-410c-ac81-2893dd81e2c8",
                "title": "iuap 云表单 V2_0 孵化版 产品总结报告",
                "descript": "此文档介绍了云表单的架构、关键特性、业务模式、关键功能和目标规划",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E4%BA%91%E6%9C%8D%E5%8A%A1/%E4%BA%91%E8%A1%A8%E5%8D%95/iuap%20%E4%BA%91%E8%A1%A8%E5%8D%95%20V2_0%20%E5%AD%B5%E5%8C%96%E7%89%88%20%E4%BA%A7%E5%93%81%E6%80%BB%E7%BB%93%E6%8A%A5%E5%91%8A.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:41.0",
                "author": "王爱熙",
                "updateTime": "2017-06-26 10:40:41.0",
                "id": "eeca96db-f22c-4972-9081-db72b7a4f3cd",
                "title": "iuap 云表单 v2_0 孵化版 操作手册 ",
                "descript": "此文档是对云表单的一个详细描述。包括产品概念、特性、功能点以及具体的操作过程。",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E4%BA%91%E6%9C%8D%E5%8A%A1/%E4%BA%91%E8%A1%A8%E5%8D%95/iuap%20%E4%BA%91%E8%A1%A8%E5%8D%95%20v2_0%20%E5%AD%B5%E5%8C%96%E7%89%88%20%E6%93%8D%E4%BD%9C%E6%89%8B%E5%86%8C%20.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:38.0",
                "author": "张毫",
                "updateTime": "2017-06-26 10:40:38.0",
                "id": "fd3062a6-2960-46e3-861e-8a352954964c",
                "title": "2017集成平台产品总体介绍V2.0",
                "descript": "主要说明了在2017年中集成平台的变化",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E9%9B%86%E6%88%90%E5%B9%B3%E5%8F%B0/MDM/2017%E9%9B%86%E6%88%90%E5%B9%B3%E5%8F%B0%E4%BA%A7%E5%93%81%E6%80%BB%E4%BD%93%E4%BB%8B%E7%BB%8DV2.0.pdf"
            },{
                "descriptImg": "",
                "createTime": "2017-06-26 10:40:26.0",
                "author": "刘志鹏",
                "updateTime": "2017-06-26 10:40:26.0",
                "id": "fe4e1371-6a9b-4752-8b04-1db83ce9a7d0",
                "title": "008_iuap mobile_EMM",
                "descript": "本文档介绍了EMM即企业移动管理，包含的内容有应用管理、用户管理、内容管理、策略管理等到",
                "url": "http://ncc-ys-prod-oss-01.oss-cn-beijing.aliyuncs.com/%E7%A7%BB%E5%8A%A8%E5%B9%B3%E5%8F%B0/008_iuap%20mobile_EMM.pdf"
            }],
            "numFound": 252,
            "start": 0
        }
    }
    
### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded 
* application/json 

### js示例代码
    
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