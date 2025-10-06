# Halo 快速参考手册

> 常用命令、API 模式、调试技巧速查表，提升开发效率。

## 📋 目录

- [常用命令](#常用命令)
- [API 开发速查](#api-开发速查)
- [Extension 操作](#extension-操作)
- [前端开发](#前端开发)
- [调试技巧](#调试技巧)
- [问题排查](#问题排查)

---

## ⚡ 常用命令

### 后端命令

```bash
# 完整构建（包括前端）
./gradlew build

# 仅构建后端，跳过检查和测试
./gradlew build -x check -x test

# 快速启动后端
./gradlew bootRun

# 运行单个测试
./gradlew test --tests "PostServiceTest"

# 运行测试并生成覆盖率报告
./gradlew test jacocoTestReport

# 生成 OpenAPI 文档
./gradlew generateOpenApiDocs

# 检查代码风格
./gradlew checkstyleMain

# 下载预设插件
./gradlew downloadPluginPresets

# 构建 Docker 镜像
./gradlew bootBuildImage

# 发布到 Docker Hub
./gradlew publishToDockerHub

# 清理构建产物
./gradlew clean
```

### 前端命令

```bash
# 安装依赖
cd ui && pnpm install

# 同时启动 Console 和 User Center
pnpm run dev

# 仅启动 Console
pnpm run dev:console

# 仅启动 User Center
pnpm run dev:uc

# 构建生产版本
pnpm run build

# 仅构建 Console
pnpm run build:console

# 仅构建 User Center
pnpm run build:uc

# 构建所有 packages
pnpm run build:packages

# 类型检查
pnpm run typecheck

# 代码检查
pnpm run lint

# 自动修复 ESLint 错误
pnpm run lint --fix

# 代码格式化
pnpm run prettier

# 运行单元测试
pnpm run test:unit

# 测试覆盖率
pnpm run test:unit:coverage

# 生成 API 客户端
pnpm run api-client:gen
```

### Git 命令

```bash
# 克隆项目
git clone https://github.com/halo-dev/halo.git
cd halo

# 初始化子模块
git submodule init
git submodule update

# 创建功能分支
git checkout -b feature/my-feature

# Cherry-pick PR 到其他分支
GITHUB_USER=yourname hack/cherry_pick_pull.sh upstream/release-2.x 123
```

---

## 🔌 API 开发速查

### REST Endpoint 模板

#### 基础 CRUD API

```java
@RestController
@RequestMapping("/apis/api.console.halo.run/v1alpha1/{resource}")
@RequiredArgsConstructor
public class ResourceEndpoint {

    private final ReactiveExtensionClient client;

    // 列表查询
    @GetMapping
    public Flux<ResourceVo> list(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size
    ) {
        return client.list(Resource.class, null, null)
            .skip(page * size)
            .take(size)
            .map(this::toVo);
    }

    // 单个查询
    @GetMapping("/{name}")
    public Mono<ResourceVo> get(@PathVariable String name) {
        return client.fetch(Resource.class, name)
            .map(this::toVo);
    }

    // 创建
    @PostMapping
    public Mono<ResourceVo> create(@RequestBody Resource resource) {
        return client.create(resource)
            .map(this::toVo);
    }

    // 更新
    @PutMapping("/{name}")
    public Mono<ResourceVo> update(
        @PathVariable String name,
        @RequestBody Resource resource
    ) {
        return client.fetch(Resource.class, name)
            .flatMap(old -> {
                resource.getMetadata().setVersion(old.getMetadata().getVersion());
                return client.update(resource);
            })
            .map(this::toVo);
    }

    // 删除
    @DeleteMapping("/{name}")
    public Mono<Void> delete(@PathVariable String name) {
        return client.fetch(Resource.class, name)
            .flatMap(client::delete)
            .then();
    }
}
```

#### 带权限控制的 API

```java
@PreAuthorize("hasRole('ADMIN')")
@DeleteMapping("/{name}")
public Mono<Void> delete(@PathVariable String name) {
    return client.fetch(Resource.class, name)
        .flatMap(client::delete)
        .then();
}

@PreAuthorize("hasAuthority('post:publish')")
@PostMapping("/{name}/publish")
public Mono<PostVo> publish(@PathVariable String name) {
    // 发布逻辑
}
```

### OpenAPI 注解

```java
@Tag(name = "ResourceV1alpha1Api", description = "资源管理 API")
@RestController
public class ResourceEndpoint {

    @Operation(
        summary = "获取资源列表",
        description = "分页获取资源列表"
    )
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "成功"),
        @ApiResponse(responseCode = "403", description = "无权限")
    })
    @GetMapping
    public Flux<ResourceVo> list(
        @Parameter(description = "页码，从 0 开始") @RequestParam int page,
        @Parameter(description = "每页大小") @RequestParam int size
    ) {
        // ...
    }
}
```

---

## 🧩 Extension 操作

### Extension 定义

```java
@Data
@EqualsAndHashCode(callSuper = true)
@GVK(
    group = "your.domain.run",
    version = "v1alpha1",
    kind = "YourResource"
)
public class YourResource extends AbstractExtension {

    @Schema(required = true)
    private YourResourceSpec spec;

    private YourResourceStatus status;

    @Data
    public static class YourResourceSpec {
        private String field1;
        private List<String> field2;
    }

    @Data
    public static class YourResourceStatus {
        private String phase;
        private List<Condition> conditions;
    }
}
```

### Extension Client 操作

#### 创建

```java
YourResource resource = new YourResource();
resource.setMetadata(new Metadata());
resource.getMetadata().setName("resource-001");
resource.setSpec(new YourResourceSpec());
resource.getSpec().setField1("value1");

client.create(resource)
    .subscribe(created -> {
        System.out.println("Created: " + created.getMetadata().getName());
    });
```

#### 查询

```java
// 查询单个
client.fetch(YourResource.class, "resource-001")
    .subscribe(resource -> {
        System.out.println(resource.getSpec().getField1());
    });

// 列表查询（带过滤和排序）
client.list(
    YourResource.class,
    resource -> resource.getSpec().getField1().equals("value1"),
    Comparator.comparing(r -> r.getMetadata().getCreationTimestamp())
)
.subscribe(resource -> {
    System.out.println(resource.getMetadata().getName());
});
```

#### 更新

```java
client.fetch(YourResource.class, "resource-001")
    .flatMap(resource -> {
        resource.getSpec().setField1("new-value");
        return client.update(resource);
    })
    .subscribe();
```

#### 删除

```java
client.fetch(YourResource.class, "resource-001")
    .flatMap(client::delete)
    .subscribe();
```

#### Watch（监听变化）

```java
client.watch(YourResource.class)
    .subscribe(event -> {
        System.out.println("Event: " + event.getType());
        System.out.println("Resource: " + event.getExtension().getMetadata().getName());
    });
```

### 索引定义

```java
@Component
public class YourResourceIndexer implements IndexerFactory<YourResource> {

    @Override
    public Indexer<YourResource> create() {
        return new Indexer<>(
            IndexSpec.of(
                // 简单索引
                IndexAttributeFactory.simpleAttribute(
                    YourResource.class,
                    resource -> resource.getSpec().getField1()
                ),
                // 多值索引
                IndexAttributeFactory.multiValueAttribute(
                    YourResource.class,
                    resource -> Set.copyOf(resource.getSpec().getField2())
                ),
                // 排序索引
                IndexAttributeFactory.simpleAttribute(
                    YourResource.class,
                    resource -> resource.getMetadata().getCreationTimestamp(),
                    IndexAttributeFactory.DESCENDING_ORDER
                )
            )
        );
    }
}
```

---

## 🎨 前端开发

### Vue 组件模板

#### 列表组件

```vue
<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { apiClient } from '@/utils/api-client';
import type { YourResource } from '@halo-dev/api-client';

const items = ref<YourResource[]>([]);
const loading = ref(false);

async function fetchItems() {
  loading.value = true;
  try {
    const { data } = await apiClient.yourResource.list();
    items.value = data.items;
  } finally {
    loading.value = false;
  }
}

async function handleDelete(name: string) {
  if (confirm('确认删除？')) {
    await apiClient.yourResource.delete({ name });
    await fetchItems();
  }
}

onMounted(fetchItems);
</script>

<template>
  <div>
    <div v-if="loading">加载中...</div>
    <div v-else>
      <div v-for="item in items" :key="item.metadata.name">
        {{ item.spec.field1 }}
        <button @click="handleDelete(item.metadata.name)">删除</button>
      </div>
    </div>
  </div>
</template>
```

#### 表单组件

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { FormKit } from '@formkit/vue';
import { apiClient } from '@/utils/api-client';
import { useRouter } from 'vue-router';

const router = useRouter();
const formData = ref({
  field1: '',
  field2: []
});

async function handleSubmit() {
  const resource = {
    apiVersion: 'your.domain.run/v1alpha1',
    kind: 'YourResource',
    metadata: {
      name: `resource-${Date.now()}`
    },
    spec: formData.value
  };

  await apiClient.yourResource.create({ body: resource });
  router.push({ name: 'YourResourceList' });
}
</script>

<template>
  <FormKit type="form" @submit="handleSubmit">
    <FormKit
      type="text"
      name="field1"
      label="字段 1"
      validation="required"
      v-model="formData.field1"
    />

    <FormKit
      type="checkbox"
      name="field2"
      label="字段 2"
      :options="['选项1', '选项2']"
      v-model="formData.field2"
    />
  </FormKit>
</template>
```

### Pinia Store

```typescript
// stores/your-resource-store.ts
import { defineStore } from 'pinia';
import { ref } from 'vue';
import { apiClient } from '@/utils/api-client';
import type { YourResource } from '@halo-dev/api-client';

export const useYourResourceStore = defineStore('yourResource', () => {
  const items = ref<YourResource[]>([]);
  const loading = ref(false);

  async function fetchAll() {
    loading.value = true;
    try {
      const { data } = await apiClient.yourResource.list();
      items.value = data.items;
    } finally {
      loading.value = false;
    }
  }

  async function create(resource: YourResource) {
    const { data } = await apiClient.yourResource.create({ body: resource });
    items.value.push(data);
  }

  return { items, loading, fetchAll, create };
});
```

---

## 🐛 调试技巧

### 后端调试

#### 启用 DEBUG 日志

**application.yaml**:
```yaml
logging:
  level:
    run.halo.app: DEBUG
    org.springframework.web: DEBUG
```

**临时启动参数**:
```bash
./gradlew bootRun --args='--logging.level.run.halo.app=DEBUG'
```

#### 远程调试

```bash
# 启动时添加 debug 参数
./gradlew bootRun --debug-jvm

# IDEA 配置 Remote JVM Debug
# Host: localhost
# Port: 5005
```

#### 查看 Extension 存储

```bash
# 查看所有 Extension 文件
find ~/.halo2/extensions -name "*.json"

# 查看特定 Extension
cat ~/.halo2/extensions/content.halo.run/v1alpha1/Post/post-001.json | jq
```

### 前端调试

#### Vue DevTools

```bash
# 安装 Vue DevTools 浏览器扩展
# Chrome: https://chrome.google.com/webstore
# Firefox: https://addons.mozilla.org

# 或使用独立应用
pnpm install -g @vue/devtools
vue-devtools
```

#### 调试 API 调用

```typescript
// 在浏览器控制台
console.log(apiClient);

// 查看所有可用 API
Object.keys(apiClient);

// 调用 API
await apiClient.post.list();
```

#### 启用 Vue 性能追踪

```typescript
// main.ts
import { createApp } from 'vue';

const app = createApp(App);
app.config.performance = true; // 启用性能追踪
```

---

## 🔍 问题排查

### 常见问题速查

#### 1. 后端启动失败

**问题**：`Failed to start application`

**排查步骤**：
```bash
# 检查端口占用
lsof -i :8090
netstat -tuln | grep 8090

# 查看详细错误日志
./gradlew bootRun --info

# 检查 Java 版本
java -version  # 需要 Java 21

# 清理并重新构建
./gradlew clean build -x check
```

#### 2. 前端构建错误

**问题**：`Module not found`

**排查步骤**：
```bash
# 删除 node_modules 和锁文件
rm -rf ui/node_modules ui/pnpm-lock.yaml

# 重新安装
cd ui && pnpm install

# 清理缓存
pnpm store prune
```

**问题**：类型错误

```bash
# 重新生成 API 客户端
pnpm run api-client:gen

# 运行类型检查
pnpm run typecheck
```

#### 3. OpenAPI 生成失败

**问题**：`Connection refused: localhost:8091`

**解决方案**：
```bash
# 确保没有其他服务占用 8091 端口
lsof -i :8091

# 手动启动应用到 8091
./gradlew bootRun --args='--server.port=8091 --spring.profiles.active=doc'

# 然后执行生成
./gradlew generateOpenApiDocs
```

#### 4. Extension 查询为空

**问题**：`client.list()` 返回空列表

**排查步骤**：
```java
// 检查 Extension 是否注册
schemeManager.schemes().forEach(gvk ->
    System.out.println(gvk)
);

// 检查文件是否存在
Path extensionPath = workDir.resolve("extensions")
    .resolve(gvk.group())
    .resolve(gvk.version())
    .resolve(gvk.kind());
Files.list(extensionPath).forEach(System.out::println);

// 检查索引
indexer.readIndexRecords().forEach(System.out::println);
```

#### 5. 权限错误

**问题**：`Access denied`

**排查步骤**：
```java
// 检查当前用户角色
ReactiveSecurityContextHolder.getContext()
    .map(SecurityContext::getAuthentication)
    .doOnNext(auth -> {
        System.out.println("User: " + auth.getName());
        System.out.println("Authorities: " + auth.getAuthorities());
    })
    .subscribe();

// 检查角色绑定
client.list(RoleBinding.class, null, null)
    .filter(rb -> rb.getSubjects().stream()
        .anyMatch(s -> s.getName().equals(username)))
    .subscribe(rb -> System.out.println(rb));
```

---

## 📊 性能优化检查清单

### 后端优化

- [ ] 使用索引进行查询而非全量遍历
- [ ] 避免在响应式链中使用 `block()`
- [ ] 合理使用 `@Cacheable` 缓存热点数据
- [ ] 批量操作使用 `Flux.buffer()` 而非逐个处理
- [ ] 使用 `StepVerifier` 测试响应式代码

### 前端优化

- [ ] 使用路由懒加载：`component: () => import('./Component.vue')`
- [ ] 大列表使用虚拟滚动
- [ ] 图片使用懒加载和 WebP 格式
- [ ] 使用 `computed` 而非 `methods` 计算值
- [ ] 合理使用 `v-show` 和 `v-if`

---

## 🛠️ 工具推荐

### 开发工具

- **IDE**: IntelliJ IDEA Ultimate（后端）+ VS Code（前端）
- **API 测试**: Postman / Insomnia
- **数据库**: DBeaver（查看 H2 数据库）
- **Git 客户端**: GitKraken / SourceTree

### Chrome 扩展

- Vue.js DevTools
- React Developer Tools（如果有 React 组件）
- Redux DevTools（状态调试）
- JSON Formatter
- Postman Interceptor

### 命令行工具

```bash
# jq - JSON 处理
brew install jq
cat data.json | jq '.items[] | select(.spec.published == true)'

# httpie - 友好的 HTTP 客户端
brew install httpie
http GET localhost:8090/apis/api.halo.run/v1alpha1/posts

# watchman - 文件监听（用于热更新）
brew install watchman
```

---

## 📝 快捷代码片段

### IDEA Live Templates

**Extension 定义** (`ext`):
```java
@Data
@EqualsAndHashCode(callSuper = true)
@GVK(group = "$GROUP$", version = "$VERSION$", kind = "$KIND$")
public class $NAME$ extends AbstractExtension {
    private $NAME$Spec spec;

    @Data
    public static class $NAME$Spec {
        $END$
    }
}
```

**Endpoint 定义** (`endpoint`):
```java
@RestController
@RequestMapping("/apis/api.console.halo.run/v1alpha1/$PATH$")
@RequiredArgsConstructor
public class $NAME$Endpoint {
    private final ReactiveExtensionClient client;

    @GetMapping
    public Flux<$TYPE$> list() {
        return client.list($TYPE$.class, null, null);
    }
    $END$
}
```

### VS Code Snippets

**Vue 组件** (`vuecomp`):
```vue
{
  "Vue Component": {
    "prefix": "vuecomp",
    "body": [
      "<script setup lang=\"ts\">",
      "import { ref } from 'vue';",
      "",
      "$1",
      "</script>",
      "",
      "<template>",
      "  <div>$2</div>",
      "</template>",
      "",
      "<style scoped>",
      "$3",
      "</style>"
    ]
  }
}
```

---

## 🔗 有用的链接

### 官方资源
- [Halo 官网](https://www.halo.run)
- [官方文档](https://docs.halo.run)
- [插件市场](https://www.halo.run/store/apps)
- [社区论坛](https://bbs.halo.run)
- [GitHub 仓库](https://github.com/halo-dev/halo)

### 技术文档
- [Spring WebFlux 文档](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Vue 3 文档](https://cn.vuejs.org)
- [Reactor 参考](https://projectreactor.io/docs/core/release/reference/)
- [FormKit 文档](https://formkit.com)
- [TailwindCSS 文档](https://tailwindcss.com)

---

这份快速参考手册旨在提高你的开发效率，建议收藏并经常查阅！💪
