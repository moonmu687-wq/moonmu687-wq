# 投资研究与开源工具

我关注公司盈利和组合风险。做研究时，我喜欢把一个判断拆成几步，让读者能找到原始数据、换掉假设，再看结论是否成立。

I build tools to trace portfolio exposures and check which conclusions the available data can support.

### [Portfolio Evidence Lab](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss)  ·  基金穿透与风险分析

**买了四只基金，有多少资金投向了同一只股票？**

在这个虚构组合中，两只基金持有股票 X，合计占组合的 25.75%。另一只基金通过其中一只间接持有 X，又贡献了 5.40 个百分点。沿三条路径相加，可以确认的敞口是 **31.15%**。

[![合成组合的净资产分布。股票 X 占 31.15%，其他已识别资产占 40.75%，尚未识别的部分占 28.10%。](./exposure.svg)](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/blob/main/README.zh-CN.md)

剩余 28.10% 的资产明细无法从披露中识别。因此，31.15% 回答的是“能追溯到多少”，完整敞口仍有不确定性。

[中文说明](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/blob/main/README.zh-CN.md)　·　[English guide](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss#readme)　·　[示例数据](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/blob/main/src/portfolio_lab/demo.py)　·　[复算测试](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/blob/main/tests/test_demo.py)

---

欢迎用中英文[提交可以复现的问题](https://github.com/moonmu687-wq/portfolio-evidence-lab-oss/issues/new/choose)。请使用虚构数据，避免公开个人持仓或账户信息。
