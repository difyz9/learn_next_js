# Next.js 学习大纲与详细笔记

## 📚 学习大纲

### 阶段一：基础入门 (1-2周)
- **第1章：Next.js 概述与环境搭建**
  - 1.1 什么是 Next.js？
  - 1.2 Next.js vs React
  - 1.3 环境准备与项目创建
  - 1.4 开发工具配置

- **第2章：项目结构与基础概念**
  - 2.1 App Router vs Pages Router
  - 2.2 项目目录结构详解
  - 2.3 配置文件说明
  - 2.4 第一个 Next.js 应用

### 阶段二：核心功能 (2-3周)
- **第3章：路由系统深入**
  - 3.1 文件系统路由
  - 3.2 动态路由与参数获取
  - 3.3 路由组与并行路由
  - 3.4 路由导航与拦截

- **第4章：页面与组件开发**
  - 4.1 页面组件编写
  - 4.2 布局系统 (Layout)
  - 4.3 特殊文件 (loading, error, not-found)
  - 4.4 元数据管理

- **第5章：样式与UI**
  - 5.1 CSS Modules
  - 5.2 Tailwind CSS 集成
  - 5.3 Styled Components
  - 5.4 全局样式管理

### 阶段三：数据处理 (2-3周)
- **第6章：数据获取策略**
  - 6.1 服务端数据获取 (SSR)
  - 6.2 静态生成 (SSG)
  - 6.3 增量静态再生 (ISR)
  - 6.4 客户端数据获取

- **第7章：API 路由开发**
  - 7.1 创建 API 端点
  - 7.2 处理不同 HTTP 方法
  - 7.3 动态 API 路由
  - 7.4 中间件与认证

### 阶段四：优化与部署 (1-2周)
- **第8章：性能优化**
  - 8.1 图片优化 (Image 组件)
  - 8.2 代码分割与懒加载
  - 8.3 字体优化
  - 8.4 Bundle 分析

- **第9章：生产环境部署**
  - 9.1 Vercel 部署
  - 9.2 静态导出
  - 9.3 Docker 容器化
  - 9.4 自定义服务器

### 阶段五：进阶应用 (2-3周)
- **第10章：高级特性**
  - 10.1 国际化 (i18n)
  - 10.2 PWA 支持
  - 10.3 安全最佳实践
  - 10.4 监控与分析

- **第11章：测试与维护**
  - 11.1 单元测试
  - 11.2 集成测试
  - 11.3 E2E 测试
  - 11.4 代码质量工具

---

## 📖 详细学习笔记

### 第1章：Next.js 概述与环境搭建

#### 1.1 什么是 Next.js？

**定义与特点**
- **React 生产级框架**：基于 React 的全栈框架，提供开箱即用的生产环境功能
- **零配置**：无需复杂的 Webpack 配置，自动处理构建优化
- **性能优化**：自动代码分割、图片优化、字体优化等
- **多种渲染模式**：支持 SSR、SSG、ISR、CSR 等多种渲染策略

**核心优势**
- ✅ 服务端渲染 (Server-Side Rendering)
- ✅ 静态站点生成 (Static Site Generation)
- ✅ 增量静态再生 (Incremental Static Regeneration)
- ✅ 文件系统路由 (File-based Routing)
- ✅ API 路由 (API Routes)
- ✅ 自动代码分割 (Automatic Code Splitting)
- ✅ 内置 CSS 和 Sass 支持
- ✅ 图片优化 (Image Optimization)
- ✅ TypeScript 原生支持

#### 1.2 Next.js vs React

| 特性 | React | Next.js |
|------|-------|---------|
| **路由** | 需要 React Router | 文件系统路由，开箱即用 |
| **SSR** | 需要自行配置 | 内置支持 |
| **代码分割** | 手动配置 | 自动处理 |
| **SEO** | 需要额外配置 | 天然支持 |
| **构建工具** | 需要配置 Webpack | 零配置 |
| **开发体验** | 基础框架 | 完整解决方案 |

#### 1.3 环境准备与项目创建

**系统要求**
- Node.js 18.17 或更高版本
- npm、yarn 或 pnpm 包管理器
- 现代浏览器支持

**使用 create-next-app 创建项目**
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

**手动创建项目**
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

**package.json 脚本配置**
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

#### 1.4 开发工具配置

**VS Code 扩展推荐**
- ES7+ React/Redux/React-Native snippets
- Auto Rename Tag
- Prettier - Code formatter
- ESLint
- Tailwind CSS IntelliSense
- GitLens

**ESLint 配置**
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

