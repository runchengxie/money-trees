# Money Trees · Alpha 810 Research

[Chinese version](https://runchengxie.github.io/money-trees/zh-CN/)

See [documentation language status](language-migration-status.md) for the translated page inventory and remaining scope.

Money Trees is an A-share classic-alpha toolkit for factor computation, validation, and research-evidence production. It maintains generation entry points, column-level catalogs, a factor store, and baseline evaluation for Alpha101, Alpha191, Alpha158, and Alpha360, covering 810 factors in total.

Full portfolio construction, risk analysis, execution simulation, and backtest jobs belong to `quant-platform` and `quant-backtest-runtime`. Model training and strategy promotion belong to the research layer.

| Question | Evidence | Interpretation |
| --- | --- | --- |
| Are all 810 factors validated? | [Column catalog](factor-catalog.md) | 810 counts columns across four families. Check definitions and coverage before evaluating performance. |
| Is the ranking signal stable? | [Public snapshots](public-factor-evidence.md) | Compare valid dates and RankIC by year. Missing holding periods leave inference `not_provided`. |
| Can we build a portfolio from this? | [Methodology](research-methodology.md) | Check label overlap and out-of-sample validation. Portfolio costs and risk need separate tests. |
| What can be published? | [Publication audit](publication-audit.md) | Release reviewed aggregates only. Keep security-level data private. |
