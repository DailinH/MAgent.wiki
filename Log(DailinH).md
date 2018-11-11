# 2018/11/10 update
## Part 1 - 定义三方模型trio

A方：可移动，目标是攻击C方  
B方：可移动，目标是（利用攻击A方的方式）保护C方免受A方攻击  
C方：静止  

我们可以认为，A-C之间与B-A之间存在predator-prey的捕食关系。如果更为缜密地考虑这个问题，会发现B的损失函数还应该与C的受攻击情况相关。如果想要一个更为理想的结果，需要重新构造一个具有合作意义的agent类型，但在本周的报告中对此不作考虑。

## Part 2 - 尝试更改MAgent

MAgent 本身的默认模型并没有设置特殊reward，而是较为笼统地将reward设为总攻击量，loss设为受攻击量。  
在我们新定义的场景trio下，需要更改reward rule, 对``\src\gridworld\RewardEngine.h``进行研究  

可以看到，在``class RewardRule``中有``std::vector<AgentSymbol*> receivers``, 为接收reward的agent类型分配。  

