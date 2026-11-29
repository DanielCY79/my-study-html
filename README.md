# 模型学习手账

基于静态网页的学习手账，用浏览器直接打开 `index.html` 即可阅读。站点由 nginx 这类静态服务器直接托管，无需构建，也没有后端。

## 目前内容

- [Transformer 拆解手账](transformer/index.html)：用九章互动实验拆开 Transformer，从分词一路算到下一个 token。
- [T3 Code 与 Orca：底层有何不同](t3-orca-diff/index.html)：对比 T3 Code 与 Orca 在编码 Agent 编排层上的底层实现差异（MCP 委派、事件流和会话交接 vs. CLI、收件箱和任务派工，以及共同的 Git Worktree 并行任务隔离），包含架构图解与对照表。

