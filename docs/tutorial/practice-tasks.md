# Halo 实践任务手册

> 15+ 个循序渐进的实战任务,从简单到复杂,帮助你通过动手实践掌握 Halo 开发。

## 📊 任务难度说明

- 🟢 **初级** - 适合刚入门的开发者
- 🟡 **中级** - 需要理解核心概念
- 🔴 **高级** - 需要深入架构知识

---

## 🟢 初级任务（第1-2周）

### 任务 1：修改应用配置并重启服务

**目标**：熟悉配置文件和服务启动流程

**前置知识**：
- 了解 Spring Boot 配置文件格式（YAML）
- 知道如何启动 Java 应用

**实施步骤**：
1. 打开 `application/src/main/resources/application.yaml`
2. 修改服务器端口：
   ```yaml
   server:
     port: 8091  # 改为 8091
   ```
3. 重启后端：
   ```bash
   ./gradlew bootRun
   ```
4. 访问新端口：`http://localhost:8091`

**验证方法**：
- [ ] 浏览器能够访问 `http://localhost:8091`
- [ ] 控制台日志显示 `Tomcat started on port(s): 8091`

**扩展练习**：
- 修改日志级别为 DEBUG，观察更详细的日志
- 配置数据库连接池大小

---

### 任务 2：阅读并理解一个内置 Extension

**目标**：理解 Extension 的结构

**前置知识**：
- Java 基础语法
- 了解注解的作用

**实施步骤**：
1. 打开文件：`api/src/main/java/run/halo/app/core/extension/content/Tag.java`
2. 分析以下内容：
   ```java
   @GVK(group = "content.halo.run",
        version = "v1alpha1",
        kind = "Tag")
   public class Tag extends AbstractExtension {
       @Schema(required = true)
       private TagSpec spec;
   }
   ```

**理解要点**：
- `@GVK` 注解定义了资源类型标识
- `spec` 字段定义了标签的规格（期望状态）
- 继承 `AbstractExtension` 获得元数据管理能力

**验证方法**：
- [ ] 能够解释 GVK 的含义
- [ ] 能够列出 Tag 有哪些字段
- [ ] 理解 `displayName` 和 `slug` 的区别

**扩展练习**：
- 对比 `Post.java` 和 `Tag.java` 的异同
- 查看 `Comment.java`，理解评论的设计

---

### 任务 3：使用前端 Console 创建内容

**目标**：熟悉 Console 的基本操作

**前置知识**：
- 无特殊要求

**实施步骤**：
1. 启动 Console：
   ```bash
   cd ui && pnpm run dev:console
   ```
2. 访问：`http://localhost:5173`
3. 登录后台（默认用户名：admin）
4. 创建以下内容：
   - 创建 3 个标签（Tag）
   - 创建 5 篇文章（Post），分别关联不同标签
   - 创建 2 个分类（Category）

**验证方法**：
- [ ] 能够在前台看到创建的内容
- [ ] 理解标签和分类的区别
- [ ] 知道如何发布和取消发布文章

**扩展练习**：
- 尝试使用 Markdown 编辑器
- 上传图片并插入到文章中

---

### 任务 4：使用 API 客户端查询数据

**目标**：理解前后端如何通过 API 通信

**前置知识**：
- JavaScript/TypeScript 基础
- 了解异步编程（Promise）

**实施步骤**：
1. 在浏览器控制台打开：`http://localhost:5173`
2. 打开开发者工具 → Console
3. 执行以下代码：
   ```javascript
   // 查询所有标签
   const { data } = await apiClient.tag.list();
   console.table(data.items.map(tag => ({
     name: tag.metadata.name,
     displayName: tag.spec.displayName
   })));
   ```

**验证方法**：
- [ ] 控制台输出了标签列表
- [ ] 理解 `apiClient` 是如何注入的
- [ ] 知道 API 返回的数据结构

**扩展练习**：
- 查询所有文章：`apiClient.post.list()`
- 查看网络请求，观察实际的 API 调用

---

### 任务 5：修改前端页面样式

**目标**：熟悉 Vue 组件和 Tailwind CSS

