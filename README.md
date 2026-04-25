# 感冒日历 · FluCal

> 像记录月经一样，记录你的每次感冒。

一个极简的感冒状态记录 App。以月历视图呈现生病天数，支持记录症状、体温、用药，自动统计感冒次数与平均时长。

## 功能

- 月历视图，生病天数高亮显示
- 每日记录：症状（12种）、体温、用药
- 体温颜色提示（橙色 ≥37.5，红色 ≥38.5）
- 自动识别感冒"周期"（连续天数合并为一次）
- 统计页：总次数、平均天数、常见症状排行、历史列表
- 数据存本地（localStorage），无需账号
- 移动端优先，支持 PWA 安装到手机桌面

## 技术栈

| 层 | 技术 |
|---|---|
| 前端 | 纯 HTML + Tailwind CSS (CDN) |
| 数据 | localStorage |
| 托管 | GitHub Pages |

## 部署结构

```
用户浏览器
  └─ GitHub Pages（ericjin73.github.io/proj-flu）
       └─ index.html（单文件，无构建步骤）
```

## 文件结构

```
├── index.html    # 全部代码，单文件
└── README.md
```

## 本地开发

直接用浏览器打开 `index.html` 即可，无需任何构建工具。

## 访问地址

- 线上：https://ericjin73.github.io/proj-flu/
