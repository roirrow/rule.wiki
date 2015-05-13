demo
一个简单的使用场景，库存调度：

假如我使用mysql存储规则配置，那么规则内容为：

insert into rule(rule_name,group_type,group_name,match_condition,execute_content) values ("低价优先",1,"库存占位","true",
"
for(int i =0;i<roundInfoList.size();i++) 
{
for(int j=i+1;j< roundInfoList.size();j++)
{
if(roundInfoList.get(i).getCostAdult().compareTo(roundInfoList.get(j).getCostAdult()) >0)
{
sr = roundInfoList.get(i);
roundInfoList.set(i, roundInfoList.get(j));
roundInfoList.set(j, sr); 
} 
}
}");

规则调度代码：

RuleRunner ruleRunner = new RuleRunner();
RuleContext<String,Object> ruleContext = new RuleContext<String,Object>();
ruleContext.put("roundInfoList", roundInfoList);//这里设置规则执行上下文信息
ruleContext.setGroupType(1);//规则分组，1:库存占位
ruleRunner.dispatch(ruleContext);//开始解析并执行规则