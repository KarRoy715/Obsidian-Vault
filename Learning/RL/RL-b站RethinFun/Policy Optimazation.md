## 1.2 马尔科夫决策过程（Markov Desision Process，MDP）
### 1.2.1 基本概念
- 智能体：
- 环境
- 状态：
- 状态空间:
- 动作
- 动作空间
- 奖励
### 1.2.2 有限任务和无限任务
- 轨迹(Trajectory, τ)：表示一串数据流：状态、动作、奖励、下一个状态
- 回合(Episode)：是Trajectory的一个特例，有限任务里，从开始到结束的这完整的一段轨迹，叫一个回合
- 采样(Rollout)：让这个策略与环境交互，并采集Trajectory数据
### 1.2.3 MDP五元组
$$M=<S,A,P,R,\gamma>$$
- S：状态空间（可能出现哪些状态）
- A：动作空间
- P：状态转移概率
- R：奖励函数
- γ：折扣因子
**期望**
>在一个随机事件中，重复做无数次，最终得到的长期平均

**奖励**
$$R(s,a)=E[R_{t+1}|S_t=s,A_t=a]$$
**回报**
>智能体的目标是追求一个轨迹里所有奖励的累计值最大，我们把奖励的累积叫做回报（Return），记作$G_t$.

$$G_t=R_{t+1}+R_{t+2}+R_{t+3}+...$$
直接累加的问题：
- 数学上的发散
- 未来的不确定性：未来的奖励没有眼前的奖励把握大
$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1} \qquad 0 \le \gamma \le 1
$$
**折扣因子**
>折扣因子就是上面回报公式中的$\gamma$

### 1.2.4 马尔可夫性
>未来只取决于现在的状态，而与过去的状态无关
$$
P(S_{t+1} \mid S_t) = P(S_{t+1} \mid S_t, S_{t-1}, S_{t-2}, \dots S_0)
$$

**完全可观测MDP**和**部分可观测MDP**

**策略（Policy）**
常用$\pi$表示，根据状态决定要执行的动作，可以看作是一个从状态到动作的映射函数
- 确定性策略：$a=\pi(s)$
- 随机策略：$\pi(a|s)=P[A_t=a|S_t=s]$
### 1.2.5 轨迹的随机性

### 1.2.6 ε-Greedy策略
$\epsilon$-Greedy策略

$$
a_t = 
\begin{cases} 
\text{最优动作} & \text{以概率 } 1 - \epsilon \text{ （利用）} \\ 
\text{随机动作} & \text{以概率 } \epsilon \text{ （探索）} 
\end{cases}
$$

逐步衰减$\epsilon$ 的 $\epsilon$-Greedy 策略：训练初期，设置大的 $\epsilon$，随着训练进行，逐渐减小 $\epsilon$。
训练时$\epsilon$-Greedy策略，部署时常采用贪婪策略

---
## 1.3 价值函数
累积折扣回报：
$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}
$$价值函数计算的是对回报的期望。

**状态价值函数**
状态价值函数(State-Value Function), 用符号 \(V\) 表示，从状态 \(s\) 出发，一直按照策略 $\pi$来行动，可以获得的期望回报。

$$
V_\pi(s) = E_\pi[G_t|S_t = s]
$$
**最优状态价值函数**

$$
\begin{array}{ll}
\text{最优状态价值函数：} & V_*(s) = \max\limits_{\pi} V_\pi(s)
\end{array}
$$

最优策略保证可以获得最大的期望回报。但不保证具体某一轨迹可以拿到比其他策略更大的回报。

最优状态价值函数可以帮助我们找到最优策略。

**动作价值函数**
动作价值函数 (Action-Value Function), 用符号 $Q$ 表示，从状态 $s$ 出发，并做出动作 $a$，然后按照策略 $\pi$ 来行动，可以获得的期望回报。

$$
Q_\pi(s, a) = E_\pi[G_t \mid S_t = s, A_t = a]
$$

1. 状态 $s$ 下，对动作 $a$ 的评估。
2. 在状态 $s$ 下强制执行 $a$，和策略 $\pi$ 无关。
3. 动作价值和策略密切相关。

**最优动作价值函数**
用符号 $Q_*$ 表示，在状态 $s$ 下，并做出动作 $a$，然后由最优策略接管，可以获得的期望回报。

$$
\begin{aligned}
\text{动作价值函数：} \quad & Q_\pi(s, a) = E_\pi[G_t \mid S_t = s, A_t = a] \\
\text{最优动作价值函数：} \quad & Q_*(s, a) = \max_{\pi} Q_\pi(s, a)
\end{aligned}
$$
有了 $Q_*$ 对所有动作的评分，就可以选择最优动作，做出最优决策了。

---
## 1.4 贝尔曼方程(**Bellman 方程**)
贝尔曼方程可以**简化对价值函数的计算**。它的本质可以用两个字来概括，那就是：**递归**。

回报的定义：
$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \gamma^3 R_{t+4} + \dots
$$
$$
G_t = R_{t+1} + \gamma(R_{t+2} + \gamma R_{t+3} + \gamma^2 R_{t+4} + \dots)
$$
$$
G_t = R_{t+1} + \gamma G_{t+1} \qquad \text{回报的递归定义}
$$

- **贝尔曼方程**
  - **贝尔曼期望方程**
    - 状态价值函数的贝尔曼期望方程
    - 动作价值函数的贝尔曼期望方程
  - **贝尔曼最优方程**
    - 最优状态价值函数的贝尔曼最优方程
    - 最优动作价值函数的贝尔曼最优方程

### 1.4.1 状态价值函数的贝尔曼期望方程
状态价值函数定义：
$$
V_\pi(s) = E_\pi[G_t|S_t = s]=E_\pi[R_{t+1} + \gamma G_{t+1}]
$$
利用递归思想：

当前状态价值，由即时奖励的期望和下一时刻的状态价值期望构成。

在 $t$ 时刻，$S_t = s$。状态价值 $V_\pi(s)$ 由 $R_{t+1}$ 和 $\gamma V_\pi(S_{t+1})$ 构成。

状态价值函数的贝尔曼期望方程：
$$
V_\pi(s) = E_\pi[\textcolor{red}{R_{t+1}} + \textcolor{blue}{\gamma V_\pi(S_{t+1})}|S_t = s]
$$

