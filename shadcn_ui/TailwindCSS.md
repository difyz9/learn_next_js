# Tailwind CSS 完整学习笔记

## 目录
1. [基础概念与定位](#1-基础概念与定位)
2. [安装与配置](#2-安装与配置)
3. [核心概念](#3-核心概念)
4. [工具类系统](#4-工具类系统)
5. [响应式设计](#5-响应式设计)
6. [伪类与伪元素](#6-伪类与伪元素)
7. [暗色模式](#7-暗色模式)
8. [组件抽象](#8-组件抽象)
9. [自定义配置](#9-自定义配置)
10. [性能优化](#10-性能优化)
11. [最佳实践](#11-最佳实践)
12. [插件生态](#12-插件生态)
13. [与框架集成](#13-与框架集成)
14. [常见问题解决](#14-常见问题解决)
15. [高级技巧](#15-高级技巧)

---

## 1. 基础概念与定位

### 1.1 什么是 Tailwind CSS
Tailwind CSS 是一个**功能优先**（utility-first）的 CSS 框架，提供大量原子化的 CSS 类，让你可以直接在 HTML 中构建界面。

### 1.2 核心理念

#### Utility-First vs Component-First
```html
<!-- 传统 CSS (Component-First) -->
<div class="card">
  <h2 class="card-title">标题</h2>
  <p class="card-content">内容</p>
</div>

<style>
.card {
  background: white;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.card-title {
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 16px;
}
.card-content {
  color: #666;
  line-height: 1.6;
}
</style>

<!-- Tailwind CSS (Utility-First) -->
<div class="bg-white rounded-lg p-6 shadow-md">
  <h2 class="text-2xl font-semibold mb-4">标题</h2>
  <p class="text-gray-600 leading-relaxed">内容</p>
</div>
```

### 1.3 Tailwind vs 其他方案

| 特性 | Tailwind CSS | Bootstrap | CSS-in-JS | 传统 CSS |
|------|-------------|-----------|-----------|----------|
| 学习曲线 | 中等 | 简单 | 复杂 | 简单 |
| 定制性 | 极高 | 中等 | 高 | 极高 |
| 包大小 | 小（purge后） | 大 | 中等 | 取决于写法 |
| 开发速度 | 快 | 快 | 慢 | 慢 |
| 维护性 | 高 | 中等 | 中等 | 低 |
| 设计一致性 | 高 | 高 | 中等 | 低 |

### 1.4 适用场景
```
✅ 适合：
- 快速原型开发
- 设计系统构建
- 组件库开发
- 现代前端框架项目
- 需要高度定制的项目

❌ 不适合：
- 传统 HTML 项目
- 团队不愿意学习新工具
- 已有大量传统 CSS 的项目
- 对打包大小极度敏感的项目
```

---

## 2. 安装与配置

### 2.1 基础安装

#### 通过 CDN（快速体验）
```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>
</body>
</html>
```

#### 通过 npm（推荐）
```bash
# 安装 Tailwind CSS
npm install -D tailwindcss postcss autoprefixer

# 生成配置文件
npx tailwindcss init -p
```

### 2.2 配置文件设置

#### tailwind.config.js
```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  // 指定需要扫描的文件
  content: [
    "./src/**/*.{html,js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}",
    "./pages/**/*.{js,ts,jsx,tsx}",
    "./app/**/*.{js,ts,jsx,tsx}",
  ],
  
  // 暗色模式策略
  darkMode: 'class', // 'media' | 'class'
  
  theme: {
    // 扩展默认主题
    extend: {
      // 自定义颜色
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          500: '#3b82f6',
          900: '#1e3a8a',
        },
        brand: '#ff6b35',
      },
      
      // 自定义字体
      fontFamily: {
        'sans': ['Inter', 'ui-sans-serif', 'system-ui'],
        'serif': ['ui-serif', 'Georgia'],
        'mono': ['ui-monospace', 'SFMono-Regular'],
      },
      
      // 自定义间距
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
      },
      
      // 自定义断点
      screens: {
        'xs': '475px',
        '3xl': '1600px',
      },
      
      // 自定义动画
      animation: {
        'fade-in': 'fadeIn 0.5s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
      },
      
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(20px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
  
  // 插件
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
    require('@tailwindcss/aspect-ratio'),
  ],
}
```

#### postcss.config.js
```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
```

### 2.3 CSS 入口文件

#### styles/globals.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* 自定义基础样式 */
@layer base {
  html {
    font-family: 'Inter', system-ui, sans-serif;
  }
  
  h1, h2, h3, h4, h5, h6 {
    @apply font-semibold text-gray-900 dark:text-gray-100;
  }
  
  /* 自定义 CSS 变量 */
  :root {
    --color-primary: 59 130 246; /* rgb(59 130 246) -> #3b82f6 */
    --color-secondary: 107 114 128;
  }
}

/* 自定义组件 */
@layer components {
  .btn {
    @apply px-4 py-2 rounded-md font-medium transition-colors;
  }
  
  .btn-primary {
    @apply btn bg-blue-500 text-white hover:bg-blue-600;
  }
  
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-900 hover:bg-gray-300;
  }
  
  .card {
    @apply bg-white rounded-lg shadow-md p-6 dark:bg-gray-800;
  }
}

/* 自定义工具类 */
@layer utilities {
  .text-balance {
    text-wrap: balance;
  }
  
  .scrollbar-hide {
    /* IE and Edge */
    -ms-overflow-style: none;
    /* Firefox */
    scrollbar-width: none;
    /* Safari and Chrome */
    &::-webkit-scrollbar {
      display: none;
    }
  }
}
```

---

## 3. 核心概念

### 3.1 设计系统

#### 颜色系统
```html
<!-- 灰度色板 -->
<div class="bg-gray-50">最浅灰</div>
<div class="bg-gray-100">浅灰</div>
<div class="bg-gray-200">...</div>
<div class="bg-gray-500">中灰</div>
<div class="bg-gray-900">最深灰</div>

<!-- 品牌色板 -->
<div class="bg-blue-500 text-white">主色调</div>
<div class="bg-blue-600 text-white">深一点</div>
<div class="bg-blue-400 text-white">浅一点</div>

<!-- 语义化颜色 -->
<div class="bg-red-500 text-white">危险</div>
<div class="bg-green-500 text-white">成功</div>
<div class="bg-yellow-500 text-black">警告</div>
<div class="bg-blue-500 text-white">信息</div>
```

#### 间距系统
```html
<!-- 内边距 -->
<div class="p-1">4px</div>      <!-- padding: 4px -->
<div class="p-2">8px</div>      <!-- padding: 8px -->
<div class="p-4">16px</div>     <!-- padding: 16px -->
<div class="p-8">32px</div>     <!-- padding: 32px -->
<div class="p-16">64px</div>    <!-- padding: 64px -->

<!-- 外边距 -->
<div class="m-4">16px margin</div>
<div class="mx-4">水平 margin</div>
<div class="my-4">垂直 margin</div>
<div class="mt-4">顶部 margin</div>
<div class="mr-4">右侧 margin</div>

<!-- 负边距 -->
<div class="-m-4">负 margin</div>
<div class="-mt-8">负顶部 margin</div>
```

#### 字体系统
```html
<!-- 字体大小 -->
<p class="text-xs">12px</p>       <!-- 0.75rem -->
<p class="text-sm">14px</p>       <!-- 0.875rem -->
<p class="text-base">16px</p>     <!-- 1rem -->
<p class="text-lg">18px</p>       <!-- 1.125rem -->
<p class="text-xl">20px</p>       <!-- 1.25rem -->
<p class="text-2xl">24px</p>      <!-- 1.5rem -->
<p class="text-6xl">60px</p>      <!-- 3.75rem -->

<!-- 字体粗细 -->
<p class="font-thin">100</p>
<p class="font-light">300</p>
<p class="font-normal">400</p>
<p class="font-medium">500</p>
<p class="font-semibold">600</p>
<p class="font-bold">700</p>
<p class="font-black">900</p>

<!-- 行高 -->
<p class="leading-tight">1.25</p>
<p class="leading-normal">1.5</p>
<p class="leading-relaxed">1.625</p>
```

### 3.2 布局系统

#### Flexbox 布局
```html
<!-- 基础 Flex 容器 -->
<div class="flex">
  <div>Item 1</div>
  <div>Item 2</div>
</div>

<!-- Flex 方向 -->
<div class="flex flex-col">垂直排列</div>
<div class="flex flex-row">水平排列</div>
<div class="flex flex-row-reverse">水平反向</div>

<!-- 对齐方式 -->
<div class="flex justify-center">水平居中</div>
<div class="flex justify-between">两端对齐</div>
<div class="flex justify-around">环绕对齐</div>
<div class="flex items-center">垂直居中</div>
<div class="flex items-start">顶部对齐</div>

<!-- Flex 项目属性 -->
<div class="flex">
  <div class="flex-1">占据剩余空间</div>
  <div class="flex-none">不伸缩</div>
  <div class="flex-auto">自动伸缩</div>
</div>

<!-- 完整的居中布局 -->
<div class="flex items-center justify-center min-h-screen">
  <div class="text-center">
    <h1 class="text-4xl font-bold">完全居中</h1>
  </div>
</div>
```

#### Grid 布局
```html
<!-- 基础网格 -->
<div class="grid grid-cols-3 gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<!-- 响应式网格 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div class="bg-blue-100 p-4">卡片 1</div>
  <div class="bg-blue-100 p-4">卡片 2</div>
  <div class="bg-blue-100 p-4">卡片 3</div>
</div>

<!-- 复杂网格布局 -->
<div class="grid grid-cols-4 grid-rows-3 gap-4 h-screen">
  <div class="col-span-2 row-span-1 bg-red-100">Header</div>
  <div class="col-span-2 row-span-1 bg-blue-100">Nav</div>
  <div class="col-span-3 row-span-2 bg-green-100">Main</div>
  <div class="col-span-1 row-span-2 bg-yellow-100">Sidebar</div>
</div>

<!-- 自动适应网格 -->
<div class="grid grid-cols-[repeat(auto-fit,minmax(250px,1fr))] gap-4">
  <div class="bg-purple-100 p-4">自适应卡片</div>
  <div class="bg-purple-100 p-4">自适应卡片</div>
  <div class="bg-purple-100 p-4">自适应卡片</div>
</div>
```

---

## 4. 工具类系统

### 4.1 尺寸控制

#### 宽度和高度
```html
<!-- 固定尺寸 -->
<div class="w-32 h-32">128px × 128px</div>
<div class="w-64 h-48">256px × 192px</div>

<!-- 百分比尺寸 -->
<div class="w-1/2">50% 宽度</div>
<div class="w-1/3">33.333% 宽度</div>
<div class="w-2/3">66.666% 宽度</div>
<div class="w-full">100% 宽度</div>

<!-- 视口单位 -->
<div class="w-screen h-screen">全屏</div>
<div class="min-h-screen">最小全屏高度</div>

<!-- 最大/最小尺寸 -->
<div class="max-w-md">最大宽度 28rem</div>
<div class="max-w-screen-lg">最大宽度 1024px</div>
<div class="min-w-0">最小宽度 0</div>
```

#### 容器和约束
```html
<!-- 响应式容器 -->
<div class="container mx-auto px-4">
  <!-- 内容自动居中，有响应式断点 -->
</div>

<!-- 最大宽度约束 -->
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
  <!-- 大型布局容器 -->
</div>

<!-- 宽高比 -->
<div class="aspect-w-16 aspect-h-9">
  <!-- 16:9 宽高比 -->
  <img class="object-cover" src="image.jpg" alt="图片" />
</div>
```

### 4.2 定位系统

#### Position 定位
```html
<!-- 基础定位 -->
<div class="relative">
  相对定位容器
  <div class="absolute top-0 right-0">
    绝对定位在右上角
  </div>
</div>

<!-- 固定定位 -->
<div class="fixed top-4 right-4 z-50">
  固定在右上角的通知
</div>

<!-- 粘性定位 -->
<div class="sticky top-0 bg-white z-10">
  粘性导航栏
</div>

<!-- 完整定位示例 -->
<div class="relative bg-gray-100 h-64">
  <div class="absolute inset-0 flex items-center justify-center">
    <div class="bg-white p-4 rounded shadow">
      绝对居中的卡片
    </div>
  </div>
</div>
```

#### Z-index 层级
```html
<!-- 层级控制 -->
<div class="relative">
  <div class="absolute z-0">背景层</div>
  <div class="absolute z-10">内容层</div>
  <div class="absolute z-20">遮罩层</div>
  <div class="absolute z-50">最顶层</div>
</div>

<!-- 常用层级值 -->
<div class="z-auto">自动</div>     <!-- z-index: auto -->
<div class="z-0">0</div>          <!-- z-index: 0 -->
<div class="z-10">10</div>        <!-- z-index: 10 -->
<div class="z-20">20</div>        <!-- z-index: 20 -->
<div class="z-30">30</div>        <!-- z-index: 30 -->
<div class="z-40">40</div>        <!-- z-index: 40 -->
<div class="z-50">50</div>        <!-- z-index: 50 -->
```

### 4.3 视觉效果

#### 阴影系统
```html
<!-- 盒阴影 -->
<div class="shadow-sm">小阴影</div>
<div class="shadow">默认阴影</div>
<div class="shadow-md">中等阴影</div>
<div class="shadow-lg">大阴影</div>
<div class="shadow-xl">超大阴影</div>
<div class="shadow-2xl">巨大阴影</div>

<!-- 内阴影 -->
<div class="shadow-inner">内阴影</div>

<!-- 无阴影 -->
<div class="shadow-none">无阴影</div>

<!-- 彩色阴影 -->
<div class="shadow-lg shadow-blue-500/25">蓝色阴影</div>
<div class="shadow-xl shadow-red-500/50">红色阴影</div>
```

#### 圆角系统
```html
<!-- 圆角大小 -->
<div class="rounded-none">无圆角</div>
<div class="rounded-sm">小圆角 2px</div>
<div class="rounded">默认圆角 4px</div>
<div class="rounded-md">中圆角 6px</div>
<div class="rounded-lg">大圆角 8px</div>
<div class="rounded-xl">超大圆角 12px</div>
<div class="rounded-full">完全圆形</div>

<!-- 方向性圆角 -->
<div class="rounded-t-lg">顶部圆角</div>
<div class="rounded-r-lg">右侧圆角</div>
<div class="rounded-b-lg">底部圆角</div>
<div class="rounded-l-lg">左侧圆角</div>

<!-- 角落圆角 -->
<div class="rounded-tl-lg">左上圆角</div>
<div class="rounded-tr-lg">右上圆角</div>
<div class="rounded-bl-lg">左下圆角</div>
<div class="rounded-br-lg">右下圆角</div>
```

#### 边框系统
```html
<!-- 边框宽度 -->
<div class="border">1px 边框</div>
<div class="border-2">2px 边框</div>
<div class="border-4">4px 边框</div>
<div class="border-8">8px 边框</div>

<!-- 方向性边框 -->
<div class="border-t">顶部边框</div>
<div class="border-r">右侧边框</div>
<div class="border-b">底部边框</div>
<div class="border-l">左侧边框</div>

<!-- 边框颜色 -->
<div class="border border-gray-300">灰色边框</div>
<div class="border border-blue-500">蓝色边框</div>
<div class="border border-red-500/50">半透明红色边框</div>

<!-- 边框样式 -->
<div class="border border-solid">实线边框</div>
<div class="border border-dashed">虚线边框</div>
<div class="border border-dotted">点线边框</div>
```

---

## 5. 响应式设计

### 5.1 断点系统

#### 默认断点
```javascript
// Tailwind 默认断点
const screens = {
  'sm': '640px',   // @media (min-width: 640px)
  'md': '768px',   // @media (min-width: 768px)
  'lg': '1024px',  // @media (min-width: 1024px)
  'xl': '1280px',  // @media (min-width: 1280px)
  '2xl': '1536px', // @media (min-width: 1536px)
}
```

#### 响应式工具类
```html
<!-- 基础响应式 -->
<div class="text-base md:text-lg lg:text-xl">
  <!-- 基础大小16px，中等屏幕18px，大屏幕20px -->
</div>

<!-- 隐藏/显示 -->
<div class="block md:hidden">只在小屏显示</div>
<div class="hidden md:block">只在中屏以上显示</div>

<!-- 布局响应式 -->
<div class="flex flex-col md:flex-row">
  <!-- 小屏垂直，中屏以上水平 -->
</div>

<!-- 网格响应式 -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">
  <!-- 1列 → 2列 → 3列 → 4列 -->
</div>
```

### 5.2 移动优先设计

#### 渐进增强方法
```html
<!-- ❌ 错误：桌面优先 -->
<div class="hidden lg:block md:hidden sm:hidden">
  <!-- 复杂且难维护 -->
</div>

<!-- ✅ 正确：移动优先 -->
<div class="text-sm sm:text-base md:text-lg lg:text-xl">
  <!-- 从小到大渐进增强 -->
</div>

<!-- 完整的响应式卡片 -->
<div class="
  bg-white 
  p-4 sm:p-6 
  rounded-lg 
  shadow-sm hover:shadow-md 
  transition-shadow
  max-w-sm sm:max-w-md lg:max-w-lg
  mx-auto
">
  <h3 class="text-lg sm:text-xl font-semibold mb-2">标题</h3>
  <p class="text-gray-600 text-sm sm:text-base leading-relaxed">
    内容文本会根据屏幕大小调整字体大小和行高
  </p>
</div>
```

### 5.3 容器查询（实验性）

#### 基于容器的响应式
```css
/* 在 CSS 中定义容器查询 */
@layer utilities {
  .container-query {
    container-type: inline-size;
  }
  
  @container (min-width: 400px) {
    .container-query .cq-text-lg {
      font-size: 1.125rem;
    }
  }
}
```

```html
<!-- 使用容器查询 -->
<div class="container-query">
  <p class="text-base cq-text-lg">
    根据容器宽度而非视口宽度调整
  </p>
</div>
```

---

## 6. 伪类与伪元素

### 6.1 交互状态

#### 鼠标状态
```html
<!-- Hover 悬停 -->
<button class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded">
  悬停变色
</button>

<!-- Focus 焦点 -->
<input class="border border-gray-300 focus:border-blue-500 focus:ring focus:ring-blue-200" />

<!-- Active 激活 -->
<button class="bg-blue-500 active:bg-blue-700 active:scale-95 transition-transform">
  点击缩放
</button>

<!-- 组合状态 -->
<a class="
  text-blue-600 
  hover:text-blue-800 
  hover:underline 
  focus:outline-none 
  focus:ring-2 
  focus:ring-blue-500
">
  链接样式
</a>
```

#### 表单状态
```html
<!-- 表单验证状态 -->
<input class="
  border 
  border-gray-300 
  valid:border-green-500 
  invalid:border-red-500
  focus:ring
  focus:ring-blue-200
" required />

<!-- 禁用状态 -->
<button class="
  bg-blue-500 
  text-white 
  disabled:bg-gray-300 
  disabled:cursor-not-allowed
  px-4 py-2 rounded
" disabled>
  禁用按钮
</button>

<!-- 选中状态 -->
<input type="checkbox" class="
  rounded 
  border-gray-300 
  text-blue-600 
  checked:bg-blue-600 
  focus:ring-blue-500
" />
```

### 6.2 结构伪类

#### 子元素选择
```html
<!-- 首尾元素 -->
<ul class="space-y-2">
  <li class="first:pt-0 last:pb-0 py-2 border-b last:border-b-0">
    第一项（无上内边距）
  </li>
  <li class="first:pt-0 last:pb-0 py-2 border-b last:border-b-0">
    中间项
  </li>
  <li class="first:pt-0 last:pb-0 py-2 border-b last:border-b-0">
    最后项（无下内边距和边框）
  </li>
</ul>

<!-- 奇偶元素 -->
<table class="w-full">
  <tbody>
    <tr class="even:bg-gray-50">
      <td>第一行</td>
    </tr>
    <tr class="even:bg-gray-50">
      <td>第二行（有背景色）</td>
    </tr>
    <tr class="even:bg-gray-50">
      <td>第三行</td>
    </tr>
  </tbody>
</table>

<!-- 空状态 -->
<div class="min-h-32 flex items-center justify-center empty:bg-gray-100 empty:text-gray-500">
  <!-- 当此div为空时显示灰色背景 -->
</div>
```

### 6.3 伪元素

#### Before & After
```html
<!-- 使用 before 伪元素 -->
<blockquote class="
  relative 
  pl-6 
  italic 
  before:content-['\"'] 
  before:absolute 
  before:left-0 
  before:text-4xl 
  before:text-gray-400
">
  这是一段引用文字
</blockquote>

<!-- 装饰性元素 -->
<h2 class="
  relative 
  text-2xl 
  font-bold 
  text-center 
  before:content-[''] 
  before:absolute 
  before:left-0 
  before:top-1/2 
  before:w-full 
  before:h-px 
  before:bg-gray-300 
  before:-z-10
">
  <span class="bg-white px-4">标题</span>
</h2>
```

#### 特殊效果
```html
<!-- 悬停显示提示 -->
<div class="
  group 
  relative 
  inline-block 
  cursor-help
">
  悬停我
  <div class="
    absolute 
    bottom-full 
    left-1/2 
    transform 
    -translate-x-1/2 
    mb-2 
    px-2 py-1 
    bg-black 
    text-white 
    text-sm 
    rounded 
    opacity-0 
    group-hover:opacity-100 
    transition-opacity
    pointer-events-none
  ">
    这是提示信息
  </div>
</div>
```

---

## 7. 暗色模式

### 7.1 基础配置

#### 配置暗色模式策略
```javascript
// tailwind.config.js
module.exports = {
  darkMode: 'class', // 'media' | 'class'
  // ...
}
```

#### 基础使用
```html
<!-- 基础暗色模式 -->
<div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
  这段文字在亮色模式下是黑色，暗色模式下是白色
</div>

<!-- 完整的组件暗色适配 -->
<div class="
  bg-white dark:bg-gray-800
  border border-gray-200 dark:border-gray-700
  rounded-lg 
  p-6 
  shadow-lg
">
  <h3 class="text-lg font-semibold text-gray-900 dark:text-white mb-4">
    卡片标题
  </h3>
  <p class="text-gray-600 dark:text-gray-300">
    这是卡片内容，在不同主题下有不同的颜色
  </p>
  <button class="
    mt-4 
    bg-blue-500 hover:bg-blue-600 
    dark:bg-blue-600 dark:hover:bg-blue-700
    text-white 
    px-4 py-2 
    rounded
  ">
    行动按钮
  </button>
</div>
```

### 7.2 主题切换实现

#### HTML 结构
```html
<!DOCTYPE html>
<html class="dark"> <!-- 动态添加/移除 dark 类 -->
<head>
  <title>暗色模式应用</title>
</head>
<body class="bg-white dark:bg-gray-900 transition-colors">
  <!-- 页面内容 -->
</body>
</html>
```

#### JavaScript 控制
```javascript
// 主题切换逻辑
class ThemeManager {
  constructor() {
    this.theme = localStorage.getItem('theme') || 'system'
    this.init()
  }

  init() {
    // 应用保存的主题
    this.applyTheme(this.theme)
    
    // 监听系统主题变化
    window.matchMedia('(prefers-color-scheme: dark)')
      .addEventListener('change', (e) => {
        if (this.theme === 'system') {
          this.applySystemTheme()
        }
      })
  }

  setTheme(theme) {
    this.theme = theme
    localStorage.setItem('theme', theme)
    this.applyTheme(theme)
  }

  applyTheme(theme) {
    const root = document.documentElement
    
    if (theme === 'dark' || 
        (theme === 'system' && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
      root.classList.add('dark')
    } else {
      root.classList.remove('dark')
    }
  }

  applySystemTheme() {
    const root = document.documentElement
    if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
      root.classList.add('dark')
    } else {
      root.classList.remove('dark')
    }
  }

  toggle() {
    const newTheme = this.theme === 'dark' ? 'light' : 'dark'
    this.setTheme(newTheme)
  }
}

// 使用
const themeManager = new ThemeManager()

// 主题切换按钮
document.getElementById('theme-toggle').addEventListener('click', () => {
  themeManager.toggle()
})
```

### 7.3 高级暗色模式技巧

#### 图片适配
```html
<!-- 根据主题显示不同图片 -->
<img 
  class="block dark:hidden" 
  src="logo-light.png" 
  alt="Light logo" 
/>
<img 
  class="hidden dark:block" 
  src="logo-dark.png" 
  alt="Dark logo" 
/>

<!-- 图片叠加效果 -->
<div class="relative">
  <img src="image.jpg" alt="图片" class="dark:opacity-75" />
  <div class="absolute inset-0 bg-black opacity-0 dark:opacity-25"></div>
</div>
```

#### 渐变和特效
```html
<!-- 自适应渐变 -->
<div class="
  bg-gradient-to-r 
  from-blue-400 to-purple-500
  dark:from-blue-600 dark:to-purple-800
  text-white 
  p-8 
  rounded-lg
">
  渐变背景
</div>

<!-- 自适应阴影 -->
<div class="
  bg-white dark:bg-gray-800
  shadow-lg dark:shadow-none
  dark:ring-1 dark:ring-gray-700
  rounded-lg p-6
">
  在暗色模式下使用边框替代阴影
</div>
```

---

## 8. 组件抽象

### 8.1 @apply 指令

#### 基础组件抽象
```css
/* styles/components.css */
@layer components {
  /* 按钮组件 */
  .btn {
    @apply inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-md transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2;
  }
  
  .btn-primary {
    @apply btn bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500;
  }
  
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500;
  }
  
  .btn-danger {
    @apply btn bg-red-600 text-white hover:bg-red-700 focus:ring-red-500;
  }
  
  /* 卡片组件 */
  .card {
    @apply bg-white dark:bg-gray-800 rounded-lg shadow-md border border-gray-200 dark:border-gray-700;
  }
  
  .card-header {
    @apply px-6 py-4 border-b border-gray-200 dark:border-gray-700;
  }
  
  .card-body {
    @apply px-6 py-4;
  }
  
  .card-footer {
    @apply px-6 py-4 border-t border-gray-200 dark:border-gray-700 bg-gray-50 dark:bg-gray-750;
  }
  
  /* 表单组件 */
  .form-input {
    @apply block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm placeholder-gray-400 focus:outline-none focus:ring-blue-500 focus:border-blue-500;
  }
  
  .form-label {
    @apply block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1;
  }
  
  .form-error {
    @apply mt-1 text-sm text-red-600 dark:text-red-400;
  }
  
  /* 徽章组件 */
  .badge {
    @apply inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium;
  }
  
  .badge-primary {
    @apply badge bg-blue-100 text-blue-800 dark:bg-blue-800 dark:text-blue-100;
  }
  
  .badge-success {
    @apply badge bg-green-100 text-green-800 dark:bg-green-800 dark:text-green-100;
  }
  
  .badge-warning {
    @apply badge bg-yellow-100 text-yellow-800 dark:bg-yellow-800 dark:text-yellow-100;
  }
  
  .badge-danger {
    @apply badge bg-red-100 text-red-800 dark:bg-red-800 dark:text-red-100;
  }
}
```

#### 使用抽象组件
```html
<!-- 使用自定义按钮类 -->
<button class="btn-primary">主要按钮</button>
<button class="btn-secondary">次要按钮</button>
<button class="btn-danger">危险按钮</button>

<!-- 使用卡片组件 -->
<div class="card">
  <div class="card-header">
    <h3 class="text-lg font-semibold">卡片标题</h3>
  </div>
  <div class="card-body">
    <p>卡片内容区域</p>
  </div>
  <div class="card-footer">
    <button class="btn-primary">行动按钮</button>
  </div>
</div>

<!-- 使用表单组件 -->
<div>
  <label class="form-label">邮箱地址</label>
  <input type="email" class="form-input" placeholder="输入邮箱" />
  <p class="form-error">请输入有效的邮箱地址</p>
</div>
```

### 8.2 组件变体

#### 尺寸变体
```css
@layer components {
  /* 按钮尺寸变体 */
  .btn-xs {
    @apply btn text-xs px-2.5 py-1.5;
  }
  
  .btn-sm {
    @apply btn text-sm px-3 py-2;
  }
  
  .btn-md {
    @apply btn text-sm px-4 py-2;
  }
  
  .btn-lg {
    @apply btn text-base px-6 py-3;
  }
  
  .btn-xl {
    @apply btn text-base px-8 py-4;
  }
  
  /* 圆形按钮 */
  .btn-circle {
    @apply btn rounded-full p-2;
  }
  
  /* 全宽按钮 */
  .btn-block {
    @apply btn w-full;
  }
}
```

#### 状态变体
```css
@layer components {
  /* 加载状态 */
  .btn-loading {
    @apply btn opacity-75 cursor-not-allowed;
  }
  
  .btn-loading::before {
    content: '';
    @apply inline-block w-4 h-4 mr-2 border-2 border-current border-t-transparent rounded-full animate-spin;
  }
  
  /* 禁用状态 */
  .btn-disabled {
    @apply btn opacity-50 cursor-not-allowed pointer-events-none;
  }
  
  /* 激活状态 */
  .btn-active {
    @apply btn ring-2 ring-offset-2;
  }
}
```

### 8.3 复杂组件模式

#### 导航组件
```css
@layer components {
  .nav {
    @apply flex space-x-8;
  }
  
  .nav-item {
    @apply px-3 py-2 rounded-md text-sm font-medium transition-colors;
  }
  
  .nav-item-active {
    @apply nav-item bg-blue-100 text-blue-700 dark:bg-blue-800 dark:text-blue-100;
  }
  
  .nav-item-inactive {
    @apply nav-item text-gray-500 hover:text-gray-700 hover:bg-gray-100 dark:text-gray-400 dark:hover:text-gray-300 dark:hover:bg-gray-700;
  }
}
```

#### 模态框组件
```css
@layer components {
  .modal-overlay {
    @apply fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50;
  }
  
  .modal-container {
    @apply bg-white dark:bg-gray-800 rounded-lg shadow-xl max-w-md w-full max-h-full overflow-y-auto;
  }
  
  .modal-header {
    @apply flex items-center justify-between p-6 border-b border-gray-200 dark:border-gray-700;
  }
  
  .modal-title {
    @apply text-lg font-semibold text-gray-900 dark:text-white;
  }
  
  .modal-close {
    @apply text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 transition-colors;
  }
  
  .modal-body {
    @apply p-6;
  }
  
  .modal-footer {
    @apply flex justify-end space-x-3 p-6 border-t border-gray-200 dark:border-gray-700;
  }
}
```

#### 颜色系统扩展
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        // 品牌色
        brand: {
          50: '#f0f9ff',
          100: '#e0f2fe',
          200: '#bae6fd',
          300: '#7dd3fc',
          400: '#38bdf8',
          500: '#0ea5e9',
          600: '#0284c7',
          700: '#0369a1',
          800: '#075985',
          900: '#0c4a6e',
          950: '#082f49',
        },
        
        // 语义化颜色
        success: {
          50: '#f0fdf4',
          500: '#22c55e',
          900: '#14532d',
        },
        warning: {
          50: '#fffbeb',
          500: '#f59e0b',
          900: '#78350f',
        },
        danger: {
          50: '#fef2f2',
          500: '#ef4444',
          900: '#7f1d1d',
        },
        
        // 灰度色板（自定义）
        gray: {
          25: '#fcfcfd',
          750: '#374151',
          850: '#1f2937',
          950: '#030712',
        },
        
        // CSS 变量颜色
        primary: 'rgb(var(--color-primary) / <alpha-value>)',
        secondary: 'rgb(var(--color-secondary) / <alpha-value>)',
      },
    },
  },
}
```

#### 字体系统扩展
```javascript
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        // 自定义字体族
        'display': ['Oswald', 'ui-serif'],
        'body': ['Open Sans', 'ui-sans-serif'],
        'mono': ['Fira Code', 'ui-monospace'],
      },
      
      fontSize: {
        // 自定义字体大小
        'xs': ['0.75rem', { lineHeight: '1rem' }],
        'sm': ['0.875rem', { lineHeight: '1.25rem' }],
        'base': ['1rem', { lineHeight: '1.5rem' }],
        'lg': ['1.125rem', { lineHeight: '1.75rem' }],
        'xl': ['1.25rem', { lineHeight: '1.75rem' }],
        '2xl': ['1.5rem', { lineHeight: '2rem' }],
        '3xl': ['1.875rem', { lineHeight: '2.25rem' }],
        '4xl': ['2.25rem', { lineHeight: '2.5rem' }],
        '5xl': ['3rem', { lineHeight: '1' }],
        '6xl': ['3.75rem', { lineHeight: '1' }],
        '7xl': ['4.5rem', { lineHeight: '1' }],
        '8xl': ['6rem', { lineHeight: '1' }],
        '9xl': ['8rem', { lineHeight: '1' }],
        
        // 响应式字体大小
        'responsive-sm': ['clamp(0.875rem, 0.8rem + 0.375vw, 1rem)', { lineHeight: '1.5' }],
        'responsive-base': ['clamp(1rem, 0.9rem + 0.5vw, 1.25rem)', { lineHeight: '1.6' }],
        'responsive-lg': ['clamp(1.125rem, 1rem + 0.625vw, 1.5rem)', { lineHeight: '1.4' }],
      },
      
      fontWeight: {
        'hairline': 100,
        'thin': 200,
        'light': 300,
        'normal': 400,
        'medium': 500,
        'semibold': 600,
        'bold': 700,
        'extrabold': 800,
        'black': 900,
      },
    },
  },
}
```

#### 间距系统扩展
```javascript
module.exports = {
  theme: {
    extend: {
      spacing: {
        // 精确间距
        '0.5': '0.125rem',    // 2px
        '1.5': '0.375rem',    // 6px
        '2.5': '0.625rem',    // 10px
        '3.5': '0.875rem',    // 14px
        
        // 大间距
        '18': '4.5rem',       // 72px
        '72': '18rem',        // 288px
        '84': '21rem',        // 336px
        '96': '24rem',        // 384px
        
        // 视口相关间距
        'screen-1/4': '25vw',
        'screen-1/3': '33.333333vw',
        'screen-1/2': '50vw',
        'screen-2/3': '66.666667vw',
        'screen-3/4': '75vw',
      },
      
      maxWidth: {
        'xs': '20rem',
        'sm': '24rem',
        'md': '28rem',
        'lg': '32rem',
        'xl': '36rem',
        '2xl': '42rem',
        '3xl': '48rem',
        '4xl': '56rem',
        '5xl': '64rem',
        '6xl': '72rem',
        '7xl': '80rem',
        'prose': '65ch',
      },
    },
  },
}
```

### 9.2 自定义断点

#### 自定义屏幕尺寸
```javascript
module.exports = {
  theme: {
    screens: {
      'xs': '475px',
      'sm': '640px',
      'md': '768px',
      'lg': '1024px',
      'xl': '1280px',
      '2xl': '1536px',
      '3xl': '1800px',
      
      // 自定义断点
      'tablet': '640px',
      'laptop': '1024px',
      'desktop': '1280px',
      
      // 范围断点
      'sm-only': {'min': '640px', 'max': '767px'},
      'md-only': {'min': '768px', 'max': '1023px'},
      
      // 高度断点
      'h-sm': {'raw': '(min-height: 640px)'},
      'h-md': {'raw': '(min-height: 768px)'},
      
      // 方向断点
      'portrait': {'raw': '(orientation: portrait)'},
      'landscape': {'raw': '(orientation: landscape)'},
    },
  },
}
```

#### 使用自定义断点
```html
<!-- 使用自定义断点 -->
<div class="text-sm tablet:text-base laptop:text-lg desktop:text-xl">
  响应式文字
</div>

<!-- 范围断点 -->
<div class="hidden sm-only:block">
  只在小到中等屏幕显示
</div>

<!-- 高度断点 -->
<div class="h-32 h-md:h-48">
  根据高度调整
</div>

<!-- 方向断点 -->
<div class="flex flex-col portrait:flex-row landscape:flex-col">
  根据设备方向调整布局
</div>
```

### 9.3 自定义工具类

#### 添加新的工具类
```javascript
// tailwind.config.js
const plugin = require('tailwindcss/plugin')

module.exports = {
  plugins: [
    plugin(function({ addUtilities, addComponents, addBase, theme }) {
      // 添加基础样式
      addBase({
        'h1': {
          fontSize: theme('fontSize.2xl'),
          fontWeight: theme('fontWeight.bold'),
        },
        'h2': {
          fontSize: theme('fontSize.xl'),
          fontWeight: theme('fontWeight.semibold'),
        },
      })

      // 添加组件
      addComponents({
        '.card': {
          backgroundColor: theme('colors.white'),
          borderRadius: theme('borderRadius.lg'),
          padding: theme('spacing.6'),
          boxShadow: theme('boxShadow.xl'),
        },
        '.btn': {
          padding: `${theme('spacing.2')} ${theme('spacing.4')}`,
          borderRadius: theme('borderRadius.md'),
          fontWeight: theme('fontWeight.medium'),
        },
      })

      // 添加工具类
      addUtilities({
        '.content-auto': {
          'content-visibility': 'auto',
        },
        '.content-hidden': {
          'content-visibility': 'hidden',
        },
        '.content-visible': {
          'content-visibility': 'visible',
        },
        
        // 文本平衡
        '.text-balance': {
          'text-wrap': 'balance',
        },
        
        // 滚动条隐藏
        '.scrollbar-hide': {
          '-ms-overflow-style': 'none',
          'scrollbar-width': 'none',
          '&::-webkit-scrollbar': {
            display: 'none',
          },
        },
        
        // 硬件加速
        '.gpu': {
          transform: 'translateZ(0)',
        },
      })
    }),
  ],
}
```

---

## 10. 性能优化

### 10.1 CSS 大小优化

#### 内容配置优化
```javascript
// tailwind.config.js
module.exports = {
  content: [
    // 精确匹配文件
    './src/**/*.{html,js,ts,jsx,tsx}',
    './components/**/*.{js,ts,jsx,tsx}',
    './pages/**/*.{js,ts,jsx,tsx}',
    './app/**/*.{js,ts,jsx,tsx}',
    
    // 排除不需要的文件
    '!./node_modules',
    '!./.next',
    '!./coverage',
    '!./.git',
  ],
  
  // 安全列表 - 防止被误删的类
  safelist: [
    'bg-red-500',
    'text-white',
    {
      pattern: /bg-(red|green|blue)-(400|500|600)/,
      variants: ['lg', 'hover', 'focus', 'lg:hover'],
    },
  ],
  
  // 阻止列表 - 确保不包含的类
  blocklist: [
    'container',
    'collapse',
  ],
}
```

#### PurgeCSS 进阶配置
```javascript
// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
    ...(process.env.NODE_ENV === 'production' && {
      '@fullhuman/postcss-purgecss': {
        content: [
          './src/**/*.{js,jsx,ts,tsx}',
          './public/index.html',
        ],
        defaultExtractor: content => {
          // 提取所有可能的类名
          const broadMatches = content.match(/[^<>"'`\s]*[^<>"'`\s:]/g) || []
          const innerMatches = content.match(/[^<>"'`\s.()]*[^<>"'`\s.():]/g) || []
          return broadMatches.concat(innerMatches)
        },
        safelist: [
          /^bg-/,
          /^text-/,
          /^border-/,
          /^hover:/,
          /^focus:/,
          /^active:/,
          /^dark:/,
        ],
      }
    }),
  },
}
```

### 10.2 构建优化

#### CSS 分层策略
```css
/* 基础层 - 重置样式和基础设置 */
@layer base {
  * {
    box-sizing: border-box;
  }
  
  html {
    font-family: ui-sans-serif, system-ui, sans-serif;
    line-height: 1.5;
  }
  
  body {
    margin: 0;
    color: theme('colors.gray.900');
    background-color: theme('colors.white');
  }
}

/* 组件层 - 可复用组件样式 */
@layer components {
  .btn {
    @apply inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm transition-colors;
  }
  
  .card {
    @apply bg-white overflow-hidden shadow rounded-lg;
  }
}

/* 工具层 - 原子化工具类 */
@layer utilities {
  .text-shadow {
    text-shadow: 0 2px 4px rgba(0,0,0,0.10);
  }
  
  .text-shadow-md {
    text-shadow: 0 4px 8px rgba(0,0,0,0.12), 0 2px 4px rgba(0,0,0,0.08);
  }
  
  .text-shadow-lg {
    text-shadow: 0 15px 30px rgba(0,0,0,0.11), 0 5px 15px rgba(0,0,0,0.08);
  }
  
  .text-shadow-none {
    text-shadow: none;
  }
}
```

#### 条件加载
```javascript
// 动态导入 Tailwind 组件
const loadTailwindComponent = async (componentName) => {
  const { default: component } = await import(`./styles/components/${componentName}.css`)
  return component
}

// 按需加载样式
if (typeof window !== 'undefined' && window.innerWidth >= 1024) {
  import('./styles/desktop.css')
}
```

### 10.3 运行时优化

#### CSS-in-JS 优化
```javascript
// 使用 Twin.macro 在 CSS-in-JS 中使用 Tailwind
import tw, { styled } from 'twin.macro'

// 基础样式
const Button = styled.button`
  ${tw`px-4 py-2 rounded bg-blue-500 text-white hover:bg-blue-600`}
`

// 条件样式
const Card = styled.div(({ variant }) => [
  tw`p-6 rounded-lg shadow-md`,
  variant === 'dark' && tw`bg-gray-800 text-white`,
  variant === 'light' && tw`bg-white text-gray-900`,
])

// 响应式样式
const Container = styled.div`
  ${tw`container mx-auto px-4`}
  ${tw`sm:px-6`}
  ${tw`lg:px-8`}
`
```

#### 类名优化
```javascript
// 使用 clsx 或 classnames 优化类名合并
import clsx from 'clsx'

function Button({ variant, size, disabled, className, ...props }) {
  return (
    <button
      className={clsx(
        // 基础样式
        'inline-flex items-center justify-center font-medium transition-colors',
        
        // 变体样式
        {
          'bg-blue-500 text-white hover:bg-blue-600': variant === 'primary',
          'bg-gray-200 text-gray-900 hover:bg-gray-300': variant === 'secondary',
          'bg-transparent text-blue-600 hover:bg-blue-50': variant === 'ghost',
        },
        
        // 尺寸样式
        {
          'px-3 py-1.5 text-sm': size === 'sm',
          'px-4 py-2 text-sm': size === 'md',
          'px-6 py-3 text-base': size === 'lg',
        },
        
        // 状态样式
        {
          'opacity-50 cursor-not-allowed': disabled,
        },
        
        // 自定义样式
        className
      )}
      disabled={disabled}
      {...props}
    />
  )
}
```

---

## 11. 最佳实践

### 11.1 代码组织

#### 文件结构
```
src/
├── styles/
│   ├── globals.css          # 全局样式入口
│   ├── base.css            # 基础样式
│   ├── components.css      # 组件样式
│   ├── utilities.css       # 工具类
│   └── vendor.css          # 第三方样式
├── components/
│   ├── ui/                 # 基础 UI 组件
│   │   ├── Button.jsx
│   │   ├── Card.jsx
│   │   └── Modal.jsx
│   └── layout/             # 布局组件
│       ├── Header.jsx
│       ├── Sidebar.jsx
│       └── Footer.jsx
└── utils/
    └── cn.js              # 类名合并工具
```

#### 样式分层
```css
/* globals.css */
@import 'tailwindcss/base';
@import './base.css';

@import 'tailwindcss/components';
@import './components.css';

@import 'tailwindcss/utilities';
@import './utilities.css';

/* base.css - 基础样式重置和设置 */
@layer base {
  html {
    @apply antialiased;
  }
  
  body {
    @apply bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100;
  }
  
  * {
    @apply border-gray-200 dark:border-gray-700;
  }
}

/* components.css - 组件样式 */
@layer components {
  .btn {
    @apply inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-md transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2;
  }
  
  .card {
    @apply bg-white dark:bg-gray-800 rounded-lg shadow-sm border border-gray-200 dark:border-gray-700;
  }
}

/* utilities.css - 自定义工具类 */
@layer utilities {
  .scrollbar-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
  .scrollbar-hide::-webkit-scrollbar {
    display: none;
  }
}
```

### 11.2 命名约定

#### 语义化类名
```html
<!-- ❌ 避免：意义不明的类名 -->
<div class="w-64 h-32 bg-blue-500 rounded p-4">
  内容
</div>

<!-- ✅ 推荐：使用组件类 -->
<div class="card-primary">
  内容
</div>

<!-- ✅ 推荐：组合语义化 -->
<article class="blog-post">
  <header class="blog-post-header">
    <h1 class="blog-post-title">标题</h1>
    <time class="blog-post-date">日期</time>
  </header>
  <div class="blog-post-content">
    内容
  </div>
</article>
```

#### 组件变体命名
```css
/* 按钮变体 */
@layer components {
  .btn {
    @apply inline-flex items-center justify-center font-medium rounded-md transition-colors;
  }
  
  /* 主要变体 */
  .btn-primary {
    @apply btn bg-blue-600 text-white hover:bg-blue-700;
  }
  
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-900 hover:bg-gray-300;
  }
  
  .btn-danger {
    @apply btn bg-red-600 text-white hover:bg-red-700;
  }
  
  /* 尺寸变体 */
  .btn-sm {
    @apply btn px-3 py-1.5 text-sm;
  }
  
  .btn-lg {
    @apply btn px-6 py-3 text-base;
  }
  
  /* 状态变体 */
  .btn-loading {
    @apply btn opacity-75 cursor-not-allowed;
  }
  
  .btn-disabled {
    @apply btn opacity-50 cursor-not-allowed pointer-events-none;
  }
}
```

### 11.3 响应式设计模式

#### Mobile-First 方法
```html
<!-- ✅ 推荐：移动优先 -->
<div class="
  text-sm sm:text-base md:text-lg lg:text-xl
  p-4 sm:p-6 md:p-8
  grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3
">
  <!-- 从小屏幕开始，逐步增强 -->
</div>

<!-- ❌ 避免：桌面优先 -->
<div class="
  text-xl lg:text-lg md:text-base sm:text-sm
  p-8 md:p-6 sm:p-4
">
  <!-- 难以维护和理解 -->
</div>
```

#### 容器查询模式
```css
/* 定义容器查询组件 */
@layer components {
  .card-container {
    container-type: inline-size;
    @apply w-full;
  }
  
  .card-responsive {
    @apply p-4;
  }
  
  @container (min-width: 400px) {
    .card-responsive {
      @apply p-6;
    }
  }
  
  @container (min-width: 600px) {
    .card-responsive {
      @apply p-8 grid grid-cols-2 gap-6;
    }
  }
}
```

### 11.4 可维护性

#### 组件抽象策略
```javascript
// utils/cn.js - 类名合并工具
import { clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs) {
  return twMerge(clsx(inputs))
}

// components/Button.jsx
import { cn } from '../utils/cn'

const buttonVariants = {
  variant: {
    primary: 'bg-blue-600 text-white hover:bg-blue-700',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
    outline: 'border border-gray-300 bg-transparent hover:bg-gray-50',
  },
  size: {
    sm: 'px-3 py-1.5 text-sm',
    md: 'px-4 py-2 text-sm',
    lg: 'px-6 py-3 text-base',
  },
}

export function Button({ 
  variant = 'primary', 
  size = 'md', 
  className, 
  ...props 
}) {
  return (
    <button
      className={cn(
        'inline-flex items-center justify-center font-medium rounded-md transition-colors',
        buttonVariants.variant[variant],
        buttonVariants.size[size],
        className
      )}
      {...props}
    />
  )
}
```

#### 设计系统集成
```javascript
// tokens/design-tokens.js
export const designTokens = {
  colors: {
    primary: {
      50: '#eff6ff',
      500: '#3b82f6',
      900: '#1e3a8a',
    },
    gray: {
      50: '#f9fafb',
      500: '#6b7280',
      900: '#111827',
    },
  },
  spacing: {
    xs: '0.5rem',
    sm: '1rem',
    md: '1.5rem',
    lg: '2rem',
    xl: '3rem',
  },
  typography: {
    fontSizes: {
      sm: '0.875rem',
      base: '1rem',
      lg: '1.125rem',
      xl: '1.25rem',
    },
  },
}

// 在 Tailwind 配置中使用
// tailwind.config.js
const { designTokens } = require('./tokens/design-tokens')

module.exports = {
  theme: {
    extend: {
      colors: designTokens.colors,
      spacing: designTokens.spacing,
      fontSize: designTokens.typography.fontSizes,
    },
  },
}
```

---

## 12. 插件生态

### 12.1 官方插件

#### @tailwindcss/forms
```bash
npm install @tailwindcss/forms
```

```javascript
// tailwind.config.js
module.exports = {
  plugins: [
    require('@tailwindcss/forms'),
  ],
}
```

```html
<!-- 美化的表单元素 -->
<form class="space-y-6">
  <div>
    <label for="email" class="block text-sm font-medium text-gray-700">
      邮箱
    </label>
    <input
      type="email"
      id="email"
      class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500"
      placeholder="输入邮箱地址"
    />
  </div>
  
  <div>
    <label for="message" class="block text-sm font-medium text-gray-700">
      消息
    </label>
    <textarea
      id="message"
      rows="4"
      class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500"
      placeholder="输入消息内容"
    ></textarea>
  </div>
  
  <div class="flex items-center">
    <input
      id="agree"
      type="checkbox"
      class="h-4 w-4 rounded border-gray-300 text-blue-600 focus:ring-blue-500"
    />
    <label for="agree" class="ml-2 block text-sm text-gray-900">
      我同意条款和条件
    </label>
  </div>
</form>
```

#### @tailwindcss/typography
```bash
npm install @tailwindcss/typography
```

```html
<!-- 文章排版 -->
<article class="prose prose-lg prose-blue max-w-none">
  <h1>文章标题</h1>
  <p class="lead">
    这是文章的引导段落，会有特殊的样式。
  </p>
  <p>
    这是正文段落。插件会自动为各种 HTML 元素添加合适的样式，
    包括标题、段落、列表、引用等。
  </p>
  <blockquote>
    <p>这是一个引用块，会有特殊的样式。</p>
  </blockquote>
  <ul>
    <li>列表项目一</li>
    <li>列表项目二</li>
    <li>列表项目三</li>
  </ul>
</article>

<!-- 暗色模式文章 -->
<article class="prose prose-lg prose-invert dark:prose-invert">
  <!-- 暗色模式下的文章样式 -->
</article>
```

#### @tailwindcss/aspect-ratio
```bash
npm install @tailwindcss/aspect-ratio
```

```html
<!-- 响应式宽高比 -->
<div class="aspect-w-16 aspect-h-9">
  <iframe 
    src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
    frameborder="0" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
    allowfullscreen
    class="w-full h-full object-cover"
  ></iframe>
</div>

<!-- 不同宽高比 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div class="aspect-w-1 aspect-h-1">
    <img src="square-image.jpg" alt="正方形图片" class="object-cover" />
  </div>
  
  <div class="aspect-w-3 aspect-h-2">
    <img src="landscape-image.jpg" alt="横向图片" class="object-cover" />
  </div>
  
  <div class="aspect-w-2 aspect-h-3">
    <img src="portrait-image.jpg" alt="纵向图片" class="object-cover" />
  </div>
</div>
```

### 12.2 社区插件

#### tailwindcss-animate
```bash
npm install tailwindcss-animate
```

```javascript
// tailwind.config.js
module.exports = {
  plugins: [
    require('tailwindcss-animate'),
  ],
}
```

```html
<!-- 预定义动画 -->
<div class="animate-fade-in">淡入动画</div>
<div class="animate-slide-up">向上滑动</div>
<div class="animate-bounce">弹跳动画</div>
<div class="animate-pulse">脉冲动画</div>

<!-- 悬停触发动画 -->
<button class="hover:animate-bounce transition-all duration-300">
  悬停弹跳
</button>

<!-- 延迟动画 -->
<div class="animate-fade-in animation-delay-200">
  延迟200ms的淡入
</div>
```

#### @tailwindcss/line-clamp
```bash
npm install @tailwindcss/line-clamp
```

```html
<!-- 文本截断 -->
<p class="line-clamp-2">
  这是一段很长的文本，会被截断到两行，超出的部分用省略号表示...
</p>

<p class="line-clamp-3">
  这是另一段文本，会被截断到三行。
</p>

<!-- 响应式截断 -->
<p class="line-clamp-2 md:line-clamp-3 lg:line-clamp-none">
  移动端显示2行，平板显示3行，桌面端不截断
</p>
```

### 12.3 自定义插件

#### 创建简单插件
```javascript
// plugins/text-shadow.js
const plugin = require('tailwindcss/plugin')

module.exports = plugin(function({ addUtilities, theme }) {
  const textShadowUtilities = {
    '.text-shadow-sm': {
      textShadow: '0 1px 2px rgba(0, 0, 0, 0.05)',
    },
    '.text-shadow': {
      textShadow: '0 1px 3px rgba(0, 0, 0, 0.1), 0 1px 2px rgba(0, 0, 0, 0.06)',
    },
    '.text-shadow-md': {
      textShadow: '0 4px 6px rgba(0, 0, 0, 0.07), 0 2px 4px rgba(0, 0, 0, 0.06)',
    },
    '.text-shadow-lg': {
      textShadow: '0 10px 15px rgba(0, 0, 0, 0.1), 0 4px 6px rgba(0, 0, 0, 0.05)',
    },
    '.text-shadow-xl': {
      textShadow: '0 20px 25px rgba(0, 0, 0, 0.1), 0 10px 10px rgba(0, 0, 0, 0.04)',
    },
    '.text-shadow-none': {
      textShadow: 'none',
    },
  }

  addUtilities(textShadowUtilities)
})

// 在配置中使用
// tailwind.config.js
module.exports = {
  plugins: [
    require('./plugins/text-shadow'),
  ],
}
```

#### 高级插件示例
```javascript
// plugins/scroll-snap.js
const plugin = require('tailwindcss/plugin')

module.exports = plugin(function({ addUtilities, addComponents, theme }) {
  // 添加滚动吸附工具类
  addUtilities({
    '.scroll-snap-none': {
      'scroll-snap-type': 'none',
    },
    '.scroll-snap-x': {
      'scroll-snap-type': 'x mandatory',
    },
    '.scroll-snap-y': {
      'scroll-snap-type': 'y mandatory',
    },
    '.scroll-snap-both': {
      'scroll-snap-type': 'both mandatory',
    },
    '.scroll-snap-start': {
      'scroll-snap-align': 'start',
    },
    '.scroll-snap-center': {
      'scroll-snap-align': 'center',
    },
    '.scroll-snap-end': {
      'scroll-snap-align': 'end',
    },
  })

  // 添加滚动组件
  addComponents({
    '.carousel': {
      display: 'flex',
      'overflow-x': 'auto',
      'scroll-snap-type': 'x mandatory',
      'scroll-behavior': 'smooth',
      '-webkit-overflow-scrolling': 'touch',
      
      '&::-webkit-scrollbar': {
        display: 'none',
      },
      
      '& > *': {
        'scroll-snap-align': 'start',
        'flex-shrink': '0',
      },
    },
    
    '.carousel-vertical': {
      'flex-direction': 'column',
      'overflow-y': 'auto',
      'overflow-x': 'hidden',
      'scroll-snap-type': 'y mandatory',
    },
  })
})
```

---

## 13. 与框架集成

### 13.1 React 集成

#### Create React App
```bash
# 创建项目
npx create-react-app my-app
cd my-app

# 安装 Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 配置文件会自动生成
```

```javascript
// tailwind.config.js
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

```css
/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### Next.js 集成
```bash
# 创建 Next.js 项目（已内置 Tailwind 支持）
npx create-next-app@latest my-app --tailwind --typescript

# 或手动添加到现有项目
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

#### React 组件示例
```jsx
// components/Button.jsx
import React from 'react'
import { cn } from '../lib/utils'

const Button = React.forwardRef(({ 
  className, 
  variant = 'default', 
  size = 'default',
  asChild = false,
  ...props 
}, ref) => {
  const Comp = asChild ? 'span' : 'button'
  
  return (
    <Comp
      className={cn(
        // 基础样式
        'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50',
        
        // 变体样式
        {
          'bg-primary text-primary-foreground hover:bg-primary/90': variant === 'default',
          'bg-destructive text-destructive-foreground hover:bg-destructive/90': variant === 'destructive',
          'border border-input bg-background hover:bg-accent hover:text-accent-foreground': variant === 'outline',
          'bg-secondary text-secondary-foreground hover:bg-secondary/80': variant === 'secondary',
          'hover:bg-accent hover:text-accent-foreground': variant === 'ghost',
          'text-primary underline-offset-4 hover:underline': variant === 'link',
        },
        
        // 尺寸样式
        {
          'h-10 px-4 py-2': size === 'default',
          'h-9 rounded-md px-3': size === 'sm',
          'h-11 rounded-md px-8': size === 'lg',
          'h-10 w-10': size === 'icon',
        },
        
        className
      )}
      ref={ref}
      {...props}
    />
  )
})

Button.displayName = 'Button'

export { Button }
```

### 13.2 Vue 集成

#### Vue 3 + Vite
```bash
# 创建项目
npm create vue@latest my-vue-app
cd my-vue-app

# 安装 Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
module.exports = {
  content: [
    "./index.html",
    "./src/**/*.{vue,js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

#### Vue 组件示例
```vue
<!-- components/BaseButton.vue -->
<template>
  <component
    :is="tag"
    :class="buttonClasses"
    v-bind="$attrs"
    @click="handleClick"
  >
    <slot />
  </component>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  variant: {
    type: String,
    default: 'primary',
    validator: (value) => ['primary', 'secondary', 'outline', 'ghost'].includes(value)
  },
  size: {
    type: String,
    default: 'md',
    validator: (value) => ['sm', 'md', 'lg'].includes(value)
  },
  tag: {
    type: String,
    default: 'button'
  },
  disabled: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['click'])

const buttonClasses = computed(() => {
  const baseClasses = 'inline-flex items-center justify-center font-medium rounded-md transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2'
  
  const variantClasses = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500',
    outline: 'border border-gray-300 bg-transparent hover:bg-gray-50 focus:ring-blue-500',
    ghost: 'text-gray-600 hover:bg-gray-100 focus:ring-gray-500'
  }
  
  const sizeClasses = {
    sm: 'px-3 py-1.5 text-sm',
    md: 'px-4 py-2 text-sm',
    lg: 'px-6 py-3 text-base'
  }
  
  const disabledClasses = props.disabled ? 'opacity-50 cursor-not-allowed' : ''
  
  return [
    baseClasses,
    variantClasses[props.variant],
    sizeClasses[props.size],
    disabledClasses
  ].filter(Boolean).join(' ')
})

const handleClick = (event) => {
  if (!props.disabled) {
    emit('click', event)
  }
}
</script>
```

### 13.3 Angular 集成

#### Angular CLI
```bash
# 创建项目
ng new my-angular-app
cd my-angular-app

# 安装 Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init
```

```javascript
// tailwind.config.js
module.exports = {
  content: [
    "./src/**/*.{html,ts}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

```css
/* src/styles.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### Angular 组件示例
```typescript
// button.component.ts
import { Component, Input, HostBinding } from '@angular/core'

@Component({
  selector: 'app-button',
  template: `
    <ng-content></ng-content>
  `,
  styleUrls: ['./button.component.css']
})
export class ButtonComponent {
  @Input() variant: 'primary' | 'secondary' | 'outline' = 'primary'
  @Input() size: 'sm' | 'md' | 'lg' = 'md'
  @Input() disabled: boolean = false

  @HostBinding('class') get cssClass() {
    const baseClasses = 'inline-flex items-center justify-center font-medium rounded-md transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2'
    
    const variantClasses = {
      primary: 'bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500',
      secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500',
      outline: 'border border-gray-300 bg-transparent hover:bg-gray-50 focus:ring-blue-500'
    }
    
    const sizeClasses = {
      sm: 'px-3 py-1.5 text-sm',
      md: 'px-4 py-2 text-sm',
      lg: 'px-6 py-3 text-base'
    }
    
    const disabledClasses = this.disabled ? 'opacity-50 cursor-not-allowed' : ''
    
    return [
      baseClasses,
      variantClasses[this.variant],
      sizeClasses[this.size],
      disabledClasses
    ].filter(Boolean).join(' ')
  }
}
```

---

## 14. 常见问题解决

### 14.1 样式冲突

#### 解决第三方库冲突
```css
/* 使用命名空间隔离 */
.tailwind-scope {
  @tailwind base;
  @tailwind components;
  @tailwind utilities;
}

/* 或者使用 CSS 层级 */
@layer tailwind-base {
  @tailwind base;
}

@layer tailwind-components {
  @tailwind components;
}

@layer tailwind-utilities {
  @tailwind utilities;
}
```

#### 特异性问题
```css
/* 提高 Tailwind 工具类的特异性 */
@layer utilities {
  .!text-red-500 {
    color: #ef4444 !important;
  }
  
  .!bg-blue-500 {
    background-color: #3b82f6 !important;
  }
}

/* 或者在配置中启用 important */
// tailwind.config.js
module.exports = {
  important: true, // 或者使用选择器 '#app'
  // ...
}
```

### 14.2 性能问题

#### 大文件优化
```javascript
// tailwind.config.js
module.exports = {
  content: [
    // 更精确的文件匹配
    './src/components/**/*.{js,jsx,ts,tsx}',
    './src/pages/**/*.{js,jsx,ts,tsx}',
    
    // 排除不需要的文件
    '!./src/**/*.test.{js,jsx,ts,tsx}',
    '!./src/**/*.stories.{js,jsx,ts,tsx}',
  ],
  
  // 阻止不需要的类
  blocklist: [
    'container',
    'collapse',
  ],
  
  // 安全列表确保重要类不被删除
  safelist: [
    'bg-red-500',
    'text-white',
    /^bg-\w+-\d+$/,
    {
      pattern: /^(bg|text|border)-(red|green|blue)-(400|500|600)$/,
      variants: ['hover', 'focus'],
    },
  ],
}
```

#### 运行时优化
```javascript
// 使用 CSS-in-JS 库时的优化
import { tw } from 'twind'

// ❌ 避免：在渲染中动态生成类名
function Component({ type }) {
  return <div className={tw(`bg-${type}-500`)} />
}

// ✅ 推荐：预定义类名映射
const typeClasses = {
  primary: 'bg-blue-500',
  secondary: 'bg-gray-500',
  success: 'bg-green-500',
}

function Component({ type }) {
  return <div className={tw(typeClasses[type])} />
}
```

### 14.3 开发体验

#### 编辑器配置
```json
// VS Code settings.json
{
  "tailwindCSS.includeLanguages": {
    "plaintext": "html"
  },
  "tailwindCSS.experimental.classRegex": [
    "tw`([^`]*)",
    ["clsx\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"],
    ["classnames\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]
  ],
  "editor.quickSuggestions": {
    "strings": true
  },
  "css.validate": false,
  "scss.validate": false,
  "less.validate": false
}
```

#### 类名排序
```bash
# 安装 Prettier 插件
npm install -D prettier prettier-plugin-tailwindcss

# .prettierrc
{
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

#### 智能提示配置
```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './src/**/*.{js,jsx,ts,tsx}',
  ],
  theme: {
    extend: {
      // 自定义类也会有智能提示
      colors: {
        brand: {
          50: '#eff6ff',
          500: '#3b82f6',
          900: '#1e3a8a',
        }
      }
    },
  },
  plugins: [],
}
```

---

## 15. 高级技巧

### 15.1 动态类名生成

#### 安全的动态类名
```javascript
// ❌ 不安全：可能被 PurgeCSS 误删
function Button({ color }) {
  return <button className={`bg-${color}-500`} />
}

// ✅ 安全：预定义映射
const colorMap = {
  red: 'bg-red-500 hover:bg-red-600',
  blue: 'bg-blue-500 hover:bg-blue-600',
  green: 'bg-green-500 hover:bg-green-600',
}

function Button({ color }) {
  return <button className={colorMap[color]} />
}

// ✅ 更安全：使用完整类名
const colors = ['red', 'blue', 'green']
function Button({ color }) {
  const isValidColor = colors.includes(color)
  return (
    <button 
      className={isValidColor ? `bg-${color}-500 hover:bg-${color}-600` : 'bg-gray-500'}
    />
  )
}
```

#### 条件类名模式
```javascript
import clsx from 'clsx'

function Card({ variant, size, isActive, className }) {
  return (
    <div
      className={clsx(
        // 基础样式
        'rounded-lg border shadow-sm transition-colors',
        
        // 条件样式
        {
          // 变体
          'bg-white border-gray-200': variant === 'default',
          'bg-blue-50 border-blue-200': variant === 'primary',
          'bg-red-50 border-red-200': variant === 'danger',
          
          // 尺寸
          'p-4': size === 'sm',
          'p-6': size === 'md',
          'p-8': size === 'lg',
          
          // 状态
          'ring-2 ring-blue-500': isActive,
          'opacity-50': disabled,
        },
        
        // 自定义类名
        className
      )}
    />
  )
}
```

### 15.2 高级响应式技巧

#### 容器查询实现
```css
/* 使用 CSS 容器查询 */
@layer components {
  .adaptive-card {
    container-type: inline-size;
    @apply bg-white rounded-lg shadow p-4;
  }
  
  .adaptive-content {
    @apply flex flex-col space-y-4;
  }
  
  /* 当容器宽度 >= 400px 时 */
  @container (min-width: 400px) {
    .adaptive-content {
      @apply flex-row space-y-0 space-x-4;
    }
  }
  
  /* 当容器宽度 >= 600px 时 */
  @container (min-width: 600px) {
    .adaptive-card {
      @apply p-8;
    }
    
    .adaptive-content {
      @apply space-x-8;
    }
  }
}
```

#### 自定义断点策略
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    screens: {
      // 移动设备
      'xs': '475px',
      'sm': '640px',
      
      // 平板设备
      'md': '768px',
      'lg': '1024px',
      
      // 桌面设备
      'xl': '1280px',
      '2xl': '1536px',
      
      // 自定义断点
      'tablet': '768px',
      'laptop': '1024px',
      'desktop': '1280px',
      
      // 高度断点
      'h-sm': {'raw': '(min-height: 640px)'},
      'h-md': {'raw': '(min-height: 768px)'},
      'h-lg': {'raw': '(min-height: 1024px)'},
      
      // 特殊设备
      'retina': {'raw': '(-webkit-min-device-pixel-ratio: 2)'},
      'print': {'raw': 'print'},
      
      // 范围断点
      'sm-only': {'min': '640px', 'max': '767px'},
      'md-only': {'min': '768px', 'max': '1023px'},
      'lg-only': {'min': '1024px', 'max': '1279px'},
    },
  },
}
```

### 15.3 性能优化技巧

#### 选择性导入
```css
/* 只导入需要的 Tailwind 层 */
/* @tailwind base;    不导入重置样式 */
@tailwind components;
@tailwind utilities;

/* 或者选择性导入特定组件 */
@import 'tailwindcss/components/buttons';
@import 'tailwindcss/components/forms';
```

#### 关键 CSS 提取
```javascript
// critical.config.js
module.exports = {
  base: 'dist/',
  src: 'index.html',
  css: ['dist/styles.css'],
  target: {
    css: 'critical.css',
    html: 'index-critical.html'
  },
  width: 1300,
  height: 900,
  ignore: {
    atrule: ['@font-face'],
    rule: [/^\.sr-only/]
  },
  penthouse: {
    blockJSRequests: false,
  }
}
```

### 15.4 主题系统高级用法

#### 多主题支持
```javascript
// themes.js
export const themes = {
  light: {
    primary: '#3b82f6',
    secondary: '#6b7280',
    background: '#ffffff',
    surface: '#f9fafb',
    text: '#111827',
    muted: '#6b7280',
  },
  dark: {
    primary: '#60a5fa',
    secondary: '#9ca3af',
    background: '#111827',
    surface: '#1f2937',
    text: '#f9fafb',
    muted: '#9ca3af',
  },
  high_contrast: {
    primary: '#000000',
    secondary: '#333333',
    background: '#ffffff',
    surface: '#f0f0f0',
    text: '#000000',
    muted: '#666666',
  }
}

// theme-provider.js
class ThemeProvider {
  constructor() {
    this.currentTheme = 'light'
    this.root = document.documentElement
  }
  
  setTheme(themeName) {
    const theme = themes[themeName]
    if (!theme) return
    
    // 设置 CSS 变量
    Object.entries(theme).forEach(([key, value]) => {
      this.root.style.setProperty(`--color-${key}`, value)
    })
    
    // 更新 class
    this.root.className = this.root.className
      .replace(/theme-\w+/g, '')
      .trim() + ` theme-${themeName}`
    
    this.currentTheme = themeName
    localStorage.setItem('theme', themeName)
  }
  
  getTheme() {
    return this.currentTheme
  }
  
  toggleTheme() {
    const themes = ['light', 'dark', 'high_contrast']
    const currentIndex = themes.indexOf(this.currentTheme)
    const nextIndex = (currentIndex + 1) % themes.length
    this.setTheme(themes[nextIndex])
  }
}
```

#### CSS 变量与 Tailwind 集成
```css
/* 定义 CSS 变量 */
:root {
  --color-primary-h: 217;
  --color-primary-s: 91%;
  --color-primary-l: 60%;
  --color-primary: hsl(var(--color-primary-h) var(--color-primary-s) var(--color-primary-l));
}

.theme-dark {
  --color-primary-l: 70%;
}

/* 使用变量 */
@layer utilities {
  .bg-primary-custom {
    background-color: var(--color-primary);
  }
  
  .bg-primary-alpha-50 {
    background-color: hsl(var(--color-primary-h) var(--color-primary-s) var(--color-primary-l) / 0.5);
  }
  
  .text-primary-custom {
    color: var(--color-primary);
  }
}
```

---

## 总结

### 学习路径建议

#### 🚀 **第一阶段（1-2周）：基础掌握**
1. 理解 Utility-First 概念
2. 掌握基础工具类（间距、颜色、字体、布局）
3. 学会响应式设计
4. 配置开发环境

#### 🎯 **第二阶段（2-3周）：深入应用**
1. 掌握 Flexbox 和 Grid 布局
2. 学习伪类和状态管理
3. 实现暗色模式
4. 组件抽象和 @apply 使用

#### 🔧 **第三阶段（2-4周）：高级技巧**
1. 自定义配置和主题扩展
2. 插件开发和生态利用
3. 性能优化和最佳实践
4. 与框架深度集成

#### 🏆 **第四阶段（持续）：专家级应用**
1. 构建设计系统
2. 团队规范制定
3. 复杂项目架构
4. 社区贡献

### 核心价值

- **🚀 开发效率**：大幅提升 UI 开发速度
- **🎨 设计一致性**：基于设计系统的约束
- **📱 响应式友好**：移动优先的设计理念
- **🔧 高度可定制**：完全的配置自由度
- **⚡ 性能优化**：按需打包，体积极小
- **🎯 易于维护**：原子化类名，逻辑清晰

### 最佳实践总结

1. **始终移动优先**：从小屏开始，逐步增强
2. **组件化思维**：合理使用 @apply 抽象重复样式
3. **性能意识**：配置精确的 content 路径
4. **团队规范**：建立统一的命名和组织约定
5. **持续学习**：跟进最新特性和最佳实践

Tailwind CSS 是一个强大且灵活的工具，掌握它将大大提升你的前端开发效率和代码质量。记住，最好的学习方式就是在实际项目中不断实践和探索！