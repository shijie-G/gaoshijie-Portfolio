# Cloud-Based Color Grading 云端调色平台

基于微服务架构的云端调色管理平台，提供用户认证、权限管理、工作站管理等功能。后端采用 Spring Boot 3 + Spring Cloud 微服务体系，前端采用 Vue 3 + TypeScript。

---

## 项目架构

```
cloud-based-color-grading/
├── common/                    # 公共模块（实体类、DTO、工具类）
├── gateway/                   # API 网关（端口 8080）
├── auth-service/              # 认证服务（端口 8081）
├── authz-service/             # 授权服务（端口 8082）
└── management-vue-project/    # 前端管理界面（端口 3000）
```

### 架构图

```
前端 (Vue 3)
    ↓
Gateway :8080  ──── JWT 验证 + 权限检查
    ├── /auth/**   →  Auth Service :8081  ──── MySQL + Redis
    ├── /users/**  →  Auth Service :8081
    └── /api/**    →  Authz Service :8082 ──── MySQL + Redis
```

---

## 技术栈

### 后端
| 技术 | 版本 | 用途 |
|------|------|------|
| Spring Boot | 3.2.10 | 基础框架 |
| Spring Cloud | 2023.0.3 | 微服务组件 |
| Spring Cloud Alibaba | 2023.0.1.0 | Nacos 服务注册 |
| Spring Cloud Gateway | - | API 网关 |
| MyBatis-Plus | 3.5.6 | ORM 框架 |
| JJWT | 0.12.5 | JWT 令牌 |
| MySQL | - | 持久化存储 |
| Redis | - | 缓存 / 会话管理 |
| Nacos | - | 服务注册与发现 |
| Java | 21 | 运行环境 |

### 前端
| 技术 | 版本 | 用途 |
|------|------|------|
| Vue 3 | ^3.5.24 | UI 框架 |
| TypeScript | ^5.9.3 | 类型系统 |
| Vite | ^7.2.4 | 构建工具 |
| Element Plus | ^2.13.1 | UI 组件库 |
| Pinia | ^3.0.4 | 状态管理 |
| Vue Router | ^4.6.4 | 路由管理 |
| Axios | ^1.13.2 | HTTP 客户端 |

---

## 模块说明

### common — 公共模块
所有微服务的基础依赖，不独立运行。

- **实体类**：`User`、`Role`、`Permission`、`Menu` 及关联表实体
- **DTO**：`LoginRequest`、`LoginResponse`、`MenuTreeNode`、`Result<T>`
- **工具类**：`JwtTokenProvider`（JWT 生成/验证）
- **服务**：`RedisService`（令牌、权限缓存、登录失败计数）
- **常量**：`RedisKeyConstants`、`SecurityConstants`
- **数据库脚本**：`schema.sql`（建表）、`data.sql`（初始数据）

### gateway — API 网关（:8080）
系统统一入口，所有请求必须经过网关。

- **JwtAuthenticationFilter**：验证 JWT 令牌，自动刷新即将过期的令牌，将用户信息注入请求头
- **PermissionAuthorizationFilter**：调用 authz-service 检查用户是否有权限访问目标资源
- **路由转发**：根据路径前缀转发到对应微服务
- **CORS 配置**：全局跨域支持
- **白名单**：`/auth/login`、`/auth/register`、`/actuator/**` 无需认证

### auth-service — 认证服务（:8081）
负责用户身份认证和用户账户管理。

- **登录**：BCrypt 密码验证，生成 JWT，写入 Redis，返回用户信息+菜单+权限
- **登出**：删除 Redis 中的令牌和权限缓存
- **令牌刷新**：验证旧令牌，生成新令牌
- **用户管理**：创建、查询（分页）、更新、禁用用户，重置密码
- **安全防护**：连续登录失败 5 次锁定账户 15 分钟

### authz-service — 授权服务（:8082）
基于 RBAC 模型的权限管理。

- **角色管理**：增删改查角色，为角色分配权限，为用户分配/移除角色
- **权限管理**：增删改查权限，查询用户权限列表，权限检查接口（供网关调用）
- **菜单管理**：增删改查菜单，获取用户菜单树（树形结构），关联菜单与权限
- **权限缓存**：用户权限缓存至 Redis（30 分钟），权限变更时自动清除

