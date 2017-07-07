### 请求服务的地址　
分为http调用和https调用两大类，分别为：    
http://123.103.9.206:7100/kb/mkb/QueryAllQA   
或    
https://123.103.9.206/kb/mkb/QueryAllQA  


### 参数说明  
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey    
### 返回值
返回值为json对应的字符串        
自行转成json即可，可以使用前端框架辅助进行转化成json，以方便使用     
其格式为：
    
    {     
        "response": {
            "docs": [{
                  "question":"为儿童认为",//问题
                   "answer":"人人人人人人人",//答案
                    "qtype":"",
                    "createTime":"2017-07-05 09:11:46.0",//创建时间
                    "updateTime":"2017-07-05 09:11:46.0",//更新时间
                   "id":"1a0f636d-1bba-469e-b680-06e4bcfb5ef3"//每个问题id
             },{},{}]
         },
         "responseHeader": {},
     }
     其中，    
     docs代表请求的数据列表
     
     
 
    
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