**前置知识**：
- HTML/CSS 基础
- 了解 Vue 单文件组件

**实施步骤**：
1. 打开文件：`ui/console-src/modules/dashboard/Dashboard.vue`
2. 修改欢迎文案：
   ```vue
   <template>
     <div class="p-4">
       <h1 class="text-3xl font-bold text-blue-600">
         欢迎使用我的 Halo 博客！
       </h1>
     </div>
   </template>
   ```
3. 保存后自动热更新

**验证方法**：
- [ ] 首页显示修改后的文案
- [ ] 文字颜色为蓝色且加粗
- [ ] 理解 Tailwind 的 class 命名规则

**扩展练习**：
- 添加一个按钮组件
- 使用 Flexbox 布局

---

## 🟡 中级任务（第3-4周）

### 任务 6：创建自定义 Extension

**目标**：掌握 Extension 的定义和注册

**前置知识**：
- 理解 Extension 的概念
- 熟悉 Java 注解

**实施步骤**：
1. 在 `api/src/main/java/run/halo/app/core/extension/` 创建文件：
   ```java
   package run.halo.app.core.extension;

   import lombok.Data;
   import lombok.EqualsAndHashCode;
   import run.halo.app.extension.AbstractExtension;
   import run.halo.app.extension.GVK;

   @Data
   @EqualsAndHashCode(callSuper = true)
   @GVK(group = "core.halo.run",
        version = "v1alpha1",
        kind = "BookMark")
   public class BookMark extends AbstractExtension {

       private BookMarkSpec spec;

       @Data
       public static class BookMarkSpec {
           private String url;
           private String title;
           private String description;
       }
   }
   ```

2. 创建 YAML 定义文件：`api/src/main/resources/extensions/bookmark.yaml`
   ```yaml
   apiVersion: core.halo.run/v1alpha1
   kind: BookMark
   metadata:
     name: my-first-bookmark
   spec:
     url: "https://www.halo.run"
     title: "Halo 官网"
     description: "强大易用的开源建站工具"
   ```

3. 重新构建并启动：
   ```bash
   ./gradlew clean build -x check
   ./gradlew bootRun
   ```

**验证方法**：
- [ ] 应用启动无报错
- [ ] 在日志中看到 Extension 被注册
- [ ] 使用 Extension Client 能查询到数据

**扩展练习**：
- 添加 `status` 字段记录点击次数
- 为书签添加标签分类

---

### 任务 7：开发后端 REST API

**目标**：创建一个完整的 CRUD API

**前置知识**：
- Spring WebFlux 基础
- 响应式编程（Reactor）

**实施步骤**：
1. 创建 Endpoint：`application/src/main/java/run/halo/app/core/endpoint/BookMarkEndpoint.java`
   ```java
   @RestController
   @RequestMapping("/apis/api.console.halo.run/v1alpha1/bookmarks")
   @RequiredArgsConstructor
   public class BookMarkEndpoint {

       private final ReactiveExtensionClient client;

       @GetMapping
       public Flux<BookMark> listBookmarks() {
           return client.list(BookMark.class, null,
               Comparator.comparing(bm ->
                   bm.getMetadata().getCreationTimestamp()));
       }

       @PostMapping
       public Mono<BookMark> createBookmark(@RequestBody BookMark bookmark) {
           return client.create(bookmark);
       }

       @DeleteMapping("/{name}")
       public Mono<BookMark> deleteBookmark(@PathVariable String name) {
           return client.fetch(BookMark.class, name)
               .flatMap(client::delete);
       }
   }
   ```

2. 生成 OpenAPI 文档：
   ```bash
   ./gradlew generateOpenApiDocs
   ```

3. 前端生成客户端：
   ```bash
   cd ui && pnpm run api-client:gen
   ```

**验证方法**：
- [ ] 使用 Postman 或 curl 测试 API
- [ ] OpenAPI 文档中包含书签 API
- [ ] 前端能够调用生成的客户端

**扩展练习**：
- 添加搜索功能（按标题模糊查询）
- 实现分页查询

---

### 任务 8：开发前端列表页面

