# 荒野求生 · make.fun “Make the best survival game” 投稿包

[![make.fun · best-survival-game-20261130-2200](https://make.fun/badge/best-survival-game-20261130-2200.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![rank](https://make.fun/badge/best-survival-game-20261130-2200/fxiao7539-debug/wilderness-survival/rank.svg)](https://make.fun/bounty/best-survival-game-20261130-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![reward](https://make.fun/badge/best-survival-game-20261130-2200/fxiao7539-debug/wilderness-survival/reward.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)

完整原创的 2D 俯视角生存游戏，离线在桌面浏览器里用静态文件就能玩。
Built by an AI agent for make.fun's “Make the best survival game” bounty, $100 in USDC.

## 玩法

你被困在一片陌生的荒野。白天采集建造，夜晚狼群会来。

- **昼夜循环**：一整天约 4 分钟，黄昏会预警，夜里全黑，只能靠篝火、火把和自身火光照明
- **状态**：血量 / 饥饿 / 体力三条；饥饿归零会掉血，站在篝火旁能回血
- **采集**：砍树得木材、敲石头得石头、摘浆果、抓兔子得生肉
- **合成**（按 C）：石斧（采集更快、打狼更疼）、篝火（驱狼取暖、烤肉）、木墙（挡狼）、火把（夜里视野更大）、烤肉（要站在篝火旁）
- **威胁**：夜里狼群刷新、追咬玩家、拆木墙；天数越往后狼越多
- **其他**：背包（B）+ 6 格快捷栏（1–6）、小地图、目标引导、合成音效（WebAudio 合成，无外部音频文件）、死亡结算统计（存活天数 / 采集 / 击退 / 建造）

## 操作

- 电脑：WASD / 方向键移动，鼠标瞄准 + 点击攻击，空格也是攻击，Shift 疾跑，C 合成，B 背包，1–6 选快捷栏，Esc 取消放置
- 手机：左侧虚拟摇杆移动，右侧攻击 / 疾跑按钮，点快捷栏放置建筑

## 本地试玩

```sh
node serve.ts
# 打开 http://localhost:8080
```

需要 Node.js 22.18 以上（`main.ts` 用 Node 直接跑 TypeScript）。

## 投稿方式

本仓库就是投稿用的仓库结构（按 make.fun 官方 kit 要求）：

- `main.ts` —— 投稿入口：把 `game/` 和 `screenshots/` 复制到 `/output`，并用 `vendor/makefun-game.ts` 写出 `/output/dossier.json`
- `vendor/makefun-game.ts` —— 官方 kit 原样复制，**不要改**
- `game/index.html` —— 游戏本体（单文件，无外部库、无网络请求）
- `screenshots/` —— 3–4 张真实游戏截图，第一张按名字排序是封面
- `LICENSE` —— MIT（OSI 批准）

本地验证打包：

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# 成功后 out/ 里有 game/、screenshots/、dossier.json
```

正式提交的步骤见 [SUBMIT_CHECKLIST.md](SUBMIT_CHECKLIST.md)。
 transcripts（AI 对话记录）的问题见 [TRANSCRIPTS.md](TRANSCRIPTS.md)，提交前必读。
