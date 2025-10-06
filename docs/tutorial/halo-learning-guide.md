# Halo 项目完整学习路线图

> 这是一份系统化的 Halo 学习指南，结合软件工程方法论和实战操作，帮助你从零开始掌握这个现代化的建站工具。

## 📚 学习前置知识

### 必备技能
- ✅ **Java 基础**：理解 OOP、注解、泛型
- ✅ **Spring Boot**：依赖注入、自动配置、Web 开发
- ✅ **JavaScript/TypeScript**：ES6+、Promise、异步编程
- ✅ **Vue.js 3**：组合式 API、响应式原理、组件化

### 推荐技能
- 🔧 **Gradle**：构建脚本、任务管理
- 🔧 **Reactive 编程**：Reactor、WebFlux
- 🔧 **前端工程化**：Vite、pnpm workspace
- 🔧 **REST API 设计**：OpenAPI 规范

---

## 🎯 学习路线总览

```mermaid
graph TD
    A[阶段一: 基础入门] --> B[阶段二: 核心架构]
    B --> C[阶段三: 功能开发]
    C --> D[阶段四: 高级主题]

    A --> A1[环境搭建<br/>1-2天]
    A --> A2[技术栈熟悉<br/>3-5天]
    A --> A3[项目结构理解<br/>2-3天]

    B --> B1[Extension 系统<br/>5-7天]
    B --> B2[插件机制<br/>3-5天]
    B --> B3[前后端集成<br/>2-3天]

    C --> C1[后端开发<br/>7-10天]
    C --> C2[前端开发<br/>7-10天]
    C --> C3[全栈实战<br/>5-7天]

    D --> D1[性能优化]
    D --> D2[安全加固]
    D --> D3[插件开发]
```

---

## 🚀 阶段一：基础入门（1-2周）

### 第 1 步：环境搭建与项目启动

#### 1.1 克隆项目并初始化
```bash
# 克隆仓库
git clone https://github.com/halo-dev/halo.git
cd halo

# 初始化子模块
git submodule init
git submodule update
```

#### 1.2 安装开发工具
- **JDK 21**：使用 SDKMAN 或直接下载
- **Node.js 18+**：推荐使用 nvm
- **pnpm**：`npm install -g pnpm`
- **IDE**：IntelliJ IDEA（推荐）或 VS Code

#### 1.3 启动后端服务
```bash
# 方式一：直接运行
./gradlew bootRun

# 方式二：构建并运行 JAR
./gradlew build
java -jar application/build/libs/halo-*.jar
```

访问：http://localhost:8090

#### 1.4 启动前端开发服务器
```bash
cd ui
pnpm install

# 启动 Console（管理后台）
pnpm run dev:console

# 启动 User Center（用户中心）
pnpm run dev:uc
```

### 第 2 步：熟悉项目结构

#### 2.1 后端模块分析
```
halo/
├── api/                      # 🔴 核心：API 接口定义和扩展点
│   ├── extension/            # Extension 系统核心接口
│   ├── content/              # 内容管理相关接口
│   └── plugin/               # 插件扩展点定义
│
├── application/              # 🔴 核心：Spring Boot 应用主模块
│   ├── content/              # 内容管理实现
│   ├── extension/            # Extension 系统实现
│   ├── plugin/               # 插件加载器和管理
│   ├── security/             # 安全认证授权
│   └── theme/                # 主题管理
│
└── platform/
    ├── application/          # 平台级依赖管理（BOM）
    └── plugin/               # 插件平台模块
```

**学习重点**：
1. 理解 `api` 模块为何单独存在（接口与实现分离）
2. 认识 `Extension` 是 Halo 的核心概念
3. 了解 `application` 模块包含实际业务逻辑

#### 2.2 前端项目结构
```
ui/
├── console-src/              # 🔴 Console 管理控制台
│   ├── modules/              # 功能模块（dashboard、contents、system）
│   ├── router/               # 路由配置
│   └── stores/               # Pinia 状态管理
│
├── uc-src/                   # 🔴 User Center 用户中心
│   ├── modules/              # 个人中心、通知等
│   └── router/
│
├── src/                      # 🔴 共享代码
│   ├── components/           # 通用组件
│   ├── composables/          # Vue 组合式函数
│   └── utils/                # 工具函数
│
└── packages/                 # 🔴 独立包（pnpm workspace）
    ├── api-client/           # OpenAPI 生成的 TypeScript 客户端
    ├── components/           # 基础组件库
    ├── shared/               # 共享工具
    └── richtext-editor/      # 富文本编辑器
```