### management-vue-project — 前端（:3000）

多页面（MPA）Vue 3 + TypeScript 应用，采用 Vite 构建，分为两个完全独立的 HTML 入口，各自拥有独立的 Vue 实例、Pinia Store 和路由器。

#### 应用入口

| 入口文件 | 挂载节点 | 路由模式 | 说明 |
|----------|----------|----------|------|
| `login.html` → `main-login.ts` | `#app-login` | History 模式 | 登录页独立应用 |
| `station.html` → `main-station.ts` | `#app-station` | Hash 模式（base: `/station/`） | 工作站主应用 |

两个入口均在启动时从 `localStorage` 恢复用户信息（`userStore.restoreUserInfo()`），并注册路由守卫，确保刷新后登录状态不丢失。

---

#### 登录页（LoginPage）

登录页采用全屏渐变背景（`#667eea → #764ba2`）配合毛玻璃卡片设计，视觉上有三个浮动圆形装饰元素做动画背景。

**表单逻辑（`useLoginForm.ts`）**：
- 账号字段支持手机号（`/^1\d{10}$/`）或邮箱（标准 Email 正则）两种格式，格式不符时登录按钮保持禁用状态
- 密码字段支持明文切换（Element Plus `show-password`）
- 页面挂载后自动聚焦账号输入框，支持 Enter 键直接提交
- 提交时先执行 Element Plus 表单校验，通过后调用 `userStore.login()`，成功后通过 `window.location.href` 跳转（绕过路由守卫复杂性），优先跳转 `query.redirect` 中保存的原始路径，否则跳转 `/workstation`
- 错误处理覆盖：401（账号密码错误）、403（账户锁定/禁用）、500（服务器错误）、网络错误、业务逻辑错误，均通过 `ElMessage` 弹出对应提示

---

#### 工作站页路由

| 路由 | 页面组件 | 是否需要登录 | 说明 |
|------|----------|-------------|------|
| `#/home` | `Home.vue` | 否 | 首页 |
| `#/workstation` | `WorkstationPage.vue` | 是 | 图片调色工作台 |
| `#/gallery` | `GalleryPage.vue` | 是 | 专业图库管理 |
| `#/album/:id` | `AlbumDetailPage.vue` | 是 | 相册详情与图片管理 |
| `#/personalize` | `PersonalizePage.vue` | 是 | 个性化图片设计 |
| `/` | 重定向到 `#/home` | — | — |

**路由守卫**：未登录访问受保护路由时，保存目标路径到 `query.redirect` 并跳转 `/login`；已登录访问登录页时直接跳转 `/workstation`。

---

#### 状态管理（Pinia）

**`userStore`**：
- 持有 `token`、`userId`、`username`、`nickname`、`roles`、`permissions`、`menus` 等完整用户状态
- `token` 和用户基本信息（不含 menus）持久化到 `localStorage`，页面刷新后通过 `restoreUserInfo()` 自动恢复；menus 不持久化，需重新从后端获取
- `isLoggedIn` getter：`!!token` 判断登录状态
- `hasPermission(permission)` / `hasRole(role)` getter：细粒度权限/角色判断
- `login(credentials)` action：调用 `authApi.login`，成功后调用 `setUserInfo` 保存状态
- `clearUserInfo()` action：清除 state 和 localStorage，用于登出或 401 处理

**`galleryStore`**：
- 维护 `currentAlbumId`（当前选中相册 ID），在工作站页与图库页之间共享
- 提供 `setCurrentAlbumId()` 和 `clearCurrentAlbum()` 方法

---

#### HTTP 层（Axios）

- `baseURL` 固定指向网关 `http://localhost:8080`，`timeout` 10 秒，`withCredentials: true`
- **请求拦截器**：自动从 `userStore` 读取 `token` 注入 `Authorization: Bearer {token}`，读取 `userId` 注入 `X-User-Id` 请求头，无需每个接口手动处理
- **响应拦截器**：捕获 HTTP 401 响应，自动调用 `userStore.clearUserInfo()` 清除本地状态，并通过 `router.push('/login')` 跳转登录页，实现无感知的会话过期处理

