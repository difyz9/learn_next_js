# 第7章：API 路由开发

## 7.1 基础 API 路由

### 创建简单的 API 路由
```typescript
// app/api/hello/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET() {
  return NextResponse.json({ 
    message: 'Hello, World!',
    timestamp: new Date().toISOString()
  })
}

export async function POST(request: NextRequest) {
  const body = await request.json()
  
  return NextResponse.json({
    message: '数据接收成功',
    receivedData: body,
    timestamp: new Date().toISOString()
  })
}
```

### 处理请求参数
```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'

// 模拟用户数据
const users = [
  { id: 1, name: '张三', email: 'zhangsan@example.com', age: 25 },
  { id: 2, name: '李四', email: 'lisi@example.com', age: 30 },
  { id: 3, name: '王五', email: 'wangwu@example.com', age: 28 },
]

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url)
  const page = parseInt(searchParams.get('page') || '1')
  const limit = parseInt(searchParams.get('limit') || '10')
  const search = searchParams.get('search') || ''
  
  // 过滤用户
  let filteredUsers = users
  if (search) {
    filteredUsers = users.filter(user => 
      user.name.includes(search) || user.email.includes(search)
    )
  }
  
  // 分页
  const startIndex = (page - 1) * limit
  const endIndex = startIndex + limit
  const paginatedUsers = filteredUsers.slice(startIndex, endIndex)
  
  return NextResponse.json({
    users: paginatedUsers,
    pagination: {
      page,
      limit,
      total: filteredUsers.length,
      totalPages: Math.ceil(filteredUsers.length / limit)
    }
  })
}

export async function POST(request: NextRequest) {
  try {
    const userData = await request.json()
    
    // 简单验证
    if (!userData.name || !userData.email) {
      return NextResponse.json(
        { error: '姓名和邮箱是必填项' },
        { status: 400 }
      )
    }
    
    // 检查邮箱是否已存在
    const existingUser = users.find(user => user.email === userData.email)
    if (existingUser) {
      return NextResponse.json(
        { error: '邮箱已存在' },
        { status: 409 }
      )
    }
    
    // 创建新用户
    const newUser = {
      id: users.length + 1,
      name: userData.name,
      email: userData.email,
      age: userData.age || 0
    }
    
    users.push(newUser)
    
    return NextResponse.json(
      { 
        message: '用户创建成功',
        user: newUser 
      },
      { status: 201 }
    )
  } catch (error) {
    return NextResponse.json(
      { error: '无效的JSON数据' },
      { status: 400 }
    )
  }
}
```

### 动态路由 API
```typescript
// app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server'

// 模拟数据库
const users = [
  { id: 1, name: '张三', email: 'zhangsan@example.com', age: 25 },
  { id: 2, name: '李四', email: 'lisi@example.com', age: 30 },
  { id: 3, name: '王五', email: 'wangwu@example.com', age: 28 },
]

export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const id = parseInt(params.id)
  const user = users.find(u => u.id === id)
  
  if (!user) {
    return NextResponse.json(
      { error: '用户不存在' },
      { status: 404 }
    )
  }
  
  return NextResponse.json({ user })
}

export async function PUT(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  try {
    const id = parseInt(params.id)
    const userIndex = users.findIndex(u => u.id === id)
    
    if (userIndex === -1) {
      return NextResponse.json(
        { error: '用户不存在' },
        { status: 404 }
      )
    }
    
    const updateData = await request.json()
    
    // 验证数据
    if (updateData.email) {
      const existingUser = users.find(u => u.email === updateData.email && u.id !== id)
      if (existingUser) {
        return NextResponse.json(
          { error: '邮箱已被其他用户使用' },
          { status: 409 }
        )
      }
    }
    
    // 更新用户
    users[userIndex] = { ...users[userIndex], ...updateData }
    
    return NextResponse.json({
      message: '用户更新成功',
      user: users[userIndex]
    })
  } catch (error) {
    return NextResponse.json(
      { error: '无效的请求数据' },
      { status: 400 }
    )
  }
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const id = parseInt(params.id)
  const userIndex = users.findIndex(u => u.id === id)
  
  if (userIndex === -1) {
    return NextResponse.json(
      { error: '用户不存在' },
      { status: 404 }
    )
  }
  
  const deletedUser = users.splice(userIndex, 1)[0]
  
  return NextResponse.json({
    message: '用户删除成功',
    user: deletedUser
  })
}
```

## 7.2 中间件和认证

