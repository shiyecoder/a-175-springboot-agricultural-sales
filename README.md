# 基于SpringBoot+Vue的特色农产品销售平台设计与实现

**项目编号** `A-175`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-175，基于SpringBoot+Vue的特色农产品销售平台设计与实现」。具体材料以回复为准。

## 项目简介

构建一个功能完善、用户体验优良的农产品电商平台，实现用户管理、商品展示、在线交易、订单处理、后台管理等核心功能。

为管理员提供用户、订单、商品、收货地址、公告、统计等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　商品浏览检索、购物车与下单、余额充值与退款、支付密码校验、收藏与收货地址、商品评价。

#### 核心功能

基于Spring Boot+Vue的特色农产品销售平台。

可浏览商品、下单购买、管理个人信息。

**特殊要求**

图片上传使用组件上传，保存到D盘根目录。后台首页包含5-7个数据统计图表。登录注册页面样式优化，专业商业化风格。SQL文件包含充足测试数据。

**系统特点**

- **角色分离**　管理员（ADMIN）使用侧边栏式后台界面，普通用户（USER）使用顶部导航栏式商城界面。
- **数据可视化**　管理端首页内置销售额趋势、订单趋势、分类销售占比、商品销量排行等多个 ECharts 图表。
- **安全可靠**　基于 Spring Security + JWT 的无状态认证体系，BCrypt 密码加密存储。

- **表格字段**　ID、用户名、昵称、头像、角色（ADMIN / USER 标签）、手机、邮箱、状态（开关）、注册时间、操作。

**商品管理（admin/Product.vue）**

- **表格字段**　ID、主图、名称、所属分类、价格、原价、库存、销量、是否推荐（开关）、状态（开关）、创建时间、操作。
- **"新增商品"弹出对话框**　名称、分类下拉、主图上传、价格、原价、库存、推荐、状态、富文本描述。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　订单编号 / 用户ID / 订单总额 / 实付金额 / 状态(0待付款 1待发货 2待收货 3已完成 4已取消) / 收货人 / 收货电话 / 收货地址。

- **展示列**　商品名称 / 分类ID / 商品主图 / 商品图片(JSON) / 价格 / 原价 / 库存 / 销量。

- **展示列**　用户名 / 密码 / 昵称 / 头像 / 手机号 / 邮箱 / 性别(0未知 1男 2女) / 状态(0禁用 1正常)。

- **展示列**　用户ID / 收货人 / 电话 / 省 / 市 / 区 / 详细地址 / 是否默认(0否 1是)。
- 本章选取系统中最具代表性的若干核心模块，分别从业务流程、关键代码和数据交互三个角度阐述其实现细节。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

AuthenticationEntryPointImpl 与 AccessDeniedHandlerImpl 分别处理"未登录"与"权限不足"的 JSON 响应。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

- **数据库**　MySQL 8.0（数据库名 agriculture_platform，字符集 utf8mb4）。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/01.jpg)
[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/02.jpg)

[![演示视频 01:41](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/03.jpg)
[![演示视频 01:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/04.jpg)

[![演示视频 01:49](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/05.jpg)
[![演示视频 02:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/06.jpg)

[![演示视频 02:19](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/07.jpg)
[![演示视频 02:24](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/08.jpg)

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-175/09.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-175」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
