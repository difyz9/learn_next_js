# Vite 学习笔记

## 1. Vite 基础概念

### 1.1 什么是 Vite
- **定义**：下一代前端构建工具，基于 ES 模块的快速开发服务器
- **核心理念**：利用浏览器原生 ES 模块支持，实现极快的冷启动
- **作者**：尤雨溪（Vue.js 作者）
- **首次发布**：2020年

### 1.2 Vite vs 传统构建工具

| 特性 | Vite | Webpack | Rollup |
|------|------|---------|--------|
| 开发启动速度 | 极快（秒级） | 慢（分钟级） | 中等 |
| 热更新速度 | 极快 | 中等 | 中等 |
| 生产构建 | Rollup | 自身 | 自身 |
| 配置复杂度 | 简单 | 复杂 | 中等 |
| 生态系统 | 快速增长 | 成熟 | 中等 |

### 1.3 Vite 的优势
- **快速冷启动**：无需打包，直接启动开发服务器
- **即时热更新**：基于 ESM 的 HMR，更新速度与项目大小无关
- **开箱即用**：内置 TypeScript、JSX、CSS 等支持
- **优化的构建**：基于 Rollup 的生产构建，内置优化
- **插件生态**：丰富的插件系统，兼容 Rollup 插件

## 2. 环境搭建与项目创建

### 2.1 系统要求
```bash
# Node.js 版本要求
node --version  # >= 14.18+, 16+

# 推荐使用 pnpm
npm install -g pnpm
```

### 2.2 创建项目
```bash
# 使用 create-vite
npm create vite@latest my-project
cd my-project
npm install
npm run dev

# 或使用 pnpm
pnpm create vite my-project
cd my-project
pnpm install
pnpm dev

# 直接指定模板
npm create vite@latest my-react-app -- --template react
npm create vite@latest my-vue-app -- --template vue
npm create vite@latest my-ts-app -- --template react-ts
```

### 2.3 官方模板
- `vanilla` - 原生 JavaScript
- `vanilla-ts` - 原生 TypeScript
- `react` - React
- `react-ts` - React + TypeScript
- `vue` - Vue 3
- `vue-ts` - Vue 3 + TypeScript
- `preact` - Preact
- `preact-ts` - Preact + TypeScript
- `lit` - Lit
- `lit-ts` - Lit + TypeScript
- `svelte` - Svelte
- `svelte-ts` - Svelte + TypeScript

## 3. 基本配置

### 3.1 配置文件
```javascript
// vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true,
    cors: true
  },
  build: {
    outDir: 'dist',
    sourcemap: true
  }
})
```

### 3.2 TypeScript 配置
```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@utils': path.resolve(__dirname, './src/utils')
    }
  },
  server: {
    port: 3000,
    host: true, // 允许外部访问
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  }
})
```

### 3.3 环境变量配置
```bash
# .env
VITE_APP_TITLE=My App
VITE_API_BASE_URL=https://api.example.com

# .env.development
VITE_API_BASE_URL=http://localhost:8080

# .env.production
VITE_API_BASE_URL=https://api.production.com
```

```javascript
// 在代码中使用
console.log(import.meta.env.VITE_APP_TITLE)
console.log(import.meta.env.VITE_API_BASE_URL)
```

## 4. 开发服务器

### 4.1 基本使用
```bash
# 启动开发服务器
npm run dev
# 或
vite

# 指定端口
vite --port 4000

# 指定主机
vite --host

# 打开浏览器
vite --open
```

### 4.2 服务器配置
```javascript
export default defineConfig({
  server: {
    port: 3000,
    host: '0.0.0.0', // 监听所有地址
    open: '/dashboard', // 自动打开指定路径
    cors: true,
    strictPort: true, // 端口被占用时退出
    hmr: {
      port: 24678 // HMR 端口
    }
  }
})
```

### 4.3 代理配置
```javascript
export default defineConfig({
  server: {
    proxy: {
      // 字符串简写
      '/foo': 'http://localhost:4567',
      
      // 带选项
      '/api': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      },
      
      // 正则表达式
      '^/fallback/.*': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/fallback/, '')
      },
      
      // WebSocket 代理
      '/socket.io': {
        target: 'ws://localhost:3001',
        ws: true
      }
    }
  }
})
```

