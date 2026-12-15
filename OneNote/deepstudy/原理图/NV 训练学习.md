# Lora
在计算损失的时候，</think> 前的普通内容权重是 1，其中 bbox_2d、point_2d 的坐标内容权重是 2，</think> 后的最终网表权重是 3。

# SFT

# RL

### 发现问题1：这里为什么U3和U4不属于net，而右边两个pin又分别连接一个net，net是怎么定义的
![[Pasted image 20261215142549.png]]