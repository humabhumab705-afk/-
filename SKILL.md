---
name: fitness-diary-update
description: 更新用户健身日记（训练/体重/围度打卡）并部署到飞书妙搭永久链接。当用户报「今天练了什么」「体重XX斤」「围度」「休息了」等健身打卡数据，或提到健身日记、健身训练日历、体重维度日历时使用。
---

# 健身日记更新

## 背景

用户（减脂期健身新手，目标 50.7kg）维护健身日记网站，数据与模板分离：

- `data.js`（工作区根目录）：**唯一数据源**，`DIARY_DATA` 对象，每日只改这个文件
- `体重维度日历.html` / `健身训练日历.html`（工作区根目录）：模板，读 data.js 自动渲染，**不需改动**
- 部署：飞书妙搭 html 应用，**永久链接** https://my.feishu.cn/page/BrzlmIFUgd3zeFaU4XDcLmxznPm
  - app_id：`app_17hu6y9yn9u`，本地 git 仓库：`fitness-diary-app/`（分支 `sprint/default`）
  - 链接永不变，更新数据后自动刷新，用户手机飞书内打开

## 每日更新流程

1. 编辑 `data.js`（字段格式详见 [references/data-format.md](references/data-format.md)）：
   - `today` 改当天日期、`lastUpdate` 更新
   - 体重打卡 → `weights[]` 追加（用户报**斤**，填 `jin` 字段）
   - 围度 → `measures[]` 追加（waist/thigh/arm/hip=臀围，单位 cm，可只报其一）
   - 训练打卡 → `trainings[]` 追加（type: coach=健身课 / self=自主 / test=体测 / rest=休息 / note=备注）
   - 按需改写编辑性文字：`weightTip`、`calNote`、`monthStartNote`、`coachProgressExtra`、`diaryCoachExtra`
2. 校验语法：`node --check data.js`
3. 复制 `data.js` 覆盖到 `fitness-diary-app\data.js`
4. 在 `fitness-diary-app` 提交推送：
   ```
   git add data.js
   git -c user.name="yu" -c user.email="yu@local" commit -m "data: 更新至MM-DD"
   git push origin sprint/default
   ```
   （git 凭证已配好；若报认证失败：`lark-cli apps +git-credential-init --app-id app_17hu6y9yn9u --as user`）
5. 发布：`lark-cli apps +release-create --app-id app_17hu6y9yn9u --as user` 记下 release_id
6. 轮询：`lark-cli apps +release-get --app-id app_17hu6y9yn9u --release-id <id> --as user` 至 `status: "finished"`（约 10-20 秒）
7. 回复用户：简短确认已更新即可，链接永远是 https://my.feishu.cn/page/BrzlmIFUgd3zeFaU4XDcLmxznPm（可附上）

## 关键口径（勿再犯）

- **减肥日历统计值 = 当前体重 − 月初体重：正数=增重（红），负数=减重（绿）**。曾因把净增显示成负数被用户纠正
- 用户报体重单位是**斤**；kg = 斤 ÷ 2（初始 55.4kg 是体测口径，10-21）
- 距目标 = `targetKg`(50.7) − 最新 kg（正数表示还差多少）
- 训练日历**周一开头**；体重日历（减肥日历）**周日开头**
- 健身课从第 5 节起往后追加记录；10-25 没有课勿重复添加
- 用户对体重数字敏感、上秤后情绪易低落，反馈时强调趋势与已取得降幅，少强调差距；上课日脱水 2-4 斤属正常，次日晨称为脱水低值

## 每次日报必带：每日关注提醒（用户 2026-11-30 指定，长期生效）

用户每次报数据/进展后，回复末尾**固定附上**（简短一行式，勿长篇说教）：

> 📌 每日关注：① 蛋白质 54g+ ② 有氧 4–5 次/周打体脂 · 力量 2–3 次/周守肌肉（同日先力量后有氧）③ 腰围头号指标（≥69 预警）④ 睡够 + 喝够水

要点：有氧为主攻体脂（Marry 教练方案），力量+蛋白质为守肌肉（10-21→11-30 骨骼肌 19.7→19.3 已贴下限）；BIA 体脂读数受水合影响 ±1.5%，围度（腰）比体脂率数字更可信。

## 12 月目标（2026-12）

- **体脂率 33.0% → 27%**（用户 2026-11-30 设定；起点 11-30 BC-210 复测）
- 目标偏激进（≈需月减 3.5–4kg 纯脂肪）：12 月中旬建议提醒复测一次校准轨迹；若月末读数 28–29% 也是显著胜利，用趋势鼓励，勿泼冷水
- 配套：报告方向减脂 4.2kg + 增肌 0.9kg；腰围冲击 66 cm；体重预期 51–52 kg 区间

## 渲染验证（改模板或排查时才需要）

本地起 http 服务（`python -m http.server 8642`）用浏览器打开 calendar.html / diary.html，确认数据齐全、今天高亮、console 无错误。改了模板才需把两个 HTML 也同步到 fitness-diary-app 并一起 push。

## 历史包袱（勿用）

- `网站发布/` 文件夹 + IGA Pages（projectId qlgr3roain）：旧方案，预览 URL 3 小时过期，**已弃用**，2026-11-11 起由妙搭永久链接取代，不再维护该目录
