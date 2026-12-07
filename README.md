# 健身系统 All in One

一套"数据与模板分离"的健身日记系统：每日只改 `data.js` 一个文件，两个 HTML 页面自动渲染，发布到飞书妙搭**永久链接**（链接永不变，更新即生效）。

- **在线地址（永久）**：https://my.feishu.cn/page/BrzlmIFUgd3zeFaU4XDcLmxznPm
- **主人**：减脂期健身新手（2026-10-21 开训，初始 55.4 kg / 110.8 斤）
- **当前阶段目标**：12 月体脂率 33% → 27%；长期目标体重 50.7 kg

## 文件夹内容

| 文件 | 作用 |
|---|---|
| `README.md` | 本文件：系统总览 + 接管/安装指南 |
| `SKILL.md` | 核心操作手册：每日更新流程、部署步骤、关键口径（**agent 必读**） |
| `data-format.md` | data.js 全字段格式说明（增改数据必读） |
| `data.js` | 唯一数据源（当前最新数据快照，2026-12-04） |
| `diary.html` | 《体重维度日历》模板：减肥日历、体测基线（3 次对比）、围度四维追踪 |
| `calendar.html` | 《健身训练日历》模板：月历、训练日志明细 |
| `部署工具.md` | lark-cli 部署命令速查 |

## 任意 Agent 接管指南（四步）

### 第 0 步：确认数据策略（安装后必问用户）

接管本系统后，**先询问用户选哪种**，再开始记录：

- **A. 沿用原宿主数据**（默认推荐）：文件夹内 `data.js` 已含 2026-10-21 开训以来的全部历史（体重/围度/训练/体测/用药），直接在此基础上继续追加记录
- **B. 重新开一篇**：保留现有 `data.js` 仅作格式参考，新建空数据文件从零开始——需向用户重新采集基础字段（开训日期、初始体重/体测、目标体重、教练课编号起点等），并先 git push 覆盖仓库或新建应用

用户未明确选择时不要擅自决定，尤其是选 B 会**覆盖云端历史数据**，须二次确认。

### 第 1 步：安装 Skill

把 `SKILL.md` + `data-format.md`（保持相对路径 `references/data-format.md` 或平铺均可，SKILL.md 内引用需对应改）复制到你所运行 agent 的 skill 目录：

- **Trae CN**：`C:\Users\<用户>\.trae-cn\skills\fitness-diary-update\`
- 其他 agent（Claude Code / Cursor 等）：各自的 skill/commands 目录，或直接把 `SKILL.md` 全文作为 system prompt / 项目规则加载

### 第 2 步：接管部署（飞书妙搭）

```bash
# 1. 登录飞书（设备授权，apps 域权限）
lark-cli auth login --domain apps

# 2. 配置 git 凭证（一次性）
lark-cli apps +git-credential-init --app-id app_17hu6y9yn9u --as user

# 3. 克隆仓库（或从本文件夹重建后首次推送）
git clone https://miaoda-git.feishu.cn/apaas4.0/-/t_Jum6yTQU/code_IkoWOSuLxPxn.git fitness-diary-app
cd fitness-diary-app && git checkout sprint/default
```

仓库布局：`index.html`（入口导航）、`diary.html`、`calendar.html`、`data.js` 均在仓库根。

### 第 3 步：每日更新（用户报数据后）

流程全部写在 `SKILL.md`，一句话版：改 `data.js` → `node --check` → 覆盖到仓库 → commit+push → `+release-create` → `+release-get` 至 finished → 回复用户（链接不变）。

## 关键口径（易错，务必遵守）

1. 用户报体重单位是**斤**（jin），kg = 斤 ÷ 2
2. 减肥日历色块：**正数=增重（红）、负数=减重（绿）**
3. 训练日历**周一开头**；体重日历（减肥日历）**周日开头**
4. 围度表四列：waist / thigh / arm / **hip（臀围，2026-12-03 起新增，基线 89 cm）**
5. 距目标 = 50.7 − 最新 kg（正数=还差多少）
6. 用户对体重数字敏感：反馈强调趋势与降幅，上课日脱水 2-4 斤属正常

## 每次日报必带（用户指定的固定动作）

> 📌 每日关注：① 蛋白质 54g+ ② 有氧 4–5 次/周打体脂 · 力量 2–3 次/周守肌肉（同日先力量后有氧）③ 腰围头号指标（≥69 预警）④ 睡够 + 喝够水

## 当前训练档案速览（详见 data.js）

- 教练课：共 8 节（10 月曾勇×4，11 月 Marry×2 + 曾勇×2）
- 体测：2026-10-21（55.4 kg / 体脂 31.4-32.2%）→ 2026-11-30（53.9 kg / 33.0%*，*凌晨缺水读数偏高）
- 用药：替尔泊肽（2026-11-14 晚首针）
- 生理期：约每月 17 日前后，经期照常记录但建议减量训练
