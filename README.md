# 云图库后端

Spring Boot 2.7 / Java 8 字节码，MyBatis-Plus 与 MySQL。公共图片经过审核后展示；空间图片按成员角色授权。文件可保存至本地磁盘或腾讯云 COS。

## 已实现

- 注册、登录、登出和管理员用户管理；新密码使用 BCrypt，旧版加盐 MD5 密码在成功登录时自动升级。
- 公共图库分页与属性筛选、审核队列、所有者编辑与删除、URL 导入与管理员批量网页采集。
- 公共图库使用 Caffeine 本地缓存。启用 Redis 后提供第二级缓存，并在图片状态变更时同步缓存版本。
- 私有/团队空间、额度、成员角色、配额原子预留，以及分类、标签、尺寸、用户和空间容量分析。
- 私有媒体读取授权、7 天分享链接和撤销、下载计数。
- 图片校验、内容 SHA-256 去重存储、缩略图、主色与感知哈希索引、颜色/相似检索、旋转/翻转。
- 团队图片 WebSocket 协作锁与编辑通知；AI 图像编辑与透明遮罩扩图对接 OpenAI Images Edits 兼容接口。
- 管理员生成一次性会员兑换码，用户兑换后按剩余期限累加会员天数；并发兑换由数据库锁和事务保证。
- 公网 URL 下载启用 DNS 公网地址校验、关闭重定向并限制文件尺寸。

## 本地运行

### 环境要求

- JDK 21（源码按 Java 8 字节码编译）
- Maven 3.8+
- MySQL 8
- Node.js 22.18+ 或 24.12+（仅前端需要）

后端与前端是两个独立目录，需要各自启动。前端开发服务器把 `/api` 和 `/api/ws` 代理到后端 `8123`，**必须先启动后端**。

### 1. 初始化数据库

全新数据库先建库，再执行建表脚本：

```powershell
mysql -uroot -p -e "CREATE DATABASE IF NOT EXISTS yx_picture CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

```powershell
mysql -uroot -p yx_picture -e "source sql/create_table.sql"
```

已有数据库不要执行 `create_table.sql`，改用升级脚本补齐新列和表（执行前先备份 `mysqldump -uroot -p yx_picture > backup.sql`）：

```powershell
mysql -uroot -p yx_picture -e "source sql/upgrade_existing_picture.sql"
```

```powershell
mysql -uroot -p yx_picture -e "source sql/upgrade_vip_codes.sql"
```

> PowerShell 不支持 `<` 重定向，所以用 `-e "source ..."` 的形式执行 SQL 文件。

### 2. 启动后端

设置数据库连接，再启动。密码不要写进配置文件，用环境变量传入：

```powershell
$env:DB_PASSWORD = '你的数据库密码'
```

```powershell
mvn spring-boot:run
```

也可以先打包再运行（部署或不想每次编译时用）：

```powershell
mvn -DskipTests package
```

```powershell
java -jar target\picture-backend-0.0.1-SNAPSHOT.jar
```

后端地址为 `http://localhost:8123/api`，接口文档为 `http://localhost:8123/api/doc.html`。上传文件写到 `./data/uploads`；媒体 URL 仍经过应用鉴权。

其他可选环境变量：`DB_URL`（默认 `jdbc:mysql://localhost:3306/yx_picture?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai`）、`DB_USERNAME`（默认 `root`）、`APP_STORAGE`（默认 `local`）。

### 3. 启动前端

在 `picture-frontend` 目录执行：

```powershell
npm ci
```

```powershell
npm run dev
```

浏览器打开 `http://127.0.0.1:5173`。后端未启动时页面能打开，但所有接口都会失败。

### 4. 设为管理员

先在页面上正常注册一个账号，再执行（把账号名换成你自己的）：

```powershell
mysql -uroot -p yx_picture -e "UPDATE user SET userRole='admin' WHERE userAccount='your-account';"
```

登录态在登录时读取，改完需要**退出后重新登录**才会出现管理员菜单。

COS 模式需设置 `APP_STORAGE=cos` 以及 `COS_HOST`、`COS_SECRET_ID`、`COS_SECRET_KEY`、`COS_REGION`、`COS_BUCKET`。AI 图片编辑和扩图需要设置 `AI_IMAGE_API_URL`、`AI_IMAGE_API_KEY`、`AI_IMAGE_MODEL`；模型服务需支持 Images Edits 的 `image` 与 `mask` multipart 字段。扩图支持同步 `/api/picture/ai/outpaint`，也支持创建任务 `/api/picture/ai/outpaint/task` 和查询任务 `/api/picture/ai/outpaint/task?taskId=...`。模型服务不配置时接口明确返回不可用。外部以图搜图需要设置 `IMAGE_SEARCH_ENABLED=true` 和可被外部搜索服务访问的 `IMAGE_SEARCH_PUBLIC_BASE_URL`，接口为 `/api/picture/search/external`，仅允许已审核的公共图片，以免将私有内容发送给第三方。

本地运行默认使用进程内会话和 Caffeine 缓存。需要共享会话与二级缓存时，启动 Redis 并设置 `REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`SESSION_STORE_TYPE=redis`、`APP_CACHE_REDIS_ENABLED=true`。Docker Compose 已包含 Redis 服务，需在 `.env` 中分别设置数据库和 Redis 密码。

## 数据库升级

新库执行 `sql/create_table.sql`。已有图库需备份数据库后，按 [`sql/upgrade_existing_picture.sql`](sql/upgrade_existing_picture.sql) 为原图片表补列并创建空间表，再执行 [`sql/upgrade_vip_codes.sql`](sql/upgrade_vip_codes.sql) 创建兑换码表。旧版专业和旗舰空间还需执行 [`sql/upgrade_space_quotas.sql`](sql/upgrade_space_quotas.sql)，将旧默认容量调整为 1000 MB 和 10000 MB。新表脚本不会自动修改已有表。

## 验证

```powershell
mvn test
mvn package
```

测试使用隔离的 H2 MySQL 模式数据库，验证注册登录、上传审核、空间权限、分享撤销、配额回滚，以及公共标签接口的隐私隔离。Docker Compose 启动说明见仓库根目录部署文件，前端目录需要与后端目录处于同一父目录。

协作锁当前存储在单个应用实例内存中，适合单节点部署；多副本部署前需把会话和协作锁迁移到 Redis，并为图片变换/协作事件配置共享协调层。大规模冷存储清理和分片也需按目标云环境配置。
