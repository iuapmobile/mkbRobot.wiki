# 场景对象scene结构
    
    
    {
	 "status": 1, //状态 0 会话前 1 会话中 2 会话结束
	 "msg": "服务问句", //服务问句 进行下一步会话的依据
	 "data": {
            "travelDate":"2017-05-23",
            "travelWay":"飞机",
            "money":"4000",
            "fromCity":"北京",
            "toCity":"上海"
          }, //用户后台定义的扩展信息
	 "dilog": "db83e6ce1e9c45648e83512acf810c47",//会话的id
	 "scene": "xxxxxxxxxxxxxxxxxxxxxxx",//场景的id
	 "scenename": "xxxxxxx",//场景的name
	 "sceneuserdata":"用户自定义的数据",
	  "sceneset":[
        {
            "name":"新增凭证",
            "userdata":"voucher-add"
        },
        {
            "name":"报表项目趋势分析",
            "userdata":"TrendAnalysis"
        },
        {
            "name":"资产负债表",
            "userdata":"BalanceSheet"
        },
        {
            "name":"利润表",
            "userdata":"ProfitStatement"
        },
        {
            "name":"财务数据指标",
            "userdata":"FinancialData"
        },
        {
            "name":"科目发生额、余额",
            "userdata":"Accrual"
        }
    ]//当没有匹配到场景的时候会返回该信息
  }
    