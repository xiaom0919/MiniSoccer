# ⚽ 迷你足球 Mini Soccer - HTML5 Canvas + WebRTC + BroadcastChannel

一个基于 HTML5 Canvas 的俯视角足球对战游戏，支持人机对战、本地联机和在线联机三种模式。

![游戏截图](https://via.placeholder.com/800x400/2d5a27/ffffff?text=Mini+Soccer+Game)

## ✨ 特性

- 🎯 **三种游戏模式**
  - 人机模式：与智能 AI 对手进行单人对战
  - 本地联机：通过同一台设备进行双人对战
  - 在线联机：通过 WebRTC 实现跨设备远程对战

- ⚽ **丰富的游戏机制**
  - 射门系统：球在射程范围内才能射门
  - 球掌控：靠近球可获得掌控权，回弹距离减小
  - 瞬移技能：掌控球时使用空格键可带球瞬移
  - 实时比分：动态显示双方得分

- 🎨 **精美的视觉效果**
  - 真实球门：带网格纹理和加粗门柱
  - 流畅动画：60 FPS 游戏体验
  - 响应式设计：适配不同屏幕尺寸

- 🌐 **在线对战功能**
  - 房间系统：创建/加入房间进行对战
  - 网络延迟显示：实时显示连接质量
  - P2P 连接：基于 PeerJS 的点对点通信

## 🎮 游戏玩法

| 操作 | 功能 |
|------|------|
| 🖱️ 鼠标移动 | 控制角色移动方向 |
| 🖱️ 左键点击 | 射门（球在射程范围内） |
| ␣ 空格键 | 快速移动/瞬移（掌控球时可带球） |

## 🛠️ 技术栈

- **HTML5 Canvas** - 游戏渲染
- **JavaScript** - 游戏逻辑
- **PeerJS** - 在线联机通信
- **BroadcastChannel** - 本地联机通信
- **WebRTC** - 跨设备连接

## 🚀 快速开始

直接在浏览器中打开对应的 HTML 文件即可开始游戏：

```bash
# 克隆项目
git clone https://github.com/xiaom0919/MiniSoccer.git

# 进入项目目录
cd MiniSoccer

# 在浏览器中打开
# index.html - 主菜单
# ai-mode.html - 人机模式
# pvp-mode.html - 本地联机
# pvp-online.html - 在线联机
```

或者直接访问 [在线演示](https://your-demo-url.com)

## 📸 游戏截图

（添加一些游戏截图）

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 🌟 Star History

如果这个项目对你有帮助，请给个 Star ⭐
