# Kotoba · 日语学习

沉浸式日语学习 PWA：单词、语法、听力、阅读与间隔重复复习。

- 在线玩：https://woodennelly-pixel.github.io/kotoba/
- 纯静态版本，进度保存在浏览器本地（IndexedDB），不同设备不互相同步
- 部署：GitHub Pages（main 分支根目录），`404.html` 用于深链接回退

## 更新

在 `jpn-learn` 里执行：

```bash
npm run build:standalone
```

然后把 `web/dist-standalone` 同步到本仓库并提交推送（见 `scripts` 外部的 `kotoba-deploy.sh`）。
