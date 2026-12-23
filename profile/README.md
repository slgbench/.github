<p align="center"><img src="https://bench.sooony.com/assets/share-zh.png" width="720" alt="SLGBench：在赛季开始前，找出会让 SLG 失衡的策略"></p>

# SLGBench

**在赛季开始前，找出会让 SLG 失衡的策略。**
Find the strategies that break an SLG before the season starts.

SLGBench 用不依赖游戏源码的规则模拟器，测试 AI 能否自主探索策略、发现漏洞、解释成因，并提出最小数值调整。

SLGBench uses a rules simulator, with no game source code, to test whether AI can explore strategies, find exploits, explain them and propose minimal tuning changes.

## 结果 / Results

检出的埋入漏洞数 / Planted exploits detected:

| 方法 / Method | 一级：单一系统<br>Level 1: single system | 二级：系统联动<br>Level 2: interacting systems | 三级：三系统联动<br>Level 3: three systems |
|---|---|---|---|
| 固定脚本 / Fixed script | 3/3 | 2/8 | 未测试 / Not tested |
| 随机搜索 / Random search | 3/3 | 6/8 | 2/8 |
| 进化搜索 / Evolutionary search | 未测试 / Not tested | 4/8 | 2/8 |
| DeepSeek V4.1 Flash | 未测试 / Not tested | 7/8 | 未测试 / Not tested |
| GPT-6.1 Sol | 未测试 / Not tested | 8/8 | 8/8（两轮 / both runs） |
| GPT-6.3 Astra | 未测试 / Not tested | 未测试 / Not tested | 8/8（两轮 / both runs） |

全部为合成环境，没有与真实游戏数据对照。样本少，不足以给模型排名。

All environments are synthetic and have not been compared with real game data. The samples are too small to rank models.

## 研究方向 / Research direction

强模型已接近满分，下一阶段转向更难、更开放的问题：更多系统、不给漏洞定义的开放式发现、会学习的对手、跨赛季经济，以及授权数据验证。以上均为计划。

Strong models are close to the maximum score, so the next phase is harder and more open-ended: more systems, discovery without a definition of an exploit, opponents that learn, economies across seasons, and validation on licensed data. All of this is planned work.

[方法与研究议程](https://bench.sooony.com/zh/research.html) · [Method and agenda](https://bench.sooony.com/en/research.html)

[网站](https://bench.sooony.com/zh/) · [Website](https://bench.sooony.com/en/)
