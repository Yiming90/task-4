# Vue Login Project

这是一个使用 Vue 3 + Vuex + Vue Router + Element Plus 构建的登录功能项目。

## 功能特性

1. ✅ 创建了自己的 Vue 项目
2. ✅ 在 views 中新建了 Login.vue 单页面组件
3. ✅ 注册了路径为"/login"的路由（在 router/index.js）
4. ✅ 注册了名为 isLogin 的状态（初始为 false 即未登录）
5. ✅ 增加了两个 mutation：login 和 logout
6. ✅ 在 Home 页面使用条件渲染显示不同状态
7. ✅ 使用了 element-plus UI 组件库
8. ✅ 未登录时显示登录按钮（状态2）
9. ✅ 登录时显示退出登录按钮（状态1）

## 项目结构

```
vue-login-project/
├── src/
│   ├── views/
│   │   ├── HomeView.vue     # 首页，包含条件渲染
│   │   ├── AboutView.vue    # 关于页面
│   │   └── Login.vue        # 登录页面
│   ├── router/
│   │   └── index.js         # 路由配置
│   ├── store/
│   │   └── index.js         # Vuex 状态管理
│   ├── App.vue              # 根组件
│   └── main.js              # 入口文件
├── package.json
├── vite.config.js
└── index.html
```

## 安装和运行

1. 安装依赖：
```bash
npm install
```

2. 运行开发服务器：
```bash
npm run dev
```

3. 构建生产版本：
```bash
npm run build
```

## 使用说明

1. 访问首页，默认显示"状态2"（未登录状态）
2. 点击"登录"按钮或导航栏的"Login"链接进入登录页面
3. 在登录页面输入任意用户名和密码，点击登录
4. 登录成功后自动跳转到首页，显示"状态1"（已登录状态）
5. 在首页点击"退出登录"按钮可以退出登录

## 技术栈

- Vue 3
- Vue Router 4
- Vuex 4
- Element Plus
- Vite