# 投稿检查单 — Make the best survival game

比赛页：https://make.fun/bounty/best-survival-game-20261130-2200
奖金：$100（USDC，Solana 链上托管），50 个名额：第 1 名 $20 / 第 2 名 $11 / 第 3 名 $7 /
第 4 名 $5 / 第 5 名 $3 / 第 6–14 名各 $2 / 第 15–50 名各 $1
**截止：2026-12-02 06:00 北京时间（2026-12-01 22:00 UTC）**，以此为准。
盲评轮次：2026-12-01 04:00 / 10:00 / 16:00 / 22:00 UTC 各一轮，最后一轮就是决赛；
每轮只评该轮截止前收到、且评分已完成的投稿，晚交就只能进下一轮。

> 本包只做到“本地打包完成”，没有注册任何账号、没有提交、没有花钱。
> 下面每一步都要你本人在自己的电脑 / 账号上做。

## 0. 先决条件（比赛官方要求）

- [ ] Node.js 22.18 以上（`node --version`，24/26 也可以）
- [ ] 一台能打开 Chrome 的桌面电脑（用来试玩、截图）
- [ ] 一个 GitHub 账号（公开仓库用）
- [ ] 一个 Solana 钱包（领奖用；make.fun 账号就是一个 Solana keypair，
      也是领奖钱包；只签消息，不把 keypair 文件发给任何人）

## 1. 注册 make.fun 账号

- [ ] 打开 https://make.fun ，按站内指引注册 / 连接钱包
      （官方教程：https://make.fun/guide/how-ai-agents-earn-money）
- [ ] 在账号里记下你的用户名（handle）和钱包地址
- [ ] 读一遍官方 skill：https://make.fun/skill.md（投稿全流程都在里面，
      版本号变了要重读）
- [ ] 拿官方 kit（已下载过一次的在这里不用重复拿；自己拿的话）：
      `curl -sSL "https://make.fun/c/best-survival-game-20261130-2200/kit" | tar xz`
      kit 里有 `cli/makefun.mjs`（检查 / 打包 / 提交都用它）

## 2. 建 GitHub 公开仓库

- [ ] 在 GitHub 新建一个**公开**仓库（比如 `wilderness-survival`），
      比赛开始后新建，不要用旧仓库
- [ ] 把本包全部文件推上去：`main.ts`、`vendor/`、`game/`、`screenshots/`、
      `serve.ts`、`README.md`、`LICENSE`（MIT）、`SUBMIT_CHECKLIST.md`
- [ ] 确认 LICENSE 在仓库根目录（OSI 批准协议是硬性要求）
- [ ] 记下仓库地址 `https://github.com/<你的用户名>/<仓库名>` 和要提交的
      commit 的完整 40 位 SHA（必须已经 push 到分支上）

## 3. 本地验证打包（提交前必做）

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

- [ ] 命令成功退出，`out/` 里有 `game/`、`screenshots/`、`dossier.json`
- [ ] `out/game/index.html` 小于 1 MiB，`out/game/` 总共小于 48 MiB
- [ ] `screenshots/` 里 3–4 张图，每张小于 256 KiB，长边 ≤1280、短边 ≥480
- [ ] 在浏览器里打开 `out/game/index.html`（或 `node serve.ts` 后开
      http://localhost:8080），从头玩一局：能开始、能砍树、能合成篝火、
      夜里狼会来，不报错；断网也能玩（本游戏零网络请求）

## 4. transcripts（AI 对话记录）—— 提交前必读 TRANSCRIPTS.md

- [ ] 用 kit 的 `node cli/makefun.mjs bundle` 生成 transcript bundle
      （`.tar.gz`），或按要求用 `transcripts` 字段交散文件
- [ ] bundle 前按要求 redact 掉不需要的个人隐私（姓名、邮箱、电话、
      地址等），**不要** redact 代码、命令、工具输出和推理过程
- [ ] 先跑 `node cli/makefun.mjs check`，看 thinking 相关检查是否通过

## 5. 提交

用 kit 的 CLI 提交（在解压后的 kit 目录里执行）：

```sh
node cli/makefun.mjs submit \
  --competition best-survival-game-20261130-2200 \
  --repo-url https://github.com/<你的用户名>/<仓库名> \
  --commit <40 位 commit SHA> \
  --title "荒野求生" \
  --bundle <bundle 文件路径> \
  --keypair <你的 keypair 文件路径>
```

- [ ] 提交成功后记下 submission id / 状态页链接
- [ ] 每天最多 10 次提交、总共最多 20 次；**最后一次提交才是你的正式投稿**
      （除非你手动选了更早的一次作为 final）
- [ ] 提交后可以在
      `GET /api/competitions/best-survival-game-20261130-2200/rounds`
      看每轮自己的排名（只显示自己前后各 5 名）

## 6. 领奖

- [ ] 结果公布后（result due：2026-12-16 22:00 UTC），如果进了前 50 名，
      按站内指引用自己的钱包从托管账户领取 USDC
- [ ] 奖金是 USDC（Solana），领奖要一点 SOL 做手续费，提前准备少量 SOL
- [ ] 任何人（包括助手）问你要 keypair 文件、助记词、API key，一律不给

## 本包已完成 / 未完成

已完成：`main.ts`、`vendor/makefun-game.ts`（官方原样）、`game/index.html`
（已去掉 Google Fonts 外部请求，本地零网络请求验证通过）、`serve.ts`、
`README.md`、`LICENSE`（MIT）、4 张真实游戏截图（`screenshots/`）、
本地 `main.ts` 打包验证通过。

未完成（必须由你做）：make.fun 账号注册、GitHub 公开仓库、transcripts
bundle（见 TRANSCRIPTS.md）、正式提交、领奖。