---

#### 图片调色工作台（WorkstationPage）

工作台是前端最核心的功能模块，实现了一套完整的浏览器端非破坏性图片调色系统，所有处理均在本地完成，无需上传图片到服务器。

**整体布局**：
- 顶部导航栏（5vh）
- 左侧图片区（默认 80%）：上方图片预览画布 + 下方图片全览横向列表（默认 20vh）
- 右侧调色面板（默认 20%）：三个 Tab（基础调色 / 裁切 / 蒙版）+ 右侧竖向 Tab 导航
- 左右面板之间、预览区与全览区之间均有可拖拽分割线，布局尺寸持久化到 `localStorage`

**图片管理**：
- 支持点击选择或拖拽上传图片（批量，最多 10 张），上传时自动生成 200px 缩略图
- 以 `name_size_type` 哈希去重，防止重复上传同一文件
- 图片数据（原始 Blob + dataUrl + 缩略图）持久化到 IndexedDB（`WorkstationDB` v5），页面刷新后自动恢复图片列表
- 图片预览画布使用 `<canvas>` 渲染（非 `<img>` 标签），支持鼠标滚轮缩放（0.2x ~ 4x）、拖拽平移、双击复位/放大

**基础调色（Basic Tab）**：
- 7 个调色参数：亮度（-150~+150）、对比度（-100~+100）、清晰度（-100~+100）、饱和度、自然饱和度、色相（-180~+180°）、色温（-100~+100）
- 色温/饱和度/色相滑块带对应渐变轨道，非零值高亮显示，每项有单独重置按钮
- 调色参数变化后防抖 500ms 自动写入 IndexedDB，切换图片时自动加载对应参数

**HSL 颜色范围调节**：
- 对红/橙/黄/绿/青/蓝/紫 7 个颜色范围独立调整色相偏移（H）、饱和度（S）、明度（L）
- 每个颜色范围的滑块轨道颜色随当前颜色动态变化
- 权重混合算法：每个像素根据其色相与各颜色范围中心的距离计算权重，多范围叠加时归一化

**蒙版局部调色（Mask Tab）**：
- 支持添加多个蒙版层，每层独立的调色参数（曝光/对比度/饱和度/自然饱和度/色温/清晰度/色相）
- 线性渐变蒙版：在图片上拖拽设置起止点，支持羽化
- 径向渐变蒙版：拖拽设置椭圆中心、半径、旋转角度，支持内部/外部模式切换和反转
- 蒙版层支持显隐切换、双击重命名、删除，多层按顺序叠加合成
- 蒙版坐标系基于图片归一化（0~1），与缩放/平移无关

**裁切工具（Crop Tab）**：
- 比例预设：自由 / 1:1 / 4:3 / 3:4 / 16:9 / 9:16，支持自定义宽高比输入
- 旋转（±90°）、水平翻转、垂直翻转，非破坏性存储（原图永不覆盖）
- 裁切框支持四角 + 四边 + 中心 8 个拖拽手柄，固定比例时只显示四角手柄，带三等分参考线（九宫格）
- Enter 确认裁切，Esc 取消并恢复原图预览；裁切提交后自动清除蒙版（坐标失效）
- 支持"复原原图"功能，清除 IndexedDB 中的裁切数据

**RGB 分析**：
- 直方图：三通道 screen 混合叠加，鼠标悬停显示像素值 tooltip，支持单通道查看
- 波形图：按列采样，三通道叠加显示
- 通过 Web Worker 异步计算，防抖 80ms，不阻塞主线程

**Web Worker 像素处理架构**：
- `basicWorker`：基础调色（色温→亮度→对比度→清晰度→饱和度→自然饱和度→色相）
- `hslWorker`：HSL 颜色范围调节（七色权重混合）
- `maskWorker`：蒙版 lerp 合成（`output = original × (1-alpha) + adjusted × alpha`）
- `rgbWorker`：RGB 直方图 + 波形图计算
- Worker 数量 = `min(hardwareConcurrency, 8)`，像素数据均分分片并行处理，使用 `Transferable`（ArrayBuffer）零拷贝传递
- 双缓存策略：预览版（≤1200px）实时响应拖动，原图版（500ms 后）精细处理
- Worker 忙时新请求排队（只保留最新），避免积压

