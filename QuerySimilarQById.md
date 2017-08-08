### 请求服务的地址　
分为http调用和https调用两大类，分别为：    
http://aiserver.yonyoucloud.com/kb/mkb/QuerySimilarQById   
或    
https://aiserver.yonyoucloud.com/kb/mkb/QuerySimilarQById   


### 参数说明  
* id : 必选字段，每个问答都有一个唯一的id         
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey       
### 返回值
返回值为json对应的字符串        
自行转成json即可，可以使用前端框架辅助进行转化成json，以方便使用     
其格式为：
    
       {
            "createBy":"",
            "qs":[
                   {"question":"同仁堂杯",
                    "id":"dffa19f5-aa23-4f24-99a3-2b6023ebc353",
                    "qid":"1a0f636d-1bba-469e-b680-06e4bcfb5ef3"
                   },
                   {"question":"隐隐约约有意义",
                    "id":"f1b0d5c0-29bd-4da6-bed1-933c7f8c8a4d",
                   "qid":"1a0f636d-1bba-469e-b680-06e4bcfb5ef3"
                   },
                   {"question":"而问题",
                    "id":"f2e4dffd-13c9-42c5-8e52-c5fbfde31fcc",
                    "qid":"1a0f636d-1bba-469e-b680-06e4bcfb5ef3"
                   }
                 ],
                 "question":"为儿童认为",
                 "answer":"人人人人人人人",
                  "qtype":"",
                  "createTime":"2017-07-05 09:11:46.0",
                   "updateBy":"",
                   "updateTime":"2017-07-05 09:11:46.0",
                  "id":"1a0f636d-1bba-469e-b680-06e4bcfb5ef3"
           }
     其中，    
     qs代表相似问法列表
     
     
 
    
### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded 
* application/json 

### js示例代码    
        $.ajax({    
            type : "get",    
            dataType : "json",       
            url : "http://123.103.9.206:7100/kb/mkb/QuerySimilarQById",//后台请求url    
            data : {      
                "apiKey" : "8001",//每一个租户的apiKey 
                "id":"1a0f636d-1bba-469e-b680-06e4bcfb5ef3"//每个问答唯一
            },    
            success : function(data) {    
              //alert("数据获取成功");   
                    
            },    
            error : function(res) {    
                  //alert(JSON.stringify(res));
            }    
        });    