# A股两融 · 平均维持担保比例监控

单文件 HTML 看板，监控 A 股融资融券账户的**平均维持担保比例**走势与风险区间。

- 在线访问：<https://adolphus0alien.github.io/margin-ratio-monitor/>
- 数据来源：东方财富数据中心 · 融资融券账户统计（每日 / 月度），原始披露方为中证数据有限责任公司
- 技术形态：纯静态单文件（`index.html`），无构建步骤、无后端；页面在浏览器端直接请求东方财富公开接口

## 目录结构

```
index.html   # 看板页面（唯一交付文件）
README.md
```

## 本地查看

直接用浏览器打开 `index.html` 即可；或：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署方式

仓库已启用 GitHub Pages（`main` 分支根目录）。更新页面：

```bash
cp /path/to/两融平均担保比例监控.html index.html
git add index.html && git commit -m "update dashboard" && git push
```

推送后 1–2 分钟 Pages 自动重新发布。

## 免责声明

页面数据来自公开渠道，仅供研究参考，不构成任何投资建议。
