# 龙马 - 个人主页

现代化的个人主页项目，使用 Next.js 16 + React 19 + Tailwind CSS 4 构建。

## 技术栈

- **Next.js 16** - React 框架，支持服务端渲染和静态生成
- **React 19** - 最新的 React 版本
- **Tailwind CSS 4** - 原子化 CSS 框架
- **TypeScript** - 类型安全的 JavaScript
- **Geist Font** - 现代化字体

## 功能特性

- 响应式设计，适配各种设备
- 深色模式支持
- 现代化的渐变色设计
- 平滑滚动和交互动画
- SEO 优化
- 静态页面生成，极快的加载速度

## 开始使用

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

在浏览器中打开 [http://localhost:3000](http://localhost:3000) 查看效果。

### 构建生产版本

```bash
npm run build
```

### 运行生产版本

```bash
npm start
```

## 项目结构

```
homepage_lm/
├── app/
│   ├── page.tsx        # 主页面
│   ├── layout.tsx      # 根布局
│   └── globals.css     # 全局样式
├── public/             # 静态资源
├── package.json        # 项目配置
└── README.md          # 项目说明
```

## 自定义内容

要修改个人信息，请编辑 [app/page.tsx](app/page.tsx) 文件。

## 部署

推荐使用 [Vercel](https://vercel.com) 进行部署：

1. 将代码推送到 GitHub
2. 在 Vercel 中导入项目
3. Vercel 会自动检测 Next.js 并完成部署

其他部署选项：
- [Netlify](https://www.netlify.com/)
- [Railway](https://railway.app/)
- 任何支持 Node.js 的云平台

## 了解更多

- [Next.js 文档](https://nextjs.org/docs)
- [Tailwind CSS 文档](https://tailwindcss.com/docs)
- [React 文档](https://react.dev/)
