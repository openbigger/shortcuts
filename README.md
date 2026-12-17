# iOS Shortcuts
<p align="center">
  <img src="https://img.shields.io/badge/Write_with-GPT-10a37f?logo=openai&logoColor=white" alt="GPT Badge"/>
  <img src="https://img.shields.io/badge/背单词_Idea_by-Claude-D97757?logo=claude&logoColor=white" alt="Claude Badge"/>
  <img src="https://img.shields.io/badge/Platform-iOS_Shortcuts-0af?logo=apple&logoColor=white" alt="iOS Badge"/>
  <img src="https://img.shields.io/badge/打卡系统-提醒事项集成-blue?style=flat-square" alt="ClockIn Badge"/>
  <img src="https://img.shields.io/badge/记账功能-流水记录-orange?style=flat-square" alt="Accounting Badge"/>
  <img src="https://img.shields.io/badge/背单词-间隔复习-green?style=flat-square" alt="Vocab Badge"/>
  <img src="https://img.shields.io/badge/Mac截屏-剪贴板-lightgrey?style=flat-square" alt="Screenshot Badge"/>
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
- [背单词](#背单词)
- [把Mac截屏放到剪贴板📋](#把mac截屏放到剪贴板)
- [待续](#待续)

---

### 工作打卡

1. 在 `提醒事项（Reminder）`中建立一个新列表，例如命名为“工作时间记录”。
2. 将“时间统计”、“工作打卡详”或“工作打卡简”导入到捷径（Shortcuts）应用中。
3. 编辑这两个捷径，把最后输出的列表修改为你自己建立的名称，例如“工作时间记录”。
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
  <img src="images/spending_record.jpeg" width="200"/>
</p>

---

### 背单词

用 `提醒事项（Reminder）` 当单词本，根据每次是否记住，自动安排下一次复习的时间（简单的间隔复习）。
* 每个人的记忆曲线不同，可以编辑“复习单词”if里的下次复习增加的天数来优化。

1. 在 `提醒事项（Reminder）` 中建立一个名为“单词”的新列表。
2. 将“加单词”和“复习单词”导入到捷径（Shortcuts）应用中。如果你的列表不叫“单词”，需要在这两个捷径里把列表改成你自己建立的名称。
3. 运行“加单词”：输入一个新单词，完成后，会自动在`提醒事项（Reminder）`-“单词”列表中新建一条提醒，备注记为 `1`，截止日期为明天。
4. 运行“复习单词”（运行之前最好在`提醒事项（Reminder）`里复习一遍）：逐个弹出“单词”列表中未完成、已到复习时间的单词，每个单词选“记住啦”或“忘啦”，然后`提醒事项（Reminder）`里的这些单词自动变成如下状态：

| 当前备注（阶段） | 选“记住啦”后                | 选“忘啦”后           |
|----------------|---------------------------|---------------------|
| 1              | 备注改为 `2`，7 天后再复习     | 备注改回 `1`，明天再复习 |
| 2              | 备注改为 `3`，1 个月后再复习   | 同上                  |
| 3              | 备注改为 `4`，3 个月后再复习   | 同上                  |
| 4              | 标记为已完成，不再复习          | 同上                  |

5. 提醒事项中每个单词下面显示的数字就是它当前所处的阶段。

<p align="center">
  <img src="images/IMG_5284.PNG" width="200"/>
  <img src="images/IMG_5286.PNG" width="200"/>
  <img src="images/IMG_5285.PNG" width="200"/>
</p>

---

### 把Mac截屏放到剪贴板📋

在 Mac 上截屏后，想把图片用到别处比较麻烦。运行这个快捷指令，会把**桌面上最新的一张图片**复制到剪贴板，在 Mac 上可以直接粘贴；如果开启了“通用剪贴板”（同一 Apple ID 并打开接力 Handoff），在 iPhone / iPad 上也能直接粘贴。

1. 将 `ScreenshotClip.shortcut` 导入 Mac 的快捷指令（Shortcuts）应用。
2. 截屏（例如 `⌘⇧4`），截图默认保存在桌面。
3. 运行这个快捷指令（可以用聚焦搜索 Spotlight 搜索运行，也可以在快捷指令中给它设置一个键盘快捷键）。
4. 到需要的地方粘贴（Mac 上按 `⌘V`，iPhone 上长按后选“粘贴”）。

注意：它取的是桌面上**修改时间最新的图片**，不一定是刚截的图。如果你改过截图的保存位置（`⌘⇧5` → 选项），需要把快捷指令中“获取文件夹内容”的文件夹改成对应的位置。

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

---

### `Vocab/` 文件夹（背单词）

| 中文文件名          | 英文文件名               | 说明                                 |
|-------------------|------------------------|--------------------------------------|
| 加单词.shortcut     | `AddWord.shortcut`       | 添加一个新单词到“单词”列表，明天开始复习   |
| 复习单词.shortcut   | `ReviewWords.shortcut`   | 复习到期的单词，按记住与否安排下次复习时间  |

---

### 根目录

| 文件名                      | 说明                               |
|---------------------------|------------------------------------|
| `ScreenshotClip.shortcut` | Mac 用：把桌面最新的截图复制到剪贴板     |