**Prettier 配置**
```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

---

### 第2章：项目结构与基础概念

#### 2.1 App Router vs Pages Router

**App Router (Next.js 13+) - 推荐**
- 新的路由系统，基于 React Server Components
- 更好的数据获取和缓存策略
- 支持布局嵌套和并行路由
- 文件放在 `app/` 目录下

**Pages Router (传统方式)**
- Next.js 12 及以前的路由系统
- 基于文件系统的页面路由
- 文件放在 `pages/` 目录下
- 仍然支持，但建议新项目使用 App Router

#### 2.2 项目目录结构详解

**App Router 项目结构**
```
my-nextjs-app/
├── public/                     # 静态资源目录
│   ├── images/                 # 图片资源
│   ├── icons/                  # 图标文件
│   └── favicon.ico            # 网站图标
├── src/                       # 源代码目录 (可选)
│   ├── app/                   # App Router 核心目录
│   │   ├── globals.css        # 全局样式
│   │   ├── layout.tsx         # 根布局组件
│   │   ├── page.tsx           # 首页组件
│   │   ├── loading.tsx        # 全局加载组件
│   │   ├── error.tsx          # 全局错误组件
│   │   ├── not-found.tsx      # 404 页面
│   │   ├── about/             # 关于页面目录
│   │   │   ├── page.tsx       # 关于页面组件
│   │   │   └── loading.tsx    # 页面加载组件
│   │   ├── blog/              # 博客模块
│   │   │   ├── page.tsx       # 博客列表页
│   │   │   ├── [slug]/        # 动态路由
│   │   │   │   └── page.tsx   # 博客详情页
│   │   │   └── layout.tsx     # 博客布局
│   │   └── api/               # API 路由目录
│   │       ├── hello/         # API 端点
│   │       │   └── route.ts   # API 处理器
│   │       └── users/
│   │           ├── route.ts
│   │           └── [id]/
│   │               └── route.ts
│   ├── components/            # 可复用组件
│   │   ├── ui/               # UI 基础组件
│   │   ├── forms/            # 表单组件
│   │   └── layout/           # 布局组件
│   ├── lib/                  # 工具函数和配置
│   │   ├── utils.ts          # 通用工具函数
│   │   ├── api.ts            # API 请求工具
│   │   └── constants.ts      # 常量定义
│   ├── hooks/                # 自定义 React Hooks
│   ├── types/                # TypeScript 类型定义
│   └── styles/               # 样式文件
├── next.config.js            # Next.js 配置文件
├── tailwind.config.js        # Tailwind CSS 配置
├── tsconfig.json             # TypeScript 配置
├── package.json              # 项目依赖和脚本
└── README.md                 # 项目说明文档
```

**Pages Router 项目结构**
```
my-nextjs-app/
├── public/
├── pages/                    # 页面路由目录
│   ├── _app.tsx             # 应用程序入口
│   ├── _document.tsx        # HTML 文档结构
│   ├── index.tsx            # 首页 (/)
│   ├── about.tsx            # 关于页面 (/about)
│   ├── blog/                # 博客目录
│   │   ├── index.tsx        # 博客列表 (/blog)
│   │   └── [slug].tsx       # 博客详情 (/blog/[slug])
│   └── api/                 # API 路由
│       ├── hello.ts         # API 端点 (/api/hello)
│       └── users/
│           └── [id].ts      # 动态 API (/api/users/[id])
├── components/
├── styles/
│   ├── globals.css          # 全局样式
│   └── Home.module.css      # 模块化样式
├── lib/
├── next.config.js
└── package.json
```

#### 2.3 配置文件说明

**next.config.js - Next.js 主配置文件**
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // 实验性功能
  experimental: {
    appDir: true,              // 启用 App Router
  },
  
  // 图片配置
  images: {
    domains: ['example.com'],   // 允许的外部图片域名
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },
  
  // 环境变量
  env: {
    CUSTOM_KEY: 'my-value',
  },
  
  // 重定向规则
  async redirects() {
    return [
      {
        source: '/old-blog/:slug',
        destination: '/blog/:slug',
        permanent: true,
      },
    ]
  },
  
  // 重写规则
  async rewrites() {
    return [
      {
        source: '/api/old/:path*',
        destination: '/api/new/:path*',
      },
    ]
  },
}

module.exports = nextConfig
```

**tsconfig.json - TypeScript 配置**
```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "es6"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],           // 路径别名配置
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts"
  ],
  "exclude": ["node_modules"]
}
```

#### 2.4 第一个 Next.js 应用

**创建首页组件**
```typescript
// src/app/page.tsx
export default function HomePage() {
  return (
    <main className="container mx-auto px-4 py-8">
      <h1 className="text-4xl font-bold text-center mb-8">
        欢迎来到 Next.js 学习之旅
      </h1>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div className="p-6 border rounded-lg shadow-sm">
          <h2 className="text-xl font-semibold mb-4">🚀 快速开始</h2>
          <p>Next.js 提供零配置的开发体验，让你专注于构建应用。</p>
        </div>
        <div className="p-6 border rounded-lg shadow-sm">
          <h2 className="text-xl font-semibold mb-4">⚡ 性能优化</h2>
          <p>自动代码分割、图片优化等功能，确保应用高性能运行。</p>
        </div>
        <div className="p-6 border rounded-lg shadow-sm">
          <h2 className="text-xl font-semibold mb-4">📱 全栈开发</h2>
          <p>前端和 API 路由一体化开发，构建完整的 Web 应用。</p>
        </div>
      </div>
    </main>
  )
}
```

**配置根布局**
```typescript
// src/app/layout.tsx
import './globals.css'
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: 'Next.js 学习应用',
  description: '使用 Next.js 构建的现代 Web 应用',
  keywords: 'Next.js, React, TypeScript, Web开发',
  authors: [{ name: '你的名字' }],
  openGraph: {
    title: 'Next.js 学习应用',
    description: '使用 Next.js 构建的现代 Web 应用',
    type: 'website',
  },
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="zh-CN">
      <body className={inter.className}>
        <header className="bg-white shadow-sm border-b">
          <nav className="container mx-auto px-4 py-4">
            <div className="flex justify-between items-center">
              <h1 className="text-xl font-bold">Next.js 应用</h1>
              <div className="space-x-4">
                <a href="/" className="hover:text-blue-600">首页</a>
                <a href="/about" className="hover:text-blue-600">关于</a>
                <a href="/blog" className="hover:text-blue-600">博客</a>
              </div>
            </div>
          </nav>
        </header>
        
        <main className="min-h-screen">
          {children}
        </main>
        
        <footer className="bg-gray-50 border-t py-8">
          <div className="container mx-auto px-4 text-center text-gray-600">
            <p>&copy; 2025 Next.js 学习应用. 保留所有权利.</p>
          </div>
        </footer>
      </body>
    </html>
  )
}
```

