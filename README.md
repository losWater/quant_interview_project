# Quant Factor Research

一个用 Python 写的日频多因子研究和回测项目。项目目前以美股数据为主，保留了 A 股数据源适配代码，方便后续替换市场或数据接口。

这个仓库主要关注三件事：

- 数据、因子、回测和报告能按固定流程重跑
- 回测里明确处理交易成本和信号延迟
- 结果里保留样本外、年度、参数和成本敏感性检查

这不是交易建议，也不是一个已经可以直接实盘的策略。

## 当前设置

- 数据源：`yfinance`
- 股票池：`config.yaml` 中的 20 只美股
- 时间区间：2018-01-01 到 2023-12-31
- 调仓频率：月度
- 选股规则：按 `momentum` 因子选前 20%，等权持有
- 交易成本：买卖佣金 + 滑点
- 基准：`SPY` 和当前股票池等权买入持有

当前实现的因子：

- `momentum`：过去 N 日收益率
- `reversal`：短期收益率取反
- `volatility`：过去 N 日收益波动率
- `ma_deviation`：收盘价相对移动均线的偏离

## 结果摘要

完整样本表现：

| series | total_return | annualized_return | sharpe_ratio | max_drawdown |
|---|---:|---:|---:|---:|
| strategy | 4.6999 | 0.3373 | 1.2558 | -0.3054 |
| SPY | 0.9554 | 0.1185 | 0.6519 | -0.3372 |
| equal_weight_universe | 2.3805 | 0.2256 | 0.9996 | -0.2913 |

样本内 / 样本外：

| sample | total_return | annualized_return | sharpe_ratio | max_drawdown |
|---|---:|---:|---:|---:|
| 2018-2021 in-sample | 3.3184 | 0.4416 | 1.5486 | -0.2783 |
| 2022-2023 out-of-sample | 0.3199 | 0.1498 | 0.6686 | -0.3054 |

几个需要注意的点：

- 完整样本里策略跑赢了 `SPY` 和股票池等权基准。
- 样本外表现明显弱于样本内，说明不能只看完整样本结果。
- 2022 年策略为负收益，策略并不是每一年都有效。
- 成本提高后收益和夏普会下降，交易成本不能省略。
- 当前股票池较小，结果可能受到样本选择影响。

## 项目结构

```text
.
├── config.yaml
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── results/
│   ├── figures/
│   └── reports/
├── src/
│   └── quant_factor/
│       ├── data_sources/
│       ├── data_loader.py
│       ├── factors.py
│       ├── evaluation.py
│       ├── backtest.py
│       ├── metrics.py
│       ├── robustness.py
│       └── pipeline.py
└── tests/
```

## 安装

建议使用 Python 3.11。

```bash
uv python install 3.11
uv venv --python 3.11
source .venv/bin/activate
uv pip install -r requirements-dev.txt
```

也可以直接使用已有 Python 环境安装依赖：

```bash
pip install -r requirements-dev.txt
```

## 运行

先用少量股票确认流程能跑通：

```bash
uv run python -m quant_factor.pipeline --limit 3
```

跑完整配置：

```bash
uv run python -m quant_factor.pipeline
```

完整流程包括：

```text
data -> factors -> evaluation -> backtest -> metrics -> robustness
```

也可以单独运行某一步：

```bash
uv run python -m quant_factor.data_loader
uv run python -m quant_factor.factors
uv run python -m quant_factor.evaluation
uv run python -m quant_factor.backtest
uv run python -m quant_factor.metrics
uv run python -m quant_factor.robustness
```

## 主要输出

数据文件：

- `data/processed/daily_prices.csv`
- `data/processed/factors.csv`
- `data/processed/download_failures.csv`

因子评估：

- `results/reports/ic_series.csv`
- `results/reports/ic_summary.csv`
- `results/reports/group_returns.csv`
- `results/reports/group_nav.csv`
- `results/figures/group_nav.png`

回测和绩效：

- `results/reports/backtest_nav.csv`
- `results/reports/backtest_target_weights.csv`
- `results/reports/backtest_active_weights.csv`
- `results/reports/backtest_timing_audit.csv`
- `results/reports/performance_summary.csv`
- `results/reports/performance_comparison.csv`
- `results/reports/benchmark_nav.csv`
- `results/reports/holding_summary.csv`
- `results/reports/drawdown.csv`
- `results/figures/backtest_nav.png`
- `results/figures/backtest_drawdown.png`
- `results/figures/benchmark_comparison_nav.png`

稳健性检查：

- `results/reports/yearly_performance.csv`
- `results/reports/sample_split_performance.csv`
- `results/reports/cost_sensitivity.csv`
- `results/reports/momentum_window_sensitivity.csv`

## 测试

```bash
uv run pytest -q
uv run ruff check .
```

当前测试主要覆盖：

- 数据字段标准化和股票代码格式化
- 停牌过滤、重复数据处理、下载失败记录
- 因子按股票独立滚动计算
- 去极值和标准化
- 因子与未来收益的时间对齐
- 回测调仓、换手率、成本和信号延迟
- 基准净值、年度表现、样本内外和参数敏感性

## 设计细节

回测里做了一个比较保守的时间处理：

- T 日收盘后计算因子并生成目标持仓
- T+1 记录调仓成本
- T+2 开始计算新持仓收益

这样做会牺牲一部分看起来更好的收益，但能避免把信号生成日的收益算进策略里。

项目里还会输出 `backtest_timing_audit.csv`，用于检查每次调仓的信号日、成本日和开始收益日是否按预期错开。

## 局限

目前这个版本仍然有不少简化：

- 股票池只有 20 只，样本偏小。
- 股票池是当前手动列表，存在幸存者偏差。
- 没有做行业、市值或风格中性化。
- 没有接入财报、新闻、公告等非价格数据。
- 回测使用日频 close-to-close 收益近似，未建模真实盘口冲击和容量。
- 样本外弱于样本内，后续需要更严格的滚动验证。

## 后续方向

- 扩大股票池，降低小样本影响
- 使用历史成分股，减少幸存者偏差
- 加入行业、市值和风格暴露分析
- 尝试简单多因子组合
- 增加持仓集中度、波动率目标或回撤控制

更多开发记录见 [docs/development_log.md](docs/development_log.md)。