### 基础中间件
```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // 记录请求日志
  console.log(`${request.method} ${request.url} - ${new Date().toISOString()}`)
  
  // 检查API路由
  if (request.nextUrl.pathname.startsWith('/api')) {
    // 添加CORS头
    const response = NextResponse.next()
    response.headers.set('Access-Control-Allow-Origin', '*')
    response.headers.set('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS')
    response.headers.set('Access-Control-Allow-Headers', 'Content-Type, Authorization')
    
    return response
  }
  
  // 保护管理员路由
  if (request.nextUrl.pathname.startsWith('/admin')) {
    const token = request.cookies.get('auth-token')
    
    if (!token) {
      return NextResponse.redirect(new URL('/login', request.url))
    }
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: [
    '/api/:path*',
    '/admin/:path*',
    '/((?!_next/static|_next/image|favicon.ico).*)',
  ],
}
```

### JWT 认证 API
```bash
npm install jsonwebtoken bcryptjs
npm install -D @types/jsonwebtoken @types/bcryptjs
```

```typescript
// app/api/auth/login/route.ts
import { NextRequest, NextResponse } from 'next/server'
import jwt from 'jsonwebtoken'
import bcrypt from 'bcryptjs'

// 模拟用户数据
const users = [
  {
    id: 1,
    username: 'admin',
    email: 'admin@example.com',
    password: '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', // password
    role: 'admin'
  },
  {
    id: 2,
    username: 'user',
    email: 'user@example.com',
    password: '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', // password
    role: 'user'
  }
]

export async function POST(request: NextRequest) {
  try {
    const { email, password } = await request.json()
    
    if (!email || !password) {
      return NextResponse.json(
        { error: '邮箱和密码不能为空' },
        { status: 400 }
      )
    }
    
    // 查找用户
    const user = users.find(u => u.email === email)
    if (!user) {
      return NextResponse.json(
        { error: '用户不存在' },
        { status: 401 }
      )
    }
    
    // 验证密码
    const isValidPassword = await bcrypt.compare(password, user.password)
    if (!isValidPassword) {
      return NextResponse.json(
        { error: '密码错误' },
        { status: 401 }
      )
    }
    
    // 生成JWT令牌
    const token = jwt.sign(
      { 
        userId: user.id,
        username: user.username,
        email: user.email,
        role: user.role
      },
      process.env.JWT_SECRET || 'your-secret-key',
      { expiresIn: '24h' }
    )
    
    // 设置HTTP-only cookie
    const response = NextResponse.json({
      message: '登录成功',
      user: {
        id: user.id,
        username: user.username,
        email: user.email,
        role: user.role
      }
    })
    
    response.cookies.set('auth-token', token, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'strict',
      maxAge: 86400 // 24小时
    })
    
    return response
  } catch (error) {
    return NextResponse.json(
      { error: '服务器内部错误' },
      { status: 500 }
    )
  }
}
```

### 认证中间件工具
```typescript
// lib/auth.ts
import jwt from 'jsonwebtoken'
import { NextRequest } from 'next/server'

export interface AuthUser {
  userId: number
  username: string
  email: string
  role: string
}

export function verifyToken(token: string): AuthUser | null {
  try {
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET || 'your-secret-key'
    ) as AuthUser
    return decoded
  } catch {
    return null
  }
}

export function getAuthUser(request: NextRequest): AuthUser | null {
  const token = request.cookies.get('auth-token')?.value
  if (!token) return null
  
  return verifyToken(token)
}

export function requireAuth(handler: Function) {
  return async (request: NextRequest, ...args: any[]) => {
    const user = getAuthUser(request)
    
    if (!user) {
      return new Response(
        JSON.stringify({ error: '未授权访问' }),
        { 
          status: 401,
          headers: { 'Content-Type': 'application/json' }
        }
      )
    }
    
    // 将用户信息添加到请求中
    ;(request as any).user = user
    
    return handler(request, ...args)
  }
}

export function requireRole(role: string) {
  return function(handler: Function) {
    return async (request: NextRequest, ...args: any[]) => {
      const user = getAuthUser(request)
      
      if (!user) {
        return new Response(
          JSON.stringify({ error: '未授权访问' }),
          { 
            status: 401,
            headers: { 'Content-Type': 'application/json' }
          }
        )
      }
      
      if (user.role !== role) {
        return new Response(
          JSON.stringify({ error: '权限不足' }),
          { 
            status: 403,
            headers: { 'Content-Type': 'application/json' }
          }
        )
      }
      
      ;(request as any).user = user
      return handler(request, ...args)
    }
  }
}
```

