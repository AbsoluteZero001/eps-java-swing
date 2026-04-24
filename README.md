# 快递打印系统(EPS)

一个基于Java Swing的桌面应用程序，用于管理快递单据和用户信息。

## 项目简介

快递打印系统(EPS - Express Printing System)是一个简单的快递管理系统，提供快递单管理、打印管理和用户管理等功能。该系统采用Java Swing构建图形用户界面，使用MySQL作为数据存储。

## 功能模块

### 1. 用户登录

- 用户名和密码验证
- 登录状态保持

### 2. 快递单管理

- 添加快递单：录入寄件人和收件人的详细信息
- 修改快递单：更新已有快递单的信息

### 3. 打印管理

- 打印快递单：查看和打印快递单信息

### 4. 用户管理

- 添加用户：创建新的系统用户
- 修改个人密码：更改当前用户的登录密码

## 技术架构

### 后端技术

- Java SE
- JDBC连接MySQL数据库
- 面向对象编程(OOP)

### 前端技术

- Java Swing GUI框架
- AWT布局管理

### 数据库设计

数据库使用 MySQL，JDBC 直连方式（无连接池）。连接参数配置在 `DbUtils.java` 中：

| 参数   | 默认值                                       |
| ------ | -------------------------------------------- |
| URL    | `jdbc:mysql://127.0.0.1:3306/db_express_app` |
| 用户名 | `root`                                       |
| 密码   | `123456`                                     |

系统包含两个数据表：

#### 1. `db_user` — 用户表

| 字段     | 类型         | 说明           |
| -------- | ------------ | -------------- |
| username | VARCHAR(50)  | 用户名（主键） |
| password | VARCHAR(100) | 密码           |

#### 2. `db_express` — 快递单表

| 字段            | 类型         | 说明           |
| --------------- | ------------ | -------------- |
| id              | INT (自增)   | 快递单ID       |
| sendName        | VARCHAR(50)  | 寄件人姓名     |
| sendPhone       | VARCHAR(20)  | 寄件人手机号码 |
| sendCompany     | VARCHAR(100) | 寄件人单位     |
| sendAddress     | VARCHAR(200) | 寄件人地址     |
| sendPostcode    | VARCHAR(10)  | 寄件人邮编     |
| receiveName     | VARCHAR(50)  | 收件人姓名     |
| receivePhone    | VARCHAR(20)  | 收件人手机号码 |
| receiveCompany  | VARCHAR(100) | 收件人单位     |
| receiveAddress  | VARCHAR(200) | 收件人地址     |
| receivePostcode | VARCHAR(10)  | 收件人邮编     |

### 测试数据

`sql/db_express_app.sql` 中预置了以下测试数据：

- **1 个用户**：`admin / 123456`
- **10 条快递单**：覆盖北京→上海、广州→深圳、杭州→南京等跨城市寄件场景

## 项目结构

```
EPS/
├── sql/
│   └── db_express_app.sql           # 数据库建表脚本 + 测试数据
├── src/
│   ├── edu.cdivtc.dao/              # 数据访问层
│   │   ├── ExpressDao.java          # 快递单数据操作
│   │   └── UserDao.java             # 用户数据操作
│   ├── edu.cdivtc.entity/           # 实体类
│   │   ├── Express.java             # 快递单实体
│   │   └── User.java                # 用户实体
│   ├── edu.cdivtc.page/             # 界面层
│   │   ├── LoginFrame.java          # 登录界面
│   │   ├── MainFrame.java           # 主界面
│   │   ├── AddExpressPanel.java     # 添加快递单界面
│   │   ├── UpdateExpressPanel.java  # 更新快递单界面
│   │   ├── PrintExpressPanel.java   # 打印快递单界面
│   │   ├── AddUserPanel.java        # 添加用户界面
│   │   └── UpdateUserPasswordPanel.java # 修改密码界面
│   └── edu.cdivtc.utils/            # 工具类
│       ├── DbUtils.java             # 数据库连接工具
│       └── UserSaveTool.java        # 用户信息保存工具
├── lib/
    └── mysql-connector-java-8.0.28.jar  # MySQL JDBC 驱动
```

## 运行环境

- Java 8或更高版本
- MySQL数据库
- 支持Swing的操作系统(Windows/Linux/Mac)

## 安装与配置

1. 克隆或下载本项目源代码
2. 在MySQL中执行 `sql/db_express_app.sql` 创建数据库、表结构并导入测试数据：
   ```bash
   mysql -u root -p < sql/db_express_app.sql
   ```
   > 默认连接参数：`root / 123456`，如需修改请编辑 `src/edu/cdivtc/utils/DbUtils.java`
3. 推荐使用 IntelliJ IDEA 打开项目并运行 `LoginFrame.java` 启动程序

## 使用说明

1. 启动程序后进入登录界面
2. 输入正确的用户名和密码登录系统
3. 登录成功后进入主界面，可通过左侧菜单导航到各个功能模块
4. 可以添加、修改快递单信息，以及进行打印操作
5. 管理员可以添加新用户或修改个人密码

## 界面预览

系统主要界面包括：

- ![登录界面](EPS/src/images/LoginTest.png)
- ![主界面(包含功能菜单)](EPS/src/images/MainTest.png)
- ![添加快递单](EPS/src/images/AddShippingLabelTest.png)
- ![修改快递单](EPS/src/images/ShippingLabelTest.png)
- ![打印快递单](EPS/src/images/PrintShippingLabelTest.png)
- ![添加用户](EPS/src/images/AddUserTest.png)
- ![修改密码](EPS/src/images/ChangePasswordTest.png)

## 许可证

---

## 📬 Contact Me | 联系我

如有问题、建议或合作交流，欢迎通过以下方式联系我：

[![Email Me](https://img.shields.io/badge/Email-absolutezero.cold200@simplelogin.com-blue?style=for-the-badge)](mailto:absolutezero.cold200@simplelogin.com)

---

## 👤 Author | 作者信息

https://github.com/AbsoluteZero001

本项目由本人独立开发与维护，为学习Java Swing和JDBC开发的示例项目。。

---

## ⚖️ Copyright | 著作权声明

© 2026 All Rights Reserved.

本项目为原创学习项目，仅用于学习交流与技术研究目的。  
未经授权禁止用于商业用途、二次发布或剽窃行为。

如有引用或使用需求，请提前联系作者获得授权。

---

## 📌 项目说明补充

- 本项目遵循开源学习与技术交流原则
- 不涉及任何真实银行业务
- 数据均为模拟测试数据
- 欢迎 Fork 与学习
