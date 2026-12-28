# Quant Lab — a research platform for testing trading ideas honestly

**Most trading ideas don't work. This platform exists to find that out cheaply, rigorously, and before any real money is involved.**

This is a public showcase of a private personal project. The full code and data live in a private repository; this page describes the method, the machinery, and what the experiments actually found — including the failures, which are most of them.

**No returns are claimed anywhere in this project.** Financial effectiveness is unvalidated. Nothing here has passed the platform's own gates for real capital, and the platform is deliberately built so that it *cannot* trade: there is no order placement, no broker or exchange account access, and no API-key capability for trading. A test in the suite enforces that.

## The problem

Backtesting is easy to do badly. Look-ahead bias, survivorship bias, data snooping, ignoring transaction costs, and quietly re-running until the chart looks good will manufacture a "strategy" out of noise. Formula-mining tools make it worse: they search thousands of expressions and report the best in-sample fit as if it meant something.

Quant Lab is my answer: a single interface and one workflow — **idea → test → portfolio plan → paper trading → monthly review** — where every idea has to survive pre-registered experiments, out-of-sample validation, cost accounting and multiple-testing correction before it is even allowed into a paper portfolio. So far, none has. That is the system working as intended.

## How it works

### Pre-registration and gates

Every experiment is written down as a config file and committed *before* it is run, pinned to an immutable data snapshot (never "latest"). Ideas derived from looking at earlier results must declare that in the config header and count toward multiple testing.

Experiments pass through five gates:

| Gate | What it checks |
|---|---|
| G1 Data | Snapshot completeness. US data excludes delisted members, so this gate is explicitly **WAIVED** — results are optimistic and labelled as such, never shown as PASS |
| G2 Correctness | Truncating the data and recomputing must give identical factors (no look-ahead); two runs must agree; code must be committed |
| G3 Predictive power | Development-period Rank IC with Newey–West t ≥ 3 |
| G4 Validation | Only the same registered config that passed G1–G3 may look at the validation period; needs information ratio ≥ 0.5, beating the benchmark in ≥ 60% of years, and still winning with doubled costs |
| G5 Final exam | 2025 onward. Locked — the data is not even downloaded |

Development/validation splits: US equities 2012–2019 / 2020–2024; crypto 2018–2022 / 2023–2024; China A-shares on point-in-time CSI 800 constituents.

Every run produces a "health report": returns after removing Fama–French five-factor plus momentum exposure (Bitcoin for crypto), Benjamini–Hochberg q-values across everything tried in that market, Deflated Sharpe, and a cross-check of factor implementations against the published JKP academic factors.

### The formula-mining validation gate

The platform integrates AlphaMaster, a formula-mining tool, but treats its output as a suspect, not a result. The validation gate gives it only pre-2020 data to mine on, freezes the formula, then tests it on unseen 2020–2024 data. Passing formulas may be tested once — only once — on 2025-to-date. Every attempt is logged. The first full run (EXP-022, mining on SPY) is a clean demonstration of overfitting: Sharpe 0.86 vs 0.54 for buy-and-hold in the mining period, −0.02 vs 0.79 out of sample.

### Paper trading and portfolio discipline

- A **core** portfolio is a fixed, self-chosen ETF allocation with a risk line, rebalanced monthly in a paper account. It does not need to beat the market.
- A **satellite** sleeve may only hold strategies that passed validation *and* ran six months in paper trading. Currently zero strategies qualify, so the satellite is 0%.
- Unvalidated ideas are shown in the UI marked red and can never enter a rebalance order list. The program can compute an order list from your real holdings, but you place orders yourself at your broker; it never connects to one.

## What the experiments found

27 pre-registered experiments so far across US equities, cross-asset ETFs, crypto spot and China A-shares. Headlines, failures included:

- **US large-cap price and fundamental factors showed almost no cross-sectional predictive power in 2012–2019**: 12-1 momentum, 52-week high, low volatility, low MAX, gross-profit/assets, ROA, accruals, asset growth, earnings-surprise drift, crash rebound, equal-weight composites and a walk-forward gradient-boosting model all failed G3 (t between −0.03 and 1.00). The implementations check out — monthly correlation 0.69–0.81 with JKP's same-definition factors, and JKP's own t-stats in that period are also below 3. The signals, in that universe and period, simply are not there.
- **Crypto 20-day reversal is a real signal** (survives multiple-testing correction, q = 0.0002) but it is cross-sectional and relative: daily, weekly and rank-buffered long-only versions all failed to keep up with Bitcoin in 2023–2024 once costs were counted.
- **China A-share short-term reversal is real but eaten by costs**: development t = 3.29, validation direction held at half strength, but monthly full turnover cost more than the edge.
- **China A-share low volatility (EXP-027) is the strongest signal found so far**: development t = 3.86, validation t = 3.68, lower drawdown than equal-weight in unseen 2020–2024 data — and it still **failed G4**, because it does not beat the benchmark consistently year by year (information ratio 0.24 < 0.5). It is running in paper trading as a risk-reduction candidate, still marked unvalidated, still not allowed near real allocation decisions.
- **Mined formulas overfit**, as described above. In-sample backtest scores from a mining tool are not evidence.

