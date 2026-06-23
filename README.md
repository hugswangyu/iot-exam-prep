# 物联网系统习题题库

物联网系统必修课的习题题库，基于 [Quarto](https://quarto.org) 构建，部署于 GitHub Pages。

**在线阅读：[hugswangyu.github.io/iot-exam-prep](https://hugswangyu.github.io/iot-exam-prep/)**

## 内容

| 章节 | 主题 |
|------|------|
| Ch1 | 绪论 |
| Ch2 | 物联网体系结构 |
| Ch3 | 传感与检测技术 |
| Ch4 | 标识与定位技术 |
| Ch5 | 物联网通信技术 |
| Ch6 | 物联网数据处理 |

## 本地构建

```bash
quarto render
quarto preview
```

## 部署

推送到 `main` 分支后，GitHub Actions 自动渲染并部署到 GitHub Pages。
