# 🎮 坦克大战 (Tank Battle)

经典的坦克大战网页游戏，使用纯 HTML5 Canvas 实现。

## 🕹️ 游戏玩法

- 控制你的黄色坦克消灭所有敌方坦克
- 保护底部的基地（鹰标志），基地被摧毁则游戏结束
- 摧毁砖墙可以开辟新路径
- 钢铁墙壁无法被摧毁
- 击败敌人有几率掉落道具

## 🎯 操作方式

| 按键 | 操作 |
|------|------|
| ↑ ↓ ← → / WASD | 移动坦克 |
| 空格键 | 发射子弹 |
| P | 暂停/继续 |
| R | 重新开始 |

## ✨ 特性

- 🎨 经典像素风格画面
- 🧱 可破坏的砖墙和不可破坏的钢铁墙
- 🦅 需要保护的基地
- 🤖 多种颜色的敌人坦克，带 AI 追踪
- 💥 爆炸粒子特效
- 🎁 道具系统（加分、加命、护盾、冰冻）
- 📊 计分系统
- 📈 多个关卡，难度递增
- 📱 支持移动端触屏操作
- ⏸️ 暂停功能
- 📳 屏幕震动效果

## 🚀 运行方式

直接用浏览器打开 `index.html` 即可开始游戏。

或者使用任意 HTTP 服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js (需要安装 http-server)
npx http-server
```

然后在浏览器访问 `http://localhost:8000`

## 📁 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- CSS3 动画

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
