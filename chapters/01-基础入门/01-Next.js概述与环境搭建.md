# 第1章：Next.js 概述与环境搭建

## 1.1 什么是 Next.js？

### 定义与特点
- **React 生产级框架**：基于 React 的全栈框架，提供开箱即用的生产环境功能
- **零配置**：无需复杂的 Webpack 配置，自动处理构建优化
- **性能优化**：自动代码分割、图片优化、字体优化等
- **多种渲染模式**：支持 SSR、SSG、ISR、CSR 等多种渲染策略

### 核心优势
- ✅ 服务端渲染 (Server-Side Rendering)
- ✅ 静态站点生成 (Static Site Generation)
- ✅ 增量静态再生 (Incremental Static Regeneration)
- ✅ 文件系统路由 (File-based Routing)
- ✅ API 路由 (API Routes)
- ✅ 自动代码分割 (Automatic Code Splitting)
- ✅ 内置 CSS 和 Sass 支持
- ✅ 图片优化 (Image Optimization)
- ✅ TypeScript 原生支持

## 1.2 Next.js vs React

| 特性 | React | Next.js |
|------|-------|---------|
| **路由** | 需要 React Router | 文件系统路由，开箱即用 |
| **SSR** | 需要自行配置 | 内置支持 |
| **代码分割** | 手动配置 | 自动处理 |
| **SEO** | 需要额外配置 | 天然支持 |
| **构建工具** | 需要配置 Webpack | 零配置 |
| **开发体验** | 基础框架 | 完整解决方案 |

## 1.3 环境准备与项目创建

### 系统要求
- Node.js 18.17 或更高版本
- npm、yarn 或 pnpm 包管理器
- 现代浏览器支持

### 使用 create-next-app 创建项目
```bash
# 创建新项目
npx create-next-app@latest my-nextjs-app

# 交互式配置选项
✔ Would you like to use TypeScript? Yes
✔ Would you like to use ESLint? Yes  
✔ Would you like to use Tailwind CSS? Yes
✔ Would you like to use `src/` directory? Yes
✔ Would you like to use App Router? Yes
✔ Would you like to customize the default import alias (@/*)? Yes

# 进入项目目录
cd my-nextjs-app

# 启动开发服务器
npm run dev
```

### 手动创建项目
```bash
# 创建项目目录
mkdir my-nextjs-app && cd my-nextjs-app

# 初始化 package.json
npm init -y

# 安装核心依赖
npm install next@latest react@latest react-dom@latest

# 安装 TypeScript 开发依赖 (可选)
npm install --save-dev typescript @types/react @types/node

# 创建基础目录结构
mkdir pages public styles
```

### package.json 脚本配置
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build", 
    "start": "next start",
    "lint": "next lint"
  }
}
```

## 1.4 开发工具配置

### VS Code 扩展推荐
- ES7+ React/Redux/React-Native snippets
- Auto Rename Tag
- Prettier - Code formatter
- ESLint
- Tailwind CSS IntelliSense
- GitLens

### ESLint 配置
```json
// .eslintrc.json
{
  "extends": "next/core-web-vitals",
  "rules": {
    "prefer-const": "error",
    "no-unused-vars": "warn"
  }
}
```

### Prettier 配置
```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

## 学习检查点

完成本章后，您应该能够：
- [ ] 理解 Next.js 的核心概念和优势
- [ ] 了解 Next.js 与 React 的区别
- [ ] 成功创建一个新的 Next.js 项目
- [ ] 配置开发环境和必要工具
- [ ] 启动开发服务器并查看默认页面

## 下一步
完成环境搭建后，继续学习第2章《项目结构与基础概念》，深入了解 Next.js 的项目组织方式。
