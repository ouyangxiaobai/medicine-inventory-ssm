# 医药进销存管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/55580) · [GitHub](https://github.com/ouyangxiaobai/medicine-inventory-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/medicine-inventory-ssm)

药品进销存系统把采购、入库、销售和财务记录放在同一个后台。建议先准备药品、供应商和仓库，再用一笔小额测试采购核对库存变动。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 登录入口

![登录入口](docs/1.jpeg)

### 管理看板

![管理看板](docs/2.jpeg)

### 业务单据列表

![业务单据列表](docs/3.jpeg)

### 资料维护

![资料维护](docs/4.jpeg)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 49 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE medicine CHARACTER SET utf8mb4;
USE medicine;
SOURCE schema.sql;
~~~

## 部署应用

[Spring 数据源](src/main/resources/config/spring.xml) 负责实际连接。请同时核对 [数据库属性](src/main/resources/config/db.properties)。使用 JDK 8 和 Maven，在根目录执行 `mvn clean package`，将生成的 WAR 重命名为 KangMin_ERP.war 部署到 Tomcat。

若 Tomcat 使用 8080 端口，部署上下文设为 `/KangMin_ERP`，访问 `http://localhost:8080/KangMin_ERP/`。请勿将本机数据库口令提交到仓库。

## 功能检查

先用测试商品建立采购单，再检查审核状态和入库数量。出现库存不一致时，对照原始单据、明细和库存记录，不要直接修改库存汇总。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
