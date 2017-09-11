### 是否进行推荐
该服务可以通过获取租户信息api来获取是否开启bot推荐功能
http://aiserver.yonyoucloud.com/kb/mkb/QueryTenant    
支持http和https         

### 参数说明  
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey

### 提交的数据的Content-Type
目前支持两大类：
* application/x-www-form-urlencoded 
* application/json 

### 返回值
返回值为json对应的字符串        
自行转成json即可，可以使用前端框架辅助进行转化成json，以方便使用     
其格式为：     
    
     {     
     "response": {
        "data": [{},{}]
     },
     


     其中，response.data是一个JSON数组，每一个JSON对象的recommended字段表示是否显示推荐内容      
     例如，response.data[0].recommended    
        
 
    


### js示例代码    
        var url = "https://123.103.9.206/kb"       
       if(location.protocal.indexOf("https")==0){       
        var url = "https://123.103.9.206/kb"        
      }      
      $.ajax({    
        type : "post",    
        dataType : "json",       
        url : "https://aiserver.yonyoucloud.com/kb/mkb/QueryTenant",    
        data : {               
            "apiKey" : "60f3deba47794a50a04f980046b31158",//每一个租户的apiKey   
        },    
        success : function(data) {    
            debugger;  
            var tdata = data.response.data;       
            var flag = tdata.recommended.;//机器人是否开始推荐服务      
                
        },    
        error : function(res) {    
              
        }    
       });    