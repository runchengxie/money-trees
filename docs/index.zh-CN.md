# Money Trees · Alpha 810 Research

[English page](https://runchengxie.github.io/money-trees/)

页面翻译范围和剩余事项见[文档语言状态](https://runchengxie.github.io/money-trees/zh-CN/language-migration-status/)。

Money Trees 是面向 A 股经典 Alpha 因子计算、验证和研究证据生产的工具。项目维护 Alpha101、Alpha191、Alpha158 和 Alpha360 共 810 个因子的生成入口、列级目录、因子仓库和基础评估。

完整组合、风险、执行模拟和回测任务运行分别属于 `quant-platform` 和 `quant-backtest-runtime`；模型训练和策略晋升属于研究层。

| 要核对什么 | 去哪里查 | 如何判断 |
| --- | --- | --- |
| 810 个因子都有效吗？ | [列级目录](factor-catalog.md) | 810 是四个因子族的列数。先核对公式和覆盖率，再看验证结果。 |
| 排名相关性稳定吗？ | [公开快照](public-factor-evidence.md) | 按年看有效日期和 RankIC。缺少持有期时，统计推断标为 `not_provided`。 |
| 可以据此构建组合吗？ | [研究方法](research-methodology.md) | 先检查标签重叠和样本外验证。组合还需单独测算成本和风险。 |
| 哪些结果可以公开？ | [发布审计](publication-audit.md) | 只发布通过检查的汇总结果，逐股数据留在本地。 |