**全局样式配置**
```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  html {
    scroll-behavior: smooth;
  }
  
  body {
    @apply text-gray-900 bg-white;
  }
}

@layer components {
  .btn {
    @apply px-4 py-2 rounded-md font-medium transition-colors;
  }
  
  .btn-primary {
    @apply bg-blue-600 text-white hover:bg-blue-700;
  }
  
  .btn-secondary {
    @apply bg-gray-200 text-gray-900 hover:bg-gray-300;
  }
}

@layer utilities {
  .text-gradient {
    @apply bg-gradient-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent;
  }
}
```

---

### 第3章：路由系统深入

#### 3.1 文件系统路由

**基本路由规则**

Next.js 使用文件系统作为路由的基础，每个文件自动成为一个路由：

```
app/
├── page.tsx                 # 匹配 / (首页)
├── about/
│   └── page.tsx            # 匹配 /about
├── blog/
│   ├── page.tsx            # 匹配 /blog
│   └── [slug]/
│       └── page.tsx        # 匹配 /blog/[任何值]
├── shop/
│   ├── page.tsx            # 匹配 /shop
│   ├── category/
│   │   └── page.tsx        # 匹配 /shop/category
│   └── product/
│       └── [id]/
│           └── page.tsx    # 匹配 /shop/product/[id]
└── dashboard/
    ├── layout.tsx          # 仅布局，不是路由
    ├── page.tsx            # 匹配 /dashboard
    ├── settings/
    │   └── page.tsx        # 匹配 /dashboard/settings
    └── analytics/
        └── page.tsx        # 匹配 /dashboard/analytics
```

**特殊文件说明**
- `page.tsx` - 定义路由的 UI，使该目录可公开访问
- `layout.tsx` - 为段及其子段定义共享 UI
- `template.tsx` - 类似布局但重新挂载
- `loading.tsx` - 为段及其子段定义加载 UI
- `error.tsx` - 为段及其子段定义错误 UI
- `not-found.tsx` - 为段及其子段定义 404 UI

#### 3.2 动态路由与参数获取

**单个动态段**
```typescript
// app/blog/[slug]/page.tsx
interface BlogPostProps {
  params: {
    slug: string
  }
  searchParams: {
    [key: string]: string | string[] | undefined
  }
}

export default function BlogPost({ params, searchParams }: BlogPostProps) {
  const { slug } = params
  
  return (
    <div>
      <h1>博客文章: {slug}</h1>
      <p>搜索参数: {JSON.stringify(searchParams)}</p>
    </div>
  )
}

// 访问 /blog/hello-world?category=tech
// params = { slug: "hello-world" }
// searchParams = { category: "tech" }
```

**捕获所有段**
```typescript
// app/shop/[...categories]/page.tsx
interface ShopProps {
  params: {
    categories: string[]
  }
}

export default function Shop({ params }: ShopProps) {
  const { categories } = params
  
  return (
    <div>
      <h1>商店分类</h1>
      <p>路径: {categories.join(' / ')}</p>
    </div>
  )
}

// 访问 /shop/clothing/mens/shirts
// params = { categories: ["clothing", "mens", "shirts"] }
```

**可选捕获所有段**
```typescript
// app/docs/[[...slug]]/page.tsx
interface DocsProps {
  params: {
    slug?: string[]
  }
}

export default function Docs({ params }: DocsProps) {
  const { slug } = params
  
  if (!slug) {
    return <div>文档首页</div>
  }
  
  return (
    <div>
      <h1>文档: {slug.join(' / ')}</h1>
    </div>
  )
}

// 匹配:
// /docs → params = {}
// /docs/getting-started → params = { slug: ["getting-started"] }
// /docs/api/routes → params = { slug: ["api", "routes"] }
```

#### 3.3 路由组与并行路由

**路由组 (不影响 URL 结构)**
```
app/
├── (marketing)/             # 路由组
│   ├── about/
│   │   └── page.tsx        # /about
│   ├── contact/
│   │   └── page.tsx        # /contact
│   └── layout.tsx          # 营销页面布局
├── (shop)/                 # 另一个路由组
│   ├── products/
│   │   └── page.tsx        # /products
│   ├── cart/
│   │   └── page.tsx        # /cart
│   └── layout.tsx          # 商店页面布局
└── page.tsx                # /
```

```typescript
// app/(marketing)/layout.tsx
export default function MarketingLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <div className="marketing-layout">
      <nav className="marketing-nav">
        {/* 营销页面导航 */}
      </nav>
      {children}
    </div>
  )
}
```

**并行路由 (同时渲染多个页面)**
```
app/
└── dashboard/
    ├── @analytics/         # 命名插槽
    │   ├── page.tsx
    │   └── loading.tsx
    ├── @team/              # 另一个命名插槽
    │   ├── page.tsx
    │   └── error.tsx
    ├── layout.tsx
    └── page.tsx
```

```typescript
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
  analytics,    // @analytics 插槽
  team,        // @team 插槽
}: {
  children: React.ReactNode
  analytics: React.ReactNode
  team: React.ReactNode
}) {
  return (
    <div className="dashboard-layout">
      <div className="main-content">{children}</div>
      <div className="sidebar">
        <div className="analytics-section">{analytics}</div>
        <div className="team-section">{team}</div>
      </div>
    </div>
  )
}
```

#### 3.4 路由导航与拦截

