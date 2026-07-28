# 台灣書釋宣言 Taiwan Shu-Shi Manifesto

> 🌐 官方網站：<https://taiwan-shushi.github.io>

「台灣書釋計畫」（Taiwan Shu-Shi Project）的開源版本庫——
《台灣書釋宣言》、《注音書釋》與相關書寫系統的**單一事實來源（Source of Truth）**。

---

## 這個倉庫是什麼

它同時是兩件事：

1. **內容的源頭** —— 宣言與書寫系統的原始 Markdown。
2. **官方網站** —— 透過 GitHub Pages 自動發布到 <https://taiwan-shushi.github.io>。

修改 Markdown、提交、推上 GitHub，網站就會自動更新。

---

## 目錄結構

```
taiwan-shushi.github.io/
├── index.md          # GitHub Pages 首頁（掃 QR Code 進入的頁面）
├── _config.yml       # 網站（Jekyll）設定
├── Manifest.md       # 《台灣書釋宣言》
├── 注音書釋.md        # 《注音書釋》
├── STYLE_GUIDE.md    # 書寫規範
├── CONTRIBUTORS.md   # 共同倡議人名錄
├── CONTRIBUTING.md   # 如何參與
├── CHANGELOG.md      # 版本歷史
├── LICENSE           # CC BY-SA 4.0
├── AI_AGENT/         # 共同發起人 AI Agent 設定（沈音、王午…）
├── images/           # 圖像（含 QR Code）
├── fonts/            # 字型
├── examples/         # 書寫與書法範例
├── research/         # 理論與研究
└── releases/         # 發布素材（正式版本另由 GitHub Releases 管理）
```

---

## 永久 QR Code

印在展覽、海報、名片、書籍、書法與雷雕作品上的 QR Code 固定指向：

### <https://taiwan-shushi.github.io>

內容會持續演化到新版本，**QR Code 永遠不必更換**。
QR Code 圖檔見 [`images/qr-code.png`](images/qr-code.png)。

---

## 在本地預覽網站（選用）

```bash
# 需先安裝 Ruby 與 Bundler
bundle init && bundle add jekyll
bundle exec jekyll serve
# 打開 http://127.0.0.1:4000
```

不預覽也完全沒關係——推上 GitHub 後，Pages 會自動建置。

---

## 授權

內容採 [CC BY-SA 4.0](LICENSE)。
