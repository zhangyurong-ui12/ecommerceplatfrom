# ecommerceplatfrom
这是一个由Spring Boot + Vue + Mybatis Plus开发的电商平台
📖 项目简介
本项目是一套前后端分离电商平台，分为用户前台商城、管理员后台两大模块，完整覆盖电商全业务流程，适用于课程设计、Java Web 学习演示。
技术栈
后端
SpringBoot 2.x
MyBatis-Plus
MySQL 8.0
Redis
前端
Vue2 / Vue3
Element UI
Axios
Vue Router
🧩 核心功能模块
用户模块：注册、登录、个人信息维护、收货地址管理、密码修改
商品模块：商品分类、商品列表、商品详情、商品上下架管理
购物车模块：添加购物车、修改商品数量、批量选中、删除购物车商品
订单模块：创建订单、模拟支付、订单查询、取消订单、商品评价
营销模块：首页轮播广告、优惠券管理
后台权限模块：用户管理、商品管理、订单管理、分类管理、RBAC 角色权限控制
⚙️ 环境依赖
后端环境
JDK 1.8+
Maven 3.6+
MySQL 8.0
Redis 5.0+
默认服务端口：9999
前端环境
Node.js v14 ~ v16
npm / yarn
默认访问端口：8081
🚀 快速本地启动
1. 克隆项目
bash
运行
git clone https://github.com/zhangyurong-ui12/ecommerceplatfrom.git
cd ecommerceplatfrom
2. 数据库初始化
本地 MySQL 创建数据库 ecommerce_db
进入项目 sql 目录，依次执行建表脚本、测试数据脚本
修改后端配置文件 springboot/src/main/resources/application-dev.yml，替换数据库、Redis 连接账号密码
3. 启动后端服务
进入 springboot 目录
Maven 刷新加载全部依赖
运行 SpringBoot 主启动类
接口文档访问地址：http://localhost:9999
4. 启动前端页面
bash
运行
# 进入前端目录
cd vue
# 安装项目依赖
npm install
# 启动开发服务
npm run serve
前台商城首页：http://localhost:8080/front/home
管理员后台页面：http://localhost:8080/home
🔐 测试账号信息
表格
用户类型	账号	密码
普通用户 1	rong	123
普通用户 2	zhang	123
管理员	admin	123
📂 项目完整目录结构
plaintext
ecommerceplatfrom
├── docs                 # 项目文档、数据库ER图、部署说明
├── sql                  # MySQL建表脚本、测试数据脚本
├── springboot           # SpringBoot后端工程
│   └── src/main/java
│       ├── controller   # 接口控制器层
│       ├── service      # 业务逻辑层
│       ├── mapper       # 数据库DAO映射层
│       ├── entity       # 数据库实体类
│       ├── config       # Redis、拦截器、权限全局配置
│       ├── util         # 通用工具类
│       └── exception    # 全局统一异常处理
├── vue                  # Vue前端工程
│   └── src
│       ├── api          # 统一接口请求封装
│       ├── components   # 全局公共组件
│       ├── views        # 业务页面视图
│       ├── router       # 路由配置
│       └── store        # 全局状态管理
├── files                # 本地图片素材（仅演示使用，线上不提交Git）
├── .gitignore           # Git忽略文件配置
├── LICENSE              # MIT开源协议
└── README.md            # 项目说明文档
✨ 项目核心亮点
统一接口返回格式 + 全局异常捕获，前端统一处理错误提示
JWT 无状态登录鉴权，前端路由拦截未授权访问
Redis 缓存商品、分类热点数据，降低数据库查询压力
RBAC 多级角色权限体系，区分管理员、运营账号操作权限
本地文件上传模块，支持商品图片存储，可无缝扩展 OSS 云存储
MyBatis-Plus 简化基础 CRUD，内置分页、逻辑删除能力
集成 Knife4j 在线接口文档，前后端联调高效便捷
📝 迭代优化计划
安全优化
配置文件敏感信息加密，禁止明文密钥提交代码仓库
用户密码采用 BCrypt 加盐加密存储
全局参数校验，防御 XSS 注入、非法参数攻击
性能优化
接入 Elasticsearch 实现商品全文检索，优化大数据查询性能
引入分布式锁解决并发下单超卖问题
前端路由懒加载、静态资源 CDN 加速，提升首屏加载速度
业务功能完善
对接支付宝 / 微信真实支付接口，替换模拟支付
完善售后退款、退货、物流跟踪完整流程
新增秒杀、积分、团购等营销模块
👤 作者信息
作者：张雨容
仓库地址：https://github.com/zhangyurong-ui12/ecommerceplatfrom.git