**Link 组件导航**
```typescript
// components/Navigation.tsx
import Link from 'next/link'
import { usePathname } from 'next/navigation'

export default function Navigation() {
  const pathname = usePathname()
  
  const navLinks = [
    { href: '/', label: '首页' },
    { href: '/about', label: '关于我们' },
    { href: '/blog', label: '博客' },
    { href: '/contact', label: '联系我们' },
  ]
  
  return (
    <nav className="flex space-x-4">
      {navLinks.map((link) => (
        <Link
          key={link.href}
          href={link.href}
          className={`px-3 py-2 rounded-md text-sm font-medium transition-colors ${
            pathname === link.href
              ? 'bg-blue-600 text-white'
              : 'text-gray-700 hover:bg-gray-100'
          }`}
          prefetch={true}  // 预加载页面
        >
          {link.label}
        </Link>
      ))}
    </nav>
  )
}
```

**编程式导航**
```typescript
// components/NavigationButton.tsx
'use client'
import { useRouter } from 'next/navigation'
import { useState } from 'react'

export default function NavigationButton() {
  const router = useRouter()
  const [loading, setLoading] = useState(false)
  
  const handleNavigation = async (path: string) => {
    setLoading(true)
    
    try {
      // 可以在导航前执行异步操作
      await new Promise(resolve => setTimeout(resolve, 1000))
      
      router.push(path)           // 导航到新页面
      // router.replace(path)     // 替换当前页面 (不添加到历史记录)
      // router.back()            // 返回上一页
      // router.forward()         // 前进到下一页
      // router.refresh()         // 刷新当前页面
    } finally {
      setLoading(false)
    }
  }
  
  return (
    <div className="space-x-2">
      <button
        onClick={() => handleNavigation('/dashboard')}
        disabled={loading}
        className="btn btn-primary"
      >
        {loading ? '跳转中...' : '前往控制台'}
      </button>
      
      <button
        onClick={() => router.back()}
        className="btn btn-secondary"
      >
        返回
      </button>
    </div>
  )
}
```

**路由拦截 (Intercepting Routes)**
```
app/
├── feed/
│   ├── page.tsx
│   └── (..)photo/          # 拦截 /photo 路由
│       └── [id]/
│           └── page.tsx
└── photo/
    └── [id]/
        └── page.tsx
```

```typescript
// app/feed/(..)photo/[id]/page.tsx - 拦截路由
import Modal from '@/components/Modal'

interface InterceptedPhotoProps {
  params: { id: string }
}

export default function InterceptedPhoto({ params }: InterceptedPhotoProps) {
  return (
    <Modal>
      <div className="photo-modal">
        <h2>照片 {params.id} (模态窗口)</h2>
        {/* 照片内容 */}
      </div>
    </Modal>
  )
}

// app/photo/[id]/page.tsx - 常规路由  
interface PhotoProps {
  params: { id: string }
}

export default function Photo({ params }: PhotoProps) {
  return (
    <div className="photo-page">
      <h1>照片 {params.id}</h1>
      {/* 完整照片页面 */}
    </div>
  )
}
```

**拦截符号说明**
- `(.)` - 匹配同级段
- `(..)` - 匹配上一级段  
- `(..)(..)` - 匹配上两级段
- `(...)` - 匹配根 app 目录

---

### 第4章：页面与组件开发

#### 4.1 页面组件编写

**基础页面组件**
```typescript
// app/about/page.tsx
import type { Metadata } from 'next'

// 页面元数据
export const metadata: Metadata = {
  title: '关于我们 - Next.js 学习应用',
  description: '了解我们的团队和使命',
  openGraph: {
    title: '关于我们',
    description: '了解我们的团队和使命',
  },
}

// 页面组件
export default function AboutPage() {
  return (
    <div className="container mx-auto px-4 py-8">
      <div className="max-w-4xl mx-auto">
        <h1 className="text-4xl font-bold text-center mb-8">关于我们</h1>
        
        <div className="prose lg:prose-xl mx-auto">
          <p className="text-lg text-gray-600 mb-6">
            我们是一个专注于现代 Web 开发技术的团队，致力于分享 Next.js 等前沿技术的学习心得。
          </p>
          
          <h2>我们的使命</h2>
          <p>
            通过高质量的教程和实践项目，帮助开发者掌握 Next.js 的核心概念和最佳实践。
          </p>
          
          <h2>技术栈</h2>
          <ul>
            <li>Next.js 14+ (App Router)</li>
            <li>React 18+ (Server Components)</li>
            <li>TypeScript</li>
            <li>Tailwind CSS</li>
            <li>Vercel</li>
          </ul>
        </div>
      </div>
    </div>
  )
}
```

**带数据获取的页面**
```typescript
// app/blog/page.tsx
import Link from 'next/link'
import type { Metadata } from 'next'

// 类型定义
interface BlogPost {
  id: number
  title: string
  excerpt: string
  slug: string
  publishedAt: string
  author: {
    name: string
    avatar: string
  }
}

// 获取博客数据
async function getBlogPosts(): Promise<BlogPost[]> {
  const res = await fetch('https://api.example.com/posts', {
    next: { revalidate: 3600 } // 1小时后重新验证
  })
  
  if (!res.ok) {
    throw new Error('获取博客文章失败')
  }
  
  return res.json()
}

// 页面元数据
export const metadata: Metadata = {
  title: '博客 - Next.js 学习应用',
  description: '最新的 Next.js 技术文章和教程',
}

// 页面组件
export default async function BlogPage() {
  const posts = await getBlogPosts()
  
  return (
    <div className="container mx-auto px-4 py-8">
      <h1 className="text-4xl font-bold text-center mb-12">技术博客</h1>
      
      <div className="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
        {posts.map((post) => (
          <article key={post.id} className="border rounded-lg p-6 hover:shadow-lg transition-shadow">
            <h2 className="text-xl font-semibold mb-3">
              <Link 
                href={`/blog/${post.slug}`}
                className="hover:text-blue-600 transition-colors"
              >
                {post.title}
              </Link>
            </h2>
            
            <p className="text-gray-600 mb-4">{post.excerpt}</p>
            
            <div className="flex items-center justify-between text-sm text-gray-500">
              <div className="flex items-center space-x-2">
                <img
                  src={post.author.avatar}
                  alt={post.author.name}
                  className="w-6 h-6 rounded-full"
                />
                <span>{post.author.name}</span>
              </div>
              <time>{new Date(post.publishedAt).toLocaleDateString('zh-CN')}</time>
            </div>
          </article>
        ))}
      </div>
    </div>
  )
}
```