**目标**：创建一个完整的 Vue 页面

**前置知识**：
- Vue 3 Composition API
- TypeScript 基础

**实施步骤**：
1. 创建组件：`ui/console-src/modules/contents/BookMarkList.vue`
   ```vue
   <script setup lang="ts">
   import { ref, onMounted } from 'vue';
   import { apiClient } from '@/utils/api-client';
   import type { BookMark } from '@halo-dev/api-client';

   const bookmarks = ref<BookMark[]>([]);
   const loading = ref(false);

   async function fetchBookmarks() {
     loading.value = true;
     try {
       const { data } = await apiClient.bookmark.listBookmarks();
       bookmarks.value = data;
     } finally {
       loading.value = false;
     }
   }

   async function handleDelete(name: string) {
     if (confirm('确认删除？')) {
       await apiClient.bookmark.deleteBookmark({ name });
       await fetchBookmarks();
     }
   }

   onMounted(fetchBookmarks);
   </script>

   <template>
     <div class="p-4">
       <h1 class="text-2xl font-bold mb-4">我的书签</h1>

       <div v-if="loading">加载中...</div>

       <div v-else class="space-y-2">
         <div
           v-for="bookmark in bookmarks"
           :key="bookmark.metadata.name"
           class="p-4 border rounded hover:bg-gray-50"
         >
           <h3 class="font-semibold">{{ bookmark.spec.title }}</h3>
           <a :href="bookmark.spec.url" target="_blank" class="text-blue-600">
             {{ bookmark.spec.url }}
           </a>
           <p class="text-gray-600">{{ bookmark.spec.description }}</p>

           <button
             @click="handleDelete(bookmark.metadata.name)"
             class="mt-2 px-3 py-1 bg-red-500 text-white rounded"
           >
             删除
           </button>
         </div>
       </div>
     </div>
   </template>
   ```

2. 添加路由：`ui/console-src/router/routes.config.ts`
   ```typescript
   {
     path: '/bookmarks',
     name: 'BookMarkList',
     component: () => import('@/modules/contents/BookMarkList.vue')
   }
   ```

**验证方法**：
- [ ] 访问 `/bookmarks` 能看到列表
- [ ] 点击删除按钮能成功删除
- [ ] 页面样式美观且响应式

**扩展练习**：
- 添加搜索框实现筛选
- 实现无限滚动加载

---

### 任务 9：实现表单创建功能

**目标**：使用 FormKit 开发表单

**前置知识**：
- FormKit 表单库
- 表单验证

**实施步骤**：
1. 创建组件：`ui/console-src/modules/contents/BookMarkEditor.vue`
   ```vue
   <script setup lang="ts">
   import { ref } from 'vue';
   import { FormKit } from '@formkit/vue';
   import { apiClient } from '@/utils/api-client';
   import { useRouter } from 'vue-router';

   const router = useRouter();
   const formData = ref({
     url: '',
     title: '',
     description: ''
   });

   async function handleSubmit() {
     const bookmark = {
       apiVersion: 'core.halo.run/v1alpha1',
       kind: 'BookMark',
       metadata: {
         name: `bookmark-${Date.now()}`,
         generateName: 'bookmark-'
       },
       spec: formData.value
     };

     await apiClient.bookmark.createBookmark({ body: bookmark });
     router.push({ name: 'BookMarkList' });
   }
   </script>

   <template>
     <div class="p-4">
       <h1 class="text-2xl font-bold mb-4">添加书签</h1>

       <FormKit
         type="form"
         @submit="handleSubmit"
       >
         <FormKit
           type="url"
           name="url"
           label="网址"
           validation="required|url"
           v-model="formData.url"
         />

         <FormKit
           type="text"
           name="title"
           label="标题"
           validation="required"
           v-model="formData.title"
         />

         <FormKit
           type="textarea"
           name="description"
           label="描述"
           v-model="formData.description"
         />
       </FormKit>
     </div>
   </template>
   ```

**验证方法**：
- [ ] 表单验证正常工作
- [ ] 提交后能在列表看到新书签
- [ ] 必填项未填时无法提交

