# men_te_ka_luo

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

强化学习**蒙特卡洛（Monte Carlo）**方法练习代码，包含基于 3×4 `GridWorld` 的蒙特卡洛控制（MC Control）以及重要性采样（Importance Sampling）实验。

## 文件说明

| 文件 / 目录 | 说明 |
| --- | --- |
| `ch05/mc_control.py` | 在 3×4 网格世界中实现 $\varepsilon$-greedy 蒙特卡洛控制（`gamma = 0.9`、`alpha = 0.1`、`epsilon = 0.1`），每回合结束后反向累计回报 `G` 并更新 `Q(s, a)` 与策略，训练 10000 回合后渲染结果 |
| `ch05/importance_sampling.py` | 重要性采样数值实验：对比目标分布 `pi = [0.1, 0.1, 0.8]` 的理论期望与使用提议分布 `b = [0.2, 0.2, 0.6]` 采样 100 次后的加权估计均值和方差 |
| `common/` | 3×4 网格世界环境（`gridworld.py`）、可视化渲染器（`gridworld_render.py`）与工具函数（`utils.py`） |

## 运行

```bash
uv sync
uv run ch05/mc_control.py
uv run ch05/importance_sampling.py
```

## 环境依赖

| 依赖 | 版本 |
| --- | --- |
| Python | >= 3.13 |
| numpy | >= 2.5.5 |
| matplotlib | >= 3.11.2 |
