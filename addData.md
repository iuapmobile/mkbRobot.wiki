### 请求服务的地址　
分为http调用和https调用两大类，分别为：    
http://123.103.9.206:7100/kb/mkb/addQA  
或    
https://123.103.9.206/kb/mkb/addQA  


### 参数说明
* q : 必选字段，表示发送给后端新增的问题
* s : 必选字段，表示发送给后端新增的答案
* qs : 可选字段（array），表示发送给后端相似问法的字符串数组
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey    
*
### 返回值
返回值为json对应的字符串        
自行转成json即可，可以使用前端框架辅助进行转化成json，以方便使用     
其格式为：
    
    {"response":{"docs":[]},"responseHeader":{"status":"0"}}
     其中，    
     responseHeader.status代表提交成功的状态  
### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded 
* application/json 

### js示例代码    
      $.ajaxSettings.traditional=true;
      $.ajax({
            url:"http://123.103.9.206:7100/kb/mkb/addQA",
            data: {    
                "q":"友云采",    
                "a":"友云采是。。。。",
                "qs":["云采","云彩","采购云"],
                "apiKey":"8002"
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