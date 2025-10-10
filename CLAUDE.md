# Halo 项目开发指南

## H2 数据库配置 - 同时支持应用和外部工具连接

### 问题背景

默认情况下，Halo 使用 H2 文件数据库，外部数据库工具（如 DataGrip）无法直接连接。本配置实现了 Halo 应用和 DataGrip 同时访问同一个 H2 数据库。

### 技术难点

- **R2DBC H2 驱动限制**: 只支持 `file` 和 `mem` 模式，不支持 `tcp` 协议
- **解决方案**: 使用混合连接模式 - 应用使用文件模式，同时启动 H2 TCP Server 供外部工具连接

### 配置修改

#### 1. 添加 H2 依赖 (`application/build.gradle`)

```gradle
dependencies {
    // ... 其他依赖 ...

    // H2 Database - compileOnly for TCP Server in dev mode
    compileOnly 'com.h2database:h2'
    runtimeOnly 'com.h2database:h2'
}
```

**位置**: 第 109-111 行

#### 2. 配置 H2 Console (`application-dev.yaml`)

```yaml
spring:
  r2dbc:
    url: r2dbc:h2:file:///${halo.work-dir}/db/halo-next?MODE=MySQL
  h2:
    console:
      enabled: true
      path: /h2-console
      settings:
        web-allow-others: true
```

**位置**: 第 5-15 行
**注意**: R2DBC 连接必须使用 `file://` 协议，不能使用 `tcp://`

#### 3. 启用 H2 TCP Server (`HaloConfiguration.java`)

在 `run.halo.app.infra.config.HaloConfiguration` 中添加:

```java
import java.sql.SQLException;
import org.h2.tools.Server;
import org.springframework.context.annotation.Profile;

/**
 * H2 TCP Server for external database connections (e.g., DataGrip).
 * Only enabled in dev profile.
 */
@Bean(initMethod = "start", destroyMethod = "stop")
@Profile("dev")
@ConditionalOnProperty(prefix = "spring.h2.console", name = "enabled", havingValue = "true")
public Server h2TcpServer() throws SQLException {
    return Server.createTcpServer("-tcp", "-tcpAllowOthers", "-tcpPort", "9092");
}
```

**位置**: 第 41-50 行

### 连接配置

#### DataGrip / JDBC 工具连接

```
Host: localhost
Port: 9092
Database: halo-next
URL: jdbc:h2:tcp://localhost:9092/~/halo2-dev/db/halo-next;MODE=MySQL
或: jdbc:h2:tcp://localhost:9092//home/user/halo2-dev/db/halo-next;MODE=MySQL
User: sa
Password: (留空)
```

#### H2 Web Console

访问: `http://localhost:8090/h2-console`

连接信息同上

### 验证

启动 Halo 应用后，检查 TCP Server 是否运行:

```bash
lsof -i :9092
```

应该看到 Java 进程监听 9092 端口。

### 工作原理

```
┌─────────────────┐
│  Halo 应用      │
│  (R2DBC File)   │
└────────┬────────┘
         │
         ↓
┌─────────────────────────┐
│  H2 数据库文件          │
│  ~/halo2-dev/db/        │
└────────┬────────────────┘
         ↑
         │
┌────────┴────────┐
│ H2 TCP Server   │
│  (Port 9092)    │
└────────┬────────┘
         ↑
         │
┌────────┴────────┐
│   DataGrip      │
│  (JDBC TCP)     │
└─────────────────┘
```

1. Halo 应用通过 R2DBC 文件模式直接访问数据库文件
2. H2 TCP Server 在应用启动时自动启动（端口 9092）
3. DataGrip 通过 TCP 连接到 H2 TCP Server
4. 两者可以并发访问同一个数据库文件

### 注意事项

- 此配置仅在 `dev` profile 下启用
- H2 TCP Server 会在应用停止时自动关闭
- 生产环境建议使用 MySQL/PostgreSQL 等专业数据库

---

**配置日期**: 2025-10-10
**H2 版本**: 2.3.232
**R2DBC H2 版本**: 1.0.0.RELEASE
