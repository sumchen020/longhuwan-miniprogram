# 龙湖湾智慧景区小程序

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

龙湖湾智慧景区小程序是一款面向文旅场景的轻量化 Web 应用，集**门票预约、智慧导览、线上商城、数字藏品（NFT）、智慧停车与客流大数据监测**于一体，为游客提供一站式数字化服务体验。

## 功能特性

| 模块 | 功能描述 |
|------|----------|
| **首页** | 天气 widget、轮播 Banner、快捷入口网格、热门推荐 |
| **门票预约** | 日期/时段/票型选择、人数计数、预约须知 |
| **智慧导览** | SVG 景点地图、语音讲解开关、景点/路线/设施三栏切换 |
| **线上商城** | 商品搜索、分类筛选（非遗美食/非遗好物/文创/大圣IP）、购物车、结算 |
| **数字藏品** | NFT 展示与购买、区块链确权、我的藏品管理 |
| **智慧停车** | 三停车场实时余位、客流分布可视化、今日数据统计 |
| **个人中心** | 用户信息、订单/藏品/预约聚合入口 |

## 项目结构

```
longhuwan-miniprogram/
├── index.html          # 主应用（单页面，含所有模块的 HTML/CSS/JS）
├── assets/             # 静态资源
│   ├── banner1.jpg     # 轮播图
│   ├── banner2.jpg
│   ├── banner3.jpg
│   ├── spot1.jpg       # 景点图
│   └── spot2.jpg
├── README.md           # 项目说明
├── LICENSE             # 开源许可证
└── .gitignore          # Git 忽略规则
```

## 快速开始

本项目为纯前端实现，无需构建工具，直接在浏览器中打开即可预览。

```bash
# 克隆仓库
git clone https://github.com/your-username/longhuwan-miniprogram.git

# 进入目录
cd longhuwan-miniprogram

# 本地预览（任选一种方式）
# 方式1：直接打开文件
open index.html

# 方式2：使用 Python 简易服务器
python -m http.server 8080
# 然后访问 http://localhost:8080

# 方式3：使用 Node.js serve
npx serve .
```

## 技术亮点

- **单页应用（SPA）**：通过 CSS `display` 切换实现无刷新页面跳转，体验接近原生小程序
- **响应式设计**：基于 CSS 变量与 Flex/Grid 布局，适配移动端各种屏幕尺寸
- **CSS 动画**：页面切换淡入、购物车面板滑出、轮播图平滑过渡
- **模块化 JavaScript**：IIFE 封装避免全局污染，各模块逻辑清晰分离
- **轻量无依赖**：不依赖任何第三方框架或库，加载速度极快

## 页面预览

| 页面 | 截图说明 |
|------|----------|
| 首页 | 天气、Banner、快捷入口、热门推荐 |
| 预约 | 日期时段选择、票型、人数、价格计算 |
| 导览 | SVG 地图、语音讲解、景点列表 |
| 商城 | 搜索、分类标签、商品网格、购物车浮窗 |
| NFT | 数字藏品展示、限量标签、购买确权 |
| 停车 | 车位进度条、客流分布图、数据统计 |
| 我的 | 用户信息、订单/藏品/预约聚合 |

## 浏览器兼容

- iOS Safari 12+
- Android Chrome 80+
- 微信内置浏览器

## 开源协议

本项目基于 [MIT License](LICENSE) 开源，欢迎 Fork 和提交 PR。

## 致谢

- 龙湖湾景区提供文化素材与场景支持
- 顺昌县非遗工坊提供商品与 NFT 创意灵感