**IndexedDB 持久化策略**：

| 数据 | 存储字段 | 写入时机 |
|------|----------|----------|
| 原始图片 Blob + dataUrl | `blob` / `src` | 上传时一次性写入，永不覆盖 |
| 裁切后图片 dataUrl | `editedSrc` | 裁切提交时 |
| 裁切状态（旋转/翻转/区域） | `cropStateJson` | 裁切提交时 |
| 调色参数（基础+HSL+蒙版） | `adjustmentsJson` | 防抖 500ms 自动保存 |
| 缩略图 | `thumbnail` | 上传时生成 |
| 面板布局（宽度/高度） | `localStorage` | 拖拽结束时 |

---

#### 专业图库（GalleryPage + AlbumDetailPage）

图库模块提供类似 Lightroom 的本地图片管理体验，所有数据存储在浏览器 IndexedDB 中，无需后端支持。

**相册管理（GalleryPage）**：
- 相册列表按月份自动分组展示，每个相册显示封面图、名称、图片数量
- 支持新建相册、双击重命名、删除相册（同时删除相册内所有图片）
- 相册封面可在详情页中指定任意图片设置

**图片浏览（AlbumDetailPage）**：
- 左侧缩略图条（纵向滚动）+ 右侧大图查看器的双栏布局
- 大图查看器支持鼠标滚轮缩放（10% ~ 1000%）、拖拽平移、双击重置缩放和旋转
- 快速筛选栏：全部 / 仅收藏 / 最新上传（24 小时内）
- 多选操作：`Ctrl/Cmd + 点击` 多选，`Shift + 点击` 范围选择，`Esc` 取消全选
- 批量操作栏（多选时显示）：批量收藏、批量永久删除、批量转移到其他相册

**图片操作**：
- 收藏/取消收藏（星标按钮）
- 永久删除（二次确认弹窗）
- 旋转（顺时针 90°）
- 设为相册封面
- 转移到其他相册（弹出相册选择器）

**拖拽上传**：
- 支持将图片文件直接拖拽到页面任意位置上传，单次最多 50 张
- 支持格式：JPEG、PNG、WEBP、GIF
- 同时支持拖入 `.gsj` 工程文件（项目自定义格式），自动解析并导入图片和相册数据
- 上传时显示进度浮层（`上传中 X / Y`），完成后弹出通知（成功数/重复数/失败数）
- 文件去重：同一相册内相同文件不重复上传

**IndexedDB 数据结构**：

```typescript
// 相册记录
AlbumRecord { id, name, createdAt, sortOrder, coverImageId? }

// 图片记录
ImageRecord {
  id, albumId, blob, filename, format,
  width, height, size, uploadedAt,
  isFavorite, favoritedAt?,
  isDeleted, deletedAt?,
  tags, sortOrder
}
```

---

#### 个性化设计（PersonalizePage）

个性化模块是一个基于图层的图片合成设计工具，以调色工作台处理后的图片为底图，在其上叠加文字、形状、贴纸等图层元素，实现类似简单版 Photoshop 的合成效果。

**整体布局**（四栏可拖拽）：
- 左侧素材库面板（默认 260px，可拖拽至 500px）：提供文字、形状（矩形/圆形/三角形/星形/心形/箭头/五边形/六边形）、贴纸、从相册选图等素材入口
- 中间画布区域：以底图为背景，渲染所有图层，支持图层选中、拖拽移动、缩放旋转
- 右侧属性面板（默认 280px）：编辑选中图层的属性（位置、尺寸、旋转、颜色、字体等）
- 右侧图层管理面板（默认 280px）：图层列表，支持显隐切换、锁定、上移/下移、复制、删除、拖拽排序

**底图加载流程**：
1. 用户通过图片选择器从图库中选择一张图片
2. 从 IndexedDB 读取该图片的完整数据（含调色参数 `adjustmentsJson`、滤镜参数 `filterConfigJson`）
3. 复用工作台的 `useHSLState` 处理链，重新应用基础调色、HSL 调节、蒙版、滤镜，将处理后的结果作为底图渲染
4. 同时从 IndexedDB 加载该图片之前保存的图层数据，恢复设计状态

