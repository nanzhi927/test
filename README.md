# 体测中心报名管理系统

> 一个完整的体测中心报名管理系统，包括报名、审核、成绩录入、成绩发布、补考等全流程管理。

## 📋 项目概述

本项目是为学校体测中心设计的一站式报名管理系统，支持管理员、教师、学生三种角色，涵盖体测报名、成绩录入、成绩发布、补考管理等完整业务流程。

### 系统特性
- ✅ 完整的权限管理体系
- ✅ 灵活的报名审核流程
- ✅ 精准的成绩计算算法
- ✅ 多维度的数据统计分析
- ✅ 详细的操作日志记录
- ✅ 安全的数据备份恢复

## 📁 项目结构

```
test/
├── backend/                    # 后端项目 (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/fitness/
│   │   │   │   ├── FitnessApplication.java       # 启动类
│   │   │   │   ├── config/                       # 配置
│   │   │   │   ├── controller/                   # 控制层
│   │   │   │   ├── service/                      # 业务层
│   │   │   │   ├── mapper/                       # 数据层
│   │   │   │   ├── entity/                       # 实体类
│   │   │   │   ├── dto/                          # 数据传输对象
│   │   │   │   └── utils/                        # 工具类
│   │   │   └── resources/
│   │   │       ├── application.yml               # 配置文件
│   │   │       ├── application-dev.yml           # 开发配置
│   │   │       └── db/schema.sql                 # 数据库脚本
│   │   └── test/
│   ├── pom.xml                                   # Maven配置
│   ├── .gitignore
│   └── README.md
│
├── frontend/                   # 前端项目 (Vue 2)
│   ├── src/
│   │   ├── components/                           # 公共组件
│   │   ├── pages/                                # 页面
│   │   ├── router/                               # 路由
│   │   ├── store/                                # 状态管理
│   │   ├── api/                                  # API请求
│   │   ├── styles/                               # 样式
│   │   ├── utils/                                # 工具
│   │   ├── App.vue                               # 根组件
│   │   └── main.js                               # 入口
│   ├── public/
│   ├── package.json
│   ├── vue.config.js
│   ├── .gitignore
│   └── README.md
│
├── 管理员端API文档.md                            # API文档
├── 教师端API文档.md                              # API文档
└── README.md                                     # 本文件
```

## 🚀 快速开始

### 前置条件
- Node.js 16+
- Java 1.8+
- Maven 3.6+
- MySQL 5.7+

### 后端启动

1. **克隆项目**
```bash
git clone https://github.com/nanzhi927/test.git
cd test/backend
```

2. **数据库初始化**
```bash
# 创建数据库
mysql -u root -p -e "CREATE DATABASE fitness_test_system DEFAULT CHARSET utf8mb4"

# 导入脚本
mysql -u root -p fitness_test_system < src/main/resources/db/schema.sql
```

3. **修改数据库配置**
编辑 `src/main/resources/application-dev.yml`：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/fitness_test_system
    username: root
    password: your_password
```

4. **启动后端**
```bash
mvn clean install
mvn spring-boot:run
```
后端启动成功后访问：`http://localhost:8080`

### 前端启动

1. **安装依赖**
```bash
cd frontend
npm install
```

2. **修改API配置**
复制并编辑 `.env.local`：
```bash
cp .env.example .env.local
```

3. **启动前端**
```bash
npm run dev
```
前端启动成功后访问：`http://localhost:8081`

## 📖 API 文档

### 基础信息
- 后端API基础URL: `/api`
- 认证方式: Bearer Token (JWT)
- 数据格式: JSON

### 端点分类
- **管理员端**: `/api/admin`
- **教师端**: `/api/teacher`  
- **学生端**: `/api/student`

详细文档请查看：
- [管理员端API文档](./管理员端API文档.md)
- [教师端API文档](./教师端API文档.md)

## 🔐 默认账号

| 账号 | 密码 | 角色 |
|------|------|------|
| admin | admin | 管理员 |
| teacher001 | teacher001 | 教师 |
| student001 | student001 | 学生 |

> 注意：生产环境必须修改默认密码！

## 💻 主要功能

### 管理员
- 👥 用户管理 - 创建、编辑、删除、批量导入
- 🔐 权限管理 - 角色设置、权限分配
- 📊 体测管理 - 项目、标准、时间安排
- 📋 报名审核 - 单个/批量审核、历史记录
- 📈 成绩管理 - 审核、发布、修改申请
- 🔁 补考管理 - 申请审核、补考安排
- 📢 公告管理 - 发布、编辑、删除
- 📊 数据统计 - 多维度分析和导出
- 💾 系统管理 - 日志、备份、恢复

