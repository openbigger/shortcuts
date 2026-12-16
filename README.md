# iOS Shortcuts
<p align="center">
  <img src="https://img.shields.io/badge/Write_with-GPT-10a37f?logo=openai&logoColor=white" alt="GPT Badge"/>
  <img src="https://img.shields.io/badge/Platform-iOS_Shortcuts-0af?logo=apple&logoColor=white" alt="iOS Badge"/>
  <img src="https://img.shields.io/badge/打卡系统-提醒事项集成-blue?style=flat-square" alt="ClockIn Badge"/>
  <img src="https://img.shields.io/badge/记账功能-流水记录-orange?style=flat-square" alt="Accounting Badge"/>
  <img src="https://img.shields.io/badge/状态-开发中-yellow" alt="WIP Badge"/>
</p>
<div align="center">

## ⭐️ 特别协助
  <img src="https://cdn.deepseek.com/logo.png?x-image-process=image%2Fresize%2Cw_1920" alt="DeepSeek Logo" width="150"/>
</div>


---
This repository is used to store and version control exported `.shortcut` files from iOS.

- You can export your shortcuts to mac via airdrop, remember to choose share file in options before send.
- GitHub is used to track history and collaborate.
---
## How to Use

### 📋 Table of Contents
- [工作打卡](#工作打卡)
- [记账（原理同上）](#记账原理同上)
- [待续](#待续)

---

### 工作打卡

1. 在 `提醒事项（Reminder）`中建立一个新列表，例如命名为“工作时间记录”。
2. 将“时间统计”、“工作打卡详”或“工作打卡简”导入到捷径（Shortcuts）应用中。
3. 编辑这两个捷径，把最后输出的列表修改为你自己建立的名称。
4. 运行后，会在提醒事项的 `其他` 分组中添加一条记录，**不会进入你自己建立的分栏**。

<p align="center">
  <img src="images/IMG_66BFDDF6D35E-1.jpeg" width="200"/>
  <img src="images/IMG_3495EF3C3EFC-1.jpeg" width="200"/>
</p>

5. “简”版运行后会直接添加记录，“详”版会要求输入工作时长与备注，可以根据需求自定义。
6. “工作到 Note”：将未完成的提醒事项导出为文本，并写入备忘录（Notes）中，便于后续统计和管理。运行后会弹出预览与写入提示，allow允许后会生成新的备忘录。
7. “时间统计 不计算已完成”：是一个带有条件筛选的统计范例。

---

### 记账（原理同上）

1. 记录的时间为实际添加记录的时间，因此系统会立即提醒“已过期”。
2. `“流水总账”`没有设置筛选条件，可自行添加以满足统计需求。

<p align="center">
  <img src="images/IMG_3218.PNG" width="200"/>
  <img src="images/花钱如流水帐.jpeg" width="200"/>
</p>

---

### 待续

更多功能将在后续更新中补充。

---

## 📂 文件结构及命名对照表（git不支持中文名字）

### `WorkLog/` 文件夹（原名：`工作打卡/`）

| 中文文件名                     | 英文文件名                     | 说明                             |
|------------------------------|------------------------------|----------------------------------|
| 工作到note.shortcut          | `WorkToNote.shortcut`         | 导出未完成打卡记录到备忘录         |
| 工作打卡简.shortcut          | `WorkLog_Simple.shortcut`     | 简版快速打卡                     |
| 工作打卡详.shortcut          | `WorkLog_Detailed.shortcut`   | 详版打卡，输入时长与备注           |
| 时间统计 不算已完成.shortcut | `TimeStat_ExcludeDone.shortcut` | 不统计已完成任务                   |
| 时间统计.shortcut            | `TimeStat.shortcut`           | 所有记录的总统计                   |

---

### `Accounting/` 文件夹（原名：`记账/`）

| 中文文件名           | 英文文件名               | 说明                 |
|--------------------|------------------------|----------------------|
| 流水总账.shortcut   | `Ledger.shortcut`        | 所有记账汇总记录     |
| 记账.shortcut       | `Accounting.shortcut`     | 添加一条记账记录     |
| 记账到note.shortcut | `AccountingToNote.shortcut` | 导出记录到备忘录     |