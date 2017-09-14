### 设置指定问题为置顶问题　
目前支持http和https的调用，分别为：        
   
http://aiserver.yonyoucloud.com/kb/mkb/SetIsTop  
或    
https://aiserver.yonyoucloud.com/kb/mkb/SetIsTop  

### 参数说明
* apiKey : 必选，每一个机器人都有且仅有一个唯一的apiKey
* id : 必须，问题的id
* istop : 必选，1 或 0，1表示置顶，0表示取消置顶

### 返回值
返回值为json对应的字符串，转为JSON对象后结构如下：         
其格式为：
    
    {
        "response": {
            “docs”: [
                {...},
                {...},
                {...}
            ]
        },
        "responseHeader": {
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
            url:"http://aiserver.yonyoucloud.com/kb/mkb/SetIsTop",
            data: {    
                
                "apiKey" : "xxxxxxxxxxxxxxxxxxxx",
                "id" : "xxxxxxxxxxxxxxxxxxxxx",
                "istop" : 1,
            },
            type:'post',
            dataType:'json',
            success:function(data){
                								   										        
            },
            error:function(data){
 	      	 						              
            }
 			   
        });