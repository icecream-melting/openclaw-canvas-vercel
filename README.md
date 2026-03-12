# 🦞 OpenClaw Canvas 演示

在线演示 OpenClaw Canvas 功能的交互式网页。

## 🌟 功能特点

- 🦞 动态 OpenClaw Logo
- 🔢 点击计数器  
- 🎨 动态背景颜色切换
- ⏰ 实时时钟显示
- 💫 流畅的动画效果

## 🚀 部署到 Vercel

### 方法 1: Vercel CLI
```bash
npm install -g vercel
vercel --prod
```

### 方法 2: GitHub 集成
1. 推送到 GitHub 仓库
2. 在 Vercel 导入项目
3. 自动部署

### 方法 3: 拖拽部署
1. 访问 [vercel.com](https://vercel.com)
2. 拖拽整个文件夹到部署区域

## 📱 OpenClaw Canvas 集成

部署后可以在 OpenClaw 中使用：

```bash
# 显示 Vercel 部署的内容
openclaw canvas present --url https://your-project.vercel.app

# 或者配置为默认 Canvas URL
openclaw canvas present --url https://your-project.vercel.app
```

## 🛠️ 本地开发

```bash
# 本地预览
vercel dev

# 或者使用简单 HTTP 服务器
python3 -m http.server 3000
```

## 📂 文件结构

```
├── index.html     # 主页面
├── package.json   # 项目配置
├── vercel.json    # Vercel 部署配置
└── README.md      # 说明文档
```

## 💡 使用场景

- OpenClaw Canvas 内容托管
- 跨设备界面展示
- 远程控制面板
- 数据可视化仪表板