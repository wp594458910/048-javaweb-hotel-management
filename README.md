# 048-Javaweb酒店管理系统

## 1. 项目简介

面向酒店前台和管理人员的 Java Web 系统，覆盖楼层、房型、房间、预订、入住、结账、账单、登录账号和操作日志管理，并提供多类业务数据导出。 项目适合作为 Java Web、软件工程或数据库相关课程设计与毕业设计的学习参考。

> 关注微信小程序：南音源码库，获取更多免费源码资源

![南音源码库小程序二维码](./南音源码库小程序二维码.jpg)

运行教程入口见 [需要运行教程请看这里！.txt](./需要运行教程请看这里！.txt)。

### 1.1 主要角色与功能

| 角色 | 主要功能 |
| --- | --- |
| 酒店管理人员 | 维护楼层、房型和房间，处理预订、入住、结账、账单、账号、权限和操作日志 |

### 1.2 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 | Java、Servlet |
| 页面 | JSP、jQuery、Layui |
| 数据库 | MySQL、JDBC |

### 1.3 项目目录

```text
.
├─ 代码/
│  └─ HotelSys/        # Java Web 项目源码与配置
├─ 数据库/                         # MySQL 初始化脚本
├─ 南音源码库小程序二维码.jpg
└─ 需要运行教程请看这里！.txt
```

## 2. 环境要求

- JDK
- Apache Tomcat 7
- MySQL

## 3. 本地部署

### 3.1 初始化数据库

数据库脚本包含 `DROP TABLE`，导入时会重建同名表，请勿对已有同名业务库直接执行。

```sql
CREATE DATABASE IF NOT EXISTS `db_hotel_sys`
  DEFAULT CHARACTER SET utf8mb4;
```

Linux/macOS 命令行示例：

```bash
mysql -u root -p "db_hotel_sys" < "数据库/db_hotel_sys.sql"
```

Windows CMD 示例：

```bat
mysql -u root -p "db_hotel_sys" < "数据库\db_hotel_sys.sql"
```

### 3.2 配置并启动项目

1. 在 Eclipse 或 IntelliJ IDEA 中导入 `代码/HotelSys`；该目录是项目源码根目录。
2. 将项目运行时设置为 `JDK`，配置 `Apache Tomcat 7`，并将 Web 资源目录加入部署结构。
3. 编辑 `代码/HotelSys/src/c3p0-config.xml`，按本机环境设置 MySQL 地址、用户名和密码。
4. 将项目部署到 Tomcat 并启动，默认上下文建议使用 `HotelSys`。

浏览器访问 `http://localhost:8080/HotelSys/`。


## 4. 服务器构建与部署

### 4.1 导出并部署 WAR 包

项目未提供可直接生成 Web 应用的完整命令行构建配置，请通过 IDE 的 Web Artifact/WAR 导出功能生成 `HotelSys.war`，再复制到 Tomcat 的 `webapps` 目录并启动 Tomcat。

部署后的访问地址为 `http://服务器地址:8080/HotelSys/`。