**学习重点**：
1. Console 和 UC 是两个独立的单页应用
2. `packages/api-client` 由后端 OpenAPI 自动生成
3. 理解 pnpm workspace 的包管理方式

### 第 3 步：核心概念理解

#### 3.1 Extension（扩展）系统
Extension 是 Halo 最核心的设计，借鉴了 Kubernetes 的 CRD（Custom Resource Definition）。

**关键接口**：`run.halo.app.extension.Extension`

```java
public interface Extension extends ExtensionOperator, Comparable<Extension> {
    // 继承自 ExtensionOperator
    String getApiVersion();  // API 版本，如 "content.halo.run/v1alpha1"
    String getKind();         // 资源类型，如 "Post"、"Tag"
    MetadataOperator getMetadata();  // 元数据（名称、标签、注解）
}
```

**实际示例**：文章（Post）
```java
@GVK(group = "content.halo.run", version = "v1alpha1", kind = "Post")
public class Post extends AbstractExtension {
    private PostSpec spec;      // 规格（期望状态）
    private PostStatus status;  // 状态（实际状态）
}
```

**学习任务**：
- [ ] 阅读 `Extension.java` 和 `AbstractExtension.java`
- [ ] 查看 `Post.java`、`Tag.java` 等内置 Extension
- [ ] 理解 GVK（Group-Version-Kind）的设计

#### 3.2 响应式架构
Halo 后端使用 Spring WebFlux（响应式编程）。

```java
// 传统阻塞式
public List<Post> getPosts() {
    return postRepository.findAll();
}

// 响应式
public Flux<Post> getPosts() {
    return client.list(Post.class, null, null);
}
```

**学习任务**：
- [ ] 了解 `Mono` 和 `Flux` 的区别
- [ ] 阅读 `ReactiveExtensionClient` 的使用

---

## 🏗️ 阶段二：核心架构深入（2-3周）

### 第 4 步：Extension 系统深度理解

#### 4.1 Extension Client（客户端）
Extension Client 是操作 Extension 的统一接口，类似 Kubernetes 的 kubectl。

**核心方法**：
```java
public interface ReactiveExtensionClient {
    // 创建
    <E extends Extension> Mono<E> create(E extension);

    // 查询
    <E extends Extension> Mono<E> fetch(Class<E> type, String name);

    // 列表
    <E extends Extension> Flux<E> list(Class<E> type, Predicate<E> predicate,
                                        Comparator<E> comparator);

    // 更新
    <E extends Extension> Mono<E> update(E extension);

    // 删除
    <E extends Extension> Mono<E> delete(E extension);
}
```

**实战练习**：
```java
// 示例：查询所有已发布的文章
@Service
public class PostService {
    private final ReactiveExtensionClient client;

    public Flux<Post> listPublishedPosts() {
        return client.list(Post.class,
            post -> post.getSpec().getPublish() != null,
            Comparator.comparing(post -> post.getMetadata().getCreationTimestamp())
                      .reversed()
        );
    }
}
```

#### 4.2 Scheme（模式定义）
Scheme 管理所有 Extension 的元数据（类似数据库的 Schema）。

**关键概念**：
- **GroupVersionKind (GVK)**：唯一标识一个 Extension 类型
- **SchemeManager**：注册和查询 Extension 定义

**学习任务**：
- [ ] 阅读 `application/extension/SchemeManager.java`
- [ ] 理解如何注册自定义 Extension
- [ ] 查看 `@GVK` 注解的处理逻辑

#### 4.3 Indexer（索引器）
为了高效查询 Extension，Halo 内置了索引系统。

**索引定义**：
```java
@Component
public class PostIndexer implements IndexerFactory<Post> {
    @Override
    public Indexer<Post> create() {
        return new Indexer<>(
            // 索引字段
            IndexSpec.of(
                IndexAttributeFactory.simpleAttribute(Post.class,
                    post -> post.getSpec().getSlug()),
                IndexAttributeFactory.simpleAttribute(Post.class,
                    post -> post.getSpec().getCategories())
            )
        );
    }
}
```

**学习任务**：
- [ ] 阅读 `extension/index/IndexerFactory.java`
- [ ] 理解索引如何加速查询
- [ ] 尝试为自定义字段添加索引

### 第 5 步：插件系统剖析

#### 5.1 插件架构
Halo 的插件系统基于 Spring Plugin Framework，每个插件都是一个独立的 Spring 应用上下文。