The honest summary: a well-built machine for rejecting ideas, a handful of real-but-unusable signals, and zero strategies cleared for capital. For a research platform, that is a result, not an embarrassment.

## Tech stack

- **Python** research environment (uv-managed), **Streamlit** single-interface UI where every button runs the same `quant-lab` CLI command available in the terminal
- **Qlib** strict backtesting in an isolated Python 3.12 subprocess; AlphaMaster in its own environment as a tab in the same UI
- Immutable data snapshots with SHA-256 manifests and lineage; point-in-time index membership; SEC EDGAR fundamentals with first-disclosure, point-in-time rules; Baostock for CSI 800; Binance public archives with checksum verification and an independent-exchange cross-check
- Market rules modelled per market: calendars, trading constraints (T+1, price limits, lot sizes for A-shares), dated cost schedules — backtests use the most expensive segment, so costs are overestimated, never underestimated
- Paper-trading ledger with hash chaining; scheduled daily runs with failure notifications

## Current status

Actively used personal research system (latest status summary November 2026). Daily paper-trading accounting and monthly reviews run on schedule. Next steps are more of the same discipline: let the low-volatility paper account accumulate genuinely new data, redesign the A-share reversal experiment to cut turnover (pre-registering the turnover estimate this time), within-industry ranking, and better US data including delisted stocks if university WRDS access allows. Research data never enters Git.

## My role

Personal project: I set the research rules, the gate thresholds, the experiment designs and the interpretation of results, and directed development throughout. Code was written with heavy use of AI tools, with me reviewing and deciding. The contribution I would point to is not any single factor — it is building a system whose default answer is "no", and then actually obeying it.

*Nothing here is investment advice. Paper trading only; no live trading capability exists in the code.*

---

# Quant Lab — 一个诚实检验交易想法的研究平台

**大多数交易想法都是不成立的。这个平台存在的意义，是在真金白银介入之前，低成本、严格地把这件事查清楚。**

这是我一个私有个人项目的公开展示页。完整代码和数据在私有仓库里；这一页讲方法、机器怎么运转、以及实验真实发现了什么——包括失败，而失败占大多数。

**这个项目不声称任何收益。**金融有效性未经验证，没有任何策略通过平台自己设定的、动用真实资金的门槛。而且平台是故意做成「不能交易」的：没有下单、没有券商或交易所账户接入、没有交易密钥能力，测试套件里有一条专门强制检查这件事。

## 解决什么问题

回测很容易做错。前视偏差、幸存者偏差、数据窥探、不算交易成本、悄悄重跑到曲线好看为止——这些都能从噪声里「制造」出一个策略。公式挖掘工具更糟：搜几千个表达式，把样本内拟合最好的那个当成果汇报。

Quant Lab 是我的回答：一个界面、一条主线——**想法 → 检验 → 我的组合 → 模拟盘 → 每月复盘**。每个想法必须先通过预登记实验、样本外验证、成本核算和多重检验修正，才有资格进模拟组合。到目前为止，一个都没有。这正是系统按设计在工作。

## 怎么工作

### 预登记与五道门

每个实验先写成配置文件并提交，*然后*才能运行，且钉死在不可变的数据快照上（永远不用「最新」）。看过早期结果后提出的想法，必须在配置头部声明，并计入多重检验。

| 门槛 | 检查什么 |
|---|---|
| G1 数据 | 快照完整性。美股数据不含已退市成员，所以这一关明确标 **WAIVED**（豁免）——结果偏乐观并如实标注，永不显示为通过 |
| G2 正确性 | 截断数据重算必须一致（无前视）；两次运行一致；代码已提交 |
| G3 预测力 | 开发段 Rank IC 的 Newey–West t ≥ 3 |
| G4 验证段 | 只有同一份登记先过了 G1–G3 才能看验证段；要求信息比率 ≥ 0.5、≥ 60% 年份跑赢基准、成本翻倍仍跑赢 |
| G5 最终考试 | 2025 年起，锁定——数据都不下载 |

开发/验证分段：美股 2012–2019 / 2020–2024；加密 2018–2022 / 2023–2024；A 股按时点中证 800 成分。

