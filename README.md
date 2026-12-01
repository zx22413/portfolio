# portfolio

Source for [lbdog.uk](https://lbdog.uk) — Tsao De-Wei (曹德偉) 的個人 portfolio。

遊戲企劃，習慣先把想法做成能玩的原型。旗艦作品是一個人做到上線的策略遊戲《暗潮商戰》。

## 結構

```
.
├── index.html              ← Landing（遊戲企劃定位）
├── contrabay.html          ← 暗潮商戰（旗艦作品）
├── motion-games.html       ← 公司體感遊戲：原型與企劃的做法
├── beat-slash.html         ← Beat Slash 體感原型
├── about.html              ← 關於
├── brain.html              ← Brain 系統架構
├── mcp-retrospective.html  ← MCP Monitoring Retrospective（AI 工具長文）
├── oss.html                ← OSS Extracts (5 個 modules)
├── 404.html
├── favicon.svg
└── en/
    ├── index.html          ← English landing (partial)
    └── mcp-retrospective.html
```

## 部署

Static HTML，沒有 build step。透過 Cloudflare Pages 從 `main` branch 自動部署。

## 本機預覽

```bash
python -m http.server 8765 --directory .
# 然後開 http://localhost:8765
```