**插件生命周期**：
```
加载 → 启动 → 运行 → 停止 → 卸载
  ↓      ↓      ↓      ↓      ↓
Load  Start  Running Stop  Unload
```

**核心类**：
- `SpringPlugin`：插件抽象类
- `PluginApplicationContext`：插件的 Spring 上下文
- `PluginManager`：插件管理器

#### 5.2 插件扩展点
插件通过实现扩展点接口来扩展 Halo 功能。

**常见扩展点**：
```java
// 1. ReactiveSettingFetcher - 设置获取扩展点
public interface ReactiveSettingFetcher extends ExtensionPoint {
    Mono<Setting> fetch(String group, String name);
}

// 2. SearchEngine - 搜索引擎扩展点
public interface SearchEngine extends ExtensionPoint {
    Mono<SearchResult> search(SearchOption option);
}

// 3. CommentSubject - 评论主体扩展点
public interface CommentSubject<T extends Extension> extends ExtensionPoint {
    Mono<SubjectDisplay> getSubjectDisplay(String name);
}
```

**学习任务**：
- [ ] 查看 `api/` 下的所有 `ExtensionPoint` 接口
- [ ] 阅读 `application/plugin/SpringPlugin.java`
- [ ] 理解插件如何注册路由（`RouterFunction`）

#### 5.3 插件开发实战
创建一个简单的"Hello World"插件。

**步骤**：
1. 使用 Halo 插件脚手架：
   ```bash
   # 克隆插件模板
   git clone https://github.com/halo-sigs/plugin-starter.git my-plugin
   cd my-plugin
   ```

2. 定义插件元数据（`plugin.yaml`）：
   ```yaml
   apiVersion: plugin.halo.run/v1alpha1
   kind: Plugin
   metadata:
     name: my-hello-plugin
   spec:
     displayName: "Hello Plugin"
     version: "1.0.0"
     author:
       name: "Your Name"
   ```

3. 实现扩展点：
   ```java
   @Component
   public class HelloExtension implements ExtensionPoint {
       @GetMapping("/hello")
       public Mono<String> hello() {
           return Mono.just("Hello from plugin!");
       }
   }
   ```

4. 构建并安装：
   ```bash
   ./gradlew build
   # 将生成的 JAR 上传到 Halo 的插件市场
   ```

---

## 💻 阶段三：功能开发实战（3-4周）

### 第 6 步：后端 API 开发

#### 6.1 OpenAPI 驱动的开发流程
Halo 使用 OpenAPI（Swagger）规范生成前端 API 客户端。

**开发流程**：
```
1. 定义 Java API 接口（带 Javadoc）
   ↓
2. 运行 ./gradlew generateOpenApiDocs
   ↓
3. 生成 OpenAPI JSON 文件
   ↓
4. 前端执行 pnpm run api-client:gen
   ↓
5. 自动生成 TypeScript 客户端
```

**示例**：创建文章 API
```java
@RestController
@RequestMapping("/apis/api.console.halo.run/v1alpha1/posts")
public class PostEndpoint {

    /**
     * 获取文章列表
     *
     * @param page 页码
     * @param size 每页大小
     * @return 文章列表
     */
    @GetMapping
    public Mono<ListResult<PostVo>> listPosts(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size
    ) {
        // 实现逻辑
    }
}
```

**自动生成的前端代码**：
```typescript
// packages/api-client/src/api/post-endpoint.ts
export class PostEndpointApi {
    listPosts(page?: number, size?: number): Promise<ListResultPostVo> {
        // 自动生成的实现
    }
}
```

#### 6.2 RESTful API 设计规范
Halo 遵循的 API 设计原则：

**URL 规范**：
```
/apis/{group}/{version}/{resources}
/apis/api.console.halo.run/v1alpha1/posts
```

**HTTP 方法**：
- `GET` - 查询
- `POST` - 创建
- `PUT` - 全量更新
- `PATCH` - 部分更新
- `DELETE` - 删除

**响应格式**：
```json
{
  "page": 1,
  "size": 20,
  "total": 100,
  "items": [...],
  "first": true,
  "last": false
}
```

#### 6.3 实战任务：开发标签统计 API

**需求**：统计每个标签下的文章数量

**实现步骤**：
1. 定义 VO（Value Object）：
   ```java
   @Data
   public class TagStatsVo {
       private String name;
       private String displayName;
       private Long postCount;
   }
   ```