对期望形式展开：
$$
\textcolor{red}{E_\pi[R_{t+1}|S_t = s] = \sum_a [\pi(a|s)r(s,a)] }
$$
在状态s下，每个动作概率是不同的，每个动作的概率是$\pi(a|s)$,它获得的奖励是$r(s,a)$，对不同动作的奖励乘以即时奖励，然后累加，就可以获得即时奖励的期望
$$
\textcolor{blue}{E_\pi[\gamma V_\pi(S_{t+1})|S_t = s] = \sum_a \left\{ \pi(a|s) \sum_{s'} [p(s'|s,a)\gamma V_\pi(s')] \right\}}
$$
下一个状态$S_{t+1}$随机性来自两个
- 下一步动作a是随机的
- 状态转移的随机性，状态确定后，转移到$s'$是随机的
-上面公式的外层是对各种动作进行累加，内层则是对各种状态进行累加
$$
V_\pi(s) = \sum_a \left\{ \pi(a|s) \left[ r(s,a) + \sum_{s'} [p(s'|s,a)\gamma V_\pi(s')] \right] \right\}
$$
总结：当前状态价值=即时奖励的期望+下一状态价值的期望

### 1.4.2 例子
### 计算右偏状态价值

**\(P\)：**

| | \(a_{左}\) | \(a_{平}\) | \(a_{右}\) |
| :---: | :---: | :---: | :---: |
| **\(s_{左}\)** | \(s_{左}: 1.0\)<br>\(s_{平}: 0\)<br>\(s_{右}: 0\) | \(s_{左}: 1.0\)<br>\(s_{平}: 0\)<br>\(s_{右}: 0\) | \(s_{左}: 0.1\)<br>\(s_{平}: 0.4\)<br>\(s_{右}: 0.5\) |
| **\(s_{平}\)** | \(s_{左}: 1.0\)<br>\(s_{平}: 0\)<br>\(s_{右}: 0\) | \(s_{左}: 0.1\)<br>\(s_{平}: 0.8\)<br>\(s_{右}: 0.1\) | \(s_{左}: 0\)<br>\(s_{平}: 0\)<br>\(s_{右}: 1.0\) |
| **\(s_{右}\)** | \(s_{左}: 0.5\)<br>\(s_{平}: 0.4\)<br>\(s_{右}: 0.1\) | \(s_{左}: 0\)<br>\(s_{平}: 0\)<br>\(s_{右}: 1.0\) | \(s_{左}: 0\)<br>\(s_{平}: 0\)<br>\(s_{右}: 1.0\) |

**\(R\)：**

| | \(a_{左}\) | \(a_{平}\) | \(a_{右}\) |
| :---: | :---: | :---: | :---: |
| **\(s_{左}\)** | 0 | 0 | 1 |
| **\(s_{平}\)** | 0 | 2 | 0 |
| **\(s_{右}\)** | 1 | 0 | 0 |

**$(\pi)$：**

|               | \(a_{左}\) | \(a_{平}\) | \(a_{右}\) |
| :-----------: | :-------: | :-------: | :-------: |
| **\(s_{左}\)** |    0.2    |     0     |    0.8    |
| **\(s_{平}\)** |    0.1    |    0.8    |    0.1    |
| **\(s_{右}\)** |    0.8    |     0     |    0.2    |


贝尔曼期望方程：
$$
V_\pi(s_{右}) = E_\pi[R_{t+1} + \gamma V_\pi(S_{t+1})|S_t = s_{右}]
$$
$$
\begin{aligned}
E_\pi[R_{t+1}|S_t = s_{右}] &= \sum_a [\pi(a|s_{右})r(s_{右}, a)] \\
&= \pi(a_{左}|s_{右})r(s_{右}, a_{左}) + \pi(a_{右}|s_{右})r(s_{右}, a_{右}) \\
&= 0.8 \times 1 + 0.2 \times 0 = 0.8
\end{aligned}
$$
$$
\begin{aligned}
E_\pi[\gamma V_\pi(S_{t+1})|S_t = s_{右}] &= \sum_a \left\{ \pi(a|s_{右}) \sum_{s'} [p(s'|s_{右}, a)\gamma V_\pi(s')] \right\} \\
&= \gamma \left\{ \pi(a_{左}|s_{右}) \sum_{s'} [p(s'|s_{右}, a_{左})V_\pi(s')] + \pi(a_{右}|s_{右}) \sum_{s'} [p(s'|s_{右}, a_{右})V_\pi(s')] \right\} \\
&= 0.8 \left[ 0.8(0.5V_\pi(s_{左}) + 0.4V_\pi(s_{平}) + 0.1V_\pi(s_{右})) + 0.2V_\pi(s_{右}) \right] \\
&= 0.32V_\pi(s_{左}) + 0.256V_\pi(s_{平}) + 0.224V_\pi(s_{右})
\end{aligned}
$$
$$
V_\pi(s_{右}) = 0.8 + 0.32V_\pi(s_{左}) + 0.256V_\pi(s_{平}) + 0.224V_\pi(s_{右})
$$
$$
V_\pi(s_{右}) = 0.8 + 0.32V_\pi(s_{左}) + 0.256V_\pi(s_{平}) + 0.224V_\pi(s_{右})
$$
$$
V_\pi(s_{平}) = 1.6 + 0.144V_\pi(s_{左}) + 0.512V_\pi(s_{平}) + 0.144V_\pi(s_{右})
$$
$$
\begin{cases}
V_\pi(s_{左}) \approx 5.38 \\
V_\pi(s_{平}) \approx 6.45 \\
V_\pi(s_{右}) \approx 5.38
\end{cases}
$$

### 1.4.3 贝尔曼方程的思想
	你只考虑一步，把当前状态的价值转化为这一步得到的即时奖励和下一个状态的价值。
需要考虑从这一步到下一步的各种可能性，不同的动作，得到不同的奖励，不同的动作，导致下一步不同的状态。

### 1.4.4 动作价值函数的贝尔曼期望方程
$$
Q_\pi(s, a) = E_\pi[R_{t+1} + \gamma Q_\pi(S_{t+1}, A_{t+1})|S_t = s, A_t = a]
$$
期望展开形式：
$$
Q_\pi(s, a) = r(s, a) + \gamma \sum_{s'} \left\{ p(s'|s, a) \sum_{a'} [\pi(a'|s')Q_\pi(s', a')] \right\}
$$
### 1.4.5 **贝尔曼最优方程

贝尔曼期望方程：
$$
当前步的价值 = 即时奖励 + \gamma \times 下一步的价值
$$
全局最优策略的任意局部片段，也必然是该局部的最优策略。

### 1.4.6 最优状态价值函数的贝尔曼最优方程

状态价值函数的贝尔曼期望方程：
$$
V_\pi(s) = E_\pi[R_{t+1} + \gamma V_\pi(S_{t+1})|S_t = s]
$$
最优状态价值函数的贝尔曼最优方程：
$$
V_*(s) = \max_a E[R_{t+1} + \gamma V_*(S_{t+1})|S_t = s, A_t = a]
$$
展开期望形式：
$$
V_*(s) = \max_a \left\{ r(s,a) + \gamma \sum_{s'} [p(s'|s,a)V_*(s')] \right\}
$$
最优方程里含有 $\max$ 这个非线性的操作。所以我们无法通过解线性方程组的方式得到最优状态价值函数的值。

### 1.4.7 最优动作价值函数的贝尔曼最优方程

动作价值函数的贝尔曼期望方程：
$$
Q_\pi(s, a) = E_\pi[R_{t+1} + \gamma Q_\pi(S_{t+1}, A_{t+1})|S_t = s, A_t = a]
$$
最优动作价值函数的贝尔曼最优方程：
$$
Q_*(s, a) = E\left[R_{t+1} + \gamma \max_{a'} Q_*(S_{t+1}, a')|S_t = s, A_t = a\right]
$$
展开期望形式：
$$
Q_*(s, a) = r(s, a) + \gamma \sum_{s'} \left[ p(s'|s, a) \max_{a'} Q_*(s', a') \right]
$$
---

## 2.1 动态规划
### 2.1.1 有环境模型

**模型：环境模型**
1. 状态转移概率
2. 奖励函数

**有模型方法**：智能体已知（或者学习到）一个环境模型，在决策时，利用这个环境模型进行推演规划。

**无模型方法**：智能体在决策时不依赖一个明确的环境模型。
> 环境总是存在状态转移与奖励生成机制，有/无模型的区别是Agent是否显式学习和利用这个机制来做决策。

### 2.1.2 动态规划

有模型方法，根据环境模型，在状态的时序动态变化中，规划出最优决策。
分为**策略迭代**和**价值迭代**

**策略迭代**
	策略和状态价值函数是绑定的，策略改变状态价值函数也会随之改变
1. **策略评估**：计算出当前策略下所有的状态价值。
		通过列出状态价值函数的贝尔曼方程，解线性方程组的问题：
			1.状态数多时：变量多，方程多，导致计算量过大，解方程组变得不可求解。最优状态价值函数的贝尔曼最优方程，包含 $\max$ 操2. 作，不能通过解线性方程组求解。
		![[Pasted image 20261021202657.png]]
2. **策略改进**：根据状态价值，找出每个状态下的最优动作，用最优动作改进策略。
		![[Pasted image 20261021203533.png]]
		![[Pasted image 20261021204326.png]]![[Pasted image 20261022091755.png]]![[Pasted image 20261022091902.png]]
**代码实现：**
```python
# 定义状态和动作的映射，方便阅读
STATES = ['s左', 's平', 's右']
ACTIONS = ['a左', 'a平', 'a右']
NUM_STATES = len(STATES)
NUM_ACTIONS = len(ACTIONS)
# 初始化状态转移概率矩阵 P[state][action][next_state]
P = np.zeros((NUM_STATES, NUM_ACTIONS, NUM_STATES))
# === 填充状态转移概率 ===
# 在 s左 (0)
P[0, 0] = [1.0, 0.0, 0.0]  # 做 a左
P[0, 1] = [1.0, 0.0, 0.0]  # 做 a平
P[0, 2] = [0.1, 0.4, 0.5]  # 做 a右
# 在 s平 (1)
P[1, 0] = [1.0, 0.0, 0.0]  # 做 a左
P[1, 1] = [0.1, 0.8, 0.1]  # 做 a平
P[1, 2] = [0.0, 0.0, 1.0]  # 做 a右
# 在 s右 (2)
P[2, 0] = [0.5, 0.4, 0.1]  # 做 a左
P[2, 1] = [0.0, 0.0, 1.0]  # 做 a平
P[2, 2] = [0.0, 0.0, 1.0]  # 做 a右
# === 填充奖励矩阵 R[state][action] ===
R = np.zeros((NUM_STATES, NUM_ACTIONS))
R[0, 2] = 1.0  # 在 s左, 做 a右
R[1, 1] = 2.0  # 在 s平, 做 a平
R[2, 0] = 1.0  # 在 s右, 做 a左
```

```python
# === 价值迭代算法 ===
gamma = 0.8  # 折扣因子 (Discount factor)
theta = 1e-5 # 收敛阈值 (Threshold for convergence)
V = np.zeros(NUM_STATES)  # 初始化所有状态的价值为 0
iteration = 0
while True:
    delta = 0
    V_new = np.zeros(NUM_STATES)
    for s in range(NUM_STATES):
        # 计算当前状态下，采取每种动作的 Q 值: Q(s,a) = R(s,a) + gamma * sum(P(s'|s,a) * V(s'))
        Q_values = np.zeros(NUM_ACTIONS)
        for a in range(NUM_ACTIONS):
            expected_value = sum(P[s, a, s_prime] * V[s_prime] for s_prime in range(NUM_STATES))
            Q_values[a] = R[s, a] + gamma * expected_value
            
        # 价值迭代的核心：取最大的 Q 值作为当前状态的新价值
        V_new[s] = np.max(Q_values)
        
        # 计算最大变化量，用于判断是否收敛
        delta = max(delta, abs(V[s] - V_new[s]))
        
    V = V_new
    iteration += 1
    if delta < theta:
        break
print(f"价值迭代在 {iteration} 次后收敛。\n")
```

```python
# === 提取最优策略 (Policy Extraction) ===
optimal_policy = np.zeros(NUM_STATES, dtype=int)

for s in range(NUM_STATES):
    Q_values = np.zeros(NUM_ACTIONS)
    for a in range(NUM_ACTIONS):
        expected_value = sum(P[s, a, s_prime] * V[s_prime] for s_prime in range(NUM_STATES))
        Q_values[a] = R[s, a] + gamma * expected_value
    # 找到使 Q 值最大的动作
    optimal_policy[s] = np.argmax(Q_values)

# === 打印最终结果 ===
print("=== 最终状态价值 (State Values) ===")
for s in range(NUM_STATES):
    print(f"状态 {STATES[s]}: {V[s]:.4f}")

print("\n=== 最优策略 (Optimal Policy) ===")
for s in range(NUM_STATES):
    best_action = ACTIONS[optimal_policy[s]]
    print(f"在状态 {STATES[s]}, 机器人应该采取动作: {best_action}")
```

## 2.2 无模型方法

动态规划：基于环境模型，每一步根据 **环境模型**（奖励函数和状态转移概率），算出状态价值。状态价值就是这个状态下回报的期望。

> **大数定律**：当你把一个随机实验重复很多次时，实际结果的平均值，会越来越接近理论上的期望值。

```text
             ┌── 无模型预测
无模型方法 ──┤
             └── 无模型控制
```
在给定一个策略 $\pi$ 的情况下，计算出状态价值函数 $V_\pi(s)$。

```text
             ┌── 蒙特卡洛 (Monte Carlo MC)
无模型预测 ──┤
             └── 时序差分 (Temporal Difference TD)
```

### 2.2.1 蒙特卡洛(MC)
> 利用大数定理，从环境中多次采样，然后平均

![[Pasted image 20261022111124.png]]

对状态 $s_t$，进行n次采样，得到n个真实的回报，记为：$g_t^1, g_t^2, \dots, g_t^n$。
$$
V_\pi^n(s_t) = \frac{1}{n} \sum_{i=1}^{n} g_t^i
$$
**不保存历史值：**
	因为数据是不断产生的，不希望一直保存所有历史的回报值，用于每次重新计算均值。所以希望在上一步计算的均值上进行修改。$V_\pi^{n-1}(s_t)$是前面$n-1$次回报的均值，再乘以$n-1$就是前面$n-1$次的回报累积值了。再加上$g_t^n$，就是前面n次回报的累计值了
$$
V_\pi^n(s_t) = \frac{1}{n} [g_t^n + (n - 1)V_\pi^{n-1}(s_t)]
$$
$$
V_\pi^n(s_t) = \frac{1}{n} [g_t^n + nV_\pi^{n-1}(s_t) - V_\pi^{n-1}(s_t)]
$$
$$
\underbrace{V_\pi^n(s_t)}_{\text{新均值}} = \underbrace{V_\pi^{n-1}(s_t)}_{\text{历史均值}} + \underbrace{\frac{1}{n}}_{\text{学习率}} [\underbrace{g_t^n - V_\pi^{n-1}(s_t)}_{\text{误差}}]
$$
**$\frac{1}{n}$ 作为学习率的问题：**
随着n的增大，学习率越来越小。新采样数据对均值（状态价值）影响越来越小。
采用固定学习率：$\alpha \in (0, 1]$
$$
V_\pi^n(s_t) = V_\pi^{n-1}(s_t) + \alpha [g_t^n - V_\pi^{n-1}(s_t)]
$$
每次都是对一个回合的完整回报值的采样。
没有偏差的，但方差很大。

**限制**：只能针对有限任务，必须有终止状态。

### 2.2.2 时序差分（TD）
> 不用等回合结束就可以更新状态价值
	从A到B导航估计20小时，现在已经驾驶10个小时，导航估计还要13小时。那么一共23小时更准确，因为前面的10个小时是已经确定的。这就是时序差分的思想。

蒙特卡洛：
$$
V_\pi^n(s_t) = V_\pi^{n-1}(s_t) + \alpha[g_t^n - V_\pi^{n-1}(s_t)]
$$
时序差分：
$$
V_\pi(s_t) \leftarrow V_\pi(s_t) + \alpha\underbrace{[\underbrace{r_{t+1} + \gamma V_\pi(s_{t+1})}_{\text{TD Target}} - V_\pi(s_t)]}_{\text{TD Error}}
$$
TD Target是由，$r_{t+1}$走了一步之后的真实奖励，下一步状态价值的折扣估计$\gamma V_\pi(s_{t+1})$组成。$V_\pi(s_t)]$原来预测的状态价值

时序差分结合了动态规划和蒙特卡洛的优点：
像蒙特卡洛法一样不需要知道环境模型。
像动态规划一样每走一步就更新一次。

**SARSA**
$(S_t, A_t, R_t, S_{t+1}, A_{t+1})$ : SARSA
$$
Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha\underbrace{[\underbrace{r_{t+1} + \gamma Q(s_{t+1}, a_{t+1})}_{\text{TD Target}} - Q(s_t, a_t)]}_{\text{TD Error}}
$$

$\epsilon - Greedy$ 策略：
$$
\begin{cases}
\text{最优动作} & \text{以概率 } 1-\epsilon \text{ （利用）} \\
\text{随机动作} & \text{以概率 } \epsilon \text{ （探索）}
\end{cases}
$$
每个动作价值，都反映了在 $\epsilon - Greedy$ 策略下的真实动作价值。
采样策略和评估改进的策略是同一个的强化学习算法叫作同策略（On-policy）算法。

> 与环境交互的策略是 $\epsilon - Greedy$ 策略
> Q表里的动作价值绑定的是 $\epsilon - Greedy$ 策略

**SARSA是On-policy算法**

![[Pasted image 20261022140604.png]]
在$s_0$状态下，通过动作$a_0$，获得奖励$r_1$，更新到状态$s_1$
上面图的公式中的 $a_1$,$a_2$就是未知的，其他的都是已知的，未知的参数就是通过 $\epsilon - Greedy$ 策略生成的

**Q-Learning**
$$
Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha \underbrace{\left[ \underbrace{r_{t+1} + \gamma \max_a Q(s_{t+1}, a)}_{\text{TD Target}} - Q(s_t, a_t) \right]}_{\text{TD Error}}
$$

> 与环境交互的策略是 $\epsilon - Greedy$ 策略
> Q表里的动作价值绑定的是贪婪策略

与环境交互策略和评估改进的策略**不是**同一个的强化学习算法叫作异策略（Off-policy）算法。

Q-Learning是Off-policy算法
![[Pasted image 20261022143325.png]]

## 2.3 动手实现悬崖漫步
**悬崖漫步问题**

| | | | | | | | | | | | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| | | | | | | | | | | | |
| | | | | | | | | | | | |
| **S** | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | 🟦 | **G** |


**状态空间**：网格中地每一个格子就是一个状态。起点（Start），左下角地格子，智能体从这里出发。终点（Goal），右下角地格子，智能体到达终点意味着当前回合结束。悬崖，最下边一行里除了起点和终点，剩下地格子都是悬崖。上边3行格子都是普通路径。

**动作空间**：在每个状态下，智能体可以执行上下左右四个方向地移动动作。如果动作导致撞墙，智能体会停留在原地。

**奖励函数**：正常移动，每走一步，获得奖励是-1。这样促使智能体寻找到达终点地最短路径。掉下悬崖，如果智能体踩入“悬崖”区域，会受到一个巨大地惩罚，通常奖励是-100。

**状态转移**：所有的转移都是确定性地。正常情况下向哪个方向移动，就会到哪个方向地下一个格子。碰到墙壁会停在原地。一旦掉下悬崖，智能体会被传送回起点。而且当前地回合不会结束，智能体必须继续走，直到抵达终点。

**折扣因子**：因为这个任务是个有限任务，不会出现奖励是无穷地情况。我们简单地设置折扣因子为1。

![[Pasted image 20261023103113.png]]```

```python
import gymnasium as gym
# 1. 创建悬崖漫步环境
env = gym.make('CliffWalking-v1')
# 2. 初始化环境，获取初始状态
state, info = env.reset()
done = False
total_reward = 0
print(f"初始状态: {state}")
# 3. 开始交互循环
while not done:
    # 随机采样一个动作（在悬崖漫步中是 0, 1, 2, 3 代表上下左右）
    action = env.action_space.sample()
    # 与环境交互
    next_state, reward, terminated, truncated, info = env.step(action)
    # 只要自然终止或被截断，回合就结束
    done = terminated or truncated
    total_reward += reward
    # 状态更新
    state = next_state
print(f"回合结束！ 随机瞎逛的总奖励为: {total_reward}")
# 4. 释放环境资源
env.close()


**$\epsilon - Greedy$ 策略定义**
```python
# ==========================================
# 2. 策略定义 (Epsilon-Greedy)
# ==========================================
def epsilon_greedy(state, q_tabl12e, epsilon=EPSILON):
    if np.random.rand() < epsilon:
        return np.random.choice(4)  # 随机探索
    else:
        return np.argmax(q_table[state])  # 利用已知最优动作
        

# 创建 Q table。用 0 初始化。形状为: 状态数 x 动作数
q_table = np.zeros((env.observation_space.n, env.action_space.n))


# 创建环境并互动
env = gym.make('CliffWalking-v1')
state, _ = env.reset()
action = epsilon_greedy(state, q_table)
next_state, reward, terminated, truncated, _ = env.step(action)
```
### 代码实现

**SARSA 更新 (On-policy)**
$$
Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha[r_{t+1} + \gamma Q(s_{t+1}, a_{t+1}) - Q(s_t, a_t)]
$$

**Q-Learning 更新 (Off-policy)**
$$
Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha \left[ r_{t+1} + \gamma \max_a Q(s_{t+1}, a) - Q(s_t, a_t) \right]
$$

**完整代码逻辑：**
```python
while not done:
    next_state, reward, terminated, truncated, _ = env.step(action)
    done = terminated or truncated
    total_reward += reward

    # SARSA 更新 (On-policy)
    if algo == 'sarsa':
        next_action = epsilon_greedy(next_state, q_table)
        td_target = reward + GAMMA * q_table[next_state][next_action] * (not done)
        q_table[state][action] += ALPHA * (td_target - q_table[state][action])
        action = next_action

    # Q-Learning 更新 (Off-policy)
    elif algo == 'q_learning':
        best_next_action = np.argmax(q_table[next_state])
        td_target = reward + GAMMA * q_table[next_state][best_next_action] * (not done)
        q_table[state][action] += ALPHA * (td_target - q_table[state][action])
        action = epsilon_greedy(next_state, q_table)

    state = next_state
```
![[Pasted image 20261023113051.png]]

---
## 3.1 DQN原理及核心机制（DQN：Deep Q Network)
### 3.1.1 表格型方法的问题
![[Pasted image 20261023113246.png]]
	表格型方法是没有泛化能力的，每个表格之间是相互独立的。
比如玩游戏，假设屏幕是210×160分辨率的彩色图像，每个像素有RGB3个通道，每个通道有256种可能的取值。如果用Q表存储，即使两个图像只有一个像素的差异，也会用完全不同的Q值去存储。而且这样也导致数据稀疏，绝大部分的状态，智能体在训练数据里根本没有遇到过。Q值永远都是初始值。同一个动作对于每个状态的Q值都是独立学习的。两个图像非常相似，哪怕只有一个像素的差异也不能共享学习到的信息。

### DQN (Deep Q Network)

寻找一个函数：$F$

$$
F(s) = [q_{a_1}, q_{a_2}, q_{a_3}]
$$
<div align="center">
　↑　　　　　↑<br>
输入当前状态s　　输出每个动作的Q值
</div>

不需要存储所有状态-动作的Q值。每次输入一个状态，函数实时计算出所有动作的Q值。

神经网络的又是：1.极强表达能力；2.极强的特征表达能力；3.结构灵活，适应性强
### 3.1.2 DQN的核心思想
更新的是神经网络参数$\theta$
![[Pasted image 20261023115525.png]]
### 3.1.3 DQN的训练过程
![[Pasted image 20261023115922.png]]
但是如果用上述方法进行训练，会发现根本训练不起来
因为这里的label会随着$θ$的变化而变化

![[Pasted image 20261026093503.png]]
因此在训练的时候使用在线网络$θ$是变化的，而label使用的是目标网络$θ^-$。这个$θ^-$的参数又是怎么来的呢，它一开始会先复制一份在线网络的参数然后冻结，每当训练一段时间，比方说1000步之后把新的在线网络的参数再复制过来再冻结，进入下一个周期。这样可以保证一段时间内，在线网络的训练目标是固定的，可以稳定训练

**经验回放**
每次和环境交互，得到一条经验：
$$
e_t = (s_t, a_t, r_{t+1}, s_{t+1}, done_{t+1})
$$
$done_{t+1})$，布尔值，表示是否是结束状态

## 3.2 DQN进阶
### 3.2.1Double DQN

> DQN存在高估问题

| DQN的Label值： | $\max_a Q(s_{t+1}, a; \theta^-)$ 进行两部分操作： |
| :--- | :--- |
| $$r_{t+1} + \gamma \max_a Q(s_{t+1}, a; \theta^-)$$ | 1. 找出状态 $s_{t+1}$ 下的最优动作。<br>2. 给出最优动作的价值。<br><br>*(以上根据 Target Network 输出的 Q 值)* |

| 理论值： | 目标网络预测值： | DQN系统性高估的两个原因： |
| :--- | :--- | :--- |
| $\begin{cases} a_1 = 4.1 \\ a_2 = 5.2 \\ \color{blue}{a_3 = 5.5} \\ a_4 = 5.4 \\ a_5 = 0.5 \end{cases}$ | $\begin{cases} a_1 = 3.8 \\ \color{red}{a_2 = 5.7} \\ a_3 = 5.0 \\ a_4 = 5.4 \\ a_5 = 1.0 \end{cases}$ | 1. $\max$ 操作保留了正向误差。<br><br>2. 下游Q值高估会传递给上游Q值。 |
**解决方法：选择网络和评估网络用两个不同的模型**
Online-Network选择最优动作；Target-Network给最优动作打分

### 3.2.2 Dueling DQN
一个动作的价值很大程度上取决于当前的状态，而和具体做什么动作价值关系不大
![[Pasted image 20261029100443.png]]

$$
Q(s, a) = V(s) + A(s, a)
$$

状态价值：$(V(s))$
动作优势值：$(A(s, a))$：在s状态下，进行动作相比于进行其他动作的价值的均值高多少

|                                                                                 |              |                                                                                  |
| :-----------------------------------------------------------------------------: | :----------: | :------------------------------------------------------------------------------: |
| $$ \begin{cases} Q(s, a_1) = 3 \\ Q(s, a_2) = 4 \\ Q(s, a_1) = 5 \end{cases} $$ | \(mean = 4\) | $$ \begin{cases} A(s, a_1) = -1 \\ A(s, a_2) = 0 \\ A(s, a_1) = 1 \end{cases} $$ |
![[Pasted image 20261029105233.png]]

![[Pasted image 20261029113952.png]]
### Dueling DQN
$$ Q(s,a) = V(s) + A(s,a) $$
$$
A_{active}(s,a) = A(s,a) - \frac{\sum_{a'} A(s,a')}{action\_count}
$$
$$
\boxed{ Q(s,a) = V(s) + A(s,a) - \frac{\sum_{a'} A(s,a')}{action\_count} }
$$

Dueling DQN更稳定，表现更好的原因：

1. 同一个状态下不同动作的训练数据，都可以用来训练对同一个状态的预测。提高数据利用率，提升对状态价值预测精度。
2. 在某些状态下，不同动作的Q值区别不大。状态价值占绝大比例，优势值只占很小比例。动作优势分支能更稳定区分动作差异。

> Dueling DQN里的状态价值分支输出的V(s)并不是经典强化学习中严格定义的状态价值：
> 
> $$
> V(s) = \sum_a \pi(a|s)Q(s,a)
> $$
> 
> Dueling DQN里的状态价值V是为了网络为了更好表示动作价值Q而引入的的共享基线。

---
## 3.3 动手实现“登月舱”（Lunar Lander）
![[Pasted image 20261217094129.png]]
目标着陆点的坐标固定为（0，0）
**状态空间、动作空间和奖励机制**
- 状态空间
	在Lunar Lander中，状态空间是一个连续的8维向量：
	位置信息：以着陆点为原点，登月舱当前的水平和垂直坐标：x，y。
	速度信息：登月舱在水平和垂直方向上的速度：vx,νy。
	姿态信息：登月舱的倾斜角度θ和角速度ω。
	触地状态：两个布尔值，分别表示登月舱的左右腿是否触地。
- 动作空间
	动作0：什么都不做
	动作1：启动左引擎
	动作2：启动登月舱底部主引擎
	动作3：启动右引擎
- 奖励机制
	目标距离：登月舱越靠近着陆点，获得奖励越多。
	平稳触地：每条腿触地加10分。速度越慢奖励越大。
	倾斜越小，惩罚越小。
	成功着陆并静止奖励100，坠毁或者飞出可视区域奖励-100。节省燃料：每次启动引擎，都有惩罚，主引擎的惩罚是侧向引擎的10倍。

**经验回放池**
```python
class ReplayBuffer:

    def __init__(self, capacity):
        # 使用 deque 实现固定容量的队列，满了会自动覆盖旧数据
        self.buffer = deque(maxlen=capacity)

    def push(self, state, action, reward, next_state, done):
	    # 加入新的一条记录
        self.buffer.append((state, action, reward, next_state, done))

    def sample(self, batch_size):
        # 随机抽取一个批次的经验，打破数据间的相关性
        transitions = random.sample(self.buffer, batch_size)
        state, action, reward, next_state, done = zip(*transitions)
        return np.array(state), action, reward, np.array(next_state), done

    def __len__(self):
        return len(self.buffer)
```

**神经网络结构**
```python
class DuelingDQN(nn.Module):

    def __init__(self, state_dim, action_dim):
        super(DuelingDQN, self).__init__()
        # 第1个模块：从输入数据中提取公共特征的网络层
        self.feature_layer = nn.Sequential(
            nn.Linear(state_dim, 128),
            nn.ReLU(),
            nn.Linear(128, 128),
            nn.ReLU(),
        )

        # 【Dueling 特色 1】Value Stream: 评估当前状态有多好 V(s)
        # 第2个模块：在feature_layer的基础上计算状态价值的分支
        self.value_stream = nn.Sequential(
            nn.Linear(128, 128),
            nn.ReLU(),
            nn.Linear(128, 1),
        )

        # 【Dueling 特色 2】Advantage Stream: 评估在这个状态下，每个动作比平均水平好多少 A(s,a)
        # 第3个模块：在feature_layer提取的特征基础上，计算动作优势值
        self.advantage_stream = nn.Sequential(
            nn.Linear(128, 128),
            nn.ReLU(),
            nn.Linear(128, action_dim),
        )

    def forward(self, state):
        features = self.feature_layer(state)
        V = self.value_stream(features)      # 计算状态价值
        A = self.advantage_stream(features)  # 计算动作优势值

        # 【Dueling 聚合层】Q(s,a) = V(s) + (A(s,a) - mean(A(s,a)))
        Q = V + A - A.mean(dim=1, keepdim=True) # 计算动作价值
        return Q
```

**智能体**
```python
# 全局配置与设备
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
LR = 1e-3
MEMORY_CAPACITY = 10000

# 需确保已定义 DuelingDQN 和 ReplayBuffer

class Agent:

    def __init__(self, state_dim, action_dim): # (状态维度，动作个数)
        self.action_dim = action_dim
        self.epsilon = 1.0  # 初始 100% 随机探索

        # 实例化在线网络 (Online Network) 和目标网络 (Target Network)
        self.online_net = DuelingDQN(state_dim, action_dim).to(device)
        self.target_net = DuelingDQN(state_dim, action_dim).to(device)
        # 初始化时，两个网络权重完全一致
        self.target_net.load_state_dict(self.online_net.state_dict())
        self.target_net.eval()  # 目标网络只评估，不进行梯度更新

        self.optimizer = optim.Adam(self.online_net.parameters(), lr=LR)
        self.memory = ReplayBuffer(MEMORY_CAPACITY)

    def choose_action(self, state, evaluate=False): # (当前状态，当前是否为评估模式)
        # (评估模式使用贪婪策略，只返回当前状态下的最优动作)
        # 评估模式下不探索，只利用 
        if not evaluate and random.random() < self.epsilon:
            return random.randrange(self.action_dim)
        # 非评估模式采用ϵ-Greedy策略，训练初期ϵ值较高，模型多探索；训练后期，ϵ值较小，多利用学习到的经验
        else:
            state_tensor = torch.FloatTensor(state).unsqueeze(0).to(device)
            with torch.no_grad():
                q_values = self.online_net(state_tensor)
            # 动作的选择是从在线网络返回的q值中选择q值最大的动作
            return q_values.argmax().item()
    
    def update(self): # 负责训练每一步的更新
	    if len(self.memory) < BATCH_SIZE:
	        return  # 经验池里的数据还不够一个 Batch 时，先不训练
	
	    # 1. 从回放池采样
	    # 状态，动作，奖励，下一个状态，是否到达终止状态：都转为tensor
	    state, action, reward, next_state, done = self.memory.sample(BATCH_SIZE)
	    state = torch.FloatTensor(state).to(device)
	    action = torch.LongTensor(action).unsqueeze(1).to(device)
	    reward = torch.FloatTensor(reward).unsqueeze(1).to(device)
	    next_state = torch.FloatTensor(next_state).to(device)
	    done = torch.FloatTensor(done).unsqueeze(1).to(device)
	
	    # 2. 计算当前的 Q 值
	    # gather 的作用是提取我们实际执行过的那个动作对应的 Q 值
	    q_values = self.online_net(state).gather(1, action)
	
	    # 3. 计算目标 Q 值 (Target Q) - 【此处是 Double DQN 的核心！】
	    with torch.no_grad():
	        # 【DDQN 步骤 A】: 使用 在线网络 选出下一个状态中 Q 值最大的 动作
	        next_actions = self.online_net(next_state).argmax(dim=1, keepdim=True)
	        # 【DDQN 步骤 B】: 使用 目标网络 评估这个动作的 Q 值
	        # 这有效避免了标准 DQN 自己选自己评导致的“盲目乐观（过高估计）”
	        next_q_values = self.target_net(next_state).gather(1, next_actions)
	        # 如果游戏结束，未来收益为0；否则为 reward + 折扣后的未来收益
	        target_q_values = reward + (1 - done) * GAMMA * next_q_values
	
	    # 4. 计算损失并更新在线网络
	    loss = nn.MSELoss()(q_values, target_q_values)
	    self.optimizer.zero_grad()
	    loss.backward()
	    # 梯度裁剪，防止梯度爆炸，让训练更稳定
	    torch.nn.utils.clip_grad_norm_(self.online_net.parameters(), 1.0)
	    self.optimizer.step()
```

**主程序**
```python
import gymnasium as gym
import numpy as np
import torch

# ================= 全局超参数配置 =================
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
LR = 5e-4
GAMMA = 0.99
MEMORY_CAPACITY = 100000
BATCH_SIZE = 64

MAX_EPISODES = 2000
TARGET_UPDATE_STEPS = 200  # 每 200 步硬更新一次目标网络
MIN_EPSILON = 0.01
EPSILON_DECAY = 0.995

# 需确保已定义 ReplayBuffer、DuelingDQN、Agent
# 并在 Agent 类中补充：
# def update_target_network(self):
#     self.target_net.load_state_dict(self.online_net.state_dict())


# ================= 主训练循环 =================
if __name__ == "__main__":
    env = gym.make("LunarLander-v3")
    state_dim = env.observation_space.shape[0]  # 状态维度：8
    action_dim = (
        env.action_space.n
    )  # 动作维度：4 (无动作, 左引擎, 主引擎, 右引擎)
    agent = Agent(state_dim, action_dim)
    rewards_history = []
    global_step = 0
    print("开始训练，请耐心等待（约需几分钟）...")
    for episode in range(MAX_EPISODES):
        state, _ = env.reset()
        episode_reward = 0
        done = False
        truncated = False
        while not (done or truncated):
            action = agent.choose_action(state)  # 1. 选动作
            next_state, reward, done, truncated, _ = env.step(
                action
            )  # 2. 与环境交互
            agent.memory.push(
                state, action, reward, next_state, done or truncated
            )  # 3. 存入经验池
            agent.update()  # 4. 学习更新
            # 5. 统计全局 step，并按 step 硬更新目标网络
            global_step += 1
            if global_step % TARGET_UPDATE_STEPS == 0:
                agent.update_target_network()
            state = next_state
            episode_reward += reward
        # 探索率衰减
        agent.epsilon = max(MIN_EPSILON, agent.epsilon * EPSILON_DECAY)
        rewards_history.append(episode_reward)
        if (episode + 1) % 100 == 0:
            print(
                f"Episode: {episode + 1:3d} | Reward: {np.mean(rewards_history[-100:]):6.2f} | Epsilon: {agent.epsilon:.3f}"
            )
        # 如果连续几局平均得分超过 200（算作通关），可以提前结束训练
        if len(rewards_history) >= 100 and np.mean(rewards_history[-100:]) >= 200:
            print(f"\n太棒了！在第 {episode + 1} 回合达到目标，提前结束训练！")
            break
    env.close()
```
---

## 4.1 策略网络（Policy Network）
策略网络是通过神经网络来拟合策略函数，记作$\pi_θ(a|s)$，θ是神经网络的参数，它的输入为智能体当前观测到的特征s，输出为在该状态下采取各个动作a的概率分布
![[Pasted image 20261026094851.png]]

**基于价值和基于策略的方法**

**基于价值的方法（Value-based）：**
DQN，学习最优动作价值，然后根据最优动作价值间接得到策略。

**基于策略的方法（Policy-based）：**
直接学习一个策略函数：$\pi_\theta(a|s)$，这个策略函数可以直接给出在状态 $s$ 下，做不同的动作的概率。通过学习，让这个策略不断逼近最优策略。
 
## 4.2 策略梯度
### 4.2.1 策略网络如何训练
![[Pasted image 20261026102301.png]]
### 4.2.2 策略期望回报最大
比方：网游戏，利用策略网络的策略来玩超级玛丽，每玩一局都会得到轨迹$\tau$，$\tau=(s_0,a_0,r_1,s_1.a_1,...,s_t)$，这条策略的总回报是：$$
G(\tau) = \sum_{t=1}^{T} \gamma^{t-1} r_t
$$$\gamma$：折扣因子
因为目标不是某一局的回报最大，而是总体平均期望最大，所以目标就是最大化这个期望：$$
J(\theta) = E_{\tau \sim p_\theta(\tau)}[G(\tau)]
$$
对于具体的轨迹$\tau$，它的回报$G(\tau)$，这是由环境决定的。我们可以改变的是策略，也就是通过改变神经网络的参数$\theta$，让高回报的轨迹出现的概率高一些，让低回报的轨迹出现的概率低一些，这样就可以让回报的期望$J(\theta)$变大

数学实现：
$$
\nabla_\theta J(\theta)
$$
我们可以让目标函数$J(\theta)$对$\theta$求梯度$\nabla_\theta J(\theta)$，$\theta$沿梯度方向进行改变是$J(\theta)$增长最快的方向。利用梯度上升，我们就可以让$J(\theta)$变大
$$
\theta \leftarrow \theta + \alpha \nabla_\theta J(\theta)
$$
**求解策略梯度**
$$
J(\theta) = E_{\tau \sim p_\theta(\tau)}[G(\tau)]
$$
$$
\begin{aligned}
\nabla_\theta J(\theta) &= \nabla_\theta \sum_{\tau} p_\theta(\tau)G(\tau) \\
&= \sum_{\tau} \nabla_\theta p_\theta(\tau)G(\tau)
\end{aligned}
$$
把期望展开成轨迹概率与轨迹累计折扣回报的乘积，再把求导符号移入累加符号内，其中θ之和前两项有关，最后一项可以看成是常数。
因为上面是累加，所以要找出所有可能的轨迹τ再累加，这是不现实的。

**蒙特卡洛方法：**
当我们无法直接计算一个随机变量的期望时，可以通过大量随机采样，使用这些样本结果的平均值来近似真实期望。
**餐厅每人消费金额的期望值：**

|                      期望公式计算                       |          蒙特卡洛近似          |
| :-----------------------------------------------: | :----------------------: |
| $\sum_{\text{不同金额}} (\text{金额} \times \text{概率})$ | 客户里采样一批数据，<br>计算他们消费的平均值 |
$$
\begin{aligned}
\nabla_\theta J(\theta) &= \nabla_\theta \sum_{\tau} p_\theta(\tau)G(\tau) \\
&= \sum_{\tau} \nabla_\theta p_\theta(\tau)G(\tau) \\
&= \sum_{\tau} {\color{red}{p_\theta(\tau)}} \frac{\color{blue}{\nabla_\theta p_\theta(\tau)}}{\color{blue}{p_\theta(\tau)}} {\color{blue}{G(\tau)}} \\
&= E_{\tau \sim p_\theta(\tau)} \left[ \frac{\color{blue}{\nabla_\theta p_\theta(\tau)}}{\color{blue}{p_\theta(\tau)}} G(\tau) \right]
\end{aligned}
$$
通过同时×和÷$\color{red}{p_\theta(\tau)}$，得到期望的表达形式。$\color{red}{p_\theta(\tau)}$是概率$\frac{\color{blue}{\nabla_\theta p_\theta(\tau)}}{\color{blue}{p_\theta(\tau)}} {\color{blue}{G(\tau)}}$是统计值。就可以把第三行公式的累加形式写成期望的形式，再根据对数函数求导法则
$$
\nabla_x \log f(x) = \frac{\nabla_x f(x)}{f(x)}
$$
一个函数的梯度除以函数本身，等于对函数先取对数，再求梯度
$$ \begin{aligned} &= E_{\tau \sim p_\theta(\tau)} \left[ \frac{\nabla_\theta p_\theta(\tau)}{p_\theta(\tau)} G(\tau) \right] \\ &= E_{\tau \sim p_\theta(\tau)} [\nabla_\theta \log p_\theta(\tau) G(\tau)] \end{aligned} $$ | **蒙特卡洛法：**<br>利用 $\pi_\theta$ 采样多个轨迹，求 $\nabla_\theta \log p_\theta(\tau) G(\tau)$ 的平均值，就得到 $\nabla_\theta J(\theta)$
$$ \theta \leftarrow \theta + \alpha \nabla_\theta J(\theta) $$

$$
\boxed{\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)}[\nabla_\theta \log p_\theta(\tau)G(\tau)]}
$$
$$
p_\theta(\tau) = p(s_0) \prod_{t=0}^{T} [\pi_\theta(a_t|s_t)p(s_{t+1}|s_t, a_t)]
$$
$p_\theta(\tau)$计算的是一条轨迹出现的概率，$p(s_0)$ 是轨迹初始状态概率，后面是每一步状态的概率的连乘。每一步状态转移的概率都是由两步构成的，首先是策略选择动作的概率$\pi_\theta(a_t|s_t)$ （这个是神经网络的输出，这个我们可以知道），下一步是状态转移概率$p(s_{t+1}|s_t, a_t)$。剩下的我们因为没有环境模型，就没有办法知道了
$$
p_\theta(\tau) = p(s_0) \prod_{t=0}^{T} [\pi_\theta(a_t|s_t)p(s_{t+1}|s_t, a_t)]
$$
两边同时取对数，再把右边的对数展开
$$
\begin{aligned}
\log p_\theta(\tau) &= \log \left[ p(s_0) \prod_{t=0}^{T} [\pi_\theta(a_t|s_t)p(s_{t+1}|s_t, a_t)] \right] \\
&= \log p(s_0) + \sum_{t=0}^{T} \log \pi_\theta(a_t|s_t) + \sum_{t=0}^{T} \log p(s_{t+1}|s_t, a_t)
\end{aligned}
$$
第一项和第三项是没有θ的，所以求导后为0
$$
\nabla_\theta \log p_\theta(\tau) = \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t)
$$
再把该结果带入之前的期望公式
$$
\boxed{
\begin{aligned}
\nabla_\theta J(\theta) &= E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) G(\tau) \right] \\
&\approx \frac{1}{N} \sum_{n} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t^n|s_t^n) \right) G(\tau^n) \right]
\end{aligned}
}
$$
### 4.2.3 策略梯度的直观理解
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) G(\tau) \right]
$$
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \sum_{t=0}^{T} [\color{blue}{\nabla_\theta \log \pi_\theta(a_t|s_t) G(\tau)}] \right]
$$

