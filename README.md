# 投资研究与开源工具

我关注公司盈利和组合风险。这里记录我如何从公开披露出发，核对计算、调整假设，检查哪些判断有数据支持。

I build tools for reproducible investment research, with a focus on what fund disclosures reveal and where the gaps remain.

### [Portfolio Evidence Lab](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss) · 基金穿透与组合风险

**买了四只基金，多少资金投向同一只股票？**

在这个虚构组合中，A 和 B 直接持有股票 X，合计占组合净资产的 25.75%。联接基金 D 通过 A 又间接持有了 5.40%。三条路径合计，可以确认的敞口为 **31.15%**。

[![合成组合的净资产分布。股票 X 占 31.15%，其他已识别资产占 40.75%，未识别资产占 28.10%。点击操作演示。](./exposure.svg)](https://moonmu687-wq.github.io/portfolio-evidence-lab-oss/?lang=zh)

还有 28.10% 的资产缺少明细。要看这部分如何影响判断，可以在演示里把 D 的权重从 15% 调到 0%，比较已识别敞口和未知部分各自的变化。

**[打开交互演示](https://moonmu687-wq.github.io/portfolio-evidence-lab-oss/?lang=zh)**　·　**[Try the demo in English](https://moonmu687-wq.github.io/portfolio-evidence-lab-oss/?lang=en)**　·　[中文说明](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/blob/main/README.zh-CN.md)　·　[Source](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss)　·　[41 种情景复算](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/blob/main/tests/test_interactive_demo.py)

---

欢迎用中英文[报告计算差异或提出研究问题](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/issues/new/choose)。请使用虚构数据，避免公开个人持仓或账户信息。