每次运行都有一份「体检报告」：扣掉 Fama–French 五因子加动量暴露后还剩多少（加密扣比特币）、按该市场一共试过几个想法做 Benjamini–Hochberg 修正和 Deflated Sharpe、以及和 JKP 学术因子对答案验证实现正确性。

### 公式挖掘验证关

平台集成了公式挖掘工具 AlphaMaster，但把它的产出当嫌疑人、不当成果。验证关只给它 2020 年前的数据挖公式，冻结后在没见过的 2020–2024 检验；通过的可以再用 2025 年至今验一次——只能一次。每次尝试都记账。第一次完整运行（EXP-022，在 SPY 上挖掘）是过拟合的教科书演示：挖掘期夏普 0.86 对买入持有 0.54，样本外 −0.02 对 0.79。

### 模拟盘与组合纪律

- **核心组合**是自己定好的 ETF 配置加一条风险线，模拟账户按月调仓，不需要打败市场。
- **卫星仓位**只允许放通过验证、且在模拟盘跑满 6 个月的策略。目前合格的是 0 个，所以卫星是 0%。
- 未验证的想法在界面上标红，永远进不了调仓单。程序可以按你的真实持仓算买卖清单，但下单是你自己去券商完成，它不连任何券商。

## 实验发现了什么

至今 27 个预登记实验，覆盖美股、跨资产 ETF、加密现货和 A 股。要点如下，失败不藏：

- **美股大盘的价格与基本面因子在 2012–2019 几乎没有截面预测力**：12-1 动量、52 周高点、低波动、低 MAX、毛利/资产、ROA、应计、资产增长、财报惊喜漂移、暴跌反弹、等权合成、滚动重训梯度提升树，全部没过 G3（t 在 −0.03 到 1.00 之间）。实现本身是对的——和 JKP 同定义因子月度相关 0.69–0.81，JKP 自己在该时期的 t 也都小于 3。信号在那个股票池和时期里就是不存在。
- **加密 20 日反转是真实信号**（多重检验修正后 q = 0.0002），但它是截面相对信号：每天调、每周调、排名缓冲三种只做多版本，扣成本后在 2023–2024 都追不上比特币。
- **A 股短期反转真实存在，但被成本吃光**：开发段 t = 3.29，验证段方向不变、强度减半，每月全换的成本超过了边际收益。
- **A 股低波动（EXP-027）是目前最强的信号**：开发 t = 3.86、验证 t = 3.68，在没见过的 2020–2024 里回撤小于等权——然后它仍然**没过 G4**，因为做不到逐年稳定跑赢（信息比率 0.24 < 0.5）。它现在在模拟盘里作为降风险候选运行，仍标未验证，仍不许碰真实配置决策。
- **挖出来的公式会过拟合**，如上所述。挖掘工具的样本内回测分数不是证据。

诚实的总结：一台运转良好的「否决想法」的机器，几个真实但用不上的信号，零个获准动用资金的策略。对研究平台来说，这是结果，不是丢人。

## 技术栈

- **Python** 研究环境（uv 管理），**Streamlit** 单界面，界面上每个按钮运行的都是终端里同一条 `quant-lab` 命令
- **Qlib** 严格回测在独立的 Python 3.12 子进程里；AlphaMaster 独立环境，作为同一界面的一个标签页
- 不可变数据快照（SHA-256 清单与血缘）；按时点指数成分；SEC EDGAR 基本面按首次披露的时点规则处理；中证 800 用 Baostock；币安公开归档逐个校验校验和，并有独立交易所交叉验证
- 按市场建模交易规则：日历、交易约束（A 股 T+1、涨跌停、100 股一手）、分日期的成本表——回测取最贵的一段，成本只会高估、不会低估
- 哈希链模拟盘账本；每日定时运行，失败弹通知

## 当前状态

我自己在用的研究系统（最新现状总结为 2026 年 11 月）。模拟盘每日记账、每月复盘按计划运行。下一步还是同样的纪律：让低波动模拟账户积累真正的新数据；重新设计 A 股反转实验降换手（这次预登记时先估算换手）；行业内排名；如果学校 WRDS 权限允许，补上含退市股的美股数据。研究数据绝不进 Git。

## 作者角色

个人项目：研究规则、门槛数值、实验设计和结果解读是我定的，开发全程由我指挥。代码大量借助 AI 工具完成，我负责审查和拍板。我想指出的贡献不是某个因子，而是造了一个默认答案为「不」的系统，然后真的服从它。

*本文不是投资建议。仅模拟盘；代码里不存在实盘交易能力。*