## 5. 热模块替换 (HMR)

### 5.1 基本概念
- **HMR**：Hot Module Replacement，热模块替换
- **作用**：在运行时更新模块，无需完整刷新页面
- **优势**：保持应用状态，提高开发效率

### 5.2 HMR API
```javascript
// 检查是否支持 HMR
if (import.meta.hot) {
  // 接受自身更新
  import.meta.hot.accept()
  
  // 接受依赖更新
  import.meta.hot.accept('./utils.js', (newUtils) => {
    // 使用新的 utils
  })
  
  // 监听自定义事件
  import.meta.hot.on('custom-event', (data) => {
    console.log('Received:', data)
  })
  
  // 发送自定义事件
  import.meta.hot.send('custom-event', { message: 'Hello' })
  
  // 模块销毁时清理
  import.meta.hot.dispose(() => {
    // 清理工作
  })
}
```

### 5.3 框架集成
```javascript
// React 示例
import { useState } from 'react'

function App() {
  const [count, setCount] = useState(0)
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>
        Increment
      </button>
    </div>
  )
}

// HMR 保持状态
if (import.meta.hot) {
  import.meta.hot.accept()
}

export default App
```

## 6. 静态资源处理

### 6.1 导入静态资源
```javascript
// 导入图片
import imgUrl from './img.png'
document.getElementById('hero-img').src = imgUrl

// 显式 URL 导入
import assetAsURL from './asset.js?url'

// 导入为字符串
import assetAsString from './asset.txt?raw'

// 导入 Web Workers
import Worker from './worker.js?worker'
const worker = new Worker()

// 导入为内联字符串
import inlineWorker from './worker.js?worker&inline'
```

### 6.2 public 目录
```
public/
├── favicon.ico
├── robots.txt
└── images/
    └── logo.png
```

```html
<!-- 直接引用 public 目录资源 -->
<img src="/images/logo.png" alt="Logo">
```

### 6.3 资源处理配置
```javascript
export default defineConfig({
  build: {
    assetsDir: 'assets', // 静态资源目录
    assetsInlineLimit: 4096, // 小于 4kb 的资源内联为 base64
    rollupOptions: {
      output: {
        // 自定义资源文件名
        assetFileNames: (assetInfo) => {
          const info = assetInfo.name.split('.')
          const ext = info[info.length - 1]
          if (/png|jpe?g|svg|gif|tiff|bmp|ico/i.test(ext)) {
            return `images/[name]-[hash][extname]`
          }
          if (/woff2?|eot|ttf|otf/i.test(ext)) {
            return `fonts/[name]-[hash][extname]`
          }
          return `assets/[name]-[hash][extname]`
        }
      }
    }
  }
})
```

## 7. CSS 处理

### 7.1 CSS 模块
```css
/* styles.module.css */
.title {
  color: red;
  font-size: 24px;
}

.button {
  background: blue;
  color: white;
  padding: 10px 20px;
}
```

```javascript
// 使用 CSS 模块
import styles from './styles.module.css'

function Component() {
  return (
    <div>
      <h1 className={styles.title}>Title</h1>
      <button className={styles.button}>Click me</button>
    </div>
  )
}
```

### 7.2 CSS 预处理器
```bash
# 安装预处理器
npm install -D sass
npm install -D less
npm install -D stylus
```

```scss
// styles.scss
$primary-color: #007bff;
$border-radius: 4px;

.card {
  background: white;
  border-radius: $border-radius;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  
  &:hover {
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  }
  
  .title {
    color: $primary-color;
    font-weight: 600;
  }
}
```

### 7.3 PostCSS 配置
```javascript
// postcss.config.js
export default {
  plugins: {
    autoprefixer: {},
    cssnano: {},
    'postcss-preset-env': {
      stage: 0
    }
  }
}
```