**图层系统**：
- 支持三种图层类型：`text`（文字）、`shape`（形状）、`image`（图片/贴纸）
- 图层位置和尺寸以像素坐标存储，相对于底图左上角
- 图层数据持久化到 IndexedDB（防抖 500ms），以图片 ID 为键，支持跨会话恢复
- 存储时将像素坐标转换为百分比（相对于图片尺寸），读取时还原为像素，确保不同尺寸图片下图层位置正确

**与工作台的数据共享**：
- 个性化模块直接复用工作台的 `useHSLState` composable，确保调色效果与工作台完全一致
- 通过 `imageDB` 单例读取工作台保存的调色参数，实现两个模块之间的数据联动
- 离开个性化模块时（`onBeforeUnmount`）自动清空图层状态，避免内存泄漏

---

#### 前端目录结构

```
management-vue-project/src/
├── api/
│   └── authApi.ts              # 登录 API 封装
├── components/
│   ├── GlobalNavbar.vue        # 全局导航栏
│   └── workstation/            # 工作站共享组件
├── router/
│   ├── index.ts                # 主路由（开发用）
│   ├── loginRouter.ts          # 登录页路由（History 模式）
│   ├── stationRouter.ts        # 工作站路由（Hash 模式）
│   └── guards.ts               # 路由守卫
├── stores/
│   ├── userStore.ts            # 用户状态（token、权限、菜单）
│   └── galleryStore.ts         # 图库状态（当前相册 ID）
├── types/
│   └── auth.ts                 # 认证相关 TypeScript 类型
├── utils/
│   ├── axios.ts                # Axios 实例（拦截器）
│   ├── validators.ts           # 表单验证规则
│   └── gsj/                    # .gsj 工程文件导入/导出工具
└── views/
    ├── login/                  # 登录页
    │   ├── LoginPage.vue
    │   └── useLoginForm.ts
    ├── home/                   # 首页
    ├── workstation/            # 调色工作台
    │   ├── WorkstationPage.vue
    │   ├── components/         # 24 个 UI 组件
    │   ├── composables/        # 7 个状态管理 composable
    │   ├── workers/            # 4 个 Web Worker（像素处理）
    │   ├── types/              # 裁切类型定义
    │   └── utils/imageDB.ts    # IndexedDB 封装
    ├── gallery/                # 图库管理
    │   ├── GalleryPage.vue
    │   ├── components/         # 8 个组件
    │   └── composables/        # 4 个 composable
    ├── album/                  # 相册详情
    │   ├── AlbumDetailPage.vue
    │   └── components/
    ├── personalize/            # 个性化设计
    │   ├── PersonalizePage.vue
    │   ├── components/         # 素材库/画布/属性/图层面板
    │   └── composables/        # 图层管理/存储
    └── mask/                   # 蒙版相关组件
```

---

## 数据模型

### RBAC 权限模型

```
用户 (sys_user)
    ↕ N:M (sys_user_role)
角色 (sys_role)
    ↕ N:M (sys_role_permission)
权限 (sys_permission)
    ↕ N:M (sys_menu_permission)
菜单 (sys_menu)
```

### 核心数据库表

| 表名 | 说明 |
|------|------|
| sys_user | 用户表 |
| sys_role | 角色表 |
| sys_permission | 权限表（支持 menu/button/api 三种类型） |
| sys_menu | 菜单表（支持多级树形结构） |
| sys_user_role | 用户角色关联 |
| sys_role_permission | 角色权限关联 |
| sys_menu_permission | 菜单权限关联 |

---

## 安全机制

### JWT 认证
- 算法：HS512，有效期 2 小时
- Redis 双重验证：令牌存储于 Redis，登出/改密后立即失效
- 自动刷新：剩余有效期 < 30 分钟时网关自动刷新，新令牌通过响应头返回

### 登录保护
- 密码：BCrypt 加密存储
- 暴力破解防护：连续失败 5 次 → 锁定 15 分钟（Redis TTL 自动解锁）

### 权限缓存
- 用户权限缓存至 Redis，TTL 30 分钟
- 角色/权限变更时主动清除相关用户缓存

