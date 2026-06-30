# 验收记录

时间：2026-06-27

## 对标

- 湖南大学教务处：本科毕业论文（设计）有关表格和文件（2026届起使用）。
- 湖南大学研究生院：研究生学位论文撰写与综合素养提升经验。
- GB/T 7714-2015：参考文献著录规则。
- 国家统计局、CCFA、Deloitte China、McKinsey Greater China、CNKI。

## 验收项

- 页面可作为独立 HTML 打开。
- 初始加载自动生成论文草稿。
- 表单可修改题目、层次、行业、方法、案例、关键词和研究重点。
- 右侧引用可信度闸门能提示 CNKI 未核验风险。
- 粘贴人工核验文献后能纳入参考文献并更新审计状态。
- 复制、Word 下载、TXT 下载按钮已实现。

## 本次测试结果

- 本地服务：`http://127.0.0.1:8774/index.html` 返回 `HTTP/1.0 200 OK`。
- 桌面浏览器自动化：页面加载成功，控制台无错误，默认风险状态为 `需补 CNKI`，粘贴人工核验文献后变为 `较稳`。
- 论文全文统计：修正后按全部页签统计，当前生成量为 4789 字符。
- 移动端检查：390px 宽度无横向溢出，按钮数量 13，控制台无错误。
- 截图：`preview.png`、`mobile-preview.png` 已生成。

## GitHub Pages 发布记录

- GitHub 仓库：`https://github.com/yanruwill-dot/hnu-retail-paper-generator`
- 长期访问网址：`https://yanruwill-dot.github.io/hnu-retail-paper-generator/`
- Pages 状态：GitHub API 返回 `status: built`，source 为 `main` 分支根目录。
- 公开页校验：`curl -L https://yanruwill-dot.github.io/hnu-retail-paper-generator/` 返回 `200`，页面内容包含 `湖大论文生成工作台`。
- 边界：当前沙盒环境启动 Playwright Chromium 被 macOS MachPort 权限拦截，未做公开页浏览器截图；已用 Pages 构建状态和 HTTP 内容校验确认上线。

## 重要边界

- 工具没有虚构 CNKI 论文条目。
- 工具没有替用户完成知网登录、数据库下载、查重和学校模板最终排版。
- 正式提交前仍需导师和学院要求确认。
