# 凛冬列车 · 协作规则（Muse × 反重力 × WorkBuddy 共用）

作者 GG。三个 AI 共用此仓库联动（无官方直连，靠仓库交接）：
- Muse：负责玩法/版本/晓清投测，把问题清单写成 `TODO-xiaoqing<编号>.md` 推到仓库
- 反重力 / WorkBuddy：在 GG 电脑 Ikun 上拉最新 main，按 TODO 清单改代码，改完推回 main
- Muse 拉取后验证、同步 Space、投晓清复测

## 定论（不要改回去）
- 全程不能下火车，玩家不能决定停靠，资源车内获取
- 温度/食物调配程序随机，玩家不能手动调配
- 实时制不能暂停/调速/切回回合制
- HUD 精简，详细状态折叠，画面占大头
- 更新保留旧存档，误触操作有确认与返回
- 单文件 index.html，零外网请求，ES2017 兼容旧 WebView
- 发布前实开最终文件冒烟，不能只看构建通过

## 交接协议
1. 任务文件命名 `TODO-xiaoqing<编号>.md`（其他任务 `TODO-<主题>.md`），文件内写明「状态：待处理」
2. 接任务的 AI 先 `git pull origin main`，只做状态为「待处理」的最新一份；已完成的不要重做
3. 同一时间只让一个 AI 改 index.html（反重力和 WorkBuddy 不要同时改），避免冲突
4. 改完：升版本号（标题+README）、实开冒烟、在 TODO 文件末尾追加「状态：已完成 vX.Y」和改动说明
5. 提交信息：《凛冬列车》vX.Y 说明 · 作者 GG；推 main 前再 pull 一次，有冲突停下问 GG，不要强推
6. 推 main 后 Pages 自动更新 https://a284890192-byte.github.io/lindong-train/
