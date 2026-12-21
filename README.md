# 科技信息跟踪

中文每日科技与 PS5、Switch、PC 单机游戏新闻简报。页面支持日期切换、分类和搜索，数据保存在 `briefings.json`。

## 本地预览

在项目目录运行 `python3 -m http.server 8000`，打开 http://localhost:8000/ 。

## 更新简报

在 `briefings.json` 中添加日期、说明和新闻条目。每条新闻包含 `category`、`date`、`title`、`summary`、`url`。分类为科技、PS5、Switch、PC、破解与社区。请核实来源并标明发布日期和消息状态。保留历史简报。

## 发布

GitHub Pages 从 main 分支根目录发布。提交更新后，Pages 将重新部署。仓库本身不自动采集新闻，定时采集和提交由维护者的 Codex 定时任务执行。

## 许可

MIT
