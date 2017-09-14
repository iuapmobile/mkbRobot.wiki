### 请求服务的地址　
分为http调用和https调用两大类，分别为：    
http://aiserver.yonyoucloud.com/kb/mkb/QueryAllQA   
或    
https://aiserver.yonyoucloud.com/kb/mkb/QueryAllQA  



### 参数说明  
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey 
* rows : 可选字段，默认是10，知识库中从start开始的记录数，通过rows和start可以实现分页查询
* start : 可选字段，默认是0，知识库中QA的索引值，通过rows和start可以实现分页查询


### 返回值
返回值为json对应的字符串,可以端可转成json对象使用，例如web客户端可使用前端框架辅助进行转化成json，以方便使用     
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
             "numFound": 215,
             "start": 0,
         },
         "responseHeader": {},
     }
     其中，    
     docs代表请求返回的数据列表     
     numFound代表服务器端查询到端所有数据记录数
     start代表在所有结果中返回结果所在索引值
     
     
 
    
### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded 
* application/json 

### js示例代码    
        $.ajax({    
            type : "get",    
            dataType : "json",       
            url : "http://123.103.9.206:7100/kb/mkb/QueryAllQA",//后台请求url    
            data : {      
                "apiKey" : "8001",//每一个租户的apiKey
                "start" : 0,//知识库记录数从0开始
                "rows" : 20,//知识库记录数返回20条数据
            },    
            success : function(data) {    
              //alert("数据获取成功");   
              for(var i=0, len=data.reponse.docs.length;i<len;i++){
                //........
              }
            },    
            error : function(res) {    
                  //alert(JSON.stringify(res));
            }    
        });    