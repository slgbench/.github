<p align="center"><img src="https://bench.sooony.com/assets/share-zh.png" width="720" alt="SLGBench：在赛季开始前，找出会让 SLG 失衡的策略"></p>

# SLGBench

**在赛季开始前，找出会让 SLG 失衡的策略。**
Find the strategies that break an SLG before the season starts.

SLGBench 用不依赖游戏源码的规则模拟器，测试 AI 能否自主探索策略、发现漏洞、解释成因，并提出最小数值调整。

SLGBench uses a rules simulator, with no game source code, to test whether AI can explore strategies, find exploits, explain them and propose minimal tuning changes.

| 方法 / Method | 检出率 / Detection | 误报率 / False alarms | 错误报告 / False claims |
|---|---|---|---|
| 固定脚本 / Fixed script | 3/3 | 0/3 | 0 |
| 随机搜索 / Random search | 3/3 | 0/3 | 1 |
| 大模型 / Large models | 尚未测试 / Not tested | | |

第一版用 6 个合成版本做盲测，还没有真实游戏数据。固定脚本已经能找出全部漏洞，所以它还不能区分模型能力。

Version one uses 6 synthetic versions and no real game data. A fixed script already finds every exploit, so it cannot yet separate stronger models from weaker ones.

[网站](https://bench.sooony.com/zh/) · [Website](https://bench.sooony.com/en/)
