### 请求服务的地址　
目前支持http和https的调用，分别为：        
   
http://aiserver.yonyoucloud.com/kb/mkb/DelQA  
或    
https://aiserver.yonyoucloud.com/kb/mkb/DelQA  

### 参数说明
* id : 必选字段，表示发送给后端该QA的id
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey    
### 返回值
返回值为json对应的字符串        
请求端自行转成json即可，例如可以使用前端框架辅助进行转化成json，方便使用     
其格式为：
    {
       "response":
                   {
                        "docs":[],
                        "id":"01b8f6a7-8fcb-4afb-a09c-0d7d0aa5feab"
                   },
        "responseHeader":{"status":0}
    }
       
     其中，    
     responseHeader.status代表提交是否成功的状态，0表示成功，1表示失败 

### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded （推荐）
* application/json 

### js示例代码    
       $.ajax({
 	      	url:KBCONFIG.MKBURL + '/mkb/DelQA',
 	        data: viewModel(),
 	        type:'post',
 	        dataType:'json',
               success:function(data){
                       alert("删除成功");//弹窗
		 	 alert(JSON.stringify(data));//弹窗		 
	       },
	       error:function(data){
	              alert(JSON.stringify(data));//弹窗
		    }
	   });