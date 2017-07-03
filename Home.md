### 请求服务的地址　
http://123.103.9.206:7100/kb/mkb/s

https://123.103.9.206/kb/mkb/s


### 参数说明
q:表示发送给后台的内容,想查询全部为*:*    
apiKey:每一个机器人都有且仅有一个唯一的apiKey    

### 返回值
返回值为json对应的字符串        
自行转成json即可，可以使用前端框架辅助进行转化成json，以方便使用     
其格式为：    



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
                q : "移动开发平台",//要查询的内容，查询全部写"*:*",          
                apiKey : "60f3deba47794a50a04f980046b31158"//每一个租户的apiKey   
            },    
            success : function(data) {    
                debugger;  
                var botResponse = data.response.botResponse;//机器人回答内容          
                var doc = data.response.docs;//机器人推荐的内容列表      
                    
            },    
            error : function(res) {    
                var data = data_demo;    
                renderRobotResponse(data, $li);    
            }    
        });    