2. 创建 Endpoint：
   ```java
   @GetMapping("/tags/stats")
   public Flux<TagStatsVo> getTagStats() {
       return client.list(Tag.class, null, null)
           .flatMap(tag ->
               countPostsByTag(tag.getMetadata().getName())
                   .map(count -> new TagStatsVo(
                       tag.getMetadata().getName(),
                       tag.getSpec().getDisplayName(),
                       count
                   ))
           );
   }
   ```

3. 生成 OpenAPI 文档：
   ```bash
   ./gradlew generateOpenApiDocs
   ```

4. 前端调用：
   ```typescript
   import { apiClient } from "@/utils/api-client";

   const { data } = await apiClient.tag.getTagStats();
   ```

### 第 7 步：前端功能开发

#### 7.1 Vue 3 组合式 API 模式
Halo 前端全面使用 Vue 3 Composition API。

**标准组件结构**：
```vue
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { apiClient } from '@/utils/api-client';

// 响应式数据
const posts = ref<Post[]>([]);
const loading = ref(false);

// 计算属性
const publishedPosts = computed(() =>
  posts.value.filter(p => p.spec.publish)
);

// 生命周期
onMounted(async () => {
  loading.value = true;
  const { data } = await apiClient.post.listPosts();
  posts.value = data.items;
  loading.value = false;
});
</script>

<template>
  <div v-if="loading">加载中...</div>
  <div v-else>
    <div v-for="post in publishedPosts" :key="post.metadata.name">
      {{ post.spec.title }}
    </div>
  </div>
</template>
```

#### 7.2 状态管理（Pinia）
使用 Pinia 管理全局状态。

**创建 Store**：
```typescript
// stores/post-store.ts
import { defineStore } from 'pinia';
import { ref } from 'vue';

export const usePostStore = defineStore('post', () => {
  const posts = ref<Post[]>([]);

  async function fetchPosts() {
    const { data } = await apiClient.post.listPosts();
    posts.value = data.items;
  }

  return { posts, fetchPosts };
});
```

**使用 Store**：
```vue
<script setup lang="ts">
import { usePostStore } from '@/stores/post-store';

const postStore = usePostStore();
postStore.fetchPosts();
</script>
```

#### 7.3 实战任务：开发标签云组件

**需求**：展示标签及其文章数量，点击跳转到标签页

**实现**：
```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { apiClient } from '@/utils/api-client';

const router = useRouter();
const tagStats = ref<TagStatsVo[]>([]);

onMounted(async () => {
  const { data } = await apiClient.tag.getTagStats();
  tagStats.value = data;
});

function navigateToTag(tagName: string) {
  router.push({ name: 'TagPosts', params: { name: tagName } });
}
</script>

<template>
  <div class="tag-cloud">
    <button
      v-for="tag in tagStats"
      :key="tag.name"
      @click="navigateToTag(tag.name)"
      class="tag-item"
    >
      {{ tag.displayName }}
      <span class="count">{{ tag.postCount }}</span>
    </button>
  </div>
</template>

<style scoped>
.tag-cloud {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tag-item {
  padding: 4px 12px;
  border-radius: 16px;
  background: var(--primary-color);
  color: white;
  cursor: pointer;
}

.count {
  margin-left: 4px;
  opacity: 0.8;
}
</style>
```

### 第 8 步：全栈联调与测试

#### 8.1 本地开发环境配置
前后端联调配置：

**后端（application.yaml）**：
```yaml
server:
  port: 8090

halo:
  cors:
    allowed-origins:
      - http://localhost:5173  # Console dev server
      - http://localhost:5174  # UC dev server
```

**前端（vite.config.ts）**：
```typescript
export default defineConfig({
  server: {
    port: 5173,
    proxy: {
      '/apis': {
        target: 'http://localhost:8090',
        changeOrigin: true
      }
    }
  }
});
```

#### 8.2 单元测试
后端使用 JUnit 5 + Reactor Test：

```java
@SpringBootTest
class PostServiceTest {
    @Autowired
    private PostService postService;

    @Test
    void shouldListPublishedPosts() {
        StepVerifier.create(postService.listPublishedPosts())
            .expectNextCount(5)
            .verifyComplete();
    }
}
```

前端使用 Vitest：

```typescript
import { describe, it, expect } from 'vitest';
import { mount } from '@vue/test-utils';
import TagCloud from '@/components/TagCloud.vue';

describe('TagCloud', () => {
  it('renders tags correctly', () => {
    const wrapper = mount(TagCloud, {
      props: {
        tags: [
          { name: 'vue', displayName: 'Vue.js', postCount: 10 }
        ]
      }
    });

    expect(wrapper.text()).toContain('Vue.js');
    expect(wrapper.text()).toContain('10');
  });
});
```