### 受保护的 API 路由
```typescript
// app/api/admin/users/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { requireRole } from '@/lib/auth'

async function handleGet(request: NextRequest) {
  // 获取所有用户（仅管理员）
  const users = [
    { id: 1, name: '张三', email: 'zhangsan@example.com', role: 'user' },
    { id: 2, name: '李四', email: 'lisi@example.com', role: 'admin' },
  ]
  
  return NextResponse.json({ users })
}

async function handlePost(request: NextRequest) {
  const userData = await request.json()
  
  // 创建新用户逻辑
  const newUser = {
    id: Date.now(),
    ...userData,
    createdAt: new Date().toISOString()
  }
  
  return NextResponse.json(
    { message: '用户创建成功', user: newUser },
    { status: 201 }
  )
}

export const GET = requireRole('admin')(handleGet)
export const POST = requireRole('admin')(handlePost)
```

## 7.3 文件上传处理

### 单文件上传
```typescript
// app/api/upload/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { writeFile, mkdir } from 'fs/promises'
import path from 'path'

export async function POST(request: NextRequest) {
  try {
    const formData = await request.formData()
    const file = formData.get('file') as File
    
    if (!file) {
      return NextResponse.json(
        { error: '没有上传文件' },
        { status: 400 }
      )
    }
    
    // 验证文件类型
    const allowedTypes = ['image/jpeg', 'image/png', 'image/gif', 'image/webp']
    if (!allowedTypes.includes(file.type)) {
      return NextResponse.json(
        { error: '不支持的文件类型' },
        { status: 400 }
      )
    }
    
    // 验证文件大小（5MB限制）
    if (file.size > 5 * 1024 * 1024) {
      return NextResponse.json(
        { error: '文件大小超过5MB限制' },
        { status: 400 }
      )
    }
    
    // 创建上传目录
    const uploadDir = path.join(process.cwd(), 'public', 'uploads')
    await mkdir(uploadDir, { recursive: true })
    
    // 生成唯一文件名
    const timestamp = Date.now()
    const extension = path.extname(file.name)
    const fileName = `${timestamp}-${Math.random().toString(36).substring(2)}${extension}`
    const filePath = path.join(uploadDir, fileName)
    
    // 保存文件
    const bytes = await file.arrayBuffer()
    const buffer = Buffer.from(bytes)
    await writeFile(filePath, buffer)
    
    // 返回文件信息
    return NextResponse.json({
      message: '文件上传成功',
      file: {
        name: fileName,
        originalName: file.name,
        size: file.size,
        type: file.type,
        url: `/uploads/${fileName}`
      }
    })
  } catch (error) {
    console.error('文件上传错误:', error)
    return NextResponse.json(
      { error: '文件上传失败' },
      { status: 500 }
    )
  }
}
```

### 多文件上传
```typescript
// app/api/upload/multiple/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { writeFile, mkdir } from 'fs/promises'
import path from 'path'

export async function POST(request: NextRequest) {
  try {
    const formData = await request.formData()
    const files = formData.getAll('files') as File[]
    
    if (!files || files.length === 0) {
      return NextResponse.json(
        { error: '没有上传文件' },
        { status: 400 }
      )
    }
    
    // 验证文件数量
    if (files.length > 10) {
      return NextResponse.json(
        { error: '最多只能上传10个文件' },
        { status: 400 }
      )
    }
    
    const uploadDir = path.join(process.cwd(), 'public', 'uploads')
    await mkdir(uploadDir, { recursive: true })
    
    const uploadResults = []
    const allowedTypes = ['image/jpeg', 'image/png', 'image/gif', 'image/webp']
    
    for (const file of files) {
      // 验证每个文件
      if (!allowedTypes.includes(file.type)) {
        uploadResults.push({
          originalName: file.name,
          error: '不支持的文件类型'
        })
        continue
      }
      
      if (file.size > 5 * 1024 * 1024) {
        uploadResults.push({
          originalName: file.name,
          error: '文件大小超过5MB限制'
        })
        continue
      }
      
      try {
        // 生成文件名并保存
        const timestamp = Date.now()
        const extension = path.extname(file.name)
        const fileName = `${timestamp}-${Math.random().toString(36).substring(2)}${extension}`
        const filePath = path.join(uploadDir, fileName)
        
        const bytes = await file.arrayBuffer()
        const buffer = Buffer.from(bytes)
        await writeFile(filePath, buffer)
        
        uploadResults.push({
          originalName: file.name,
          fileName,
          size: file.size,
          type: file.type,
          url: `/uploads/${fileName}`,
          success: true
        })
      } catch (error) {
        uploadResults.push({
          originalName: file.name,
          error: '文件保存失败'
        })
      }
    }
    
    const successCount = uploadResults.filter(result => result.success).length
    
    return NextResponse.json({
      message: `成功上传 ${successCount} 个文件，共 ${files.length} 个文件`,
      results: uploadResults
    })
  } catch (error) {
    console.error('批量上传错误:', error)
    return NextResponse.json(
      { error: '批量上传失败' },
      { status: 500 }
    )
  }
}
```

