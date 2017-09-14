### 获取热门（访问次数最多）的QA　
目前支持http和https的调用，分别为：        
   
http://aiserver.yonyoucloud.com/kb/mkb/QATop  
或    
https://aiserver.yonyoucloud.com/kb/mkb/QATop  

### 参数说明
* apiKey : 必选，每一个机器人都有且仅有一个唯一的apiKey
* top : 可选，表示返回最热门的前top条问题

### 返回值
返回值为json对应的字符串        
请求端自行转成json即可，例如可以使用前端框架辅助进行转化成json，方便使用     
其格式为：
    
    {
        "response":{
            “id”:"1e1ef2e6-32b5-43db-b416-6b792667c820"
        },
        "responseHeader":{
            "status":"0"
        }
    }
       
     其中，    
     response.id表示持久化后的数据的id
     responseHeader.status代表提交是否成功的状态，0表示成功，100表示重复  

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
                // alert("创建成功"); 								   										        
            },
            error:function(data){
 	        alert(JSON.stringify(data));//弹窗	 						              
            }
 			   
        });