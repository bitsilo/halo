# Halo 架构深度剖析

> 深入理解 Halo 的核心架构设计，从 Extension 系统到插件机制，掌握现代化建站工具的设计精髓。

## 目录

- [整体架构](#整体架构)
- [Extension 系统](#extension-系统)
- [插件系统](#插件系统)
- [前后端集成](#前后端集成)
- [安全与权限](#安全与权限)
- [存储与索引](#存储与索引)

---

## 🏛️ 整体架构

### 系统架构图

```mermaid
graph TB
    subgraph "客户端层"
        Console[Console 管理后台]
        UC[User Center 用户中心]
        Theme[主题前端]
    end

    subgraph "API 网关层"
        Router[Spring WebFlux Router]
    end

    subgraph "业务层"
        ContentService[内容服务]
        UserService[用户服务]
        PluginService[插件服务]
        ThemeService[主题服务]
    end

    subgraph "核心层"
        ExtensionClient[Extension Client]
        SchemeManager[Scheme Manager]
        Indexer[索引系统]
    end

    subgraph "存储层"
        ExtensionStore[Extension Store]
        FileStorage[文件存储]
    end

    Console --> Router
    UC --> Router
    Theme --> Router

    Router --> ContentService
    Router --> UserService
    Router --> PluginService
    Router --> ThemeService

    ContentService --> ExtensionClient
    UserService --> ExtensionClient
    PluginService --> ExtensionClient

    ExtensionClient --> SchemeManager
    ExtensionClient --> Indexer
    ExtensionClient --> ExtensionStore
```

### 技术栈架构

```
┌─────────────────────────────────────────┐
│           前端技术栈                     │
├─────────────────────────────────────────┤
│  Vue 3 + TypeScript + Vite              │
│  Pinia (状态管理)                        │
│  Vue Router (路由)                       │
│  FormKit (表单)                          │
│  TailwindCSS (样式)                      │
│  Axios (HTTP 客户端)                     │
└─────────────────────────────────────────┘
                    ↕ (OpenAPI)
┌─────────────────────────────────────────┐
│           后端技术栈                     │
├─────────────────────────────────────────┤
│  Spring Boot 3.4 + Java 21              │
│  Spring WebFlux (响应式)                 │
│  Reactor (响应式编程)                    │
│  Spring Security (安全)                  │
│  Extension System (自研)                 │
└─────────────────────────────────────────┘
                    ↕
┌─────────────────────────────────────────┐
│           存储层                         │
├─────────────────────────────────────────┤
│  H2/PostgreSQL/MySQL (可选)             │
│  JSON 文件存储 (默认)                    │
│  本地文件系统 / 对象存储                  │
└─────────────────────────────────────────┘
```

---

## 🧩 Extension 系统

Extension 是 Halo 最核心的设计，借鉴了 Kubernetes 的 CRD（Custom Resource Definition）理念。

### 核心概念

#### 1. Extension 定义

**接口层次**：
```java
ExtensionOperator           // 基础操作接口
    ↓
Extension                   // 扩展接口
    ↓
AbstractExtension          // 抽象实现
    ↓
具体 Extension (Post, Tag, etc.)
```

**Extension 接口**：
```java
public interface Extension extends ExtensionOperator, Comparable<Extension> {
    @Override
    default int compareTo(Extension another) {
        // 按名称排序
        return Objects.compare(
            getMetadata().getName(),
            another.getMetadata().getName(),
            Comparator.naturalOrder()
        );
    }
}
```

**ExtensionOperator 接口**：
```java
public interface ExtensionOperator {
    String getApiVersion();           // 如 "content.halo.run/v1alpha1"
    String getKind();                 // 如 "Post"
    MetadataOperator getMetadata();   // 元数据操作

    void setApiVersion(String apiVersion);
    void setKind(String kind);
    void setMetadata(MetadataOperator metadata);
}
```

#### 2. GVK（Group-Version-Kind）

**设计目的**：唯一标识一个 Extension 类型

```java
@GVK(
    group = "content.halo.run",    // 资源组
    version = "v1alpha1",          // API 版本
    kind = "Post"                  // 资源类型
)
public class Post extends AbstractExtension {
    // ...
}
```

**GVK 的作用**：
1. **资源隔离**：不同 group 的资源相互独立
2. **版本管理**：支持 API 平滑升级（v1alpha1 → v1beta1 → v1）
3. **类型识别**：通过 Kind 快速识别资源类型

#### 3. Metadata（元数据）

**元数据结构**：
```java
public class Metadata {
    private String name;                    // 唯一标识
    private String generateName;            // 名称前缀（用于自动生成）
    private Map<String, String> labels;     // 标签（用于分组查询）
    private Map<String, String> annotations;// 注解（用于存储额外信息）
    private Instant creationTimestamp;      // 创建时间
    private Long version;                   // 乐观锁版本号
    private List<OwnerReference> owners;    // 所有者引用（级联删除）
    private Instant deletionTimestamp;      // 删除时间（软删除）
    private List<String> finalizers;        // 终结器（清理逻辑）
}
```

**Labels vs Annotations**：
- **Labels**：用于查询和过滤（如 `env=prod`, `tier=backend`）
- **Annotations**：用于存储不参与查询的元数据（如 UI 配置、外部系统 ID）

#### 4. Spec 和 Status

**设计模式**：声明式 API

```java
public class Post extends AbstractExtension {
    private PostSpec spec;       // Spec：期望状态（用户定义）
    private PostStatus status;   // Status：实际状态（系统维护）
}
```

**Spec（规格）**：
```java
@Data
public class PostSpec {
    private String title;              // 标题
    private String slug;               // URL 别名
    private String coverImage;         // 封面图
    private List<String> categories;   // 分类
    private List<String> tags;         // 标签
    private PostPublish publish;       // 发布信息
    private Boolean deleted;           // 删除标记
}
```

**Status（状态）**：
```java
@Data
public class PostStatus {
    private String phase;              // 阶段：DRAFT, PUBLISHED
    private List<Condition> conditions;// 条件列表
    private String excerpt;            // 摘要
    private Instant lastModifyTime;    // 最后修改时间
}
```

### Extension Client

Extension Client 是操作 Extension 的统一接口，类似 Kubernetes 的 kubectl。

#### 核心接口

```java
public interface ReactiveExtensionClient {
    // 创建
    <E extends Extension> Mono<E> create(E extension);

    // 查询单个
    <E extends Extension> Mono<E> fetch(Class<E> type, String name);

    // 列表查询
    <E extends Extension> Flux<E> list(
        Class<E> type,
        Predicate<E> predicate,      // 过滤条件
        Comparator<E> comparator      // 排序规则
    );

    // 更新
    <E extends Extension> Mono<E> update(E extension);

    // 删除
    <E extends Extension> Mono<E> delete(E extension);

    // Watch（监听变化）
    <E extends Extension> Flux<E> watch(Class<E> type);
}
```

#### 实现原理

**DefaultExtensionClient 核心逻辑**：

1. **乐观锁控制**：
   ```java
   public Mono<E> update(E extension) {
       return store.fetch(gvk, name)
           .flatMap(old -> {
               if (!Objects.equals(old.getVersion(), extension.getVersion())) {
                   return Mono.error(new OptimisticLockException());
               }
               extension.getMetadata().setVersion(old.getVersion() + 1);
               return store.update(extension);
           });
   }
   ```

2. **级联删除**：
   ```java
   public Mono<E> delete(E extension) {
       // 1. 标记为删除（设置 deletionTimestamp）
       extension.getMetadata().setDeletionTimestamp(Instant.now());

       // 2. 执行终结器（Finalizers）
       return executeFinalizers(extension)
           .then(store.delete(extension));
   }
   ```

3. **Watch 机制**：
   ```java
   public Flux<E> watch(Class<E> type) {
       return store.watch(gvk)
           .map(event -> (E) event.getExtension());
   }
   ```

### Scheme Manager

Scheme Manager 管理所有 Extension 的定义（Schema），类似数据库的 Schema 管理。

#### 核心功能

**注册 Extension**：
```java
@Component
public class ExtensionSchemeRegistrar implements ApplicationListener<ApplicationStartedEvent> {

    @Override
    public void onApplicationEvent(ApplicationStartedEvent event) {
        // 扫描所有 @GVK 注解的类
        Set<Class<? extends Extension>> extensionClasses =
            scanExtensionClasses();

        // 注册到 SchemeManager
        extensionClasses.forEach(clazz -> {
            GVK gvk = clazz.getAnnotation(GVK.class);
            schemeManager.register(clazz, gvk);
        });
    }
}
```

**根据 GVK 查找类型**：
```java
public <E extends Extension> Class<E> get(GroupVersionKind gvk) {
    return (Class<E>) schemes.get(gvk);
}
```

---

## 🔌 插件系统

Halo 的插件系统基于 Spring Plugin Framework，每个插件都是一个独立的 Spring 应用上下文。

### 插件架构

```mermaid
graph TB
    MainContext[主应用上下文]

    PluginManager[插件管理器]
    PluginClassLoader1[插件 ClassLoader 1]
    PluginClassLoader2[插件 ClassLoader 2]

    PluginContext1[插件上下文 1]
    PluginContext2[插件上下文 2]

    MainContext --> PluginManager
    PluginManager --> PluginClassLoader1
    PluginManager --> PluginClassLoader2

    PluginClassLoader1 --> PluginContext1
    PluginClassLoader2 --> PluginContext2
```

### 核心组件

#### 1. PluginManager

**职责**：
- 加载插件 JAR 包
- 创建插件 ClassLoader（类隔离）
- 管理插件生命周期

**关键代码**：
```java
@Component
public class HaloPluginManager {

    public Mono<Plugin> loadPlugin(Path pluginPath) {
        return Mono.fromCallable(() -> {
            // 1. 读取 plugin.yaml
            PluginDescriptor descriptor = parseDescriptor(pluginPath);

            // 2. 创建插件 ClassLoader
            PluginClassLoader classLoader = new PluginClassLoader(
                pluginPath,
                getClass().getClassLoader()
            );

            // 3. 创建插件上下文
            PluginApplicationContext context =
                createPluginContext(descriptor, classLoader);

            // 4. 启动插件
            context.refresh();

            return new SpringPlugin(descriptor, context);
        });
    }
}
```

#### 2. PluginApplicationContext

**特点**：
- 继承自 `AnnotationConfigApplicationContext`
- 父上下文为主应用上下文（可访问主应用的 Bean）
- 使用独立的 ClassLoader（类隔离）

**创建过程**：
```java
public PluginApplicationContext createPluginContext(
    PluginDescriptor descriptor,
    ClassLoader classLoader
) {
    PluginApplicationContext context =
        new PluginApplicationContext();

    // 设置父上下文
    context.setParent(mainApplicationContext);

    // 设置 ClassLoader
    context.setClassLoader(classLoader);

    // 注册插件配置类
    context.register(PluginConfiguration.class);

    return context;
}
```

#### 3. 扩展点机制

**ExtensionPoint 接口**：
```java
public interface ExtensionPoint {
    // 标记接口，所有扩展点都继承此接口
}
```

**常见扩展点**：

1. **ReactiveSettingFetcher**（设置获取）：
   ```java
   public interface ReactiveSettingFetcher extends ExtensionPoint {
       Mono<Setting> fetch(String group, String name);
   }
   ```

2. **SearchEngine**（搜索引擎）：
   ```java
   public interface SearchEngine extends ExtensionPoint {
       Mono<SearchResult> search(SearchOption option);
       Mono<Void> addDocuments(Collection<HaloDocument> documents);
       Mono<Void> deleteDocument(String id);
   }
   ```

3. **CommentSubject**（评论主体）：
   ```java
   public interface CommentSubject<T extends Extension> extends ExtensionPoint {
       Supports supports();
       Mono<SubjectDisplay> getSubjectDisplay(String name);
   }
   ```

**扩展点发现**：
```java
@Component
public class ExtensionPointDiscoverer {

    public <T extends ExtensionPoint> List<T> getExtensions(Class<T> type) {
        List<T> extensions = new ArrayList<>();

        // 1. 从主应用上下文查找
        extensions.addAll(mainContext.getBeansOfType(type).values());

        // 2. 从所有插件上下文查找
        pluginManager.getPlugins().forEach(plugin -> {
            extensions.addAll(
                plugin.getContext().getBeansOfType(type).values()
            );
        });

        return extensions;
    }
}
```

### 插件路由注册

插件可以注册自己的路由（RouterFunction）。

**插件中定义路由**：
```java
@Component
public class MyPluginRouter {

    @Bean
    public RouterFunction<ServerResponse> pluginRoutes() {
        return route()
            .GET("/plugins/my-plugin/hello", this::hello)
            .build();
    }

    private Mono<ServerResponse> hello(ServerRequest request) {
        return ServerResponse.ok()
            .bodyValue("Hello from plugin!");
    }
}
```

**主应用聚合路由**：
```java
@Component
public class PluginRouterFunctionRegistry {

    public RouterFunction<ServerResponse> getRouterFunction() {
        return pluginManager.getPlugins().stream()
            .flatMap(plugin ->
                plugin.getContext()
                      .getBeansOfType(RouterFunction.class)
                      .values()
                      .stream()
            )
            .reduce(RouterFunction::and)
            .orElse(route().build());
    }
}
```

---

## 🔗 前后端集成

### OpenAPI 驱动的开发流程

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant Backend as 后端代码
    participant Gradle as Gradle 任务
    participant OpenAPI as OpenAPI 文档
    participant Frontend as 前端代码

    Dev->>Backend: 1. 编写 Java API（带 Javadoc）
    Dev->>Gradle: 2. 执行 generateOpenApiDocs
    Gradle->>Backend: 3. 启动临时应用（8091 端口）
    Backend->>OpenAPI: 4. 生成 JSON 文档
    Dev->>Frontend: 5. 执行 pnpm run api-client:gen
    Frontend->>OpenAPI: 6. 读取 JSON 文档
    Frontend->>Frontend: 7. 生成 TypeScript 客户端
```

### 后端 API 开发

#### 1. Endpoint 定义

```java
/**
 * 文章管理 API
 */
@RestController
@RequestMapping("/apis/api.console.halo.run/v1alpha1/posts")
@RequiredArgsConstructor
public class PostEndpoint {

    private final ReactiveExtensionClient client;

    /**
     * 获取文章列表
     *
     * @param page 页码，从 0 开始
     * @param size 每页大小，默认 20
     * @param keyword 搜索关键词
     * @return 文章列表
     */
    @GetMapping
    @Operation(summary = "获取文章列表")
    public Mono<ListResult<PostVo>> listPosts(
        @Parameter(description = "页码") @RequestParam(defaultValue = "0") int page,
        @Parameter(description = "每页大小") @RequestParam(defaultValue = "20") int size,
        @Parameter(description = "关键词") @RequestParam(required = false) String keyword
    ) {
        return client.list(Post.class,
            post -> matchKeyword(post, keyword),
            Comparator.comparing(Post::getCreationTimestamp).reversed()
        )
        .skip(page * size)
        .take(size)
        .map(this::toVo)
        .collectList()
        .map(items -> new ListResult<>(page, size, total, items));
    }
}
```

#### 2. OpenAPI 注解

```java
@Tag(name = "PostV1alpha1Api", description = "文章管理 API")
@RestController
public class PostEndpoint {

    @Operation(
        summary = "创建文章",
        description = "创建一篇新文章"
    )
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "创建成功"),
        @ApiResponse(responseCode = "400", description = "请求参数错误"),
        @ApiResponse(responseCode = "403", description = "无权限")
    })
    @PostMapping
    public Mono<PostVo> createPost(
        @Parameter(description = "文章数据", required = true)
        @RequestBody Post post
    ) {
        return client.create(post).map(this::toVo);
    }
}
```

### 前端 API 调用

#### 1. 自动生成的客户端

**生成的 TypeScript 代码**：
```typescript
// packages/api-client/src/api/post-v1alpha1-api.ts
export class PostV1alpha1Api extends BaseAPI {
    /**
     * 获取文章列表
     */
    listPosts(
        page?: number,
        size?: number,
        keyword?: string,
        options?: AxiosRequestConfig
    ): Promise<AxiosResponse<ListResultPostVo>> {
        return PostV1alpha1ApiFp(this.configuration)
            .listPosts(page, size, keyword, options)
            .then(request => request(this.axios, this.basePath));
    }
}
```

#### 2. 前端调用

```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { apiClient } from '@/utils/api-client';
import type { PostVo } from '@halo-dev/api-client';

const posts = ref<PostVo[]>([]);
const loading = ref(false);

async function fetchPosts() {
    loading.value = true;
    try {
        const { data } = await apiClient.post.listPosts(
            0,   // page
            20,  // size
            ''   // keyword
        );
        posts.value = data.items;
    } catch (error) {
        console.error('Failed to fetch posts:', error);
    } finally {
        loading.value = false;
    }
}

onMounted(fetchPosts);
</script>
```

---

## 🔐 安全与权限

### 认证机制

Halo 使用 Spring Security + JWT 实现认证。

#### 1. JWT Token 生成

```java
@Service
public class JwtTokenService {

    public String generateToken(User user) {
        Instant now = Instant.now();
        Instant expiry = now.plus(7, ChronoUnit.DAYS);

        return Jwts.builder()
            .setSubject(user.getMetadata().getName())
            .claim("roles", user.getSpec().getRoles())
            .setIssuedAt(Date.from(now))
            .setExpiration(Date.from(expiry))
            .signWith(getSigningKey(), SignatureAlgorithm.HS256)
            .compact();
    }
}
```

#### 2. 认证过滤器

```java
@Component
public class JwtAuthenticationFilter implements WebFilter {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
        String token = extractToken(exchange);

        if (token == null) {
            return chain.filter(exchange);
        }

        return validateToken(token)
            .flatMap(claims -> {
                // 设置认证信息
                Authentication auth = createAuthentication(claims);
                return chain.filter(exchange)
                    .contextWrite(ReactiveSecurityContextHolder.withAuthentication(auth));
            })
            .onErrorResume(e -> chain.filter(exchange));
    }
}
```

### 权限控制

#### 1. RBAC 模型

**角色定义**：
```yaml
apiVersion: v1alpha1
kind: Role
metadata:
  name: contributor
  labels:
    halo.run/role-template: "true"
rules:
  - apiGroups: ["content.halo.run"]
    resources: ["posts", "comments"]
    verbs: ["create", "update", "get", "list"]
```

**角色绑定**：
```yaml
apiVersion: v1alpha1
kind: RoleBinding
metadata:
  name: user-contributor-binding
subjects:
  - kind: User
    name: "user-001"
roleRef:
  kind: Role
  name: contributor
```

#### 2. 权限检查

**基于注解的权限控制**：
```java
@PreAuthorize("hasRole('ADMIN') or hasAuthority('post:delete')")
@DeleteMapping("/{name}")
public Mono<Void> deletePost(@PathVariable String name) {
    return client.fetch(Post.class, name)
        .flatMap(client::delete)
        .then();
}
```

**编程式权限检查**：
```java
@Service
public class PostService {

    public Mono<Boolean> canDelete(String postName) {
        return ReactiveSecurityContextHolder.getContext()
            .map(SecurityContext::getAuthentication)
            .flatMap(auth ->
                permissionEvaluator.hasPermission(
                    auth,
                    postName,
                    "Post",
                    "delete"
                )
            );
    }
}
```

---

## 💾 存储与索引

### Extension Store

Extension Store 是 Extension 的持久化层，支持多种存储后端。

#### 存储接口

```java
public interface ExtensionStore {
    // 创建
    <E extends Extension> Mono<E> create(String name, E extension);

    // 更新
    <E extends Extension> Mono<E> update(String name, E extension);

    // 删除
    <E extends Extension> Mono<E> delete(String name, E extension);

    // 查询
    <E extends Extension> Mono<E> fetch(GroupVersionKind gvk, String name);

    // 列表
    <E extends Extension> Flux<E> listAll(GroupVersionKind gvk);

    // 监听变化
    <E extends Extension> Flux<ExtensionStoreEvent> watch(GroupVersionKind gvk);
}
```

#### JSON 文件存储实现

```java
@Component
public class JsonExtensionStore implements ExtensionStore {

    @Override
    public <E extends Extension> Mono<E> create(String name, E extension) {
        Path filePath = getExtensionPath(extension);

        return Mono.fromCallable(() -> {
            // 序列化为 JSON
            String json = objectMapper.writeValueAsString(extension);

            // 写入文件
            Files.writeString(filePath, json);

            // 触发 Watch 事件
            publishEvent(new ExtensionStoreEvent(
                ExtensionStoreEvent.EventType.CREATED,
                extension
            ));

            return extension;
        });
    }

    private Path getExtensionPath(Extension extension) {
        // 文件路径：{workDir}/extensions/{group}/{version}/{kind}/{name}.json
        return workDir
            .resolve("extensions")
            .resolve(extension.groupVersionKind().group())
            .resolve(extension.groupVersionKind().version())
            .resolve(extension.groupVersionKind().kind())
            .resolve(extension.getMetadata().getName() + ".json");
    }
}
```

### 索引系统

为了高效查询 Extension，Halo 实现了内存索引系统。

#### 索引定义

```java
@Component
public class PostIndexer implements IndexerFactory<Post> {

    @Override
    public Indexer<Post> create() {
        return new Indexer<>(
            // 索引规格
            IndexSpec.of(
                // 按 slug 索引
                IndexAttributeFactory.simpleAttribute(
                    Post.class,
                    post -> post.getSpec().getSlug()
                ),
                // 按分类索引（多值）
                IndexAttributeFactory.multiValueAttribute(
                    Post.class,
                    post -> Set.copyOf(post.getSpec().getCategories())
                ),
                // 按发布时间索引（排序）
                IndexAttributeFactory.simpleAttribute(
                    Post.class,
                    post -> post.getSpec().getPublishTime(),
                    IndexAttributeFactory.DESCENDING_ORDER
                )
            )
        );
    }
}
```

#### 索引查询

```java
public Flux<Post> findByCategory(String category) {
    // 使用索引查询
    return indexedQueryEngine.retrieve(
        Query.and(
            Query.equal("spec.categories", category),
            Query.equal("spec.deleted", false)
        ),
        PageRequest.of(0, 20)
    );
}
```

---

## 🎨 设计模式应用

### 1. 观察者模式（Event System）

```java
// 事件发布
applicationContext.publishEvent(new PostCreatedEvent(post));

// 事件监听
@EventListener
public void onPostCreated(PostCreatedEvent event) {
    // 更新索引、清理缓存等
}
```

### 2. 策略模式（Storage Backend）

```java
public interface ExtensionStore {
    // 存储策略接口
}

@ConditionalOnProperty(name = "halo.storage.type", havingValue = "json")
public class JsonExtensionStore implements ExtensionStore { }

@ConditionalOnProperty(name = "halo.storage.type", havingValue = "h2")
public class H2ExtensionStore implements ExtensionStore { }
```

### 3. 责任链模式（Filter Chain）

```java
public interface WebFilter {
    Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain);
}

// CORS Filter → JWT Filter → Permission Filter → Business Logic
```

---

## 📚 参考资料

### 官方文档
- [Halo 开发者指南](https://docs.halo.run/developer-guide/core/structure)
- [Extension API 文档](https://docs.halo.run/developer-guide/core/extension)

### 相关技术
- [Kubernetes CRD](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Project Reactor](https://projectreactor.io/docs/core/release/reference/)

---

通过深入理解这些架构设计，你将能够：
- ✅ 设计符合 Halo 架构的功能
- ✅ 开发高质量的插件
- ✅ 为 Halo 核心贡献代码
- ✅ 解决复杂的技术问题