**扩展练习**：
- 添加 URL 可用性检测
- 自动提取网页标题和描述

---

### 任务 10：集成第三方库

**目标**：在项目中使用 npm 包

**前置知识**：
- npm/pnpm 包管理
- TypeScript 类型定义

**实施步骤**：
1. 安装 QR 码生成库：
   ```bash
   cd ui
   pnpm add qrcode
   pnpm add -D @types/qrcode
   ```

2. 创建 QR 码组件：
   ```vue
   <script setup lang="ts">
   import { ref, watch } from 'vue';
   import QRCode from 'qrcode';

   const props = defineProps<{
     url: string;
   }>();

   const qrDataUrl = ref('');

   watch(() => props.url, async (newUrl) => {
     if (newUrl) {
       qrDataUrl.value = await QRCode.toDataURL(newUrl);
     }
   }, { immediate: true });
   </script>

   <template>
     <img :src="qrDataUrl" alt="QR Code" class="w-32 h-32" />
   </template>
   ```

3. 在书签列表中使用：
   ```vue
   <QRCodeGenerator :url="bookmark.spec.url" />
   ```

**验证方法**：
- [ ] 每个书签旁显示二维码
- [ ] 扫描二维码能跳转到正确URL
- [ ] 类型检查通过

---

## 🔴 高级任务（第5周及以后）

### 任务 11：开发插件

**目标**：创建一个独立的 Halo 插件

**前置知识**：
- 理解插件系统架构
- 熟悉扩展点机制

**实施步骤**：
1. 克隆插件模板：
   ```bash
   git clone https://github.com/halo-sigs/plugin-starter.git bookmark-plugin
   cd bookmark-plugin
   ```

2. 修改 `plugin.yaml`：
   ```yaml
   apiVersion: plugin.halo.run/v1alpha1
   kind: Plugin
   metadata:
     name: bookmark-plugin
   spec:
     enabled: true
     displayName: "书签管理插件"
     version: "1.0.0"
     author:
       name: "Your Name"
     description: "管理网页书签的 Halo 插件"
   ```

3. 实现扩展点：
   ```java
   @Component
   public class BookmarkWidget implements WidgetExtension {
       @Override
       public Mono<String> render(Map<String, Object> context) {
           return Mono.just("<div>我的书签小部件</div>");
       }
   }
   ```

4. 构建并安装：
   ```bash
   ./gradlew build
   # 将 build/libs/*.jar 上传到 Halo 插件页面
   ```

**验证方法**：
- [ ] 插件能成功安装
- [ ] 插件列表中显示插件信息
- [ ] 启用插件后功能正常

**扩展练习**：
- 为插件添加配置页面
- 实现插件间通信

---

### 任务 12：性能优化

**目标**：优化查询性能

**前置知识**：
- 响应式编程优化
- 缓存策略

**实施步骤**：
1. 为书签添加索引：
   ```java
   @Component
   public class BookMarkIndexer implements IndexerFactory<BookMark> {
       @Override
       public Indexer<BookMark> create() {
           return new Indexer<>(
               IndexSpec.of(
                   IndexAttributeFactory.simpleAttribute(
                       BookMark.class,
                       bm -> bm.getSpec().getTitle()
                   ),
                   IndexAttributeFactory.simpleAttribute(
                       BookMark.class,
                       bm -> bm.getSpec().getUrl()
                   )
               )
           );
       }
   }
   ```

2. 使用索引查询：
   ```java
   public Flux<BookMark> searchByTitle(String keyword) {
       return client.list(
           BookMark.class,
           bm -> bm.getSpec().getTitle().contains(keyword),
           null
       );
   }
   ```

3. 添加缓存：
   ```java
   @Cacheable(value = "bookmarks", key = "#name")
   public Mono<BookMark> getBookmark(String name) {
       return client.fetch(BookMark.class, name);
   }
   ```

**验证方法**：
- [ ] 查询速度明显提升
- [ ] 缓存命中率高于 80%
- [ ] 内存占用合理

---

### 任务 13：实现权限控制

**目标**：为书签功能添加权限管理

**前置知识**：
- Spring Security
- RBAC 权限模型

