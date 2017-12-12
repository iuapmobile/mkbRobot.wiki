### 请求API说明
`http://aiserver.yonyoucloud.com/kb/mkb/QueryQACommand`     
`https://aiserver.yonyoucloud.com/kb/mkb/QueryQACommand`     
获取所有命令唤醒定义
### 请求类型  
支持`get`，`post`
### 参数说明  
* apiKey : `必选字段`，每一个机器人都有且仅有一个唯一的apiKey     
### 提交的数据的Content-Type：
* application/x-www-form-urlencoded 
### 返回值
返回值为json对应的字符串，客户端可自行转成json对象以方便使用。     
其格式为：
               
    `{    
      "response": {     
        "botResponse": {},     
        "docs": [    
            {        
                "createBy": "",            
                "question": "开会",        
                "answer": "{\"appid\":\"summer_component_meeting\",\"title\":\"预定会议室可以点击这里\"}",    
                "qtype": "openApp",        
                "createTime": "2017-12-09 12:17:26.0",        
                "updateBy": "",    
                "updateTime": "2017-12-09 12:17:26.0",    
                "id": "88ff66a6-dc94-4c09-a40c-ed17a95c80dc",    
                "qid": "",    
                "ktype": "command"    
            },    
            {    
                "createBy": "",    
                "question": "召开一个会议",    
                "answer": "",    
                "qtype": "",    
                "createTime": "2017-12-09 12:17:26.0",    
                "updateBy": "",    
                "updateTime": "2017-12-09 12:27:09.0",    
                "id": "3ea4e44c-cc8b-4892-9b68-58225cca3e38",    
                "qid": "88ff66a6-dc94-4c09-a40c-ed17a95c80dc",        
                "ktype": "command"    
            },    
            {    
                "createBy": "",    
                "question": "一起讨论一下",    
                "answer": "",        
                "qtype": "",    
                "createTime": "2017-12-09 12:17:26.0",    
                "updateBy": "",    
                "updateTime": "2017-12-09 12:27:09.0",    
                "id": "5f7613ca-4bbd-4112-ba17-c82b7ca9aab7",    
                "qid": "88ff66a6-dc94-4c09-a40c-ed17a95c80dc",    
                "ktype": ""    
            },    
            {    
                "createBy": "",    
                "question": "讨论会",    
                "answer": "",    
                "qtype": "",    
                "createTime": "2017-12-09 12:21:40.0",    
                "updateBy": "",    
                "updateTime": "2017-12-09 12:27:09.0",    
                "id": "8526b8f1-2e3f-4722-9265-e6322905264d",    
                "qid": "88ff66a6-dc94-4c09-a40c-ed17a95c80dc",    
                "ktype": ""    
            },    
            {    
                "createBy": "",    
                "question": "定个会议室",    
                "answer": "",    
                "qtype": "",    
                "createTime": "2017-12-09 12:21:40.0",
                "updateBy": "",
                "updateTime": "2017-12-09 12:27:09.0",    
                "id": "cb9751be-a364-4330-9043-82869174059d",    
                "qid": "88ff66a6-dc94-4c09-a40c-ed17a95c80dc",    
                "ktype": ""    
            }    
        ]    
      },    
      "responseHeader": {    
        "param": {},    
        "status": 0    
      }    
    }`    
      
### js示例代码    
      
      $.ajax({    
            url:"http://aiserver.yonyoucloud.com/kb/mkb/QueryQACommand",    
            data: {        
                "apiKey":"xxxxxxxxxxxxxxxxxxxx"    
            },    
            type:'post',    
            dataType:'application/x-www-form-urlencoded',    
            success:function(data){    
                if(data.responseHeader.status == 0){    
 	      	     for(var i=0,len=data.response.docs.length;i<len;i++){    
                         console.log("唤醒词：" + data.response.docs[i].question)；    
                         console.log("定义时间：" + data.response.docs[i].createTime)；    
                         console.log("");    
                     }    
                 }    	 								   										        
            },
            error:function(data){    
                console.log("发生错误")	 			              
            }    
 			   
        });