### 7.4 Tailwind CSS 集成
```bash
# 安装 Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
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

## 8. TypeScript 支持

### 8.1 基本配置
```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ESNext",
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"]
    }
  },
  "include": [
    "src",
    "vite.config.ts"
  ],
  "references": [
    { "path": "./tsconfig.node.json" }
  ]
}
```

### 8.2 环境变量类型
```typescript
// src/vite-env.d.ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_TITLE: string
  readonly VITE_API_BASE_URL: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

### 8.3 类型导入
```typescript
// 仅类型导入
import type { ComponentProps } from 'react'
import type { UserConfig } from 'vite'

// 运行时 + 类型导入
import { defineConfig } from 'vite'
import type { Plugin } from 'vite'
```

## 9. 插件系统

### 9.1 常用官方插件
```bash
# React 插件
npm install -D @vitejs/plugin-react

# Vue 插件
npm install -D @vitejs/plugin-vue

# Legacy 浏览器支持
npm install -D @vitejs/plugin-legacy

# PWA 支持
npm install -D vite-plugin-pwa
```

### 9.2 插件配置示例
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import legacy from '@vitejs/plugin-legacy'
import { VitePWA } from 'vite-plugin-pwa'

export default defineConfig({
  plugins: [
    react(),
    legacy({
      targets: ['defaults', 'not IE 11']
    }),
    VitePWA({
      registerType: 'autoUpdate',
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg}']
      }
    })
  ]
})
```

### 9.3 热门社区插件
```bash
# ESLint 集成
npm install -D vite-plugin-eslint

# 环境变量校验
npm install -D vite-plugin-env-compatible

# 别名自动导入
npm install -D unplugin-auto-import

# 组件自动导入
npm install -D unplugin-vue-components

# 图标支持
npm install -D unplugin-icons

# 模拟数据
npm install -D vite-plugin-mock
```

### 9.4 自定义插件
```javascript
// plugins/custom-plugin.js
export function customPlugin() {
  return {
    name: 'custom-plugin',
    configResolved(config) {
      // 配置解析完成
    },
    buildStart() {
      // 构建开始
    },
    transform(code, id) {
      // 转换代码
      if (id.endsWith('.custom')) {
        return `export default ${JSON.stringify(code)}`
      }
    },
    generateBundle() {
      // 生成 bundle
    }
  }
}
```

## 10. 构建和部署

### 10.1 构建配置
```javascript
export default defineConfig({
  build: {
    outDir: 'dist', // 输出目录
    assetsDir: 'assets', // 静态资源目录
    sourcemap: true, // 生成 sourcemap
    minify: 'terser', // 压缩器：'terser' | 'esbuild'
    target: 'modules', // 构建目标
    rollupOptions: {
      input: {
        main: path.resolve(__dirname, 'index.html'),
        admin: path.resolve(__dirname, 'admin.html')
      },
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom']
        }
      }
    },
    chunkSizeWarningLimit: 1000, // chunk 大小警告限制
    emptyOutDir: true // 构建前清空输出目录
  }
})
```

### 10.2 多页面应用
```javascript
// vite.config.js
import { defineConfig } from 'vite'
import { resolve } from 'path'

export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, 'index.html'),
        nested: resolve(__dirname, 'nested/index.html')
      }
    }
  }
})
```

### 10.3 库模式构建
```javascript
// vite.config.js
export default defineConfig({
  build: {
    lib: {
      entry: resolve(__dirname, 'src/main.js'),
      name: 'MyLib',
      fileName: (format) => `my-lib.${format}.js`
    },
    rollupOptions: {
      external: ['vue'],
      output: {
        globals: {
          vue: 'Vue'
        }
      }
    }
  }
})
```

### 10.4 部署到不同平台

#### Netlify
```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

#### Vercel
```json
// vercel.json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/" }
  ]
}
```

#### GitHub Pages
```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '16'
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## 11. 性能优化

### 11.1 代码分割
```javascript
// 动态导入
const LazyComponent = lazy(() => import('./LazyComponent'))

// 路由级别分割
const Home = lazy(() => import('./pages/Home'))
const About = lazy(() => import('./pages/About'))

