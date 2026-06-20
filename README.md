# 🎮 坦克大战 (Tank Battle)

经典 FC 风格的坦克大战网页游戏，使用 HTML5 Canvas 实现。

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| **↑↓←→** | 移动坦克 |
| **空格** | 发射子弹 |
| **P** | 暂停/继续 |
| **R** | 重新开始 |

## ✨ 游戏特性

- 🏆 经典 FC 坦克大战风格
- 🧱 可破坏的砖墙 & 不可破坏的钢铁墙
- 🌊 水域障碍 & 🌲 视觉隐藏的树丛
- 🏠 需要保护的基地（鹰）
- 🤖 多种敌人 AI（不同速度、血量、分数）
- 💥 粒子爆炸效果
- 🎵 简易音效系统
- ⚡ 随机道具（加速、快速射击）
- 📊 波次系统（共 10 波）
- 🎯 得分 & 击杀统计

## 🚀 如何运行

直接在浏览器中打开 `index.html` 即可开始游戏。

或使用本地服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js (需要安装 http-server)
npx http-server
```

然后在浏览器访问 `http://localhost:8000`

## 📁 文件结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🎨 截图

![游戏画面](screenshot.png)

## 📝 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- Web Audio API (音效)

## 📄 License

MIT
