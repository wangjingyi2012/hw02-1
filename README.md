# D02 SpringBoot + MyBatis 用户CRUD模块

## 项目说明

本项目为微服务架构基础课程第2天作业，实现了基于SpringBoot和MyBatis的用户管理CRUD功能。

## 技术栈

- SpringBoot 2.7.x
- MyBatis 2.2.2
- MySQL 8.0
- Maven

## 项目结构

```
com.example.donation
├── controller      # 控制层
├── service         # 业务层
│   └── impl        # 业务实现
├── mapper          # 数据访问层
└── entity          # 实体类
```

## 运行方法

1. 创建数据库：`mysql -u root -p < init.sql`
2. 修改 `application.yml` 中的数据库密码
3. 运行 `DonationApplication`
4. 访问 `http://localhost:8080/api/users`

## API接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/users | 创建用户 |
| GET | /api/users | 查询所有用户 |
| GET | /api/users/{id} | 查询单个用户 |
| PUT | /api/users/{id} | 更新用户 |
| DELETE | /api/users/{id} | 删除用户 |