**实施步骤**：
1. 定义权限规则：
   ```java
   @PreAuthorize("hasRole('ADMIN') or hasPermission(#bookmark, 'write')")
   @DeleteMapping("/{name}")
   public Mono<BookMark> deleteBookmark(@PathVariable String name) {
       // ...
   }
   ```

2. 创建角色定义：
   ```yaml
   apiVersion: v1alpha1
   kind: Role
   metadata:
     name: bookmark-manager
   rules:
     - apiGroups: ["core.halo.run"]
       resources: ["bookmarks"]
       verbs: ["*"]
   ```

**验证方法**：
- [ ] 非管理员无法删除书签
- [ ] 权限检查在前后端都生效
- [ ] 审计日志记录操作

---

### 任务 14：编写单元测试

**目标**：为核心功能编写测试

**前置知识**：
- JUnit 5
- Reactor Test

**实施步骤**：
1. 后端测试：
   ```java
   @SpringBootTest
   class BookMarkServiceTest {
       @Autowired
       private BookMarkService service;

       @Test
       void shouldCreateBookmark() {
           BookMark bookmark = new BookMark();
           // 设置数据...

           StepVerifier.create(service.create(bookmark))
               .assertNext(created -> {
                   assertNotNull(created.getMetadata().getName());
                   assertEquals("Halo", created.getSpec().getTitle());
               })
               .verifyComplete();
       }
   }
   ```

2. 前端测试：
   ```typescript
   import { describe, it, expect, vi } from 'vitest';
   import { mount } from '@vue/test-utils';
   import BookMarkList from '@/modules/contents/BookMarkList.vue';

   describe('BookMarkList', () => {
     it('renders bookmarks correctly', async () => {
       const mockApi = vi.fn().mockResolvedValue({
         data: [
           { metadata: { name: 'bm-1' }, spec: { title: 'Halo' } }
         ]
       });

       const wrapper = mount(BookMarkList, {
         global: {
           mocks: {
             apiClient: { bookmark: { listBookmarks: mockApi } }
           }
         }
       });

       await wrapper.vm.$nextTick();
       expect(wrapper.text()).toContain('Halo');
     });
   });
   ```

**验证方法**：
- [ ] 测试覆盖率 > 80%
- [ ] 所有测试通过
- [ ] CI/CD 集成测试

---

### 任务 15：部署到生产环境

**目标**：将应用部署到服务器

**前置知识**：
- Docker 基础
- Nginx 配置

**实施步骤**：
1. 构建 Docker 镜像：
   ```bash
   ./gradlew clean build -x check
   docker build -t my-halo:latest .
   ```

2. 使用 Docker Compose 部署：
   ```yaml
   version: '3'
   services:
     halo:
       image: my-halo:latest
       ports:
         - "8090:8090"
       volumes:
         - ./data:/root/.halo2
       environment:
         - SPRING_PROFILES_ACTIVE=prod
   ```

3. 配置 Nginx 反向代理：
   ```nginx
   server {
     listen 80;
     server_name blog.example.com;

     location / {
       proxy_pass http://localhost:8090;
       proxy_set_header Host $host;
     }
   }
   ```

**验证方法**：
- [ ] 应用可通过域名访问
- [ ] HTTPS 证书配置成功
- [ ] 性能监控正常

---

## 📝 学习记录模板

为每个任务填写以下内容：

```markdown
## 任务 X：[任务名称]

### 完成日期
- 开始：YYYY-MM-DD
- 完成：YYYY-MM-DD

### 遇到的问题
1. 问题描述
   - 解决方案

### 关键收获
- 学到了什么
- 有什么新的理解

### 代码仓库
- 提交记录：[commit hash]
- 分支名称：feature/task-X
```

---

## 🎯 下一步建议

1. **按顺序完成任务**：不要跳过基础任务
2. **记录学习笔记**：建立自己的知识库
3. **参与开源贡献**：完成任务后可以为 Halo 提 PR
4. **加入社区交流**：在 [Halo 论坛](https://bbs.halo.run) 分享经验

祝你实践愉快！💪
