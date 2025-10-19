# Gempump v2.0 Mobile Navigation Menu

这是一个基于Figma设计实现的移动端导航菜单，完全响应式设计，支持现代浏览器。

## 功能特点

- 🎨 **精确还原**: 完全按照Figma设计实现
- 📱 **移动优先**: 375px宽度，完美适配移动设备
- 🌙 **深色主题**: 专业的深色UI设计
- ⚡ **交互丰富**: 下拉菜单、链选择、状态切换
- 🎯 **区块链支持**: 多种区块链网络图标
- 🔧 **纯HTML/CSS/JS**: 无外部依赖，加载快速

## 部署到GitHub Pages

### 方法一：通过GitHub网站（推荐）

1. **创建GitHub仓库**
   - 访问 [GitHub](https://github.com)
   - 点击 "New repository"
   - 仓库名：`gempump-navigation`（或您喜欢的名字）
   - 选择 "Public"
   - 点击 "Create repository"

2. **上传文件**
   - 在仓库页面点击 "uploading an existing file"
   - 将 `index.html` 和 `menu.json` 拖拽到页面
   - 添加提交信息：`Add Gempump navigation menu`
   - 点击 "Commit changes"

3. **启用GitHub Pages**
   - 进入仓库的 "Settings" 页面
   - 滚动到 "Pages" 部分
   - Source 选择 "Deploy from a branch"
   - Branch 选择 "main"
   - 点击 "Save"
   - 等待几分钟，您的网站将在 `https://yourusername.github.io/gempump-navigation` 上线

### 方法二：通过命令行

```bash
# 添加远程仓库（替换为您的GitHub用户名和仓库名）
git remote add origin https://github.com/yourusername/gempump-navigation.git

# 推送到GitHub
git branch -M main
git push -u origin main
```

然后在GitHub仓库设置中启用Pages功能。

## 本地预览

```bash
# 启动本地服务器
python3 -m http.server 8000

# 访问 http://localhost:8000
```

## 文件结构

```
├── index.html          # 主HTML文件
├── menu.json          # Figma设计数据
└── README.md          # 说明文档
```

## 技术栈

- **HTML5**: 语义化结构
- **CSS3**: 现代样式，Flexbox布局
- **JavaScript**: 原生JS，无依赖
- **SVG**: 矢量图标，清晰缩放

## 浏览器支持

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 许可证

MIT License
