### 获取热门（访问次数最多）的QA　
目前支持http和https的调用，分别为：        
   
http://aiserver.yonyoucloud.com/kb/mkb/QATop  
或    
https://aiserver.yonyoucloud.com/kb/mkb/QATop  

### 参数说明
* apiKey : 必选，每一个机器人都有且仅有一个唯一的apiKey
* top : 可选，表示返回最热门的前top条问题

### 返回值
返回值为json对应的字符串，转为JSON对象后结构如下：         
其格式为：
    
    {
        "response":{
            “docs”:[
                {...},
                {...},
                {...}
            ]
        },
        "responseHeader":{
            "status":"0"
        }
    }
       
     其中，    
     response.docs表示返回的结果，类型为JSON数组
     responseHeader.status代表提交是否成功的状态，0表示成功  

### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded （推荐）
* application/json 

### js示例代码    
      
      $.ajax({
            url:"http://aiserver.yonyoucloud.com/kb/mkb/QATop",
            data: {    
                "top":5,
                "apiKey":"xxxxxxxxxxxxxxxxxxxx"
            },
            type:'post',
            dataType:'json',
            success:function(data){
                								   										        
            },
            error:function(data){
 	      	 						              
            }
 			   
        });