* 如果一条轨迹的总回报 $G(\tau)$ 是一个正数，那么梯度方向就是增加这个轨迹里所有动作出现的概率。回报越大，提升幅度越大。
* 如果一条轨迹的总回报 $G(\tau)$ 是一个负数，那么梯度方向就是减少这个轨迹里所有动作出现的概率。回报越小，降低幅度越大。

## 4.3 REINFORCE
	 REINFORCE算法本质上是一个基于蒙特卡洛采样的算法。
	 智能体必须使用当前的策略网络，从初始状态开始，一步步和环境交互

$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta log \, \pi_\theta(a_t | s_t) \right) G(\tau) \right]
$$
DQN：TD算法，不需要跑完全局
策略梯度：需要完整的回合数据

逻辑漏洞
![[Pasted image 20261222163846.png]]

**引入因果律**
一个动作只能影响它发生之后的奖励，动作发生之前获得的奖励和这个动作无关。（上面这个例子之前赚的3亿和赌博无关；之后输掉的1亿，和赌博这个动作有关）
把 $(G(\tau))$ 改进为 $(G_t)$：
$$
G_t = r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + \cdots + \gamma^{T-t-1} r_T
$$ **REINFORCE算法训练方法**
第一步：定义策略网络，随机初始化网络参数网络 $\theta$。

