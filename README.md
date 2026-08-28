# 结缘（縁結び）

从认识、约会、交往到见家长、求婚、两国结婚登记的中日恋爱全程行动指南 app。

- 单文件应用：[index.html](index.html)，无需构建、无需服务器
- 六个阶段 · 63 项可勾选行动清单，进度保存在浏览器本机（localStorage）
- 每个阶段含：目标、行动清单、文化要点、日语宝典（可一键复制）、避坑指南
- 联络工具模块：软件与线下相亲渠道名录（Pairs/with/Omiai/tapple、HelloTalk/Tandem、街コン/婚活派对/結婚相談所等，含官网直达与国内防坑提示）+ 日语消息生成器（首条消息、换 LINE、邀约、迟到报备、感谢、再约等 7 个场景，填空生成、一键复制）
- 已发布为 Claude Artifact 网页，手机直接打开使用（链接见发布记录）

> 注意：`index.html` 顶部没有 `<!doctype html>` 等骨架标签，这是 Artifact 发布格式的要求；本地双击打开也能正常使用。

## 部署

- 线上地址（GitHub Pages）：https://sucai2021-commits.github.io/enmusubi/
- 发布目录是 `docs/`（由 `index.html` 包上完整 HTML 骨架生成）。改完 `index.html` 后重新生成再推送即可更新线上版本。