---

## Next.js 简介

### 什么是 Next.js？
- **React 生产级框架**：基于 React 的全栈框架
- **零配置**：开箱即用，无需复杂配置
- **性能优化**：自动代码分割、图片优化、字体优化
- **多种渲染模式**：SSR、SSG、ISR、CSR

### 核心特性
- ✅ 服务端渲染 (SSR)
- ✅ 静态站点生成 (SSG)
- ✅ 增量静态再生 (ISR)
- ✅ 文件系统路由
- ✅ API 路由
- ✅ 自动代码分割
- ✅ 内置 CSS 和 Sass 支持
- ✅ 图片优化
- ✅ TypeScript 支持

---

## 环境配置

### 系统要求
- Node.js 18.17 或更高版本
- macOS、Windows 或 Linux

### 创建项目
```bash
# 使用 create-next-app 创建项目
npx create-next-app@latest my-app

# 选择配置选项
✔ Would you like to use TypeScript? Yes
✔ Would you like to use ESLint? Yes
✔ Would you like to use Tailwind CSS? Yes
✔ Would you like to use `src/` directory? Yes
✔ Would you like to use App Router? Yes
✔ Would you like to customize the default import alias (@/*)? Yes

# 进入项目目录
cd my-app

# 启动开发服务器
npm run dev
```

### 手动创建项目
```bash
# 创建项目目录
mkdir my-nextjs-app
cd my-nextjs-app

# 初始化 package.json
npm init -y

# 安装依赖
npm install next@latest react@latest react-dom@latest

# 安装开发依赖
npm install --save-dev typescript @types/react @types/node
```

---

## 项目结构

### App Router 结构 (推荐)
```
my-nextjs-app/
├── public/                 # 静态资源
│   ├── images/
│   └── favicon.ico
├── src/
│   └── app/               # App Router 目录
│       ├── globals.css    # 全局样式
│       ├── layout.tsx     # 根布局
│       ├── page.tsx       # 首页
│       ├── loading.tsx    # 加载组件
│       ├── error.tsx      # 错误组件
│       ├── not-found.tsx  # 404 页面
│       └── about/         # 子路由
│           └── page.tsx
├── components/            # 可复用组件
├── lib/                   # 工具函数
├── types/                 # TypeScript 类型定义
├── next.config.js         # Next.js 配置
├── package.json
└── tsconfig.json
```

### Pages Router 结构 (传统)
```
my-nextjs-app/
├── public/
├── pages/                 # 页面路由
│   ├── _app.tsx          # 应用入口
│   ├── _document.tsx     # 文档结构
│   ├── index.tsx         # 首页
│   └── api/              # API 路由
│       └── hello.ts
├── components/
├── styles/
└── next.config.js
```

---

## 路由系统

### App Router (Next.js 13+)

#### 基本路由
```
app/
├── page.tsx                 # 匹配 /
├── about/page.tsx          # 匹配 /about
├── blog/
│   ├── page.tsx            # 匹配 /blog
│   └── [slug]/page.tsx     # 匹配 /blog/hello-world
└── dashboard/
    ├── page.tsx            # 匹配 /dashboard
    └── settings/page.tsx   # 匹配 /dashboard/settings
```

#### 动态路由
```typescript
// app/blog/[slug]/page.tsx
export default function BlogPost({ params }: { params: { slug: string } }) {
  return <h1>博客文章: {params.slug}</h1>
}

// app/shop/[...slug]/page.tsx - 捕获所有路由
export default function Shop({ params }: { params: { slug: string[] } }) {
  return <h1>商店: {params.slug.join('/')}</h1>
}

// app/shop/[[...slug]]/page.tsx - 可选捕获所有路由
```

#### 路由组和并行路由
```
app/
├── (marketing)/           # 路由组 - 不影响 URL
│   ├── about/page.tsx
│   └── contact/page.tsx
└── dashboard/
    ├── @analytics/        # 并行路由
    │   └── page.tsx
    ├── @team/
    │   └── page.tsx
    └── layout.tsx
```

#### 拦截路由
```
app/
├── feed/
│   ├── page.tsx
│   └── (..)photo/         # 拦截 /photo 路由
│       └── [id]/page.tsx
└── photo/
    └── [id]/page.tsx
```

### 路由导航

#### Link 组件
```typescript
import Link from 'next/link'

export default function Navigation() {
  return (
    <nav>
      <Link href="/">首页</Link>
      <Link href="/about">关于</Link>
      <Link href="/blog/hello-world">博客</Link>
      
      {/* 预加载 */}
      <Link href="/dashboard" prefetch={true}>
        控制台
      </Link>
      
      {/* 外部链接 */}
      <Link href="https://example.com" target="_blank">
        外部链接
      </Link>
    </nav>
  )
}
```