---

## 🔥 阶段四：高级主题（持续学习）

### 第 9 步：性能优化

#### 9.1 后端优化策略
- **响应式编程最佳实践**：避免阻塞操作
- **缓存策略**：使用 Caffeine 缓存热点数据
- **数据库优化**：合理使用索引、批量操作

#### 9.2 前端优化策略
- **代码分割**：路由懒加载
  ```typescript
  const routes = [
    {
      path: '/posts',
      component: () => import('@/views/PostList.vue')
    }
  ];
  ```

- **虚拟滚动**：大列表优化
- **构建优化**：Tree Shaking、压缩

### 第 10 步：安全加固

#### 10.1 认证与授权
Halo 使用 Spring Security + JWT：

```java
@PreAuthorize("hasRole('ADMIN')")
@DeleteMapping("/{name}")
public Mono<Void> deletePost(@PathVariable String name) {
    // 只有管理员可以删除
}
```

#### 10.2 XSS 防护
前端使用 `sanitize-html` 清理用户输入：

```typescript
import sanitizeHtml from 'sanitize-html';

const cleanHtml = sanitizeHtml(userInput, {
  allowedTags: ['p', 'br', 'strong', 'em'],
  allowedAttributes: {}
});
```

### 第 11 步：插件开发进阶

#### 11.1 复杂插件示例
开发一个"阅读统计"插件，追踪文章浏览量。

**扩展自定义 Extension**：
```java
@GVK(group = "plugin.halo.run", version = "v1alpha1", kind = "PostView")
public class PostView extends AbstractExtension {
    private PostViewSpec spec;

    @Data
    public static class PostViewSpec {
        private String postName;
        private Long viewCount;
        private Instant lastViewedAt;
    }
}
```

**实现统计逻辑**：
```java
@Component
public class ViewCountFilter implements WebFilter {
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
        return chain.filter(exchange)
            .doOnSuccess(v -> incrementViewCount(exchange.getRequest()));
    }

    private void incrementViewCount(ServerHttpRequest request) {
        // 提取文章名称，更新浏览量
    }
}
```

---

## 📖 学习资源推荐

### 官方文档
- [Halo 官方文档](https://docs.halo.run)
- [Halo 开发者指南](https://docs.halo.run/developer-guide/core/prepare)
- [插件开发文档](https://docs.halo.run/developer-guide/plugin/hello-world)

### 技术栈深入
- **Spring WebFlux**：[官方文档](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- **Vue 3**：[中文文档](https://cn.vuejs.org)
- **Reactor**：[参考指南](https://projectreactor.io/docs/core/release/reference/)

### 源码阅读路径
1. `Extension.java` - 理解核心抽象
2. `ReactiveExtensionClient.java` - Extension 操作接口
3. `DefaultExtensionClient.java` - 客户端实现
4. `SchemeManager.java` - 模式管理
5. `SpringPlugin.java` - 插件抽象

---

## ✅ 学习检查清单

### 基础阶段
- [ ] 成功启动 Halo 后端服务
- [ ] 成功启动前端开发服务器
- [ ] 理解项目的模块划分
- [ ] 能够解释 Extension 的概念
- [ ] 了解前后端如何通过 OpenAPI 集成

### 进阶阶段
- [ ] 能够创建自定义 Extension
- [ ] 理解插件的生命周期
- [ ] 掌握响应式编程基础
- [ ] 能够开发一个简单的 REST API
- [ ] 能够开发一个 Vue 组件并集成 API

### 高级阶段
- [ ] 开发过至少一个完整的插件
- [ ] 理解 Halo 的安全机制
- [ ] 能够优化性能瓶颈
- [ ] 为 Halo 贡献过代码或文档

---

## 🎓 学习建议

1. **循序渐进**：不要跳过基础阶段，扎实的基础是进阶的前提
2. **实践导向**：每学一个概念，立即动手写代码验证
3. **阅读源码**：遇到问题优先查看源码，而不是猜测
4. **参与社区**：在 [Halo 论坛](https://bbs.halo.run) 提问和分享
5. **记录笔记**：建立自己的知识库，总结关键点

---

## 🚧 下一步行动

1. 📋 完成环境搭建（参考阶段一）
2. 📝 阅读 `docs/practice-tasks.md` 开始实战任务
3. 🏗️ 深入学习 `docs/architecture-deep-dive.md` 理解架构
4. 🔖 使用 `docs/quick-reference.md` 作为速查手册

祝你学习愉快！🎉