第二步：使用当前策略 $\pi_\theta$ 在环境中玩 $N$ 局游戏，记录下整个轨迹。

第三步：计算每一局里每个时刻回报 $G_t$。--- 这里的计算可以使用倒退的方法，从最后一个时刻往前算：
$$
\begin{aligned}
G_T &= 0 \\
G_{T-1} &= r_T + \gamma G_T \\
G_{T-2} &= r_{T-1} + \gamma G_{T-1} \\
G_t &= r_{t+1} + \gamma G_{t+1}
\end{aligned}
$$

第四步：定义Loss函数，利用Pytorch自动求导。
$$
Loss = -\frac{1}{N} \sum_{n=1}^{N} \left[ \sum_{t=0}^{T} [log \, \pi_\theta(a_t^n | s_t^n) G_t^n] \right]
$$
      这里的内层是对一个回合内的多个时刻，外层是表示多个回合
第五步：利用梯度下降更新策略网络。

第六步：回到第二步。

![[Pasted image 20261217144646.png]]
**On Policy**：与环境交互的策略和要优化的策略是同一个

直观理解：**某个动作后拿到高回报，就提高这个动作的概率；拿到低回报，就降低它的概率。** 这就是 REINFORCE 的核心。

---
## 4.4 Baseline
### 4.4.1 好的局势VS坏的局势
![[Pasted image 20261222201638.png]]在某些情况下，得到的回报都很高；在有些情况下，得到的回报的期望都很低。
	注意：这里说的是回报的期望，而不是某一个回合的具体回报值