#### useRouter Hook
```typescript
'use client'
import { useRouter } from 'next/navigation'

export default function Button() {
  const router = useRouter()
  
  return (
    <button 
      onClick={() => {
        router.push('/dashboard')     // 导航
        router.replace('/dashboard')  // 替换
        router.back()                 // 后退
        router.forward()              // 前进
        router.refresh()              // 刷新
      }}
    >
      导航
    </button>
  )
}
```

---

## 页面和组件

### 页面组件
```typescript
// app/page.tsx - 首页
export default function HomePage() {
  return (
    <main>
      <h1>欢迎来到 Next.js</h1>
      <p>这是首页内容</p>
    </main>
  )
}
```

### 布局组件
```typescript
// app/layout.tsx - 根布局
import './globals.css'

export const metadata = {
  title: 'Next.js App',
  description: 'Generated by create next app',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="zh">
      <body>
        <header>
          <nav>导航栏</nav>
        </header>
        <main>{children}</main>
        <footer>页脚</footer>
      </body>
    </html>
  )
}
```

### 嵌套布局
```typescript
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <div className="dashboard">
      <aside>侧边栏</aside>
      <main>{children}</main>
    </div>
  )
}
```

### 特殊文件

#### 加载组件
```typescript
// app/loading.tsx
export default function Loading() {
  return <div>加载中...</div>
}

// app/dashboard/loading.tsx - 仅对 dashboard 路由生效
export default function DashboardLoading() {
  return <div>加载控制台...</div>
}
```

#### 错误处理
```typescript
// app/error.tsx
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div>
      <h2>出错了！</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>重试</button>
    </div>
  )
}
```

#### 404 页面
```typescript
// app/not-found.tsx
import Link from 'next/link'

export default function NotFound() {
  return (
    <div>
      <h2>页面未找到</h2>
      <p>抱歉，我们找不到您要访问的页面。</p>
      <Link href="/">返回首页</Link>
    </div>
  )
}
```

---

## 样式处理

### CSS Modules
```typescript
// components/Button.module.css
.button {
  background: blue;
  color: white;
  padding: 10px;
}

.button:hover {
  background: darkblue;
}
```

```typescript
// components/Button.tsx
import styles from './Button.module.css'

export default function Button({ children }: { children: React.ReactNode }) {
  return (
    <button className={styles.button}>
      {children}
    </button>
  )
}
```

### 全局样式
```css
/* app/globals.css */
html,
body {
  padding: 0;
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto;
}

* {
  box-sizing: border-box;
}
```

