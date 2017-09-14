### 请求服务的地址　
目前支持http和https的调用，分别为：        
   
http://aiserver.yonyoucloud.com/kb/mkb/addQA  
或    
https://aiserver.yonyoucloud.com/kb/mkb/addQA  

### 参数说明
* q : 必选字段，表示发送给后端新增的问题
* s : 必选字段，表示发送给后端新增的答案
* qs : 可选字段（array），表示发送给后端相似问法的字符串数组
* istop : 可选字段，取值范围0或1，表示是否置顶，设置置顶为1，取消置顶为0
* ext_scope : 可选字段，取值范围是 personinside 或 “”，该参数不存在或为空串，表示全员可见，该参数为personinside，表示仅内部人员可见
* apiKey : 必选字段，每一个机器人都有且仅有一个唯一的apiKey    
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
      $.ajaxSettings.traditional=true;
      $.ajax({
            url:"http://123.103.9.206:7100/kb/mkb/addQA",
            data: {    
                "q":"友云采",    
                "a":"友云采是企业互联网采购服务平台，旨在帮助企业做最佳采购决策和高效协同。友云采提供云采超市、工业品超市、供应商门户协同三个交易场景服务，为办公用品、MRO工业品、BOM原材料不同品类采购提供一站式服务，同时提供采购搜索、采购寻源、招投标、实时竞价、供应商推荐引擎、供应商关系管理服务，帮助企业采购更高效、更透明，获得更低的采购成本和更高的采购质量。",
                "qs":["云采","云彩","采购云","友云采是什么","什么是友云采"],
                "apiKey":"bc2b9ac6ea134eeb940bb1ec43ff3a5a"//对云市场服务调用的apiKey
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