### 图片上传组件
```typescript
// components/FileUpload.tsx
'use client'
import { useState } from 'react'

interface UploadResult {
  success?: boolean
  fileName?: string
  url?: string
  originalName: string
  error?: string
}

export default function FileUpload() {
  const [uploading, setUploading] = useState(false)
  const [results, setResults] = useState<UploadResult[]>([])
  
  const handleUpload = async (event: React.ChangeEvent<HTMLInputElement>) => {
    const files = event.target.files
    if (!files || files.length === 0) return
    
    setUploading(true)
    setResults([])
    
    const formData = new FormData()
    for (let i = 0; i < files.length; i++) {
      formData.append('files', files[i])
    }
    
    try {
      const response = await fetch('/api/upload/multiple', {
        method: 'POST',
        body: formData,
      })
      
      const data = await response.json()
      
      if (response.ok) {
        setResults(data.results)
      } else {
        alert(data.error || '上传失败')
      }
    } catch (error) {
      alert('上传失败：网络错误')
    } finally {
      setUploading(false)
      // 清空input
      event.target.value = ''
    }
  }
  
  return (
    <div className="max-w-2xl mx-auto p-6">
      <div className="mb-6">
        <label className="block text-sm font-medium text-gray-700 mb-2">
          选择图片文件
        </label>
        <input
          type="file"
          multiple
          accept="image/*"
          onChange={handleUpload}
          disabled={uploading}
          className="block w-full text-sm text-gray-500
            file:mr-4 file:py-2 file:px-4
            file:rounded-full file:border-0
            file:text-sm file:font-semibold
            file:bg-blue-50 file:text-blue-700
            hover:file:bg-blue-100
            disabled:opacity-50"
        />
        <p className="text-xs text-gray-500 mt-1">
          支持 JPEG, PNG, GIF, WebP 格式，单个文件最大 5MB
        </p>
      </div>
      
      {uploading && (
        <div className="flex items-center justify-center p-4">
          <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600"></div>
          <span className="ml-2">上传中...</span>
        </div>
      )}
      
      {results.length > 0 && (
        <div className="space-y-4">
          <h3 className="text-lg font-semibold">上传结果</h3>
          {results.map((result, index) => (
            <div
              key={index}
              className={`p-4 rounded-lg border ${
                result.success 
                  ? 'border-green-200 bg-green-50' 
                  : 'border-red-200 bg-red-50'
              }`}
            >
              <div className="flex items-start justify-between">
                <div>
                  <p className="font-medium">{result.originalName}</p>
                  {result.success ? (
                    <p className="text-green-600 text-sm">上传成功</p>
                  ) : (
                    <p className="text-red-600 text-sm">{result.error}</p>
                  )}
                </div>
                {result.success && result.url && (
                  <img
                    src={result.url}
                    alt={result.originalName}
                    className="w-16 h-16 object-cover rounded"
                  />
                )}
              </div>
              {result.success && result.url && (
                <div className="mt-2">
                  <a
                    href={result.url}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="text-blue-600 hover:text-blue-800 text-sm"
                  >
                    查看图片 →
                  </a>
                </div>
              )}
            </div>
          ))}
        </div>
      )}
    </div>
  )
}
```

## 7.4 错误处理和验证

### 统一错误处理
```typescript
// lib/api-error.ts
export class ApiError extends Error {
  public statusCode: number
  public code: string
  
  constructor(message: string, statusCode: number = 500, code?: string) {
    super(message)
    this.name = 'ApiError'
    this.statusCode = statusCode
    this.code = code || 'INTERNAL_ERROR'
  }
}

export function handleApiError(error: unknown) {
  console.error('API错误:', error)
  
  if (error instanceof ApiError) {
    return new Response(
      JSON.stringify({
        error: error.message,
        code: error.code
      }),
      { 
        status: error.statusCode,
        headers: { 'Content-Type': 'application/json' }
      }
    )
  }
  
  // 未知错误
  return new Response(
    JSON.stringify({
      error: '服务器内部错误',
      code: 'INTERNAL_ERROR'
    }),
    { 
      status: 500,
      headers: { 'Content-Type': 'application/json' }
    }
  )
}
```