// 组件级别分割
const HeavyComponent = lazy(() => 
  import('./components/HeavyComponent')
)
```

### 11.2 预构建优化
```javascript
export default defineConfig({
  optimizeDeps: {
    include: [
      'react',
      'react-dom',
      'react-router-dom'
    ],
    exclude: [
      'some-large-dependency'
    ]
  }
})
```

### 11.3 构建优化
```javascript
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          // 将大型库分离
          'react-vendor': ['react', 'react-dom'],
          'router-vendor': ['react-router-dom'],
          'ui-vendor': ['antd', '@ant-design/icons'],
          'utils-vendor': ['lodash', 'moment']
        }
      }
    },
    // 启用 terser 压缩
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true
      }
    }
  }
})
```

### 11.4 资源优化
```javascript
export default defineConfig({
  build: {
    // 内联小文件
    assetsInlineLimit: 4096,
    rollupOptions: {
      output: {
        // 静态资源分类
        assetFileNames: (assetInfo) => {
          const info = assetInfo.name.split('.')
          const ext = info[info.length - 1]
          if (/png|jpe?g|svg|gif|tiff|bmp|ico/i.test(ext)) {
            return `img/[name]-[hash][extname]`
          }
          return `assets/[name]-[hash][extname]`
        }
      }
    }
  }
})
```

## 12. 调试和故障排除

### 12.1 常见问题

#### 依赖预构建问题
```bash
# 清除缓存
rm -rf node_modules/.vite

# 强制重新预构建
vite --force
```

#### 路径解析问题
```javascript
// 检查路径别名配置
export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src')
    }
  }
})
```

#### 环境变量问题
```javascript
// 确保环境变量以 VITE_ 开头
console.log(import.meta.env.VITE_API_URL) // ✅
console.log(process.env.API_URL) // ❌ 在客户端代码中不可用
```

### 12.2 调试技巧
```javascript
// 开启详细日志
vite --debug

// 检查依赖预构建
vite optimize

// 分析构建产物
npm run build -- --report
```

### 12.3 性能分析
```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      plugins: [
        // 分析插件
        import('rollup-plugin-analyzer').then(({ default: analyzer }) =>
          analyzer({ summaryOnly: true })
        )
      ]
    }
  }
})
```

## 13. 最佳实践

### 13.1 项目结构
```
src/
├── assets/          # 静态资源
├── components/      # 可复用组件
├── hooks/           # 自定义 hooks
├── layouts/         # 布局组件
├── pages/           # 页面组件
├── store/           # 状态管理
├── styles/          # 全局样式
├── utils/           # 工具函数
├── types/           # TypeScript 类型
├── App.tsx
└── main.tsx
```

### 13.2 配置管理
```javascript
// config/index.js
const config = {
  development: {
    API_BASE_URL: 'http://localhost:8080',
    ENABLE_MOCK: true
  },
  production: {
    API_BASE_URL: 'https://api.production.com',
    ENABLE_MOCK: false
  }
}

export default config[import.meta.env.MODE]
```

### 13.3 错误处理
```javascript
// utils/error-handler.js
export function handleError(error) {
  if (import.meta.env.DEV) {
    console.error('Development Error:', error)
  } else {
    // 生产环境错误上报
    reportError(error)
  }
}
```

### 13.4 代码规范
```json
// .eslintrc.js
{
  "extends": [
    "eslint:recommended",
    "@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended"
  ],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "prefer-const": "error",
    "no-unused-vars": "warn"
  }
}
```

## 14. 高级特性

### 14.1 服务端渲染 (SSR)
```javascript
// vite.config.js
export default defineConfig({
  ssr: {
    noExternal: ['react', 'react-dom']
  }
})
```

### 14.2 Web Workers
```javascript
// worker.js
self.onmessage = function(e) {
  const result = heavyComputation(e.data)
  self.postMessage(result)
}

// main.js
import Worker from './worker.js?worker'

const worker = new Worker()
worker.postMessage(data)
worker.onmessage = (e) => {
  console.log('Result:', e.data)
}
```

### 14.3 WASM 支持
```javascript
// 导入 WASM 模块
import init, { add } from './pkg/my_wasm.js'