结合Reinforce算法，如果Gt大于0，就增大做出动作at的概率；反之小于0，就减小做出动作at的概率
在好的局势下，原始的REINFORCE算法。如果某一时刻是好的局势，那么任何采样的动作都会被增加概率。只不过相对更好的动作，增加的更多。最终在softmax归一化的结果下，更好的动作概率更大。但是这种方式效率低下。
我们最好是在训练时能增加当前局势下相对更好动作的概率，减小相对更差动作的概率。这个时候我们就要引入基线Baseline的概念了

Baseline可以表示在当前局势下的平均分。最理想的平均分基线，就是智能体在状态 $S_t$ 下，按照当前的策略一直走下去所能获得的期望累积回报。这正是我们之前学过的状态价值函数 $V_\pi(st)$

用状态价值$V_\pi(s_t)$ 表示基线。**基线**用来表示当前状态下的平均分

将 $G_t$ 替换为 $G_t-V_\pi(s_t)$
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta log \, \pi_\theta(a_t | s_t) \right) (G_t - V_\pi(s_t)) \right]
$$
![[Pasted image 20261228104835.png]]
这样就可以不论在好的局势还是坏的局势下，都增加相对更好动作的概率，减少相对更差的动作的概率
## 5.1 Actor-Critic算法A2C