### 请求头传递
网关验证通过后，向后端服务注入：
```
X-User-Id: 1
X-User-Name: admin
X-User-Roles: ROLE_ADMIN
```

---

## 快速开始

### 前置依赖

| 服务 | 地址 | 说明 |
|------|------|------|
| MySQL | 139.199.17.216:13306 | 数据库：`cloud_color_grading` |
| Redis | 139.199.17.216:16739 | 缓存服务 |
| Nacos | 139.199.17.216:18080 | 服务注册中心 |

### 后端启动顺序

```bash
# 1. 初始化数据库（执行 common 模块下的脚本）
# common/src/main/resources/schema.sql
# common/src/main/resources/data.sql

# 2. 启动 Auth Service
cd auth-service && mvn spring-boot:run

# 3. 启动 Authz Service
cd authz-service && mvn spring-boot:run

# 4. 启动 Gateway
cd gateway && mvn spring-boot:run
```

### 前端启动

```bash
cd management-vue-project
npm install
npm run dev
# 访问 http://localhost:3000
```

### 验证服务

```bash
# 测试登录
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin123"}'

# 使用 token 访问接口
curl -X GET http://localhost:8080/users \
  -H "Authorization: Bearer {token}"
```

---

## API 接口概览

### Auth Service（通过网关 :8080 访问）

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /auth/login | 用户登录 | ✗ |
| POST | /auth/logout | 用户登出 | ✓ |
| POST | /auth/refresh | 刷新令牌 | ✓ |
| POST | /users | 创建用户 | ✓ |
| GET | /users | 分页查询用户 | ✓ |
| PUT | /users/{id} | 更新用户 | ✓ |
| DELETE | /users/{id} | 禁用用户 | ✓ |
| POST | /users/{id}/reset-password | 重置密码 | ✓ |

### Authz Service（通过网关 :8080 访问）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST/PUT/DELETE | /api/roles/** | 角色管理 |
| GET/POST/PUT/DELETE | /api/permissions/** | 权限管理 |
| GET/POST/PUT/DELETE | /api/menus/** | 菜单管理 |

> 完整接口文档见 [`file/后端接口完整文档.md`](file/后端接口完整文档.md)

---

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DB_URL` | jdbc:mysql://139.199.17.216:13306/cloud_color_grading | 数据库地址 |
| `DB_USERNAME` | root | 数据库用户名 |
| `DB_PASSWORD` | 123456 | 数据库密码 |
| `REDIS_HOST` | 139.199.17.216 | Redis 地址 |
| `REDIS_PORT` | 16739 | Redis 端口 |
| `REDIS_PASSWORD` | 123456 | Redis 密码 |
| `JWT_SECRET` | - | JWT 签名密钥（生产环境必须修改） |
| `JWT_EXPIRATION` | 7200000 | JWT 有效期（毫秒） |
| `AUTH_SERVICE_URL` | http://localhost:8081 | 认证服务地址 |
| `AUTHZ_SERVICE_URL` | http://localhost:8082 | 授权服务地址 |

---

## 测试

### 后端测试
```bash
# 单元测试（JUnit 5 + Mockito）
mvn test

# 属性测试（jqwik）：密码加密、登录失败计数等
# 集成测试（TestContainers）：完整登录流程
```

### 前端测试
```bash
cd management-vue-project

# 单元测试（Vitest）
npm run test

# E2E 测试（Playwright）
npm run test:e2e
```

---

## 项目文档

| 文档 | 说明 |
|------|------|
| [后端接口完整文档](file/后端接口完整文档.md) | 所有 REST API 详细说明 |
| [服务启动指南](file/服务启动指南.md) | 环境配置与启动步骤 |
| [用户登录及权限系统完整流程](file/用户登录及权限系统-完整流程总结.md) | 登录、Token 验证、RBAC 流程详解 |
| [日志管理说明](file/日志管理说明.md) | 日志配置与审计日志说明 |
| [auth-service 模块说明](auth-service/模块说明.md) | 认证服务详细文档 |
| [authz-service 模块说明](authz-service/模块说明.md) | 授权服务详细文档 |
| [common 模块说明](common/模块说明.md) | 公共模块详细文档 |
| [gateway 模块说明](gateway/模块说明.md) | 网关详细文档 |