async function run() {
  await init()
  const result = add(1, 2)
  console.log(result)
}
```

### 14.4 微前端支持
```javascript
// vite.config.js
import federation from '@originjs/vite-plugin-federation'

export default defineConfig({
  plugins: [
    federation({
      name: 'shell',
      remotes: {
        mf_app: 'http://localhost:3001/assets/remoteEntry.js'
      }
    })
  ]
})
```

## 15. 生态系统和工具

### 15.1 开发工具
- **Vite DevTools**：浏览器扩展
- **vite-plugin-inspect**：构建分析
- **vite-bundle-analyzer**：bundle 分析

### 15.2 测试集成
```bash
# Vitest - Vite 原生测试框架
npm install -D vitest @testing-library/react @testing-library/jest-dom

# 配置
// vite.config.js
export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts'
  }
})
```

### 15.3 CSS 框架集成
```bash
# Tailwind CSS
npm install -D tailwindcss postcss autoprefixer

# UnoCSS
npm install -D unocss @unocss/vite

# Windi CSS
npm install -D windicss vite-plugin-windicss
```

### 15.4 状态管理
```bash
# Zustand
npm install zustand

# Redux Toolkit
npm install @reduxjs/toolkit react-redux

# Jotai
npm install jotai
```

## 16. 实战项目示例

### 16.1 React + TypeScript + Tailwind 项目
```bash
# 创建项目
npm create vite@latest my-react-app -- --template react-ts
cd my-react-app

# 安装依赖
npm install
npm install -D tailwindcss postcss autoprefixer
npm install react-router-dom @types/react-router-dom

# 初始化 Tailwind
npx tailwindcss init -p
```

### 16.2 Vue 3 + TypeScript 项目
```bash
# 创建项目
npm create vite@latest my-vue-app -- --template vue-ts
cd my-vue-app

# 安装依赖
npm install
npm install vue-router@4 pinia
npm install -D @types/node
```

### 16.3 全栈应用结构
```
my-fullstack-app/
├── apps/
│   ├── web/              # 前端应用
│   └── api/              # 后端 API
├── packages/
│   ├── shared/           # 共享代码
│   └── ui/               # UI 组件库
├── package.json
└── pnpm-workspace.yaml
```

## 17. 学习资源

### 17.1 官方文档
- [Vite 官方文档](https://vitejs.dev/)
- [Vite GitHub](https://github.com/vitejs/vite)
- [插件列表](https://github.com/vitejs/awesome-vite)

### 17.2 教程和文章
- 《深入理解 Vite》系列
- Vite 最佳实践指南
- 从 Webpack 迁移到 Vite

### 17.3 视频教程
- Vite 快速入门
- Vite 高级配置
- Vite 插件开发

### 17.4 实战项目
- [Vite React Starter](https://github.com/vitejs/vite-react-starter)
- [Vite Vue Starter](https://github.com/vitejs/vite-vue-starter)
- [Vite Plugin Examples](https://github.com/vitejs/vite-plugin-examples)

## 18. 总结

### 18.1 Vite 的核心价值
1. **开发体验**：极速启动和热更新
2. **现代化**：基于 ES 模块和现代浏览器特性
3. **简单性**：开箱即用，配置简单
4. **灵活性**：丰富的插件生态
5. **性能**：优化的生产构建

### 18.2 适用场景
- ✅ 新项目（强烈推荐）
- ✅ 现代浏览器为主的项目
- ✅ 开发体验要求高的项目
- ✅ 中小型到大型项目
- ⚠️ 需要 IE 支持的项目（需要额外配置）

### 18.3 学习路径建议
1. **基础阶段**：理解概念，创建第一个项目
2. **进阶阶段**：掌握配置和插件使用
3. **高级阶段**：插件开发和性能优化
4. **专家阶段**：解决复杂场景和架构设计

### 18.4 持续关注
- Vite 版本更新和新特性
- 插件生态发展
- 性能优化最佳实践
- 社区最佳实践分享

---

**最后更新**：2025年8月9日  
**版本**：基于 Vite 5.x  
**适用人群**：前端开发者、全栈开发者