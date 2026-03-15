# Postiz 繁體中文（台灣）語系檔 🇹🇼

Postiz 社群驅動的繁體中文翻譯，採用台灣用語習慣。

## 相容版本

- Postiz v2.14.0+
- 翻譯 key 數：694

## 安裝方式

### 方式一：手動安裝

```bash
# 複製翻譯檔到 Postiz 容器
docker cp translation.json <postiz-container>:/app/libraries/react-shared-libraries/src/translation/locales/zh-TW/translation.json

# 重啟容器
docker restart <postiz-container>
```

### 方式二：使用 Auto-Patch 方案

搭配 [postiz-zh-tw-auto-patch](https://github.com/PingpowerTW/postiz-zh-tw-auto-patch) 使用，
每次容器啟動自動套用翻譯檔 + patch 編譯後的前端 chunk。

## 台灣用語對照

| 簡體 / 中國用語 | 本翻譯（台灣用語） |
|----------------|-------------------|
| 设置 | 設定 |
| 帐号 | 帳號 |
| 视频 | 影片 |
| 信息 | 資訊 |
| 网络 | 網路 |
| 文件 | 檔案 |

## 貢獻

歡迎提交 PR 修正翻譯或補充遺漏的 key！

1. Fork 本專案
2. 編輯 `translation.json`
3. 提交 Pull Request

## 授權

本翻譯檔採用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 授權。

## 致謝

- [Postiz](https://github.com/gitroomhq/postiz-app) — AGPL-3.0 授權的社群媒體排程工具
- [屏實力數位服務有限公司](https://github.com/PingpowerTW) — 初始翻譯
