# Ice's Cosmic Exploration（繁中服移植版）

自動循環宇宙探索的任務：重選任務、接取、移動、製作或採集、達到指定評價後交件，再接下一個。

這是 [LeontopodiumNivale14/Ices-Cosmic-Exploration](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration) 的非官方移植版，供繁體中文版 FFXIV 使用。所有插件的安裝方式和說明請看[插件總覽](https://github.com/lilasrepo/DalamudPlugins#readme)。

## 功能

- 自動接取並完成選定的任務
- 可設定交件的評價門檻
- 支援製作、採集與釣魚任務

## 搭配的插件

| 插件 | 用途 | 必要 |
|---|---|---|
| [Artisan](https://github.com/lilasrepo/Artisan) | 製作任務 | 是 |
| [AutoHook](https://github.com/lilasrepo/AutoHook) | 釣魚任務 | 是 |
| [vnavmesh](https://github.com/lilasrepo/ffxiv_navmesh) | 採集任務與移動 | 是 |

## 安裝

1. 在遊戲內輸入 `/xlsettings`，切到「實驗性功能」分頁。
2. 在「自訂插件存放庫」貼上下面的網址，按 **+**，再儲存。

   ```
   https://raw.githubusercontent.com/lilasrepo/DalamudPlugins/main/pluginmaster.json
   ```

3. 輸入 `/xlplugins`，搜尋 **Ice's Cosmic Exploration** 並安裝。

## 使用方式

輸入 `/ice` 開啟視窗，勾選要做的任務後開始。插件內的說明視窗會列出每種任務需要哪些插件。

| 指令 | 說明 |
|---|---|
| `/ice` | 開啟主視窗 |
| `/ice start` | 開始 |
| `/ice stop` | 停止 |
| `/ice clear` | 清除所有已選任務 |
| `/ice help` | 顯示所有指令 |

## 繁中版差異

- 繁中服目前只有第一顆星球「渴望灣」（Sinus Ardorum），其他星球的介面會是空白。

## 問題回報

請到 [DalamudPlugins 的 Issues](https://github.com/lilasrepo/DalamudPlugins/issues) 回報，**不要回報給原作者**。

## 原作者與授權

- 原作者：Ice（LeontopodiumNivale14）
- 原始 repo：[LeontopodiumNivale14/Ices-Cosmic-Exploration](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration)
- 授權依原始 repo 為準，著作權屬於原作者。
- 使用第三方插件可能違反遊戲規範，請自行評估並承擔風險。

---

**English**: Unofficial port of [LeontopodiumNivale14/Ices-Cosmic-Exploration](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration) for the Traditional Chinese FFXIV client. All original work belongs to its authors. Please report problems with this port [here](https://github.com/lilasrepo/DalamudPlugins/issues), not to the original authors.