### 教师
- 👨‍🎓 学生管理 - 查看、搜索学生信息
- 📋 报名审核 - 审核本班学生报名
- 📝 成绩录入 - 单个/批量录入、导入
- ✅ 成绩确认 - 审核与发布
- 🔁 补考管理 - 审核申请、安排补考
- 📊 成绩分析 - 班级统计、个人对比
- 📄 数据导出 - 成绩单导出

### 学生
- 👤 个人信息 - 查看和修改
- 📝 体测报名 - 查询时间、报名参加
- 📊 成绩查询 - 查看个人成绩
- 🔁 补考申请 - 申请补考
- 📢 公告浏览 - 查看系统公告

## 🔄 核心业务流程

### 报名流程
```
学生报名 → 教师初审 → 管理员终审 → 审核通过 → 参加体测
                                 → 审核拒绝 → 可重新申请
```

### 成绩流程
```
教师录入 → 教师确认 → 管理员审核 → 成绩发布 → 学生查看
                                 → 审核拒绝 → 重新录入
```

### 补考流程
```
成绩不及格 → 学生申请 → 教师审核 → 安排补考 → 参加补考 → 成绩更新
```

## 🛠 技术栈

### 后端
- Spring Boot 2.7.14
- Spring Security + JWT
- MyBatis + JPA
- MySQL 5.7
- Maven

### 前端
- Vue 2.6
- Vue Router 3
- Vuex
- Element UI
- Axios
- npm 8

## 📚 开发规范

### 后端命名规范
- 包名: `com.fitness.模块名`
- 类名: PascalCase (如：UserController）
- 方法名: camelCase (如：getUserList)
- 常量: UPPER_CASE
- 数据库表: snake_case

### 前端命名规范
- 文件名: kebab-case (如：user-management.vue)
- 组件名: PascalCase (如：UserManagement)
- 方法名: camelCase
- 常量: UPPER_CASE

### Git 提交规范
```
feat: 新功能
fix: 修复bug
refactor: 重构
style: 代码格式
test: 测试
docs: 文档
chore: 构建工具
```

## 🐛 常见问题

### Q: 如何修改数据库连接信息?
A: 编辑 `backend/src/main/resources/application-dev.yml` 中的 `spring.datasource` 配置

### Q: 前端无法连接后端API?
A: 
1. 检查后端是否启动在 `http://localhost:8080`
2. 编辑 `frontend/.env.local` 修改 `VUE_APP_API_BASE_URL`
3. 检查 `frontend/vue.config.js` 中的代理配置

### Q: 如何修改前后端端口?
A: 
- 后端: 编辑 `application.yml` 中的 `server.port`
- 前端: 编辑 `vue.config.js` 中的 `devServer.port`

### Q: 如何重置数据库?
A:
```bash
# 删除数据库
mysql -u root -p -e "DROP DATABASE fitness_test_system"

# 重新创建并导入
mysql -u root -p -e "CREATE DATABASE fitness_test_system"
mysql -u root -p fitness_test_system < backend/src/main/resources/db/schema.sql
```

## 📦 部署

### Docker 部署

**后端 Dockerfile**
```dockerfile
FROM java:8
COPY backend/target/fitness-test-system-1.0.0.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

**前端 Dockerfile**
```dockerfile
FROM node:16 as builder
WORKDIR /app
COPY frontend .
RUN npm install && npm run build

FROM nginx:latest
COPY --from=builder /app/dist /usr/share/nginx/html
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf
```

### 生产环境配置

1. **修改数据库配置**
```yaml
# application-prod.yml
spring:
  datasource:
    url: jdbc:mysql://prod-db-host:3306/fitness_test_system
    username: prod_user
    password: ${DB_PASSWORD}
```

2. **修改API地址**
```
# .env.prod
VUE_APP_API_BASE_URL=https://api.example.com
```

## 📞 联系方式

- 项目负责人: nanzhi927
- 邮箱: nanzhi927@gmail.com
- GitHub: https://github.com/nanzhi927/test

## 📄 许可证

MIT License

## 🙏 致谢

感谢所有贡献者的支持！

---

**最后更新**: 2026-03-02