### 5.1.1 基于Baseline的REINFORCE算法
$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim p_\theta(\tau)} \left[ \sum_{t=0}^{T-1} \nabla_\theta \log \pi_\theta(a_t \mid s_t) \left( G_t - V^{\pi_\theta}(s_t) \right) \right]
$$

其中 $G_t = \sum_{k=0}^{T-1-t} \gamma^k r_{t+k}$ 为从 $t$ 时刻起的折扣回报。
$G_t$：从时刻t到回合结束获得的回报。

直观理解：
如果 $G_t - V_\pi(s_t)$大于0，则增大策略$\pi_(\theta)$在 $s_t$ 做动作 $a_t$ 的概率。
如果 $G_t - V_\pi(s_t)$小于0，则减小策略$\pi_(\theta)$在 $s_t$ 做动作 $a_t$ 的概率。

**举例**：把人的一生看作一场游戏，金钱是系统给的奖励
![[Pasted image 20261228105815.png]]
小明初中辍学，后来做生意很成功，最终获得远超初中同学的巨额财富。他的一生就是一局游戏。如果用之前的学过的算法来调整策略网络，就会增加初中辍学这个动作的概率。当然如果训练样本足够多，就会有更多初中辍学后来收入低于初中同学的例子来拉低策略网络做出辍学这个动作的概率。但是这样还是会让我们的网络训练发生波动

