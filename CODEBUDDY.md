# 凛冬列车 · WorkBuddy / CodeBuddy 入口

@AGENTS.md

先读同目录 `AGENTS.md` 全文，定论和交接协议以它为准，本文件不重复。

## 你（WorkBuddy）接任务时
1. 在本仓库目录先 `git pull origin main` 拉最新
2. 找根目录 `TODO-*.md`，只做状态为「待处理」的最新一份；没有待处理就报告 GG，不要自己找活干
3. 按清单改 `index.html`，遵守 AGENTS.md 定论；不要和反重力同时改 index.html
4. 改完实开最终文件冒烟（不能只看构建通过），升版本号（标题+README），保留旧存档兼容
5. 在 TODO 文件末尾追加「状态：已完成 vX.Y」和改动说明
6. 提交信息：《凛冬列车》vX.Y 说明 · 作者 GG；推 main 前再 pull，有冲突停下问 GG，不要强推