### Tailwind CSS
```bash
# 安装 Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

```css
/* app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Styled Components
```bash
npm install styled-components
npm install -D @types/styled-components
```

```typescript
// components/StyledButton.tsx
'use client'
import styled from 'styled-components'

const Button = styled.button`
  background: ${props => props.primary ? 'blue' : 'white'};
  color: ${props => props.primary ? 'white' : 'blue'};
  padding: 10px 20px;
  border: 2px solid blue;
  border-radius: 4px;
  cursor: pointer;
  
  &:hover {
    background: ${props => props.primary ? 'darkblue' : 'lightblue'};
  }
`

export default function StyledButton({ primary, children }) {
  return <Button primary={primary}>{children}</Button>
}
```

---

## API 路由

### 创建 API 路由
```typescript
// app/api/hello/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(request: NextRequest) {
  return NextResponse.json({ message: 'Hello World' })
}

export async function POST(request: NextRequest) {
  const body = await request.json()
  
  return NextResponse.json({ 
    message: 'Data received',
    data: body 
  })
}
```

### 动态 API 路由
```typescript
// app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const id = params.id
  
  // 模拟获取用户数据
  const user = { id, name: '用户' + id }
  
  return NextResponse.json(user)
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const id = params.id
  
  // 模拟删除用户
  return NextResponse.json({ message: `用户 ${id} 已删除` })
}
```

### 处理表单数据
```typescript
// app/api/contact/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function POST(request: NextRequest) {
  const formData = await request.formData()
  
  const name = formData.get('name') as string
  const email = formData.get('email') as string
  const message = formData.get('message') as string
  
  // 处理表单数据
  console.log({ name, email, message })
  
  return NextResponse.json({ success: true })
}
```

### 中间件
```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // 检查认证
  const token = request.cookies.get('token')
  
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: ['/dashboard/:path*', '/admin/:path*']
}
```

---

## 数据获取

### 服务端数据获取

#### async/await 组件
```typescript
// app/posts/page.tsx
async function getPosts() {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts', {
    next: { revalidate: 3600 } // 缓存 1 小时
  })
  
  if (!res.ok) {
    throw new Error('Failed to fetch posts')
  }
  
  return res.json()
}

export default async function PostsPage() {
  const posts = await getPosts()
  
  return (
    <div>
      <h1>文章列表</h1>
      {posts.map(post => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <p>{post.body}</p>
        </article>
      ))}
    </div>
  )
}
```

#### 并行数据获取
```typescript
// app/dashboard/page.tsx
async function getUser() {
  const res = await fetch('https://api.example.com/user')
  return res.json()
}

async function getPosts() {
  const res = await fetch('https://api.example.com/posts')
  return res.json()
}

export default async function Dashboard() {
  // 并行获取数据
  const [user, posts] = await Promise.all([
    getUser(),
    getPosts()
  ])
  
  return (
    <div>
      <h1>欢迎, {user.name}</h1>
      <div>
        {posts.map(post => (
          <div key={post.id}>{post.title}</div>
        ))}
      </div>
    </div>
  )
}
```

### 客户端数据获取

#### 使用 useEffect
```typescript
'use client'
import { useState, useEffect } from 'react'

export default function ClientComponent() {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  
  useEffect(() => {
    fetch('/api/data')
      .then(res => res.json())
      .then(data => {
        setData(data)
        setLoading(false)
      })
  }, [])
  
  if (loading) return <div>加载中...</div>
  
  return <div>{JSON.stringify(data)}</div>
}
```

#### 使用 SWR
```bash
npm install swr
```

```typescript
'use client'
import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then(res => res.json())

export default function Profile() {
  const { data, error, isLoading } = useSWR('/api/user', fetcher)
  
  if (error) return <div>加载失败</div>
  if (isLoading) return <div>加载中...</div>
  
  return <div>你好 {data.name}!</div>
}
```

### 数据缓存和重新验证

#### 缓存配置
```typescript
// 强制缓存
fetch('https://api.example.com/data', { cache: 'force-cache' })

// 不缓存
fetch('https://api.example.com/data', { cache: 'no-store' })

// 定时重新验证
fetch('https://api.example.com/data', { 
  next: { revalidate: 60 } // 60 秒后重新验证
})

// 根据标签重新验证
fetch('https://api.example.com/data', { 
  next: { tags: ['posts'] }
})
```

#### 手动重新验证
```typescript
import { revalidateTag, revalidatePath } from 'next/cache'

// 重新验证特定标签
revalidateTag('posts')

// 重新验证特定路径
revalidatePath('/posts')
```

---

## 图片优化

### Image 组件
```typescript
import Image from 'next/image'

export default function MyComponent() {
  return (
    <div>
      {/* 本地图片 */}
      <Image
        src="/images/hero.jpg"
        alt="Hero image"
        width={800}
        height={400}
        priority // 优先加载
      />
      
      {/* 远程图片 */}
      <Image
        src="https://example.com/image.jpg"
        alt="Remote image"
        width={400}
        height={300}
        placeholder="blur"
        blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAYEBQYFBAYGBQYHBwYIChAKCgkJChQODwwQFxQYGBcUFhYaHSUfGhsjHBYWICwgIyYnKSopGR8tMC0oMCUoKSj/2wBDAQcHBwoIChMKChMoGhYaKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCj/wAARCAABAAEDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAhEAACAQMDBQAAAAAAAAAAAAABAgMABAUGIWGRkqGx0f/EABUBAQEAAAAAAAAAAAAAAAAAAAMF/8QAGhEAAgIDAAAAAAAAAAAAAAAAAAECEgMRkf/aAAwDAQACEQMRAD8AltJagyeH0AthI5xdrLcNM91BF5pX2HaH9bcfaSXWGaRmknyJckliyjqTzSlT54b6bk+h0R+H2q7wP1t2MzK+W2uDblXdOMHr8vqnJJ3dYF9LsYXzHxKFHcwJEfSlSgA+VKlAB8qVKAD5UqUAHypUoAPlSpQA/9k="
      />
      
      {/* 响应式图片 */}
      <Image
        src="/images/responsive.jpg"
        alt="Responsive image"
        fill
        style={{ objectFit: 'cover' }}
      />
      
      {/* 懒加载 */}
      <Image
        src="/images/lazy.jpg"
        alt="Lazy loaded image"
        width={300}
        height={200}
        loading="lazy"
      />
    </div>
  )
}
```

### 配置远程图片域名
```javascript
// next.config.js
module.exports = {
  images: {
    domains: ['example.com', 'cdn.example.com'],
    // 或使用 remotePatterns (推荐)
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'example.com',
        port: '',
        pathname: '/images/**',
      },
    ],
  },
}
```

---

## 性能优化

### 代码分割
```typescript
// 动态导入组件
import dynamic from 'next/dynamic'

const DynamicComponent = dynamic(() => import('../components/Heavy'), {
  loading: () => <p>加载中...</p>,
  ssr: false // 仅客户端渲染
})

export default function Page() {
  return <DynamicComponent />
}
```

### 字体优化
```typescript
// app/layout.tsx
import { Inter, Roboto_Mono } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
})

const robotoMono = Roboto_Mono({
  subsets: ['latin'],
  display: 'swap',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  )
}
```

### Bundle 分析
```bash
# 安装 bundle analyzer
npm install --save-dev @next/bundle-analyzer

# 分析 bundle
ANALYZE=true npm run build
```

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({
  // Next.js 配置
})
```

---

## 部署

### Vercel 部署
```bash
# 安装 Vercel CLI
npm install -g vercel

# 登录 Vercel
vercel login

# 部署项目
vercel

# 生产部署
vercel --prod
```

### 静态导出
```javascript
// next.config.js
module.exports = {
  output: 'export',
  distDir: 'dist',
  images: {
    unoptimized: true
  }
}
```

```bash
# 构建并导出
npm run build

# 生成的静态文件在 out 目录
```

### Docker 部署
```dockerfile
# Dockerfile
FROM node:18-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production

FROM node:18-alpine AS builder
WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules
RUN npm run build

FROM node:18-alpine AS runner
WORKDIR /app
ENV NODE_ENV production

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

USER nextjs
EXPOSE 3000
ENV PORT 3000

CMD ["npm", "start"]
```

---

## 常用命令

### 开发命令
```bash
# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器
npm run start

# 代码检查
npm run lint

# 类型检查
npx tsc --noEmit
```

### 生成命令
```bash
# 创建新页面
mkdir app/new-page
touch app/new-page/page.tsx

# 创建新 API 路由
mkdir app/api/new-route
touch app/api/new-route/route.ts
```

