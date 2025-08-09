# shadcn/ui 完整学习笔记

## 目录
1. [基础概念与定位](#1-基础概念与定位)
2. [预备知识](#2-预备知识)  
3. [初始化与环境搭建](#3-初始化与环境搭建)
4. [项目结构约定](#4-项目结构约定)
5. [设计 Tokens 与主题](#5-设计-tokens-与主题)
6. [组件模式与实现细节](#6-组件模式与实现细节)
7. [Variants 与样式系统](#7-variants-与样式系统)
8. [深度定制与维护](#8-深度定制与维护)
9. [Dark Mode 与外观切换](#9-dark-mode-与外观切换)
10. [表单体系](#10-表单体系)
11. [状态与数据交互](#11-状态与数据交互)
12. [动画与交互体验](#12-动画与交互体验)
13. [无障碍（A11y）](#13-无障碍a11y)
14. [性能与优化](#14-性能与优化)
15. [测试策略](#15-测试策略)
16. [文档与可视化](#16-文档与可视化)
17. [国际化（i18n）](#17-国际化i18n)
18. [常见业务模式示例](#18-常见业务模式示例)
19. [迁移与协作](#19-迁移与协作)
20. [常见坑与排查](#20-常见坑与排查)
21. [学习与资源维护](#21-学习与资源维护)

---

## 1. 基础概念与定位

### 1.1 什么是 shadcn/ui
shadcn/ui 是一个**可复制粘贴的组件集合**，而不是传统的 npm 包。它基于：
- **Radix UI primitives**：提供无样式的可访问组件基础
- **Tailwind CSS**：原子化 CSS 框架
- **class-variance-authority (cva)**：类型安全的样式变体管理

### 1.2 与传统组件库的区别

| 特性 | shadcn/ui | MUI/AntD/Chakra |
|------|-----------|-----------------|
| 分发方式 | 复制粘贴代码 | npm 包 |
| 定制程度 | 100% 可修改 | 受限于 API |
| 包大小 | 只包含使用的组件 | 完整库 |
| 版本管理 | 自己维护 | 跟随库版本 |
| 设计一致性 | 高度可控 | 依赖库设计 |
| 学习成本 | 需要理解底层实现 | 仅需 API |

### 1.3 核心优势
```
✅ 完全控制：源码在你的项目中，可随意修改
✅ 零依赖冲突：不会与其他 UI 库冲突
✅ 按需使用：只复制需要的组件
✅ 设计一致：基于统一的设计 token
✅ 现代化：TypeScript + React 18 + 最新标准
✅ 可访问性：基于 Radix UI，天然支持 A11y
```

### 1.4 适用场景
- ✅ **新项目**：从零开始的项目
- ✅ **设计系统**：需要构建自己的设计系统
- ✅ **高定制需求**：需要深度定制组件样式和行为
- ✅ **现代技术栈**：React 18+ + TypeScript + Tailwind
- ⚠️ **快速原型**：可能过于重量级
- ❌ **传统项目**：不使用 Tailwind 的项目

---

## 2. 预备知识

### 2.1 必备技能

#### TypeScript 核心概念
```typescript
// 基础类型和接口
interface ButtonProps {
  variant?: 'default' | 'destructive' | 'outline'
  size?: 'default' | 'sm' | 'lg'
  asChild?: boolean
  children: React.ReactNode
}

// 泛型组件
interface SelectProps<T> {
  value?: T
  onValueChange?: (value: T) => void
  options: Array<{ label: string; value: T }>
}

// 条件类型和工具类型
type RequiredKeys<T> = {
  [K in keyof T]-?: {} extends Pick<T, K> ? never : K
}[keyof T]
```

#### React 现代模式
```tsx
// Server Components (RSC)
// app/dashboard/page.tsx
async function DashboardPage() {
  const data = await fetchDashboardData()
  return <DashboardView data={data} />
}

// Client Components
// components/interactive-chart.tsx
'use client'
import { useState } from 'react'

export function InteractiveChart({ data }: { data: any[] }) {
  const [filter, setFilter] = useState('')
  // 客户端交互逻辑
}

// Composition 模式
function Dialog({ children, ...props }: DialogProps) {
  return (
    <DialogPrimitive.Root {...props}>
      {children}
    </DialogPrimitive.Root>
  )
}
```

#### Tailwind CSS 熟练度
```css
/* 布局系统 */
.container { @apply mx-auto max-w-7xl px-4 sm:px-6 lg:px-8; }

/* 响应式设计 */
.responsive-grid { 
  @apply grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6; 
}

/* 主题变量 */
.btn-primary { 
  @apply bg-primary text-primary-foreground hover:bg-primary/90; 
}
```

### 2.2 推荐掌握的库

#### Radix UI Primitives
```tsx
import * as Dialog from '@radix-ui/react-dialog'

// 理解 Primitive 概念
function CustomDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger asChild>
        <button>Open Dialog</button>
      </Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Overlay />
        <Dialog.Content>
          <Dialog.Title>Title</Dialog.Title>
          <Dialog.Description>Description</Dialog.Description>
          <Dialog.Close />
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

#### class-variance-authority (cva)
```typescript
import { cva, type VariantProps } from 'class-variance-authority'

const buttonVariants = cva(
  // 基础类
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)

type ButtonProps = VariantProps<typeof buttonVariants>
```

---

## 3. 初始化与环境搭建

### 3.1 创建 Next.js 项目 (推荐)
```bash
# 创建 Next.js 项目 (App Router)
npx create-next-app@latest my-shadcn-app \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*"

cd my-shadcn-app
```

### 3.2 安装 shadcn/ui CLI
```bash
# 全局安装 (推荐)
npm install -g shadcn-ui@latest

# 或者使用 npx
npx shadcn-ui@latest init
```

### 3.3 初始化 shadcn/ui
```bash
# 初始化配置
npx shadcn-ui@latest init

# 交互式配置选项：
# ✔ Would you like to use TypeScript (recommended)? yes
# ✔ Which style would you like to use? Default
# ✔ Which color would you like to use as base color? Slate  
# ✔ Where is your global CSS file? app/globals.css
# ✔ Would you like to use CSS variables for colors? yes
# ✔ Where is your tailwind.config.js located? tailwind.config.js
# ✔ Configure the import alias for components? @/components
# ✔ Configure the import alias for utils? @/lib/utils
```

### 3.4 生成的核心文件

#### `components.json` (配置文件)
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.js",
    "css": "app/globals.css",
    "baseColor": "slate",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

#### `lib/utils.ts` (工具函数)
```typescript
import { type ClassValue, clsx } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

#### `tailwind.config.js` (扩展配置)
```javascript
const { fontFamily } = require("tailwindcss/defaultTheme")

/** @type {import('tailwindcss').Config} */
module.exports = {
  darkMode: ["class"],
  content: [
    './pages/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
    './app/**/*.{ts,tsx}',
    './src/**/*.{ts,tsx}',
  ],
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      fontFamily: {
        sans: ["var(--font-sans)", ...fontFamily.sans],
      },
      keyframes: {
        "accordion-down": {
          from: { height: 0 },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: 0 },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
}
```

### 3.5 添加组件
```bash
# 添加具体组件
npx shadcn-ui@latest add button
npx shadcn-ui@latest add input
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add form

# 一次性添加多个组件
npx shadcn-ui@latest add button input dialog form table

# 查看可用组件
npx shadcn-ui@latest add
```

---

## 4. 项目结构约定  

### 4.1 推荐的项目结构
```
src/
├── app/                    # Next.js App Router 页面
│   ├── globals.css        # 全局样式 + CSS 变量
│   ├── layout.tsx         # 根布局
│   └── page.tsx           # 首页
├── components/
│   ├── ui/                # shadcn/ui 基础组件 (不要修改)
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   ├── input.tsx
│   │   └── ...
│   ├── layout/            # 布局组件
│   │   ├── header.tsx
│   │   ├── sidebar.tsx
│   │   └── footer.tsx
│   ├── features/          # 功能组件
│   │   ├── auth/
│   │   ├── dashboard/
│   │   └── profile/
│   └── common/            # 通用组件
│       ├── loading.tsx
│       ├── error-boundary.tsx
│       └── ...
├── lib/
│   ├── utils.ts          # cn 函数 + 其他工具
│   ├── validations.ts    # Zod schemas
│   ├── api.ts            # API 客户端
│   └── constants.ts      # 常量定义
├── hooks/                # 自定义 Hooks
├── types/                # TypeScript 类型定义
└── styles/               # 额外样式文件
```

### 4.2 组件分层原则

#### Atomic Design 层级
```
1. ui/ (Atoms)           - 最基础的 UI 组件
2. common/ (Molecules)   - 组合型通用组件  
3. features/ (Organisms) - 功能特定组件
4. layout/ (Templates)   - 布局模板
5. app/ (Pages)          - 完整页面
```

#### 命名约定
```typescript
// 文件命名：kebab-case
button.tsx
dialog-content.tsx
form-field.tsx

// 组件命名：PascalCase
export function Button() {}
export function DialogContent() {}
export function FormField() {}

// Props 接口命名
interface ButtonProps {}
interface DialogContentProps {}
```

### 4.3 导入导出约定
```typescript
// components/ui/button.tsx
export { Button, buttonVariants }
export type { ButtonProps }

// components/ui/index.ts (可选的 barrel exports)
export { Button } from './button'
export { Dialog, DialogContent, DialogTitle } from './dialog'
export { Input } from './input'

// 使用时
import { Button, Dialog, DialogContent } from '@/components/ui'
// 或者直接导入
import { Button } from '@/components/ui/button'
```

---

## 5. 设计 Tokens 与主题

### 5.1 CSS 变量系统

#### globals.css 基础结构
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    /* 语义化颜色 tokens */
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;

    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;

    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;

    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;

    --secondary: 210 40% 96%;
    --secondary-foreground: 222.2 84% 4.9%;

    --muted: 210 40% 96%;
    --muted-foreground: 215.4 16.3% 46.9%;

    --accent: 210 40% 96%;
    --accent-foreground: 222.2 84% 4.9%;

    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;

    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;

    /* 几何 tokens */
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;

    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;

    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;

    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;

    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;

    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;

    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;

    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;

    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
}
```

### 5.2 主题色彩系统

#### HSL 颜色优势
```css
/* 使用 HSL 便于调整透明度和亮度 */
.primary-button {
  background: hsl(var(--primary));           /* 100% 不透明 */
  border: hsl(var(--primary) / 0.5);        /* 50% 透明 */
}

.hover-state {
  background: hsl(var(--primary) / 0.9);    /* 90% 不透明 */
}
```

#### 自定义色彩主题
```typescript
// lib/themes.ts
export const themes = {
  default: {
    light: {
      primary: "222.2 47.4% 11.2%",
      secondary: "210 40% 96%",
      // ...
    },
    dark: {
      primary: "210 40% 98%",
      secondary: "217.2 32.6% 17.5%",
      // ...
    }
  },
  
  ocean: {
    light: {
      primary: "200 100% 40%",  // 深蓝
      secondary: "195 100% 95%", // 浅蓝
      // ...
    },
    dark: {
      primary: "200 100% 60%",
      secondary: "200 50% 10%",
      // ...
    }
  }
}

// 动态切换主题
export function setTheme(themeName: keyof typeof themes, mode: 'light' | 'dark') {
  const theme = themes[themeName][mode]
  const root = document.documentElement
  
  Object.entries(theme).forEach(([key, value]) => {
    root.style.setProperty(`--${key}`, value)
  })
}
```

### 5.3 响应式设计 Token
```css
/* 间距系统 */
:root {
  --spacing-xs: 0.25rem;    /* 4px */
  --spacing-sm: 0.5rem;     /* 8px */
  --spacing-md: 1rem;       /* 16px */
  --spacing-lg: 1.5rem;     /* 24px */
  --spacing-xl: 2rem;       /* 32px */
  --spacing-2xl: 3rem;      /* 48px */
  
  /* 字体大小 */
  --text-xs: 0.75rem;       /* 12px */
  --text-sm: 0.875rem;      /* 14px */
  --text-base: 1rem;        /* 16px */
  --text-lg: 1.125rem;      /* 18px */
  --text-xl: 1.25rem;       /* 20px */
  
  /* 断点特定的 radius */
  --radius-mobile: 0.375rem;  /* 6px */
  --radius-desktop: 0.5rem;   /* 8px */
}

@media (min-width: 768px) {
  :root {
    --radius: var(--radius-desktop);
  }
}
```

---

## 6. 组件模式与实现细节

### 6.1 Radix Primitives 基础

#### 理解 Primitive 概念
```tsx
// Radix 提供无样式的交互逻辑
import * as DialogPrimitive from '@radix-ui/react-dialog'

// shadcn/ui 在此基础上添加样式
const Dialog = DialogPrimitive.Root
const DialogTrigger = DialogPrimitive.Trigger

const DialogContent = React.forwardRef<
  React.ElementRef<typeof DialogPrimitive.Content>,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Content>
>(({ className, children, ...props }, ref) => (
  <DialogPrimitive.Portal>
    <DialogPrimitive.Overlay className="fixed inset-0 z-50 bg-background/80 backdrop-blur-sm" />
    <DialogPrimitive.Content
      ref={ref}
      className={cn(
        "fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border bg-background p-6 shadow-lg duration-200",
        className
      )}
      {...props}
    >
      {children}
      <DialogPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70">
        <X className="h-4 w-4" />
      </DialogPrimitive.Close>
    </DialogPrimitive.Content>
  </DialogPrimitive.Portal>
))
```

### 6.2 asChild 模式详解

#### Slot 模式的威力
```tsx
// 不使用 asChild - 创建额外的 DOM 节点
<Button>
  <Link href="/dashboard">Go to Dashboard</Link>
</Button>
// 结果: <button><a href="/dashboard">Go to Dashboard</a></button>

// 使用 asChild - 替换底层元素
<Button asChild>
  <Link href="/dashboard">Go to Dashboard</Link>
</Button>
// 结果: <a href="/dashboard" class="button-styles">Go to Dashboard</a>

// 实现原理
import { Slot } from '@radix-ui/react-slot'

interface ButtonProps {
  asChild?: boolean
  children: React.ReactNode
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ asChild = false, className, ...props }, ref) => {
    const Comp = asChild ? Slot : "button"
    return (
      <Comp
        className={cn(buttonVariants({ className }))}
        ref={ref}
        {...props}
      />
    )
  }
)
```

### 6.3 组合模式 (Compound Components)
```tsx
// Dialog 组合组件设计
function App() {
  return (
    <Dialog>
      <DialogTrigger asChild>
        <Button variant="outline">Edit Profile</Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-[425px]">
        <DialogHeader>
          <DialogTitle>Edit profile</DialogTitle>
          <DialogDescription>
            Make changes to your profile here.
          </DialogDescription>
        </DialogHeader>
        <div className="grid gap-4 py-4">
          <div className="grid grid-cols-4 items-center gap-4">
            <Label htmlFor="name" className="text-right">Name</Label>
            <Input id="name" defaultValue="Pedro Duarte" className="col-span-3" />
          </div>
        </div>
        <DialogFooter>
          <Button type="submit">Save changes</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

### 6.4 转发 Refs 和类型安全
```tsx
// 完整的组件类型定义示例
const Button = React.forwardRef<
  React.ElementRef<typeof buttonVariants>,  // ref 类型
  React.ComponentPropsWithoutRef<"button"> & // HTML 属性
  VariantProps<typeof buttonVariants> &     // variant 属性
  {
    asChild?: boolean
  }
>(({ className, variant, size, asChild = false, ...props }, ref) => {
  const Comp = asChild ? Slot : "button"
  return (
    <Comp
      className={cn(buttonVariants({ variant, size, className }))}
      ref={ref}
      {...props}
    />
  )
})
Button.displayName = "Button"

export { Button }
export type ButtonProps = React.ComponentProps<typeof Button>
```

---

## 7. Variants 与样式系统

### 7.1 cva 深度使用

#### 基础 Variants 定义
```typescript
import { cva, type VariantProps } from "class-variance-authority"

const buttonVariants = cva(
  // 基础样式 - 始终应用
  "inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent hover:text-accent-foreground",
        secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

#### 复合 Variants (compoundVariants)
```typescript
const alertVariants = cva(
  "relative w-full rounded-lg border p-4",
  {
    variants: {
      variant: {
        default: "bg-background text-foreground",
        destructive: "border-destructive/50 text-destructive dark:border-destructive",
      },
      size: {
        default: "p-4",
        sm: "p-3 text-sm",
        lg: "p-6 text-lg",
      }
    },
    compoundVariants: [
      // 特定组合的特殊样式
      {
        variant: "destructive",
        size: "lg",
        class: "border-2"  // 大号危险警告用粗边框
      }
    ],
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

### 7.2 高级样式合并策略

#### 智能类名合并
```typescript
import { cn } from "@/lib/utils"

// cn 函数内部使用 clsx + tailwind-merge
function Example() {
  // 自动处理冲突的 Tailwind 类
  return (
    <div 
      className={cn(
        "bg-red-500 p-4",    // 基础样式
        "bg-blue-500",       // 覆盖背景色
        "hover:bg-green-500" // 添加 hover 状态
      )}
      // 最终结果: "p-4 bg-blue-500 hover:bg-green-500"
    />
  )
}

// 条件样式应用
function ConditionalButton({ isLoading, variant }: ButtonProps) {
  return (
    <button
      className={cn(
        buttonVariants({ variant }),
        isLoading && "opacity-50 cursor-not-allowed",
        "focus:outline-none focus:ring-2"
      )}
    >
      {isLoading ? <Spinner /> : "Submit"}
    </button>
  )
}
```

#### 动态 Variants
```typescript
// 运行时动态变体
function createDynamicVariants(colors: Record<string, string>) {
  return cva("base-styles", {
    variants: {
      color: Object.fromEntries(
        Object.entries(colors).map(([key, value]) => [
          key,
          `bg-${value} text-${value}-foreground`
        ])
      )
    }
  })
}

// 使用 CSS variables 创建动态主题
const dynamicButtonVariants = cva(
  "px-4 py-2 rounded transition-colors",
  {
    variants: {
      theme: {
        primary: "bg-[hsl(var(--primary))] text-[hsl(var(--primary-foreground))]",
        custom: "bg-[var(--custom-bg)] text-[var(--custom-text)]"
      }
    }
  }
)
```

### 7.3 扩展现有组件

#### 安全的组件扩展
```typescript
// 创建扩展的 Button 变体，而不是修改原始组件
import { Button, buttonVariants } from "@/components/ui/button"

// 扩展变体
const extendedButtonVariants = cva("", {
  extends: buttonVariants,  // 继承原有变体
  variants: {
    variant: {
      // 保留原有变体...
      gradient: "bg-gradient-to-r from-purple-500 to-blue-500 text-white",
      neon: "bg-black border-2 border-green-400 text-green-400 shadow-lg shadow-green-400/25",
    }
  }
})

// 创建扩展组件
const ExtendedButton = React.forwardRef<
  HTMLButtonElement,
  React.ComponentProps<typeof Button> & {
    variant?: keyof (typeof extendedButtonVariants)["variants"]["variant"]
  }
>(({ className, variant, ...props }, ref) => {
  return (
    <Button
      ref={ref}
      className={cn(extendedButtonVariants({ variant }), className)}
      {...props}
    />
  )
})
```

---

## 8. 深度定制与维护

### 8.1 安全定制策略

#### 版本控制最佳实践
```bash
# 1. 创建组件修改前的备份
git add components/ui/button.tsx
git commit -m "feat: backup original button component before customization"

# 2. 创建定制分支
git checkout -b custom/button-variants
```

#### 保留原始组件完整性
```typescript
// ❌ 错误：直接修改原始组件
// components/ui/button.tsx
const buttonVariants = cva(
  "...",
  {
    variants: {
      variant: {
        default: "...",
        // 直接添加业务特定的变体
        companyPrimary: "bg-company-blue text-white" // ❌ 不要这样做
      }
    }
  }
)

// ✅ 正确：创建扩展组件
// components/custom/company-button.tsx
import { Button, buttonVariants } from "@/components/ui/button"
import { cva } from "class-variance-authority"

const companyButtonVariants = cva("", {
  extends: buttonVariants,
  variants: {
    variant: {
      companyPrimary: "bg-company-blue text-white hover:bg-company-blue/90",
      companySecondary: "bg-company-gray text-company-blue"
    }
  }
})

export const CompanyButton = React.forwardRef<
  React.ElementRef<typeof Button>,
  React.ComponentPropsWithoutRef<typeof Button>
>(({ className, variant, ...props }, ref) => {
  return (
    <Button
      ref={ref}
      className={cn(companyButtonVariants({ variant }), className)}
      {...props}
    />
  )
})
```

### 8.2 组件升级策略

#### 创建升级检查清单
```typescript
// scripts/check-component-updates.ts
import { exec } from 'child_process'
import { promisify } from 'util'

const execAsync = promisify(exec)

interface ComponentInfo {
  name: string
  localVersion: string
  remoteVersion: string
  hasChanges: boolean
}

async function checkComponentUpdates(): Promise<ComponentInfo[]> {
  // 获取远程组件的最新版本
  const remoteComponents = await fetchRemoteComponents()
  const localComponents = await scanLocalComponents()
  
  return localComponents.map(local => ({
    ...local,
    remoteVersion: remoteComponents[local.name]?.version,
    hasChanges: local.localVersion !== remoteComponents[local.name]?.version
  }))
}

// 安全升级流程
async function upgradeComponent(componentName: string) {
  // 1. 备份当前版本
  await execAsync(`cp components/ui/${componentName}.tsx components/ui/${componentName}.backup.tsx`)
  
  // 2. 获取新版本
  await execAsync(`npx shadcn-ui@latest add ${componentName} --overwrite`)
  
  // 3. 显示差异
  const { stdout } = await execAsync(`diff components/ui/${componentName}.backup.tsx components/ui/${componentName}.tsx`)
  console.log('Changes detected:', stdout)
  
  // 4. 提示用户确认
  // ...
}
```

#### 定制化标记系统
```typescript
// components/ui/button.tsx
/**
 * CUSTOMIZATION NOTES:
 * - Added company branding colors (v1.2.0)
 * - Modified focus ring styles (v1.1.0)
 * - Added loading state variant (v1.0.1)
 * 
 * UPSTREAM VERSION: 0.8.0
 * LAST SYNC: 2024-01-15
 */

const buttonVariants = cva(
  // 保留标准样式...
  "inline-flex items-center justify-center rounded-md text-sm font-medium...",
  {
    variants: {
      variant: {
        // 标准变体
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        
        // CUSTOM: 公司品牌变体
        // 添加日期：2024-01-10
        // 负责人：张三
        brand: "bg-[#FF6B35] text-white hover:bg-[#FF6B35]/90", // CUSTOM
      }
    }
  }
)
```

### 8.3 Design Token 抽象

#### 创建设计 Token 系统
```typescript
// lib/design-tokens.ts
export const designTokens = {
  colors: {
    // 品牌色
    brand: {
      50: '#fff7ed',
      100: '#ffedd5', 
      500: '#f97316',
      900: '#9a3412',
    },
    
    // 语义化颜色
    semantic: {
      success: '#22c55e',
      warning: '#f59e0b', 
      error: '#ef4444',
      info: '#3b82f6',
    }
  },
  
  spacing: {
    xs: '0.25rem',
    sm: '0.5rem',
    md: '1rem',
    lg: '1.5rem',
    xl: '2rem',
  },
  
  typography: {
    fontSizes: {
      xs: '0.75rem',
      sm: '0.875rem',
      base: '1rem',
      lg: '1.125rem',
      xl: '1.25rem',
    },
    lineHeights: {
      tight: '1.25',
      normal: '1.5',
      relaxed: '1.75',
    }
  },
  
  shadows: {
    sm: '0 1px 2px 0 rgb(0 0 0 / 0.05)',
    md: '0 4px 6px -1px rgb(0 0 0 / 0.1)',
    lg: '0 10px 15px -3px rgb(0 0 0 / 0.1)',
  },
  
  borderRadius: {
    sm: '0.125rem',
    md: '0.375rem', 
    lg: '0.5rem',
    full: '9999px',
  }
} as const

// 类型安全的 token 访问
export type ColorToken = keyof typeof designTokens.colors.brand
export type SpacingToken = keyof typeof designTokens.spacing
```

#### Token 与 Tailwind 集成
```javascript
// tailwind.config.js
const { designTokens } = require('./src/lib/design-tokens')

module.exports = {
  theme: {
    extend: {
      colors: {
        brand: designTokens.colors.brand,
        ...designTokens.colors.semantic,
      },
      spacing: designTokens.spacing,
      fontSize: designTokens.typography.fontSizes,
      lineHeight: designTokens.typography.lineHeights,
      boxShadow: designTokens.shadows,
      borderRadius: designTokens.borderRadius,
    }
  }
}
```

---

## 9. Dark Mode 与外观切换

### 9.1 next-themes 集成

#### 基础设置
```bash
# 安装 next-themes
npm install next-themes
```

```tsx
// app/providers.tsx
'use client'

import { ThemeProvider } from 'next-themes'

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider
      attribute="class"           // 使用 class 策略
      defaultTheme="system"       // 默认跟随系统
      enableSystem               // 启用系统主题检测
      disableTransitionOnChange  // 切换时禁用过渡效果，避免闪烁
    >
      {children}
    </ThemeProvider>
  )
}

// app/layout.tsx
import { Providers } from './providers'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <Providers>
          {children}
        </Providers>
      </body>
    </html>
  )
}
```

### 9.2 主题切换组件

#### 简单切换器
```tsx
// components/theme-toggle.tsx
'use client'

import { Moon, Sun } from "lucide-react"
import { useTheme } from "next-themes"
import { Button } from "@/components/ui/button"

export function ThemeToggle() {
  const { theme, setTheme } = useTheme()

  return (
    <Button
      variant="outline"
      size="icon"
      onClick={() => setTheme(theme === "light" ? "dark" : "light")}
    >
      <Sun className="h-[1.2rem] w-[1.2rem] rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
      <Moon className="absolute h-[1.2rem] w-[1.2rem] rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
      <span className="sr-only">切换主题</span>
    </Button>
  )
}
```

#### 高级主题选择器
```tsx
// components/theme-switcher.tsx
'use client'

import { useTheme } from "next-themes"
import { Button } from "@/components/ui/button"
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu"
import { Monitor, Moon, Sun } from "lucide-react"

export function ThemeSwitcher() {
  const { setTheme, theme } = useTheme()

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon">
          <Sun className="h-[1.2rem] w-[1.2rem] rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
          <Moon className="absolute h-[1.2rem] w-[1.2rem] rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
          <span className="sr-only">切换主题</span>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => setTheme("light")}>
          <Sun className="mr-2 h-4 w-4" />
          <span>浅色</span>
          {theme === "light" && <span className="ml-auto">✓</span>}
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("dark")}>
          <Moon className="mr-2 h-4 w-4" />
          <span>深色</span>
          {theme === "dark" && <span className="ml-auto">✓</span>}
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => setTheme("system")}>
          <Monitor className="mr-2 h-4 w-4" />
          <span>跟随系统</span>
          {theme === "system" && <span className="ml-auto">✓</span>}
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  )
}
```

### 9.3 防止闪烁 (FOUC)

#### Script 注入方案
```tsx
// components/no-ssr-wrapper.tsx
'use client'

import { useEffect, useState } from 'react'

export function NoSSRWrapper({ children }: { children: React.ReactNode }) {
  const [hasMounted, setHasMounted] = useState(false)

  useEffect(() => {
    setHasMounted(true)
  }, [])

  if (!hasMounted) {
    return null
  }

  return <>{children}</>
}

// 使用方式
function App() {
  return (
    <div>
      <h1>这部分会服务端渲染</h1>
      <NoSSRWrapper>
        <ThemeToggle />  {/* 这部分只在客户端渲染 */}
      </NoSSRWrapper>
    </div>
  )
}
```

#### 自定义主题脚本
```html
<!-- app/layout.tsx head 部分 -->
<script
  dangerouslySetInnerHTML={{
    __html: `
      (function() {
        function getThemePreference() {
          if (typeof localStorage !== 'undefined' && localStorage.getItem('theme')) {
            return localStorage.getItem('theme');
          }
          return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
        }
        const theme = getThemePreference();
        document.documentElement.classList.toggle('dark', theme === 'dark');
      })()
    `,
  }}
/>
```

### 9.4 响应式主题设计

#### 主题感知组件
```tsx
// hooks/use-theme-aware.ts
import { useTheme } from 'next-themes'
import { useEffect, useState } from 'react'

export function useThemeAware() {
  const { theme, resolvedTheme } = useTheme()
  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  const isDark = mounted ? resolvedTheme === 'dark' : false
  const isLight = mounted ? resolvedTheme === 'light' : false
  const isSystem = mounted ? theme === 'system' : false

  return {
    isDark,
    isLight,
    isSystem,
    mounted,
    theme: mounted ? resolvedTheme : undefined
  }
}

// 使用示例
function ThemedComponent() {
  const { isDark, mounted } = useThemeAware()
  
  if (!mounted) {
    return <div className="animate-pulse bg-muted h-10 w-10 rounded" />
  }

  return (
    <div className={cn(
      "transition-colors duration-300",
      isDark ? "bg-slate-900 text-white" : "bg-white text-slate-900"
    )}>
      {isDark ? <MoonIcon /> : <SunIcon />}
    </div>
  )
}
```

---

## 10. 表单体系  

### 10.1 react-hook-form + Zod 集成

#### 安装依赖
```bash
npm install react-hook-form @hookform/resolvers zod
npx shadcn-ui@latest add form
```

#### 基础表单设置
```typescript
// lib/validations.ts
import * as z from "zod"

export const profileFormSchema = z.object({
  username: z
    .string()
    .min(2, { message: "用户名至少需要2个字符" })
    .max(30, { message: "用户名最多30个字符" }),
  email: z
    .string()
    .email({ message: "请输入有效的邮箱地址" }),
  bio: z
    .string()
    .max(160, { message: "个人简介最多160个字符" })
    .optional(),
  website: z
    .string()
    .url({ message: "请输入有效的网址" })
    .optional()
    .or(z.literal("")),
})

export type ProfileFormValues = z.infer<typeof profileFormSchema>
```

#### 表单组件实现
```tsx
// components/profile-form.tsx
'use client'

import { zodResolver } from "@hookform/resolvers/zod"
import { useForm } from "react-hook-form"
import { Button } from "@/components/ui/button"
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form"
import { Input } from "@/components/ui/input"
import { Textarea } from "@/components/ui/textarea"
import { profileFormSchema, type ProfileFormValues } from "@/lib/validations"

interface ProfileFormProps {
  defaultValues?: Partial<ProfileFormValues>
  onSubmit: (data: ProfileFormValues) => Promise<void>
}

export function ProfileForm({ defaultValues, onSubmit }: ProfileFormProps) {
  const form = useForm<ProfileFormValues>({
    resolver: zodResolver(profileFormSchema),
    defaultValues: {
      username: "",
      email: "",
      bio: "",
      website: "",
      ...defaultValues,
    },
  })

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-8">
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>用户名</FormLabel>
              <FormControl>
                <Input placeholder="请输入用户名" {...field} />
              </FormControl>
              <FormDescription>
                这是您的公开显示名称。
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>邮箱</FormLabel>
              <FormControl>
                <Input type="email" placeholder="请输入邮箱" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="bio"
          render={({ field }) => (
            <FormItem>
              <FormLabel>个人简介</FormLabel>
              <FormControl>
                <Textarea
                  placeholder="介绍一下您自己"
                  className="resize-none"
                  {...field}
                />
              </FormControl>
              <FormDescription>
                您可以在这里添加个人简介。最多160个字符。
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? "保存中..." : "保存"}
        </Button>
      </form>
    </Form>
  )
}
```

### 10.2 复杂表单组件集成

#### Select 组件集成
```tsx
// 添加 Select 组件
npx shadcn-ui@latest add select

// 在表单中使用
<FormField
  control={form.control}
  name="country"
  render={({ field }) => (
    <FormItem>
      <FormLabel>国家</FormLabel>
      <Select onValueChange={field.onChange} defaultValue={field.value}>
        <FormControl>
          <SelectTrigger>
            <SelectValue placeholder="选择国家" />
          </SelectTrigger>
        </FormControl>
        <SelectContent>
          <SelectItem value="cn">中国</SelectItem>
          <SelectItem value="us">美国</SelectItem>
          <SelectItem value="uk">英国</SelectItem>
        </SelectContent>
      </Select>
      <FormMessage />
    </FormItem>
  )}
/>
```

#### DatePicker 集成
```bash
npm install react-day-picker date-fns
npx shadcn-ui@latest add calendar popover
```

```tsx
// components/date-picker.tsx
'use client'

import { format } from "date-fns"
import { Calendar as CalendarIcon } from "lucide-react"
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"
import { Calendar } from "@/components/ui/calendar"
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from "@/components/ui/popover"

interface DatePickerProps {
  value?: Date
  onChange?: (date: Date | undefined) => void
  placeholder?: string
}

export function DatePicker({ value, onChange, placeholder = "选择日期" }: DatePickerProps) {
  return (
    <Popover>
      <PopoverTrigger asChild>
        <Button
          variant={"outline"}
          className={cn(
            "w-full justify-start text-left font-normal",
            !value && "text-muted-foreground"
          )}
        >
          <CalendarIcon className="mr-2 h-4 w-4" />
          {value ? format(value, "PPP") : <span>{placeholder}</span>}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-auto p-0">
        <Calendar
          mode="single"
          selected={value}
          onSelect={onChange}
          initialFocus
        />
      </PopoverContent>
    </Popover>
  )
}

// 在表单中使用
<FormField
  control={form.control}
  name="birthDate"
  render={({ field }) => (
    <FormItem className="flex flex-col">
      <FormLabel>出生日期</FormLabel>
      <DatePicker
        value={field.value}
        onChange={field.onChange}
        placeholder="请选择出生日期"
      />
      <FormMessage />
    </FormItem>
  )}
/>
```

### 10.3 表单状态管理

#### 加载和错误状态
```tsx
// hooks/use-form-mutation.ts
import { useState } from 'react'
import { toast } from '@/components/ui/use-toast'

interface UseMutationOptions<T> {
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
}

export function useFormMutation<T = unknown, V = unknown>(
  mutationFn: (variables: V) => Promise<T>,
  options?: UseMutationOptions<T>
) {
  const [isLoading, setIsLoading] = useState(false)
  const [error, setError] = useState<Error | null>(null)

  const mutate = async (variables: V) => {
    try {
      setIsLoading(true)
      setError(null)
      const data = await mutationFn(variables)
      options?.onSuccess?.(data)
      return data
    } catch (err) {
      const error = err instanceof Error ? err : new Error('Unknown error')
      setError(error)
      options?.onError?.(error)
      throw error
    } finally {
      setIsLoading(false)
    }
  }

  return { mutate, isLoading, error }
}

// 在组件中使用
function ProfileForm() {
  const { mutate: updateProfile, isLoading } = useFormMutation(
    async (data: ProfileFormValues) => {
      const response = await fetch('/api/profile', {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      })
      if (!response.ok) throw new Error('更新失败')
      return response.json()
    },
    {
      onSuccess: () => {
        toast({
          title: "成功",
          description: "个人资料已更新",
        })
      },
      onError: (error) => {
        toast({
          title: "错误",
          description: error.message,
          variant: "destructive",
        })
      }
    }
  )

  const onSubmit = async (data: ProfileFormValues) => {
    await mutate(data)
  }

  // ... rest of component
}
```

#### 表单重置和脏值检测
```tsx
function AdvancedForm() {
  const form = useForm<FormValues>({
    resolver: zodResolver(schema),
    defaultValues,
  })

  const { isDirty, dirtyFields } = form.formState

  const handleReset = () => {
    form.reset(defaultValues)
  }

  const handleDiscard = () => {
    if (isDirty) {
      const confirmed = window.confirm('您有未保存的更改，确定要放弃吗？')
      if (confirmed) {
        form.reset()
      }
    }
  }

  // 防止意外离开
  useEffect(() => {
    const handleBeforeUnload = (e: BeforeUnloadEvent) => {
      if (isDirty) {
        e.preventDefault()
        e.returnValue = ''
      }
    }

    window.addEventListener('beforeunload', handleBeforeUnload)
    return () => window.removeEventListener('beforeunload', handleBeforeUnload)
  }, [isDirty])

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        {/* 表单字段 */}
        
        <div className="flex gap-2">
          <Button type="submit" disabled={isLoading || !isDirty}>
            保存
          </Button>
          <Button 
            type="button" 
            variant="outline" 
            onClick={handleReset}
            disabled={!isDirty}
          >
            重置
          </Button>
        </div>
      </form>
    </Form>
  )
}
```

---

## 11. 状态与数据交互

### 11.1 Server Components vs Client Components

#### 决策矩阵
```
使用 Server Component 当：
✅ 纯数据展示
✅ SEO 重要的内容
✅ 初始页面加载
✅ 静态内容

使用 Client Component 当：
✅ 需要交互（onClick, onChange）
✅ 使用 hooks（useState, useEffect）
✅ 访问浏览器 API
✅ 实时数据更新
```

#### 混合使用示例
```tsx
// app/dashboard/page.tsx (Server Component)
import { DashboardClient } from './dashboard-client'

async function DashboardPage() {
  // 服务端获取数据
  const initialData = await fetchDashboardData()
  const userPreferences = await fetchUserPreferences()

  return (
    <div>
      {/* 静态内容 - 服务端渲染 */}
      <h1>Dashboard</h1>
      <p>欢迎回来，{initialData.user.name}</p>
      
      {/* 交互内容 - 客户端渲染 */}
      <DashboardClient 
        initialData={initialData}
        preferences={userPreferences}
      />
    </div>
  )
}

// dashboard-client.tsx (Client Component)
'use client'

import { useState, useEffect } from 'react'
import { Button } from '@/components/ui/button'

interface DashboardClientProps {
  initialData: DashboardData
  preferences: UserPreferences
}

export function DashboardClient({ initialData, preferences }: DashboardClientProps) {
  const [data, setData] = useState(initialData)
  const [isRefreshing, setIsRefreshing] = useState(false)

  const handleRefresh = async () => {
    setIsRefreshing(true)
    try {
      const newData = await fetchDashboardData()
      setData(newData)
    } finally {
      setIsRefreshing(false)
    }
  }

  return (
    <div>
      <Button onClick={handleRefresh} disabled={isRefreshing}>
        {isRefreshing ? '刷新中...' : '刷新数据'}
      </Button>
      {/* 动态内容 */}
    </div>
  )
}
```

### 11.2 加载状态模式

#### Skeleton 组件
```tsx
// components/ui/skeleton.tsx
import { cn } from "@/lib/utils"

function Skeleton({
  className,
  ...props
}: React.HTMLAttributes<HTMLDivElement>) {
  return (
    <div
      className={cn("animate-pulse rounded-md bg-muted", className)}
      {...props}
    />
  )
}

export { Skeleton }

// 使用示例
function UserCardSkeleton() {
  return (
    <div className="flex items-center space-x-4">
      <Skeleton className="h-12 w-12 rounded-full" />
      <div className="space-y-2">
        <Skeleton className="h-4 w-[250px]" />
        <Skeleton className="h-4 w-[200px]" />
      </div>
    </div>
  )
}
```

#### Suspense 边界
```tsx
// components/data-wrapper.tsx
import { Suspense } from 'react'
import { ErrorBoundary } from 'react-error-boundary'

function DataWrapper({ children }: { children: React.ReactNode }) {
  return (
    <ErrorBoundary fallback={<ErrorFallback />}>
      <Suspense fallback={<LoadingSkeleton />}>
        {children}
      </Suspense>
    </ErrorBoundary>
  )
}

function ErrorFallback({ error }: { error: Error }) {
  return (
    <div className="rounded-lg border border-destructive/50 p-4">
      <h2 className="text-lg font-semibold text-destructive">出错了</h2>
      <p className="text-sm text-muted-foreground">{error.message}</p>
      <Button 
        onClick={() => window.location.reload()} 
        className="mt-2"
        size="sm"
      >
        重新加载
      </Button>
    </div>
  )
}
```

### 11.3 乐观更新模式

#### 实现乐观更新
```tsx
// hooks/use-optimistic-mutation.ts
import { useState, useTransition } from 'react'

interface OptimisticMutationOptions<T> {
  mutationFn: () => Promise<T>
  rollbackFn?: () => void
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
}

export function useOptimisticMutation<T>(
  options: OptimisticMutationOptions<T>
) {
  const [isPending, startTransition] = useTransition()
  const [error, setError] = useState<Error | null>(null)

  const mutate = () => {
    setError(null)
    
    startTransition(async () => {
      try {
        const result = await options.mutationFn()
        options.onSuccess?.(result)
      } catch (err) {
        const error = err instanceof Error ? err : new Error('Unknown error')
        setError(error)
        options.rollbackFn?.()
        options.onError?.(error)
      }
    })
  }

  return { mutate, isPending, error }
}

// 使用示例
function LikeButton({ postId, initialLiked }: { postId: string, initialLiked: boolean }) {
  const [liked, setLiked] = useState(initialLiked)
  
  const { mutate: toggleLike, isPending } = useOptimisticMutation({
    mutationFn: async () => {
      // 乐观更新 UI
      setLiked(!liked)
      
      // 发送请求
      const response = await fetch(`/api/posts/${postId}/like`, {
        method: 'POST',
      })
      
      if (!response.ok) {
        throw new Error('Failed to toggle like')
      }
      
      return response.json()
    },
    rollbackFn: () => {
      // 回滚乐观更新
      setLiked(liked)
    },
    onError: (error) => {
      toast({
        title: "错误",
        description: "操作失败，请重试",
        variant: "destructive",
      })
    }
  })

  return (
    <Button
      variant={liked ? "default" : "outline"}
      size="sm"
      onClick={toggleLike}
      disabled={isPending}
    >
      <Heart className={cn("mr-1 h-4 w-4", liked && "fill-current")} />
      {liked ? "已赞" : "点赞"}
    </Button>
  )
}
```

### 11.4 实时数据与 WebSocket

#### WebSocket Hook
```tsx
// hooks/use-websocket.ts
import { useEffect, useRef, useState } from 'react'

interface UseWebSocketOptions {
  onMessage?: (data: any) => void
  onError?: (error: Event) => void
  onOpen?: (event: Event) => void
  onClose?: (event: CloseEvent) => void
  reconnectAttempts?: number
  reconnectInterval?: number
}

export function useWebSocket(url: string, options: UseWebSocketOptions = {}) {
  const [connectionStatus, setConnectionStatus] = useState<'Connecting' | 'Open' | 'Closing' | 'Closed'>('Connecting')
  const [messageHistory, setMessageHistory] = useState<any[]>([])
  const ws = useRef<WebSocket | null>(null)
  const reconnectCount = useRef(0)

  const connect = () => {
    try {
      ws.current = new WebSocket(url)
      
      ws.current.onopen = (event) => {
        setConnectionStatus('Open')
        reconnectCount.current = 0
        options.onOpen?.(event)
      }

      ws.current.onmessage = (event) => {
        const data = JSON.parse(event.data)
        setMessageHistory(prev => [...prev, data])
        options.onMessage?.(data)
      }

      ws.current.onclose = (event) => {
        setConnectionStatus('Closed')
        options.onClose?.(event)
        
        // 自动重连
        if (reconnectCount.current < (options.reconnectAttempts || 3)) {
          setTimeout(() => {
            reconnectCount.current++
            connect()
          }, options.reconnectInterval || 3000)
        }
      }

      ws.current.onerror = (error) => {
        setConnectionStatus('Closed')
        options.onError?.(error)
      }
    } catch (error) {
      console.error('WebSocket connection failed:', error)
    }
  }

  useEffect(() => {
    connect()
    return () => {
      ws.current?.close()
    }
  }, [url])

  const sendMessage = (message: any) => {
    if (ws.current?.readyState === WebSocket.OPEN) {
      ws.current.send(JSON.stringify(message))
    }
  }

  return {
    connectionStatus,
    messageHistory,
    sendMessage,
  }
}

// 使用示例
function RealTimeChat() {
  const [messages, setMessages] = useState<Message[]>([])
  
  const { connectionStatus, sendMessage } = useWebSocket(
    'wss://api.example.com/chat',
    {
      onMessage: (data) => {
        if (data.type === 'new_message') {
          setMessages(prev => [...prev, data.message])
        }
      }
    }
  )

  return (
    <div>
      <div className="flex items-center gap-2 mb-4">
        <div className={cn(
          "h-2 w-2 rounded-full",
          connectionStatus === 'Open' ? "bg-green-500" : "bg-red-500"
        )} />
        <span className="text-sm text-muted-foreground">
          {connectionStatus === 'Open' ? '已连接' : '连接中...'}
        </span>
      </div>
      
      {/* 消息列表 */}
      <div className="space-y-2 mb-4">
        {messages.map(message => (
          <div key={message.id} className="p-2 rounded bg-muted">
            {message.content}
          </div>
        ))}
      </div>
      
      {/* 发送消息 */}
      <ChatInput onSend={sendMessage} disabled={connectionStatus !== 'Open'} />
    </div>
  )
}
```

---

## 12. 动画与交互体验

### 12.1 CSS 过渡动画

#### 基础动画类
```css
/* globals.css */
@layer utilities {
  .animate-in {
    animation: enter 0.2s ease-out;
  }
  
  .animate-out {
    animation: exit 0.2s ease-in;
  }
  
  .fade-in {
    animation: fadeIn 0.3s ease-out;
  }
  
  .slide-in-from-top {
    animation: slideInFromTop 0.3s ease-out;
  }
  
  .slide-in-from-bottom {
    animation: slideInFromBottom 0.3s ease-out;
  }
  
  .scale-in {
    animation: scaleIn 0.2s ease-out;
  }
}

@keyframes enter {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes exit {
  from {
    opacity: 1;
    transform: scale(1);
  }
  to {
    opacity: 0;
    transform: scale(0.9);
  }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideInFromTop {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInFromBottom {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.95);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}
```

#### 动画组件包装器
```tsx
// components/animated-wrapper.tsx
import { cn } from "@/lib/utils"

interface AnimatedWrapperProps {
  children: React.ReactNode
  animation?: 'fade-in' | 'slide-in-from-top' | 'slide-in-from-bottom' | 'scale-in'
  delay?: number
  className?: string
}

export function AnimatedWrapper({ 
  children, 
  animation = 'fade-in', 
  delay = 0,
  className 
}: AnimatedWrapperProps) {
  return (
    <div 
      className={cn(animation, className)}
      style={{ animationDelay: `${delay}ms` }}
    >
      {children}
    </div>
  )
}

// 使用示例
function FeatureList() {
  const features = ['功能1', '功能2', '功能3']
  
  return (
    <div className="space-y-4">
      {features.map((feature, index) => (
        <AnimatedWrapper 
          key={feature}
          animation="slide-in-from-top"
          delay={index * 100}
        >
          <Card>{feature}</Card>
        </AnimatedWrapper>
      ))}
    </div>
  )
}
```

### 12.2 交互微动画

#### Button 按压效果
```tsx
// components/ui/animated-button.tsx
import { Button, ButtonProps } from "@/components/ui/button"
import { cn } from "@/lib/utils"

interface AnimatedButtonProps extends ButtonProps {
  animation?: 'press' | 'lift' | 'pulse'
}

export function AnimatedButton({ 
  className, 
  animation = 'press',
  ...props 
}: AnimatedButtonProps) {
  const animationClasses = {
    press: "active:scale-95 transition-transform duration-75",
    lift: "hover:scale-105 hover:shadow-lg transition-all duration-200",
    pulse: "hover:animate-pulse"
  }

  return (
    <Button
      className={cn(animationClasses[animation], className)}
      {...props}
    />
  )
}
```

#### Card Hover 效果
```tsx
// components/ui/animated-card.tsx
import { Card, CardProps } from "@/components/ui/card"
import { cn } from "@/lib/utils"

interface AnimatedCardProps extends CardProps {
  hoverEffect?: 'lift' | 'glow' | 'tilt'
}

export function AnimatedCard({ 
  className, 
  hoverEffect = 'lift',
  ...props 
}: AnimatedCardProps) {
  const effectClasses = {
    lift: "hover:shadow-lg hover:-translate-y-1 transition-all duration-300",
    glow: "hover:shadow-xl hover:shadow-primary/25 transition-shadow duration-300",
    tilt: "hover:rotate-1 hover:scale-105 transition-transform duration-300"
  }

  return (
    <Card
      className={cn(effectClasses[hoverEffect], className)}
      {...props}
    />
  )
}
```

### 12.3 Framer Motion 集成

#### 安装和基础配置
```bash
npm install framer-motion
```

```tsx
// components/motion-wrapper.tsx
'use client'

import { motion, AnimatePresence } from 'framer-motion'

export const MotionDiv = motion.div
export const MotionButton = motion.button
export { AnimatePresence }

// 预定义动画变体
export const fadeInUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  exit: { opacity: 0, y: -20 }
}

export const slideInLeft = {
  initial: { opacity: 0, x: -50 },
  animate: { opacity: 1, x: 0 },
  exit: { opacity: 0, x: 50 }
}

export const scaleIn = {
  initial: { opacity: 0, scale: 0.9 },
  animate: { opacity: 1, scale: 1 },
  exit: { opacity: 0, scale: 0.9 }
}

export const staggerContainer = {
  animate: {
    transition: {
      staggerChildren: 0.1
    }
  }
}
```

#### 页面过渡动画
```tsx
// components/page-transition.tsx
'use client'

import { MotionDiv, fadeInUp } from '@/components/motion-wrapper'

interface PageTransitionProps {
  children: React.ReactNode
}

export function PageTransition({ children }: PageTransitionProps) {
  return (
    <MotionDiv
      variants={fadeInUp}
      initial="initial"
      animate="animate"
      exit="exit"
      transition={{ duration: 0.3, ease: "easeOut" }}
    >
      {children}
    </MotionDiv>
  )
}

// app/layout.tsx
import { PageTransition } from '@/components/page-transition'

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <PageTransition>
          {children}
        </PageTransition>
      </body>
    </html>
  )
}
```

#### 列表动画
```tsx
// components/animated-list.tsx
'use client'

import { MotionDiv, staggerContainer, fadeInUp } from '@/components/motion-wrapper'

interface AnimatedListProps {
  items: any[]
  renderItem: (item: any, index: number) => React.ReactNode
}

export function AnimatedList({ items, renderItem }: AnimatedListProps) {
  return (
    <MotionDiv
      variants={staggerContainer}
      initial="initial"
      animate="animate"
      className="space-y-4"
    >
      {items.map((item, index) => (
        <MotionDiv
          key={item.id || index}
          variants={fadeInUp}
          transition={{ duration: 0.3, delay: index * 0.1 }}
        >
          {renderItem(item, index)}
        </MotionDiv>
      ))}
    </MotionDiv>
  )
}
```

### 12.4 性能优化与可访问性

#### 尊重用户偏好
```css
/* 尊重用户的动画偏好 */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

```tsx
// hooks/use-reduced-motion.ts
import { useEffect, useState } from 'react'

export function useReducedMotion() {
  const [shouldReduceMotion, setShouldReduceMotion] = useState(false)

  useEffect(() => {
    const mediaQueryList = window.matchMedia('(prefers-reduced-motion: reduce)')
    setShouldReduceMotion(mediaQueryList.matches)

    const handleChange = () => setShouldReduceMotion(mediaQueryList.matches)
    mediaQueryList.addEventListener('change', handleChange)

    return () => mediaQueryList.removeEventListener('change', handleChange)
  }, [])

  return shouldReduceMotion
}

// 在组件中使用
function AnimatedComponent() {
  const shouldReduceMotion = useReducedMotion()

  return (
    <MotionDiv
      animate={{ opacity: 1, y: 0 }}
      initial={{ opacity: 0, y: 20 }}
      transition={{ 
        duration: shouldReduceMotion ? 0 : 0.3,
        ease: "easeOut"
      }}
    >
      Content
    </MotionDiv>
  )
}
```

#### 动画性能优化
```tsx
// 使用 transform 和 opacity 进行动画，避免引起 layout
const optimizedAnimation = {
  initial: { 
    opacity: 0, 
    transform: 'translateY(20px) scale(0.95)' // 使用 transform 而不是 top/left
  },
  animate: { 
    opacity: 1, 
    transform: 'translateY(0px) scale(1)' 
  }
}

// 使用 will-change 提示浏览器
const AnimatedElement = styled(motion.div)`
  will-change: transform, opacity;
`

// 完成动画后清理 will-change
<MotionDiv
  onAnimationComplete={() => {
    // 清理 will-change 属性
    element.style.willChange = 'auto'
  }}
/>
```

---

## 13. 无障碍（A11y）

### 13.1 键盘导航  

#### Focus 管理
```tsx
// 自定义 Focus Hook
import { useEffect, useRef } from 'react'

export function useFocusManagement() {
  const containerRef = useRef<HTMLDivElement>(null)

  const trapFocus = (e: KeyboardEvent) => {
    if (e.key !== 'Tab') return

    const container = containerRef.current
    if (!container) return

    const focusableElements = container.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    )
    
    const firstElement = focusableElements[0] as HTMLElement
    const lastElement = focusableElements[focusableElements.length - 1] as HTMLElement

    if (e.shiftKey) {
      if (document.activeElement === firstElement) {
        lastElement.focus()
        e.preventDefault()
      }
    } else {
      if (document.activeElement === lastElement) {
        firstElement.focus()
        e.preventDefault()
      }
    }
  }

  useEffect(() => {
    const container = containerRef.current
    if (container) {
      container.addEventListener('keydown', trapFocus)
      return () => container.removeEventListener('keydown', trapFocus)
    }
  }, [])

  return containerRef
}

// 在 Dialog 中使用
function AccessibleDialog({ children, open }: DialogProps) {
  const focusRef = useFocusManagement()

  return (
    <Dialog open={open}>
      <DialogContent ref={focusRef}>
        {children}
      </DialogContent>
    </Dialog>
  )
}
```

#### Skip Links
```tsx
// components/skip-links.tsx
export function SkipLinks() {
  return (
    <div className="skip-links">
      <a 
        href="#main-content"
        className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-primary focus:text-primary-foreground focus:rounded-md"
      >
        跳转到主要内容
      </a>
      <a 
        href="#navigation"
        className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-32 focus:z-50 focus:px-4 focus:py-2 focus:bg-primary focus:text-primary-foreground focus:rounded-md"
      >
        跳转到导航
      </a>
    </div>
  )
}
```

### 13.2 ARIA 标签和语义化

#### 语义化 HTML 结构
```tsx
// 良好的语义化结构
function ArticlePage({ article }: { article: Article }) {
  return (
    <article className="max-w-4xl mx-auto">
      <header className="mb-8">
        <h1 className="text-3xl font-bold">{article.title}</h1>
        <div className="flex items-center gap-4 mt-4 text-muted-foreground">
          <time dateTime={article.publishedAt}>
            {formatDate(article.publishedAt)}
          </time>
          <address className="not-italic">
            作者: {article.author.name}
          </address>
        </div>
      </header>

      <main>
        <div className="prose prose-lg">
          {article.content}
        </div>
      </main>

      <footer className="mt-12 pt-8 border-t">
        <nav aria-label="相关文章">
          <h2 className="text-xl font-semibold mb-4">相关阅读</h2>
          <ul className="space-y-2">
            {article.relatedArticles.map(related => (
              <li key={related.id}>
                <a href={`/articles/${related.slug}`}>
                  {related.title}
                </a>
              </li>
            ))}
          </ul>
        </nav>
      </footer>
    </article>
  )
}
```

#### ARIA 属性最佳实践
```tsx
// 搜索组件
function SearchBox() {
  const [query, setQuery] = useState('')
  const [results, setResults] = useState<SearchResult[]>([])
  const [isLoading, setIsLoading] = useState(false)

  return (
    <div className="relative">
      <div role="search">
        <label htmlFor="search-input" className="sr-only">
          搜索内容
        </label>
        <input
          id="search-input"
          type="search"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="搜索..."
          aria-describedby="search-help"
          aria-expanded={results.length > 0}
          aria-autocomplete="list"
          aria-controls="search-results"
          className="w-full px-4 py-2 border rounded-md"
        />
        <div id="search-help" className="sr-only">
          输入关键词搜索相关内容
        </div>
      </div>

      {isLoading && (
        <div 
          role="status" 
          aria-live="polite"
          className="absolute top-full left-0 right-0 p-2 bg-background border rounded-md mt-1"
        >
          <span className="sr-only">正在搜索...</span>
          <Spinner />
        </div>
      )}

      {results.length > 0 && (
        <ul
          id="search-results"
          role="listbox"
          aria-label="搜索结果"
          className="absolute top-full left-0 right-0 bg-background border rounded-md mt-1 max-h-60 overflow-y-auto"
        >
          {results.map((result, index) => (
            <li
              key={result.id}
              role="option"
              aria-selected={false}
              className="px-4 py-2 hover:bg-muted cursor-pointer"
            >
              {result.title}
            </li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

### 13.3 颜色对比度和视觉设计

#### 对比度检查工具
```typescript
// utils/color-contrast.ts
export function getContrastRatio(color1: string, color2: string): number {
  const getLuminance = (color: string): number => {
    // 简化的亮度计算
    const rgb = hexToRgb(color)
    if (!rgb) return 0
    
    const { r, g, b } = rgb
    const [rs, gs, bs] = [r, g, b].map(c => {
      c = c / 255
      return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4)
    })
    
    return 0.2126 * rs + 0.7152 * gs + 0.0722 * bs
  }

  const lum1 = getLuminance(color1)
  const lum2 = getLuminance(color2)
  const brightest = Math.max(lum1, lum2)
  const darkest = Math.min(lum1, lum2)

  return (brightest + 0.05) / (darkest + 0.05)
}

export function meetsWCAGAA(foreground: string, background: string): boolean {
  return getContrastRatio(foreground, background) >= 4.5
}

export function meetsWCAGAAA(foreground: string, background: string): boolean {
  return getContrastRatio(foreground, background) >= 7
}

function hexToRgb(hex: string): { r: number, g: number, b: number } | null {
  const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex)
  return result ? {
    r: parseInt(result[1], 16),
    g: parseInt(result[2], 16),
    b: parseInt(result[3], 16)
  } : null
}
```

#### 可访问的颜色调色板
```css
/* 确保足够的对比度 */
:root {
  /* 高对比度文本色 */
  --text-high-contrast: 0 0% 9%;        /* #171717 - 对白色背景 15.8:1 */
  --text-medium-contrast: 0 0% 45%;     /* #737373 - 对白色背景 4.6:1 */
  --text-low-contrast: 0 0% 64%;        /* #a3a3a3 - 对白色背景 3.1:1 */
  
  /* 状态颜色 - 确保可访问性 */
  --success: 142 76% 36%;   /* #16a34a - 通过 WCAG AA */
  --warning: 38 92% 50%;    /* #f59e0b - 通过 WCAG AA */
  --error: 0 84% 60%;       /* #ef4444 - 通过 WCAG AA */
  --info: 217 91% 60%;      /* #3b82f6 - 通过 WCAG AA */
}

.dark {
  --text-high-contrast: 0 0% 98%;       /* #fafafa - 对黑色背景 18.5:1 */
  --text-medium-contrast: 0 0% 64%;     /* #a3a3a3 - 对黑色背景 4.9:1 */
  --text-low-contrast: 0 0% 45%;        /* #737373 - 对黑色背景 2.8:1 */
}
```

### 13.4 屏幕阅读器支持

#### Live Regions
```tsx
// components/live-region.tsx
interface LiveRegionProps {
  children: React.ReactNode
  politeness?: 'polite' | 'assertive' | 'off'
  atomic?: boolean
}

export function LiveRegion({ 
  children, 
  politeness = 'polite', 
  atomic = false 
}: LiveRegionProps) {
  return (
    <div
      aria-live={politeness}
      aria-atomic={atomic}
      className="sr-only"
    >
      {children}
    </div>
  )
}

// 使用示例
function FormWithLiveUpdates() {
  const [status, setStatus] = useState('')

  const handleSubmit = async () => {
    setStatus('正在提交表单...')
    try {
      await submitForm()
      setStatus('表单提交成功')
    } catch (error) {
      setStatus('表单提交失败，请重试')
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {/* 表单字段 */}
      
      <LiveRegion politeness="assertive">
        {status}
      </LiveRegion>
      
      <Button type="submit">提交</Button>
    </form>
  )
}
```

#### 屏幕阅读器友好的组件
```tsx
// 可访问的 Modal
function AccessibleModal({ 
  children, 
  title, 
  description,
  open,
  onClose 
}: ModalProps) {
  useEffect(() => {
    if (open) {
      // 防止背景滚动
      document.body.style.overflow = 'hidden'
      return () => {
        document.body.style.overflow = 'unset'
      }
    }
  }, [open])

  if (!open) return null

  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
      aria-describedby="modal-description"
      className="fixed inset-0 z-50 flex items-center justify-center"
    >
      {/* 背景遮罩 */}
      <div 
        className="absolute inset-0 bg-black/50"
        onClick={onClose}
        aria-hidden="true"
      />
      
      {/* Modal 内容 */}
      <div className="relative bg-background rounded-lg p-6 max-w-md w-full mx-4">
        <h2 id="modal-title" className="text-lg font-semibold mb-2">
          {title}
        </h2>
        
        {description && (
          <p id="modal-description" className="text-muted-foreground mb-4">
            {description}
          </p>
        )}
        
        {children}
        
        <button
          onClick={onClose}
          className="absolute top-4 right-4"
          aria-label="关闭对话框"
        >
          <X className="h-4 w-4" />
        </button>
      </div>
    </div>
  )
}
```

---

## 14. 性能与优化

### 14.1 Tailwind CSS 优化

#### 精确配置 content 路径
```javascript
// tailwind.config.js
module.exports = {
  content: [
    // 精确匹配，减少扫描时间
    './app/**/*.{js,ts,jsx,tsx,mdx}',
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    
    // 排除不需要的目录
    '!./node_modules',
    '!./.next',
    '!./coverage',
  ],
  // ...
}
```

#### 移除未使用的样式
```bash
# 分析打包大小
npm run build -- --analyze

# 使用 PurgeCSS (如果需要更激进的清理)
npm install --save-dev @fullhuman/postcss-purgecss
```

```javascript
// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
    ...(process.env.NODE_ENV === 'production' ? {
      '@fullhuman/postcss-purgecss': {
        content: [
          './app/**/*.{js,ts,jsx,tsx}',
          './components/**/*.{js,ts,jsx,tsx}',
        ],
        defaultExtractor: content => content.match(/[\w-/:]+(?<!:)/g) || [],
        safelist: [
          // 保护动态生成的类
          /^bg-/,
          /^text-/,
          /^border-/,
        ]
      }
    } : {})
  },
}
```

### 14.2 组件性能优化

#### React.memo 和 useMemo
```tsx
// 避免不必要的重渲染
const ExpensiveComponent = React.memo(function ExpensiveComponent({
  data,
  onAction
}: {
  data: ComplexData
  onAction: (id: string) => void
}) {
  // 复杂计算结果缓存
  const processedData = useMemo(() => {
    return data.items.map(item => ({
      ...item,
      computed: expensiveCalculation(item)
    }))
  }, [data.items])

  // 回调函数缓存
  const handleClick = useCallback((id: string) => {
    onAction(id)
  }, [onAction])

  return (
    <div>
      {processedData.map(item => (
        <div key={item.id} onClick={() => handleClick(item.id)}>
          {item.computed}
        </div>
      ))}
    </div>
  )
})

// 使用时确保传递稳定的引用
function ParentComponent() {
  const [data, setData] = useState<ComplexData>()
  
  // 稳定的回调引用
  const handleAction = useCallback((id: string) => {
    // 处理逻辑
  }, [])

  return (
    <ExpensiveComponent 
      data={data} 
      onAction={handleAction}
    />
  )
}
```

#### 虚拟滚动
```bash
npm install @tanstack/react-virtual
```

```tsx
// components/virtual-list.tsx
import { useVirtualizer } from '@tanstack/react-virtual'
import { useRef } from 'react'

interface VirtualListProps<T> {
  items: T[]
  itemHeight: number
  renderItem: (item: T, index: number) => React.ReactNode
  height: number
}

export function VirtualList<T>({ 
  items, 
  itemHeight, 
  renderItem, 
  height 
}: VirtualListProps<T>) {
  const parentRef = useRef<HTMLDivElement>(null)

  const rowVirtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => itemHeight,
    overscan: 5,
  })

  return (
    <div
      ref={parentRef}
      className="overflow-auto"
      style={{ height }}
    >
      <div
        style={{
          height: `${rowVirtualizer.getTotalSize()}px`,
          width: '100%',
          position: 'relative',
        }}
      >
        {rowVirtualizer.getVirtualItems().map(virtualItem => (
          <div
            key={virtualItem.index}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              height: `${virtualItem.size}px`,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            {renderItem(items[virtualItem.index], virtualItem.index)}
          </div>
        ))}
      </div>
    </div>
  )
}

// 使用示例
function LargeList({ items }: { items: Item[] }) {
  return (
    <VirtualList
      items={items}
      itemHeight={60}
      height={400}
      renderItem={(item, index) => (
        <div className="flex items-center p-4 border-b">
          <span>{item.name}</span>
        </div>
      )}
    />
  )
}
```

### 14.3 代码分割和懒加载

#### 组件级懒加载
```tsx
// 动态导入重型组件
import { lazy, Suspense } from 'react'

const HeavyChart = lazy(() => import('@/components/heavy-chart'))
const ComplexTable = lazy(() => import('@/components/complex-table'))

function Dashboard() {
  const [activeTab, setActiveTab] = useState('overview')

  return (
    <div>
      <Tabs value={activeTab} onValueChange={setActiveTab}>
        <TabsList>
          <TabsTrigger value="overview">概览</TabsTrigger>
          <TabsTrigger value="charts">图表</TabsTrigger>
          <TabsTrigger value="data">数据</TabsTrigger>
        </TabsList>

        <TabsContent value="overview">
          <DashboardOverview />
        </TabsContent>

        <TabsContent value="charts">
          <Suspense fallback={<ChartSkeleton />}>
            <HeavyChart />
          </Suspense>
        </TabsContent>

        <TabsContent value="data">
          <Suspense fallback={<TableSkeleton />}>
            <ComplexTable />
          </Suspense>
        </TabsContent>
      </Tabs>
    </div>
  )
}
```

#### 路由级懒加载
```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <DashboardSkeleton />
}

// app/dashboard/page.tsx
import { lazy } from 'react'

const DashboardCharts = lazy(() => import('@/components/dashboard-charts'))

export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<div>Loading charts...</div>}>
        <DashboardCharts />
      </Suspense>
    </div>
  )
}
```

### 14.4 图片和资源优化

#### Next.js Image 组件
```tsx
import Image from 'next/image'

function OptimizedImage() {
  return (
    <div className="relative aspect-video">
      <Image
        src="/hero-image.jpg"
        alt="Hero image"
        fill
        priority // 首屏图片优先加载
        sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
        className="object-cover rounded-lg"
        placeholder="blur"
        blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQ..." // 低质量占位符
      />
    </div>
  )
}

// 响应式图片
function ResponsiveImage() {
  return (
    <picture>
      <source 
        media="(max-width: 768px)" 
        srcSet="/mobile-image.webp"
        type="image/webp"
      />
      <source 
        media="(max-width: 768px)" 
        srcSet="/mobile-image.jpg"
        type="image/jpeg"
      />
      <source 
        srcSet="/desktop-image.webp"
        type="image/webp"
      />
      <Image
        src="/desktop-image.jpg"
        alt="Responsive image"
        width={800}
        height={600}
        className="w-full h-auto"
      />
    </picture>
  )
}
```

---

## 15. 测试策略

### 15.1 单元测试设置

#### Jest + Testing Library
```bash
npm install --save-dev jest @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom
```

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  testPathIgnorePatterns: ['<rootDir>/.next/', '<rootDir>/node_modules/'],
  moduleDirectories: ['node_modules', '<rootDir>/'],
  testEnvironment: 'jsdom',
}

// jest.setup.js
import '@testing-library/jest-dom'
```

#### 组件测试示例
```tsx
// __tests__/components/ui/button.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Button } from '@/components/ui/button'

describe('Button', () => {
  it('renders correctly with default props', () => {
    render(<Button>Click me</Button>)
    
    const button = screen.getByRole('button', { name: /click me/i })
    expect(button).toBeInTheDocument()
    expect(button).toHaveClass('inline-flex', 'items-center', 'justify-center')
  })

  it('applies variant classes correctly', () => {
    render(<Button variant="destructive">Delete</Button>)
    
    const button = screen.getByRole('button', { name: /delete/i })
    expect(button).toHaveClass('bg-destructive', 'text-destructive-foreground')
  })

  it('handles click events', async () => {
    const handleClick = jest.fn()
    const user = userEvent.setup()
    
    render(<Button onClick={handleClick}>Click me</Button>)
    
    await user.click(screen.getByRole('button', { name: /click me/i }))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Disabled</Button>)
    
    const button = screen.getByRole('button', { name: /disabled/i })
    expect(button).toBeDisabled()
    expect(button).toHaveClass('disabled:pointer-events-none', 'disabled:opacity-50')
  })

  it('supports asChild prop with Link', () => {
    const MockLink = ({ children, href, ...props }: any) => (
      <a href={href} {...props}>{children}</a>
    )

    render(
      <Button asChild>
        <MockLink href="/dashboard">Go to Dashboard</MockLink>
      </Button>
    )

    const link = screen.getByRole('link', { name: /go to dashboard/i })
    expect(link).toHaveAttribute('href', '/dashboard')
    expect(link).toHaveClass('inline-flex', 'items-center') // Button classes applied to link
  })
})
```

### 15.2 可访问性测试

#### jest-axe 集成
```bash
npm install --save-dev jest-axe
```

```tsx
// __tests__/accessibility/button.a11y.test.tsx
import { render } from '@testing-library/react'
import { axe, toHaveNoViolations } from 'jest-axe'
import { Button } from '@/components/ui/button'

expect.extend(toHaveNoViolations)

describe('Button Accessibility', () => {
  it('should not have accessibility violations', async () => {
    const { container } = render(<Button>Accessible Button</Button>)
    const results = await axe(container)
    expect(results).toHaveNoViolations()
  })

  it('should support keyboard navigation', async () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Keyboard Button</Button>)
    
    const button = screen.getByRole('button')
    
    // Tab 到按钮
    await user.tab()
    expect(button).toHaveFocus()
    
    // 空格键激活
    await user.keyboard(' ')
    expect(handleClick).toHaveBeenCalled()
    
    // Enter 键激活
    await user.keyboard('{Enter}')
    expect(handleClick).toHaveBeenCalledTimes(2)
  })

  it('should have proper ARIA attributes', () => {
    render(
      <Button 
        aria-label="Close dialog"
        aria-describedby="close-help"
      >
        ×
      </Button>
    )
    
    const button = screen.getByRole('button')
    expect(button).toHaveAttribute('aria-label', 'Close dialog')
    expect(button).toHaveAttribute('aria-describedby', 'close-help')
  })
})
```

#### 键盘导航测试
```tsx
// __tests__/accessibility/keyboard-navigation.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Dialog, DialogTrigger, DialogContent } from '@/components/ui/dialog'

describe('Keyboard Navigation', () => {
  it('should trap focus within dialog', async () => {
    const user = userEvent.setup()
    
    render(
      <div>
        <button>Outside Button 1</button>
        <Dialog>
          <DialogTrigger>Open Dialog</DialogTrigger>
          <DialogContent>
            <button>Dialog Button 1</button>
            <button>Dialog Button 2</button>
            <button>Close</button>
          </DialogContent>
        </Dialog>
        <button>Outside Button 2</button>
      </div>
    )

    // 打开对话框
    await user.click(screen.getByText('Open Dialog'))
    
    // 第一个对话框按钮应该获得焦点
    expect(screen.getByText('Dialog Button 1')).toHaveFocus()
    
    // Tab 到最后一个按钮
    await user.tab()
    await user.tab()
    expect(screen.getByText('Close')).toHaveFocus()
    
    // 再 Tab 应该回到第一个按钮 (focus trap)
    await user.tab()
    expect(screen.getByText('Dialog Button 1')).toHaveFocus()
    
    // Shift+Tab 应该到最后一个按钮
    await user.tab({ shift: true })
    expect(screen.getByText('Close')).toHaveFocus()
  })

  it('should handle Escape key to close dialog', async () => {
    const user = userEvent.setup()
    
    render(
      <Dialog>
        <DialogTrigger>Open Dialog</DialogTrigger>
        <DialogContent>
          <p>Dialog content</p>
        </DialogContent>
      </Dialog>
    )

    await user.click(screen.getByText('Open Dialog'))
    expect(screen.getByText('Dialog content')).toBeInTheDocument()
    
    await user.keyboard('{Escape}')
    expect(screen.queryByText('Dialog content')).not.toBeInTheDocument()
  })
})
```

### 15.3 Visual Regression Testing

#### Storybook + Chromatic
```bash
npm install --save-dev @storybook/react @storybook/addon-essentials
npm install --save-dev chromatic
```

```typescript
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/react'

const config: StorybookConfig = {
  stories: ['../components/**/*.stories.@(js|jsx|ts|tsx|mdx)'],
  addons: [
    '@storybook/addon-essentials',
    '@storybook/addon-a11y', // 可访问性检查
  ],
  framework: {
    name: '@storybook/react-vite',
    options: {},
  },
  features: {
    storyStoreV7: true,
  },
}

export default config
```

```tsx
// components/ui/button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react'
import { Button } from './button'

const meta: Meta<typeof Button> = {
  title: 'UI/Button',
  component: Button,
  parameters: {
    layout: 'centered',
  },
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: { type: 'select' },
      options: ['default', 'destructive', 'outline', 'secondary', 'ghost', 'link'],
    },
    size: {
      control: { type: 'select' },
      options: ['default', 'sm', 'lg', 'icon'],
    },
  },
}

export default meta
type Story = StoryObj<typeof meta>

export const Default: Story = {
  args: {
    children: 'Button',
  },
}

export const Destructive: Story = {
  args: {
    variant: 'destructive',
    children: 'Delete',
  },
}

export const AllVariants: Story = {
  render: () => (
    <div className="flex gap-2 flex-wrap">
      <Button variant="default">Default</Button>
      <Button variant="destructive">Destructive</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="link">Link</Button>
    </div>
  ),
}

export const AllSizes: Story = {
  render: () => (
    <div className="flex gap-2 items-center">
      <Button size="sm">Small</Button>
      <Button size="default">Default</Button>
      <Button size="lg">Large</Button>
      <Button size="icon">🚀</Button>
    </div>
  ),
}

// 暗色主题测试
export const DarkTheme: Story = {
  args: {
    children: 'Button',
  },
  parameters: {
    backgrounds: {
      default: 'dark',
    },
  },
  decorators: [
    (Story) => (
      <div className="dark">
        <div className="bg-background text-foreground p-4">
          <Story />
        </div>
      </div>
    ),
  ],
}
```

### 15.4 端到端测试

#### Playwright 设置
```bash
npm install --save-dev @playwright/test
npx playwright install
```

```typescript
// e2e/form-submission.spec.ts
import { test, expect } from '@playwright/test'

test.describe('表单提交流程', () => {
  test('should successfully submit contact form', async ({ page }) => {
    await page.goto('/contact')

    // 填写表单
    await page.fill('[data-testid="name-input"]', '张三')
    await page.fill('[data-testid="email-input"]', 'zhangsan@example.com')
    await page.fill('[data-testid="message-textarea"]', '这是一条测试消息')

    // 提交表单
    await page.click('[data-testid="submit-button"]')

    // 验证成功消息
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible()
    await expect(page.locator('[data-testid="success-message"]')).toContainText('消息发送成功')
  })

  test('should show validation errors for empty fields', async ({ page }) => {
    await page.goto('/contact')

    // 直接提交空表单
    await page.click('[data-testid="submit-button"]')

    // 验证错误消息
    await expect(page.locator('[data-testid="name-error"]')).toContainText('姓名不能为空')
    await expect(page.locator('[data-testid="email-error"]')).toContainText('邮箱不能为空')
  })

  test('should handle form submission loading state', async ({ page }) => {
    await page.goto('/contact')

    // 填写表单
    await page.fill('[data-testid="name-input"]', '张三')
    await page.fill('[data-testid="email-input"]', 'zhangsan@example.com')
    await page.fill('[data-testid="message-textarea"]', '这是一条测试消息')

    // 点击提交并验证加载状态
    await page.click('[data-testid="submit-button"]')
    
    // 按钮应该显示加载状态
    await expect(page.locator('[data-testid="submit-button"]')).toContainText('发送中...')
    await expect(page.locator('[data-testid="submit-button"]')).toBeDisabled()
    
    // 等待提交完成
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible()
  })
})
```

---

## 16. 文档与可视化

### 16.1 Storybook 高级配置  

16. 文档与可视化  
- Storybook vs Ladle 选择  
- Props 表、交互示例、暗色/浅色预览  
- 组件用例（Do / Don’t）  

17. 国际化（i18n）  
- next-intl / lingui 集成点  
- 文案与 UI 分离、占位符策略  
- RTL 支持（dir="rtl"）注意事项  

18. 常见业务模式示例  
- Dashboard 布局与导航（Resizable Panel, Sidebar）  
- 可编辑表格（Table + Dialog + Form）  
- 通知系统（Toast + 状态机）  
- 授权流程（Dialog / Sheet / Stepper）  

19. 迁移与协作  
- 团队规范（命名、文件组织、commit message）  
- PR 审核关注点：可访问性、变体合理性、冗余类  
- 跨主题与可扩展性评估 Checklist  

20. 常见坑与排查  
- Tailwind 类冲突（后覆盖 vs merge）  
- Radix Portal z-index 问题  
- 服务器端 hydration 不匹配（主题、动态 id）  
- 表单受控与非受控混用  
- icon 尺寸与对齐  

21. 学习与资源维护  
- 官方文档、Radix、Design Tokens 文章  
- 组件差异追踪策略（watch repo commit）  

——————————  
详细笔记（按大纲对应）

1. shadcn/ui 定位  
- 不发布 npm 库 → 复制代码即资产，可 100% 修改  
- 优点：可控性、易与设计系统融合、避免黑盒；缺点：需自己维护升级  
- 原理：Radix primitives + Tailwind 原子 + cva 变体  

2. 预备知识要点  
- Tailwind 熟练度直接影响定制效率  
- Radix 提供无样式且无障碍完备的交互骨架  
- cva 用于统一 variants 语义（size、variant、state）  

3. 环境搭建关键点  
- Next.js (app router) 有利于 Server/Client 分层  
- `tailwind.config.js`：添加自定义主题、darkMode='class'  
- 建议添加 `components.json`（脚手本地记录）  

4. 结构组织原则  
- 基础与业务分层：`ui` 不含业务文案  
- 工具：`lib/utils.ts` 集中放置 `cn`, format, env helper  
- 避免深层路径地狱：别名 + 扁平化  

5. Tokens 与主题实践  
- 使用 HSL + CSS variables 方便调整透明度（`hsl(var(--primary))`）  
- 暗色主题调色：只覆盖 HSL 值，保持语义不变  
- 将 spacing / radius / duration 抽象，避免 magic numbers  

6. 组件实现模式  
- 从 Radix primitive 读交互 API，再用 Tailwind 包裹  
- 复合组件（如 Dialog）：外部只暴露语义层（<Dialog> <DialogTrigger> ...）  
- `asChild` 允许用户替换底层元素保持语义（比如按钮用 Link）  

7. Variants 策略  
- 每个基础组件限定有限变体，防止“变体爆炸”  
- 合成场景（按钮 + 图标）：通过 `size` 控制 padding / icon 尺寸  
- `compoundVariants` 解决特定组合（e.g. size=sm + variant=outline）样式微调  

8. 定制与维护  
- 不直接在业务里复制粘贴改烂：回到源组件加 variant  
- 变更前备份 diff，保留注释标记 CUSTOM  
- 定期与官方组件对照（安全补丁/无障碍修复）  

9. Dark Mode  
- `next-themes`：避免 SSR 闪烁 → `attribute="class"`, `defaultTheme="system"`  
- 避免在初次渲染中依赖 `window.matchMedia` 直接决定结构  

10. 表单整合  
- Field 包装：统一错误、标签、描述、状态  
- zod schema -> `z.infer<typeof schema>` 派生类型  
- 非原生输入（Select, DatePicker）要桥接 `Controller`  

11. 状态与数据  
- Server Component：数据获取 + 纯展示；交互（toast, dialog）放 Client  
- Skeleton 与真实组件结构保持近似，减少布局跳动  
- Toast 用队列 + 可访问 region (`role="status" aria-live="polite"`)  

12. 动画  
- 优先使用 CSS（transition, keyframes）完成简单渐隐/缩放  
- framer-motion 仅用于复杂序列或手势  
- 动画开关：respect `prefers-reduced-motion`  

13. 无障碍  
- 确认 Radix 提供的 label / aria 属性未被破坏  
- Focus ring 不要去掉，只优化样式  
- 颜色对比：WCAG AA（≥4.5:1 正文）  

14. 性能优化  
- Tailwind purge 精确 content 路径，避免打包膨胀  
- 大型列表用虚拟化（React Virtual / TanStack Virtual）  
- 避免在变体函数里做昂贵运算（纯映射）  

15. 测试  
- 交互组件：focus, keyboard nav, aria attributes  
- axe 测试基本 a11y 问题  
- Storybook：作为视觉回归与开发沙盒  

16. 文档  
- 每个组件：用途、变体表、交互状态、示例代码  
- 记录设计 rationale，降低后续随意更改风险  

17. 国际化  
- 文案不硬编码在基础组件；透传 `aria-label`  
- 日期 / 数字格式由业务层适配  
- RTL 检查：Flex 方向、箭头 Icon、方向性动画  

18. 业务模式示例亮点  
- Dashboard：Resizable Panel + ScrollArea + Command Palette  
- 表格编辑：Table + Dialog + Form（乐观更新）  
- Toast：队列 + 唯一 id + 关闭回调  
- Stepper：语义化 `<nav aria-label="Progress">`  

19. 协作流程  
- 提交前运行：lint + typecheck + a11y test  
- PR Template：变更目的 / 截图 / a11y 影响 / 截断点检查  
- 组件提交流程：需求 → 设计 Token Map → cva 定义 → 文档 → 测试  

20. 常见坑  
- className 合并顺序错误 → 导致圆角/颜色失效  
- Portal 遮挡：统一 z-index 层级 scale（e.g. 10/20/30）  
- hydrating mismatch：主题初值或使用随机 id 未稳定  
- 表单 defaultValue 与 controlled value 混杂  

21. 持续学习  
- 跟踪 shadcn/ui 仓库 commit  
- Radix 发布日志（聚焦可访问性修复）  
- 收集团队内部 Pattern（统一升级）  

快速实践建议路径（7 步）  
1. 建 Next.js + Tailwind 环境  
2. 安装并复制 Button / Input / Dialog 核心组件  
3. 引入主题 + 暗色切换  
4. 加入表单体系（react-hook-form + zod）  
5. 增加导航（Sidebar + Command + Breadcrumb）  
6. 接入动画与 toast 反馈  
7. 编写文档与测试、抽象 tokens  

资源参考（自查）  
- 官方网站组件页  
- Radix UI docs  
- class-variance-authority README  
- Tailwind 官方设计系统文章  
- A11y: web.dev / WAI-ARIA Authoring Practices  

如果需要，我可以继续：  
- 提供实践任务清单  
- 输出学习日程（按周）  
- 针对你现有项目做迁移建议  

告诉我下一步需要什么。