我们之前收集的训练数据时必须跑完完整的一局局游戏来收集$G_t$，这会带来两个问题：
- 第一：训练数据的高方差
  动作价值：$Q_\pi(s_{初中}, a_{辍学})$
  优势值：$Q_\pi(s_{初中}, a_{辍学}) - V_\pi(s_{初中})$
- 第二：训练效率低
  就像上面这个例子， 这个个例会导致震荡大，要很久才能稳定下来

### 5.1.2 Actor-Critic

**演员（Actor）**：策略网络 $\pi_\theta(a_t|s_t)$，它的职责是“表演”——决定在当前状态下做出什么动作。
**评论家（Critic）**：价值网络 $V_\phi(s_t)$，它的职责是“打分”——评估在某个状态下，演员的表现能拿到多少预期回报。

为什么Critic网络输出的是状态价值而不是对动作进行评价的动作价值？
1. 在REINFORCE梯度公式里，我们本来就需要状态价值来做Baseline。
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) (G_t - V_\pi(s_t)) \right]
$$
2. 可以通过“当前动作带来的奖励 + 下一状态的状态价值”，间接估计当前动作的动作价值。
$$
Q_\pi(s_t, a_t) = E[r_{t+1} + \gamma V_\pi(s_{t+1})]
$$
$$
Q_\pi(s_t, a_t) \approx r_{t+1} + \gamma V_\pi(s_{t+1})
$$
得到下面的公式
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \, \pi_\theta(a_t | s_t) \right) (\textcolor{#0070C0}{G_t} - V_\pi(s_t)) \right]
$$
$$
\textcolor{#0070C0}{Q_\pi(s_t, a_t) \approx r_{t+1} + \gamma V_\pi(s_{t+1})}
$$
$$
\begin{aligned}
G_t - V_\pi(s_t) &= r_{t+1} + \gamma V_\pi(s_{t+1}) - V_\pi(s_t) \\
&= \delta_t
\end{aligned}
$$
$\delta_t$是TD误差，它很重要：
第一，它是Critic 网络的训练误差信号。
第二，它是Actor 网络的策略更新信号。

### 5.1.3 $\delta_t$的作用
$$
\delta_t = r_{t+1} + \gamma V_\pi(s_{t+1}) - V_\pi(s_t)
$$
**对于Critic网络：**
让预测的状态价值 $V_\phi(s_t)$接近目标值。
TD Target：
$$
y_t = r_{t+1} + \gamma V_\phi(s_{t+1})
$$
误差为：
$$
\begin{aligned}
y_t - V_\phi(s_t) &= r_{t+1} + \gamma V_\phi(s_{t+1}) - V_\phi(s_t) \\
&= \delta_t
\end{aligned}
$$
MSE Loss为：
$$\mathrm{MSE}=\frac1N\sum_{i=1}^N(\hat y_i-y_i)^2$$
**对于Actor网络：**
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) \textcolor{#0070C0}{(G_t - V_\pi(s_t))} \right]
$$
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) \textcolor{#0070C0}{\delta_t} \right]
$$
这里用$\delta_t$代替$G_t - V_\pi(s_t)$来表示动作优势
> 同一个 $\delta_t$，可以同时用来训练Actor和Critic网络。

### 5.1.4 Actor-Critic算法的训练流程
第一步，我们随机初始化Actor网络和Critic网络。
第二步，获取环境初始状态 $s_t$，通过Actor网络，获得不同动作的概率，并按概率采样出 $a_t$
第三步，让 $a_t$ 与环境交互，获得奖励 $r_{t+1}$，转移到状态 $s_{t+1}$。
第四步，分别把状态 $s_t$ 和 $s_{t+1}$ 输入到Critic网络，获得状态价值 $V_\phi(s_t)$ 和 $V_\phi(s_{t+1})$。
第五步，计算TD Error：$\delta_t = r_{t+1} + \gamma V_\pi(s_{t+1}) - V_\pi(s_t)$
第六步，根据TD Error来更新Actor网络和Critic网络。更新当前状态 $s_t$ 为 $s_{t+1}$。返回第二步。

### 5.1.5 网络结构
![[Pasted image 20261228114526.png]]
他们可以共用前面的backbone进行特征的提取

---

## 5.2 GAE
### 5.2.1 误差分析
**REINFORCE算法：**

$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) \textcolor{#0070C0}{(G_t - V_\pi(s_t))} \right]
$$
> 高方差，低偏差：$G_t$是真实的，但是偏差大

**Actor-Critic算法：**
$$
\nabla_\theta J(\theta) = E_{\tau \sim p_\theta(\tau)} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t|s_t) \right) \textcolor{#0070C0}{\delta_t} \right]
$$
$$
\textcolor{#0070C0}{\delta_t = r_{t+1} + \gamma V_\phi(s_{t+1}) - V_\phi(s_t)}
$$
>低方差，高偏差 ：同一个网络估计后续优势，方差小，但是网络可能不准所以偏差大

上面的蓝色部分其实都是表示动作优势

### 5.2.2 广义优势估计 (Generalized Advantage Estimation, GAE)
$$
G_t - V_\phi(s_t) = r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + \dots + \gamma^{T-t-1}r_T - V_\phi(s_t)
$$
	全部来自于真实奖励值

$$
\delta_t = r_{t+1} + \gamma V_\phi(s_{t+1}) - V_\phi(s_t)
$$
	一步来自于真实奖励值

一步优势估计：$A_t^{(1)} = r_{t+1} + \gamma V(s_{t+1}) - V(s_t)$
两步优势估计：$A_t^{(2)} = r_{t+1} + \gamma r_{t+2} + \gamma^2 V(s_{t+2}) - V(s_t)$
k步优势估计：$A_t^{(k)} = r_{t+1} + \gamma r_{t+2} + \ldots + \gamma^k V(s_{t+k}) - V(s_t)$
T-t步优势估计：$A_t^{(T-t)} = r_{t+1} + \gamma r_{t+2} + \ldots + \gamma^{T-t-1}r_T - V(s_t)$
k步优势估计，可以拆解为单步的TD Error累加

TD Error：$\delta_t = r_{t+1} + \gamma V(s_{t+1}) - V(s_t)$
$$
A_t^{(1)} = \delta_t
$$
$$
\begin{aligned}
A_t^{(2)} &= r_{t+1} + \gamma r_{t+2} + \gamma^2 V(s_{t+2}) - V(s_t) \\
&= r_{t+1} + \gamma r_{t+2} + \textcolor{#0070C0}{\gamma V(s_{t+1}) - \gamma V(s_{t+1})} + \gamma^2 V(s_{t+2}) - V(s_t) \\
&= [r_{t+1} + \gamma V(s_{t+1}) - V(s_t)] + \gamma[r_{t+2} + \gamma V(s_{t+2}) - V(s_{t+1})] \\
&= \delta_t + \gamma\delta_{t+1}
\end{aligned}
$$
$$
A_t^{(k)} = \delta_t + \gamma\delta_{t+1} + \ldots + \gamma^{k-1}\delta_{t+k-1} = \sum_{l=0}^{k-1} \gamma^l \delta_{t+l}
$$
k值选多少合适呢？
全都要！把可能的k值计算出来的 $A_t^{(k)}$ 加权平均。
$$
A_t^{GAE} = \sum_{k=1}^{\infty} \lambda^{k-1} A_t^{(k)} \qquad \lambda \in [0,1]
$$
$$
\sum_{k=1}^{\infty} \lambda^{k-1} = \lambda^0 + \lambda^1 + \lambda^2 + \ldots = \frac{1}{1-\lambda}
$$
$$
\boxed{A_t^{GAE} = (1-\lambda) \sum_{k=1}^{\infty} \lambda^{k-1} A_t^{(k)}}
$$
$$
\begin{aligned}
\frac{A_t^{GAE}}{(1-\lambda)} &= \sum_{k=1}^{\infty} \lambda^{k-1} A_t^{(k)} = \quad \lambda^0 A_t^{(1)} &&= \delta_t \\
&\qquad\qquad\qquad\qquad\quad + \lambda^1 A_t^{(2)} &&= \lambda\delta_t + \lambda\gamma\delta_{t+1} \\
&\qquad\qquad\qquad\qquad\quad + \lambda^2 A_t^{(3)} &&= \lambda^2\delta_t + \lambda^2\gamma\delta_{t+1} + \lambda^2\gamma^2\delta_{t+2} \\
&\qquad\qquad\qquad\qquad\quad + \lambda^3 A_t^{(4)} &&= \lambda^3\delta_t + \lambda^3\gamma\delta_{t+1} + \lambda^3\gamma^2\delta_{t+2} + \lambda^3\gamma^3\delta_{t+2} \\
&\qquad\qquad\qquad\qquad\quad + \dots
\end{aligned}
$$
对于 $\delta_{t+l}$ 的系数：$\frac{(\lambda\gamma)^l}{1-\lambda}$

对于 $\delta_t$ 的系数：$1 + \lambda + \lambda^2 + \ldots = \frac{1}{1-\lambda}$

对于 $\delta_{t+1}$ 的系数：$\lambda\gamma + \lambda^2\gamma + \lambda^3\gamma + \ldots = \frac{\lambda\gamma}{1-\lambda}$

对于 $\delta_{t+2}$ 的系数：$\lambda^2\gamma^2 + \lambda^3\gamma^2 + \ldots = \frac{(\lambda\gamma)^2}{1-\lambda}$

上面推导带回上面的公式：
$$
\frac{A_t^{GAE}}{1-\lambda} = \frac{1}{1-\lambda}\delta_t + \frac{\lambda\gamma}{1-\lambda}\delta_{t+1} + \frac{(\lambda\gamma)^2}{1-\lambda}\delta_{t+2} + \ldots
$$
$$
\boxed{A_t^{GAE} = \sum_{l=0}^{\infty} (\lambda\gamma)^l \delta_{t+l}}
$$

最后一步的GAE优势值：$A_T^{GAE} = \delta_T$

倒数第二步的GAE优势值：$A_{T-1}^{GAE} = \delta_{T-1} + \lambda\gamma\delta_T = \delta_{T-1} + \lambda\gamma A_T^{GAE}$

倒数第三步的GAE优势值：$A_{T-2}^{GAE} = \delta_{T-2} + \lambda\gamma(\delta_{T-1} + \lambda\gamma\delta_T) = \delta_{T-2} + \lambda\gamma A_{T-1}^{GAE}$

$$
\boxed{A_t^{GAE} = \lambda\gamma A_{t+1}^{GAE}}
$$

## 5.3 PPO近端策略
### 5.3.1 重要性采样
$$
\begin{aligned}
E_{x \sim p(x)}[f(x)] &= \sum_{x} f(x)p(x) \\
&= \sum_{x} f(x)p(x)\frac{q(x)}{q(x)} \\
&= \sum_{x} f(x)\frac{p(x)}{q(x)}q(x) \\
&= E_{x \sim q(x)}\left[f(x)\frac{p(x)}{q(x)}\right]
\end{aligned}
$$
### 5.3.2 GAE优势值
$$
\nabla_\theta J(\theta) = E_{\textcolor{#0070C0}{\tau \sim p_\theta(\tau)}} \left[ \left( \sum_{t=0}^{T} \nabla_\theta \log \pi_\theta(a_t | s_t) \right) A_t^{GAE} \right]
$$
之前采集的数据：
$\textcolor{#0070C0}{\tau \sim p_{\theta_{old}}(\tau)}$
$$
\nabla_\theta J(\theta) = E_{\textcolor{#0070C0}{\tau \sim p_{\theta_{old}}(\tau)}} \left[ \left( \sum_{t=0}^{T} \textcolor{#0070C0}{\frac{\pi_\theta(a_t | s_t)}{\pi_{\theta_{old}}(a_t | s_t)}} \nabla_\theta \log \pi_\theta(a_t | s_t) \right) A_t^{GAE} \right] \qquad \nabla_\theta \log \pi_\theta(a_t | s_t) = \frac{\nabla_\theta \pi_\theta(a_t | s_t)}{\pi_\theta(a_t | s_t)}
$$

$$
\nabla_\theta J(\theta) = E_{\textcolor{#0070C0}{\tau \sim p_{\theta_{old}}(\tau)}} \left[ \left( \sum_{t=0}^{T} \frac{\textcolor{#0070C0}{\cancel{\pi_\theta(a_t | s_t)}}}{\pi_{\theta_{old}}(a_t | s_t)} \cdot \frac{\nabla_\theta \pi_\theta(a_t | s_t)}{\textcolor{#0070C0}{\cancel{\pi_\theta(a_t | s_t)}}} \right) A_t^{GAE} \right]
$$
$$
\nabla_\theta J(\theta) = E_{\textcolor{#0070C0}{\tau \sim p_{\theta_{old}}(\tau)}} \left[ \sum_{t=0}^{T} \frac{\nabla_\theta \pi_\theta(a_t | s_t)}{\pi_{\theta_{old}}(a_t | s_t)} A_t^{GAE} \right]
$$
### 5.3.3 GAE Loss
$$\mathcal L(\theta)=\mathbb E_{\tau\sim\pi_{old}}\Big[\sum_t\frac{\pi_\theta(a_t|s_t)}{\pi_{old}(a_t|s_t)}A_t^{GAE}\Big]$$
上面公式对$\theta$求导
$$
\nabla_\theta J(\theta) = E_{\textcolor{#0070C0}{\tau \sim p_{\theta_{old}}(\tau)}} \left[ \sum_{t=0}^{T} \frac{\nabla_\theta \pi_\theta(a_t | s_t)}{\pi_{\theta_{old}}(a_t | s_t)} A_t^{GAE} \right]
$$
$\text{Loss}_{ppo}$ 是上面那个期望目标的蒙特卡洛估计，再取负号；对 $\theta$ 求导并乘 $-1$，就得到上面的梯度式子
$$
Loss_{ppo} = -\frac{1}{N} \sum_{n=1}^{N} \sum_{t=0}^{T} \frac{\pi_\theta(a_t | s_t)}{\pi_{\theta_{old}}(a_t | s_t)} A_t^{GAE}(a_t^n, s_t^n)
$$
对于PPO，老策略和新策略不能相差太大，因此需要加入一个约束

**KL散度**是描述两个概率分布相似程度的量化指标，两个概率分布一致时KL散度为0，两个概率分布差异越大KL散度的值也越大。通过 $\beta$ 调节KL散度的约束强度

### 5.3.4 PPO(Proximal Policy Optimization)
$$
Loss_{ppo} = -\frac{1}{N} \sum_{n=1}^{N} \sum_{t=0}^{T} \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} A_t^{GAE}(a_t^n, s_t^n) \textcolor{#0070C0}{+ \beta KL(\pi_\theta, \pi_{\theta_{old}})}
$$
$$
Loss_{ppo-clip} = -\frac{1}{N} \sum_{n=1}^{N} \sum_{t=0}^{T} min\left( \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)} A_t^{GAE}(a_t^n, s_t^n), clip\_func \right)
$$
$$
clip\_func = clip\left( \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)}, 1 - \varepsilon, 1 + \varepsilon \right) A_t^{GAE}(a_t^n, s_t^n)
$$
这里就是就行阶段，设置一个参数 $\varepsilon$, $1+\varepsilon$ 和 $1-\varepsilon$ 分别为上下限，超过了就截断

> PPO 通常仍归为 on-policy，只是比普通 on-policy 更高效。

## 5.4 PPO的loss函数

### 5.4.1 Critic Loss
Critic网络输入 $s_t$，输出 $V_\phi(s_t)$。那么Label该为什么呢？
TD Target：$r_{t+1} + \gamma V_\phi(s_{t+1})$
> 低方差高偏差

蒙特卡洛法：$G_t = r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + \ldots$
> 高方差低偏差

$$
\boxed{Label_{critic} = A_t^{GAE} + V_{\textcolor{red}{\phi_{old}}}(s_t)}
$$

Label值用的旧策略的网络参数采集数据，计算一次，训练多次。

两步采样的TD Target：$V_t^{(2)} = r_{t+1} + \gamma r_{t+2} + \gamma^2 V_\phi(s_{t+2})$

两步采样的优势值：$A_t^{(2)} = r_{t+1} + \gamma r_{t+2} + \gamma^2 V_\phi(s_{t+2}) - V_\phi(s_t)$

$$
Loss_{ppo-mse} = E\left[ \frac{1}{2} \left( \underbrace{A_t^{GAE} + V_{\textcolor{red}{\phi_{old}}}(s_t)}_{Label} - \underbrace{V_\phi(s_t)}_{Predict} \right)^2 \right]
$$
### 5.4.2 Entropy Loss
![[Pasted image 20261228144859.png]]
可以发现分布越平均，熵越大

### 5.4.3 PPO Loss
$$
Loss_{ppo} = Loss_{ppo-clip} + c_1 Loss_{ppo-mse} + c_2 Loss_{ppo-entropy}
$$
一般来说，
$$
c_1 = 0.5;\ c_2 = 0.01
$$
训练Actor网络的clip loss
训练Critic网络的mse loss
增加策略探索性的entropy loss，设置太大的话，策略太随机；设置太小又可能导致策略探索不起作用

## 5.5 PPO的代码实现