### 请求验证
```bash
npm install zod
```

```typescript
// lib/validation.ts
import { z } from 'zod'

export const userSchema = z.object({
  name: z.string().min(2, '姓名至少2个字符').max(50, '姓名不能超过50个字符'),
  email: z.string().email('请输入有效的邮箱地址'),
  age: z.number().min(0, '年龄不能为负数').max(150, '年龄不能超过150岁').optional(),
  role: z.enum(['user', 'admin']).default('user')
})

export const loginSchema = z.object({
  email: z.string().email('请输入有效的邮箱地址'),
  password: z.string().min(6, '密码至少6个字符')
})

export const productSchema = z.object({
  name: z.string().min(1, '产品名称不能为空'),
  price: z.number().positive('价格必须大于0'),
  description: z.string().optional(),
  category: z.string().min(1, '分类不能为空'),
  stock: z.number().int().min(0, '库存不能为负数')
})

export function validateRequest<T>(schema: z.ZodSchema<T>, data: unknown): T {
  try {
    return schema.parse(data)
  } catch (error) {
    if (error instanceof z.ZodError) {
      const messages = error.errors.map(err => err.message).join(', ')
      throw new ApiError(`验证失败: ${messages}`, 400, 'VALIDATION_ERROR')
    }
    throw error
  }
}
```

### 带验证的 API 路由
```typescript
// app/api/products/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { productSchema, validateRequest } from '@/lib/validation'
import { ApiError, handleApiError } from '@/lib/api-error'

// 模拟产品数据
let products = [
  { id: 1, name: 'iPhone 15', price: 6999, category: '手机', stock: 10 },
  { id: 2, name: 'iPad Pro', price: 8999, category: '平板', stock: 5 },
]

export async function GET(request: NextRequest) {
  try {
    const { searchParams } = new URL(request.url)
    const category = searchParams.get('category')
    const page = parseInt(searchParams.get('page') || '1')
    const limit = parseInt(searchParams.get('limit') || '10')
    
    let filteredProducts = products
    if (category) {
      filteredProducts = products.filter(p => p.category === category)
    }
    
    const startIndex = (page - 1) * limit
    const endIndex = startIndex + limit
    const paginatedProducts = filteredProducts.slice(startIndex, endIndex)
    
    return NextResponse.json({
      products: paginatedProducts,
      pagination: {
        page,
        limit,
        total: filteredProducts.length,
        totalPages: Math.ceil(filteredProducts.length / limit)
      }
    })
  } catch (error) {
    return handleApiError(error)
  }
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json()
    const validatedData = validateRequest(productSchema, body)
    
    // 检查产品名称是否已存在
    const existingProduct = products.find(p => p.name === validatedData.name)
    if (existingProduct) {
      throw new ApiError('产品名称已存在', 409, 'DUPLICATE_NAME')
    }
    
    const newProduct = {
      id: Math.max(...products.map(p => p.id), 0) + 1,
      ...validatedData
    }
    
    products.push(newProduct)
    
    return NextResponse.json(
      { 
        message: '产品创建成功',
        product: newProduct 
      },
      { status: 201 }
    )
  } catch (error) {
    return handleApiError(error)
  }
}
```

## 实践练习

### 练习1：用户管理 API
1. 创建完整的用户 CRUD API
2. 实现 JWT 认证和权限控制
3. 添加参数验证和错误处理

### 练习2：文件管理系统
1. 实现文件上传、下载、删除功能
2. 添加文件类型和大小限制
3. 实现文件预览和管理界面

### 练习3：博客 API
1. 创建博客文章的增删改查 API
2. 实现分类、标签、搜索功能
3. 添加文章状态管理（草稿、发布）

## 学习检查点

完成本章后，您应该能够：
- [ ] 创建和配置 API 路由
- [ ] 处理不同的 HTTP 方法和参数
- [ ] 实现用户认证和权限控制
- [ ] 处理文件上传和下载
- [ ] 实现请求验证和错误处理
- [ ] 编写安全可靠的 API 接口

## 下一步
API 开发掌握后，继续学习第8章《性能优化策略》，了解如何优化 Next.js 应用的性能。