---

## 最佳实践

### 1. 项目组织
- 使用 `src/` 目录组织代码
- 创建 `components/`、`lib/`、`types/` 目录
- 按功能模块组织组件

### 2. 性能优化
- 使用 `Image` 组件优化图片
- 合理使用动态导入
- 避免不必要的客户端 JavaScript

### 3. SEO 优化
```typescript
// app/page.tsx
export const metadata = {
  title: '页面标题',
  description: '页面描述',
  keywords: '关键词1, 关键词2',
  openGraph: {
    title: '社交媒体标题',
    description: '社交媒体描述',
    images: ['/images/og-image.jpg'],
  },
}
```

### 4. 错误处理
- 使用 `error.tsx` 处理错误
- 实现全局错误边界
- 提供有意义的错误信息

### 5. 类型安全
- 使用 TypeScript
- 定义明确的接口和类型
- 利用 Next.js 的类型定义

### 6. 测试
```bash
# 安装测试依赖
npm install --save-dev jest @testing-library/react @testing-library/jest-dom

# 配置 Jest
# jest.config.js
const nextJest = require('next/jest')

const createJestConfig = nextJest({
  dir: './',
})

const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  testEnvironment: 'jest-environment-jsdom',
}

module.exports = createJestConfig(customJestConfig)
```

### 7. 环境变量
```bash
# .env.local
DATABASE_URL=your_database_url
API_KEY=your_api_key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

```typescript
// 使用环境变量
const apiKey = process.env.API_KEY // 服务端
const siteUrl = process.env.NEXT_PUBLIC_SITE_URL // 客户端和服务端
```

---

## 总结

Next.js 是一个功能强大的 React 框架，提供了：

1. **零配置开发体验**
2. **多种渲染模式** (SSR, SSG, ISR)
3. **优秀的性能** (自动优化)
4. **完整的工具链** (路由、API、部署)
5. **良好的开发者体验** (热重载、错误处理)

通过掌握这些核心概念和最佳实践，你可以构建高性能、可维护的现代 Web 应用程序。

---

## 📝 学习检查清单

### 阶段一完成标准 (基础入门)
- [ ] 能够创建 Next.js 项目
- [ ] 理解 App Router 和 Pages Router 的区别  
- [ ] 掌握项目目录结构
- [ ] 能够配置开发环境和工具

### 阶段二完成标准 (核心功能)
- [ ] 熟练使用文件系统路由
- [ ] 掌握动态路由和参数获取
- [ ] 能够创建布局和特殊文件
- [ ] 理解路由导航机制
- [ ] 掌握各种样式解决方案

### 阶段三完成标准 (数据处理)
- [ ] 掌握不同的数据获取策略 (SSR/SSG/ISR)
- [ ] 能够创建和使用 API 路由
- [ ] 理解缓存和重新验证机制
- [ ] 熟练处理错误和加载状态

### 阶段四完成标准 (优化与部署)
- [ ] 掌握图片和性能优化技术
- [ ] 能够分析和优化构建产物
- [ ] 熟练部署到不同平台
- [ ] 理解生产环境配置

### 阶段五完成标准 (进阶应用)
- [ ] 掌握高级特性和最佳实践
- [ ] 能够编写测试和维护代码
- [ ] 理解安全和监控概念
- [ ] 具备解决复杂问题的能力

---

## 🎯 学习建议

### 学习方法
1. **循序渐进**：按照大纲顺序学习，不要跳跃式学习
2. **实践为主**：每学完一个概念立即动手实践
3. **建立项目**：学习过程中逐步构建一个完整项目
4. **记录笔记**：记录学习过程中的问题和解决方案
5. **社区交流**：积极参与 Next.js 社区讨论

### 推荐学习资源
- **官方文档**：https://nextjs.org/docs
- **官方教程**：https://nextjs.org/learn
- **GitHub 示例**：https://github.com/vercel/next.js/tree/canary/examples
- **Vercel 博客**：https://vercel.com/blog
- **Next.js 社区**：https://github.com/vercel/next.js/discussions

### 实践项目建议
1. **个人博客**：练习 SSG 和 Markdown 处理
2. **电商网站**：练习 API 路由和数据获取
3. **控制台应用**：练习认证和权限管理
4. **社交媒体应用**：练习实时功能和优化

---

## 🔧 常用命令速查

### 项目创建
```bash
# 创建新项目
npx create-next-app@latest my-app

# 使用特定模板
npx create-next-app@latest my-app --example with-tailwindcss
```

### 开发命令
```bash
# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器  
npm run start

# 代码检查
npm run lint

# 类型检查
npx tsc --noEmit
```

### 部署命令
```bash
# Vercel 部署
npx vercel

# 静态导出
npm run build && npm run export

# Docker 构建
docker build -t my-nextjs-app .
```

---

## 🐛 常见问题解决

### 1. 路由问题
**问题**：页面404，但文件存在
**解决**：检查文件名是否为 `page.tsx`，检查目录结构

### 2. 样式问题
**问题**：Tailwind CSS 样式不生效
**解决**：检查 `tailwind.config.js` 中的 `content` 配置

### 3. 数据获取问题
**问题**：服务端组件中无法使用 hooks
**解决**：在组件顶部添加 `'use client'` 指令

### 4. 构建问题
**问题**：构建时出现类型错误
**解决**：运行 `npx tsc --noEmit` 检查类型问题

### 5. 部署问题
**问题**：Vercel 部署失败
**解决**：检查环境变量配置，查看构建日志

---

*最后更新时间：2025年8月6日*
*学习进度追踪：请在学习过程中及时更新完成状态*