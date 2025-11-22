# WordPress Blog 集成开发文档

## 目录
1. [可行性分析](#可行性分析)
2. [当前架构分析](#当前架构分析)
3. [WordPress 集成方案](#wordpress-集成方案)
4. [技术实施步骤](#技术实施步骤)
5. [数据迁移方案](#数据迁移方案)
6. [潜在问题与解决方案](#潜在问题与解决方案)
7. [成本收益分析](#成本收益分析)

---

## 可行性分析

### ✅ 可行性结论
**将 Blog 系统迁移到 WordPress 是技术上可行的**，推荐使用 **Headless WordPress** 方案。

### 推荐方案
采用 **Headless WordPress + Next.js** 架构：
- WordPress 作为内容管理后端（仅 Blog 部分）
- Next.js 前端保持不变
- 通过 WordPress REST API 或 WPGraphQL 获取数据
- 其他功能（Directory、Auth 等）继续使用 Sanity CMS

---

## 当前架构分析

### 1. 当前 Blog 数据模型（Sanity CMS）

#### BlogPost Schema
```typescript
{
  _id: string
  _createdAt: datetime
  title: string              // 文章标题
  slug: slug                 // URL slug
  excerpt: text              // 摘要
  featured: boolean          // 是否精选
  categories: reference[]    // 分类（多对多）
  author: reference          // 作者（关联 user）
  body: blockContent         // 文章内容（富文本）
  image: image               // 特色图片
  relatedPosts: reference[]  // 相关文章
  publishDate: datetime      // 发布日期
}
```

#### BlogCategory Schema
```typescript
{
  name: string          // 分类名称
  slug: slug            // URL slug
  description: text     // 描述
  priority: number      // 排序优先级
}
```

### 2. 当前实现的关键功能

- ✅ 博客文章列表（带分页）
- ✅ 博客文章详情页
- ✅ 分类筛选
- ✅ 作者信息展示
- ✅ 相关文章推荐
- ✅ 目录（Table of Contents）
- ✅ SEO 优化（Metadata、OG Image）
- ✅ 图片优化（模糊占位符、响应式）
- ✅ Markdown/MDX 渲染
- ✅ 富文本编辑（Block Content）

### 3. 当前技术栈

- **CMS**: Sanity CMS
- **前端**: Next.js 14 App Router
- **查询语言**: GROQ
- **渲染**: Server Components + MDX
- **图片**: Next Image + Sanity Image URL

---

## WordPress 集成方案

### 方案对比

| 方案 | 优势 | 劣势 | 推荐度 |
|------|------|------|--------|
| **Headless WordPress + WPGraphQL** | ✅ 强大的 GraphQL API<br>✅ 灵活的查询<br>✅ 类型安全<br>✅ 减少请求次数 | ⚠️ 需要安装插件<br>⚠️ 学习成本 | ⭐⭐⭐⭐⭐ |
| **Headless WordPress + REST API** | ✅ 原生支持<br>✅ 无需插件<br>✅ 文档完善 | ⚠️ 查询灵活性差<br>⚠️ 多个请求 | ⭐⭐⭐⭐ |
| **完全迁移到 WordPress** | ✅ 统一管理 | ❌ 失去 Next.js 优势<br>❌ 需要重写所有页面<br>❌ 影响其他功能 | ⭐⭐ |

### 推荐：Headless WordPress + WPGraphQL

```
┌─────────────────────────────────────────────────┐
│              Next.js Frontend                    │
│  ┌────────────┐  ┌─────────────┐                │
│  │ Blog Pages │  │ Directory   │                │
│  │ (WordPress)│  │ (Sanity CMS)│                │
│  └─────┬──────┘  └──────┬──────┘                │
└────────┼─────────────────┼───────────────────────┘
         │                 │
    ┌────▼─────┐     ┌─────▼──────┐
    │WordPress │     │ Sanity CMS │
    │ REST API │     │   (GROQ)   │
    │WPGraphQL │     └────────────┘
    └──────────┘
```

---

## 技术实施步骤

### 阶段 1: WordPress 环境搭建

#### 1.1 安装 WordPress
```bash
# 使用 Docker 快速搭建（推荐）
docker-compose up -d
```

**docker-compose.yml**
```yaml
version: '3.8'

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db_data:/var/lib/mysql

volumes:
  wordpress_data:
  db_data:
```

#### 1.2 安装必需插件
```
1. WPGraphQL (推荐)
   - https://wordpress.org/plugins/wpgraphql/

2. WPGraphQL for Advanced Custom Fields (如需自定义字段)
   - https://wordpress.org/plugins/wpgraphql-acf/

3. Classic Editor (可选，如果喜欢经典编辑器)
   - https://wordpress.org/plugins/classic-editor/
```

### 阶段 2: Next.js 项目集成

#### 2.1 安装依赖
```bash
# 如果使用 WPGraphQL
pnpm add graphql graphql-request

# 如果使用 REST API
pnpm add axios
# (或使用内置的 fetch)
```

#### 2.2 配置环境变量
**.env.local**
```env
# WordPress Configuration
NEXT_PUBLIC_WORDPRESS_API_URL=http://localhost:8080/graphql
# 或使用 REST API
# NEXT_PUBLIC_WORDPRESS_API_URL=http://localhost:8080/wp-json/wp/v2

# 保留 Sanity 配置（用于其他功能）
NEXT_PUBLIC_SANITY_PROJECT_ID=your-project-id
NEXT_PUBLIC_SANITY_DATASET=production
```

#### 2.3 创建 WordPress 数据层

**src/lib/wordpress/client.ts**
```typescript
import { GraphQLClient } from 'graphql-request';

const endpoint = process.env.NEXT_PUBLIC_WORDPRESS_API_URL || '';

export const wpClient = new GraphQLClient(endpoint, {
  headers: {
    'Content-Type': 'application/json',
  },
});
```

**src/lib/wordpress/queries.ts**
```typescript
export const GET_POSTS = `
  query GetPosts($first: Int = 10, $after: String) {
    posts(first: $first, after: $after, where: { status: PUBLISH }) {
      pageInfo {
        hasNextPage
        endCursor
        total
      }
      nodes {
        id
        databaseId
        title
        slug
        excerpt
        date
        modified
        featuredImage {
          node {
            sourceUrl
            altText
            mediaDetails {
              width
              height
            }
          }
        }
        author {
          node {
            name
            avatar {
              url
            }
          }
        }
        categories {
          nodes {
            id
            name
            slug
          }
        }
      }
    }
  }
`;

export const GET_POST_BY_SLUG = `
  query GetPostBySlug($slug: ID!) {
    post(id: $slug, idType: SLUG) {
      id
      databaseId
      title
      content
      excerpt
      date
      modified
      slug
      featuredImage {
        node {
          sourceUrl
          altText
          mediaDetails {
            width
            height
          }
        }
      }
      author {
        node {
          name
          avatar {
            url
          }
          description
        }
      }
      categories {
        nodes {
          id
          name
          slug
          description
        }
      }
      tags {
        nodes {
          id
          name
          slug
        }
      }
    }
  }
`;

export const GET_CATEGORIES = `
  query GetCategories {
    categories(first: 100, where: { hideEmpty: true }) {
      nodes {
        id
        databaseId
        name
        slug
        description
        count
      }
    }
  }
`;
```

#### 2.4 创建 WordPress 数据获取函数

**src/data/wordpress-blog.ts**
```typescript
import { wpClient } from '@/lib/wordpress/client';
import { GET_POSTS, GET_POST_BY_SLUG, GET_CATEGORIES } from '@/lib/wordpress/queries';

export interface WordPressBlogPost {
  id: string;
  databaseId: number;
  title: string;
  slug: string;
  excerpt: string;
  content?: string;
  date: string;
  featuredImage?: {
    sourceUrl: string;
    altText: string;
    width: number;
    height: number;
  };
  author: {
    name: string;
    avatar?: string;
    description?: string;
  };
  categories: Array<{
    id: string;
    name: string;
    slug: string;
  }>;
}

export async function getWordPressPosts({
  first = 10,
  after,
}: {
  first?: number;
  after?: string;
}): Promise<{
  posts: WordPressBlogPost[];
  hasNextPage: boolean;
  endCursor: string;
  total: number;
}> {
  try {
    const data: any = await wpClient.request(GET_POSTS, { first, after });

    const posts = data.posts.nodes.map((post: any) => ({
      id: post.id,
      databaseId: post.databaseId,
      title: post.title,
      slug: post.slug,
      excerpt: post.excerpt,
      date: post.date,
      featuredImage: post.featuredImage?.node
        ? {
            sourceUrl: post.featuredImage.node.sourceUrl,
            altText: post.featuredImage.node.altText || '',
            width: post.featuredImage.node.mediaDetails?.width || 1200,
            height: post.featuredImage.node.mediaDetails?.height || 630,
          }
        : undefined,
      author: {
        name: post.author.node.name,
        avatar: post.author.node.avatar?.url,
      },
      categories: post.categories.nodes,
    }));

    return {
      posts,
      hasNextPage: data.posts.pageInfo.hasNextPage,
      endCursor: data.posts.pageInfo.endCursor,
      total: data.posts.pageInfo.total,
    };
  } catch (error) {
    console.error('Error fetching WordPress posts:', error);
    throw error;
  }
}

export async function getWordPressPostBySlug(
  slug: string
): Promise<WordPressBlogPost | null> {
  try {
    const data: any = await wpClient.request(GET_POST_BY_SLUG, { slug });

    if (!data.post) {
      return null;
    }

    const post = data.post;

    return {
      id: post.id,
      databaseId: post.databaseId,
      title: post.title,
      slug: post.slug,
      excerpt: post.excerpt,
      content: post.content,
      date: post.date,
      featuredImage: post.featuredImage?.node
        ? {
            sourceUrl: post.featuredImage.node.sourceUrl,
            altText: post.featuredImage.node.altText || '',
            width: post.featuredImage.node.mediaDetails?.width || 1200,
            height: post.featuredImage.node.mediaDetails?.height || 630,
          }
        : undefined,
      author: {
        name: post.author.node.name,
        avatar: post.author.node.avatar?.url,
        description: post.author.node.description,
      },
      categories: post.categories.nodes,
    };
  } catch (error) {
    console.error('Error fetching WordPress post:', error);
    return null;
  }
}
```

### 阶段 3: 更新页面组件

#### 3.1 更新博客列表页

**src/app/(website)/(public)/blog/(blog)/page.tsx**
```typescript
import BlogGrid from "@/components/blog/blog-grid";
import EmptyGrid from "@/components/shared/empty-grid";
import CustomPagination from "@/components/shared/pagination";
import { siteConfig } from "@/config/site";
import { getWordPressPosts } from "@/data/wordpress-blog";
import { constructMetadata } from "@/lib/metadata";

export const metadata = constructMetadata({
  title: "Blog",
  description: "Read our latest blog posts",
  canonicalUrl: `${siteConfig.url}/blog`,
});

export default async function BlogIndexPage({
  searchParams,
}: {
  searchParams?: { [key: string]: string | string[] | undefined };
}) {
  const { page } = searchParams as { [key: string]: string };
  const currentPage = page ? Number(page) : 1;
  const postsPerPage = 10;

  // 计算游标
  const after = currentPage > 1
    ? Buffer.from(`arrayconnection:${(currentPage - 1) * postsPerPage - 1}`).toString('base64')
    : undefined;

  const { posts, total } = await getWordPressPosts({
    first: postsPerPage,
    after,
  });

  const totalPages = Math.ceil(total / postsPerPage);

  return (
    <div>
      {posts?.length === 0 && <EmptyGrid />}

      {posts && posts?.length > 0 && (
        <div>
          <BlogGrid posts={posts} />

          <div className="mt-8 flex items-center justify-center">
            <CustomPagination routePrefix="/blog" totalPages={totalPages} />
          </div>
        </div>
      )}
    </div>
  );
}
```

#### 3.2 更新博客详情页

**src/app/(website)/(public)/blog/[slug]/page.tsx**
```typescript
import { getWordPressPostBySlug } from "@/data/wordpress-blog";
import { siteConfig } from "@/config/site";
import { constructMetadata } from "@/lib/metadata";
import Image from "next/image";
import { notFound } from "next/navigation";

export async function generateMetadata({
  params,
}: {
  params: { slug: string };
}) {
  const post = await getWordPressPostBySlug(params.slug);

  if (!post) {
    return;
  }

  return constructMetadata({
    title: post.title,
    description: post.excerpt,
    canonicalUrl: `${siteConfig.url}/blog/${params.slug}`,
    image: post.featuredImage?.sourceUrl,
  });
}

export default async function PostPage({
  params
}: {
  params: { slug: string }
}) {
  const post = await getWordPressPostBySlug(params.slug);

  if (!post) {
    return notFound();
  }

  return (
    <div className="flex flex-col gap-8">
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2 flex flex-col">
          <div className="space-y-8">
            {/* Featured Image */}
            {post.featuredImage && (
              <div className="group overflow-hidden relative aspect-[16/9] rounded-lg transition-all border">
                <Image
                  src={post.featuredImage.sourceUrl}
                  alt={post.featuredImage.altText}
                  fill
                  className="object-cover"
                  priority
                />
              </div>
            )}

            {/* Title */}
            <h1 className="text-3xl font-bold">{post.title}</h1>

            {/* Excerpt */}
            <p className="text-lg text-muted-foreground">{post.excerpt}</p>
          </div>

          {/* Content */}
          <div
            className="mt-4 prose prose-lg dark:prose-invert max-w-none"
            dangerouslySetInnerHTML={{ __html: post.content || '' }}
          />
        </div>

        {/* Sidebar */}
        <div>
          <div className="space-y-4 lg:sticky lg:top-24">
            {/* Author */}
            <div className="bg-muted/50 rounded-lg p-6">
              <h2 className="text-lg font-semibold mb-4">Author</h2>
              <div className="flex items-center gap-4">
                {post.author.avatar && (
                  <Image
                    src={post.author.avatar}
                    alt={post.author.name}
                    width={48}
                    height={48}
                    className="rounded-full"
                  />
                )}
                <div>
                  <span className="font-medium">{post.author.name}</span>
                  {post.author.description && (
                    <p className="text-sm text-muted-foreground">
                      {post.author.description}
                    </p>
                  )}
                </div>
              </div>
            </div>

            {/* Categories */}
            {post.categories.length > 0 && (
              <div className="bg-muted/50 rounded-lg p-6">
                <h2 className="text-lg font-semibold mb-4">Categories</h2>
                <ul className="flex flex-wrap gap-4">
                  {post.categories.map((category) => (
                    <li key={category.id}>
                      <a
                        href={`/blog/category/${category.slug}`}
                        className="text-sm link-underline"
                      >
                        {category.name}
                      </a>
                    </li>
                  ))}
                </ul>
              </div>
            )}
          </div>
        </div>
      </div>
    </div>
  );
}
```

#### 3.3 更新组件适配 WordPress 数据结构

**src/components/blog/blog-grid.tsx** (需要修改以支持 WordPress 数据结构)
```typescript
// 添加类型适配器或修改组件以支持两种数据源
```

### 阶段 4: SEO 和性能优化

#### 4.1 添加 ISR (Incremental Static Regeneration)
```typescript
// 在页面中添加 revalidate
export const revalidate = 3600; // 每小时重新生成一次
```

#### 4.2 图片优化
```typescript
// 使用 Next.js Image 组件
import Image from 'next/image';

// WordPress 图片需要添加到 next.config.mjs 的 remotePatterns
```

**next.config.mjs**
```javascript
images: {
  remotePatterns: [
    // ... 现有配置
    {
      protocol: "http",
      hostname: "localhost",
      port: "8080",
    },
    {
      protocol: "https",
      hostname: "your-wordpress-domain.com",
    },
  ],
}
```

---

## 数据迁移方案

### 选项 1: 手动迁移（推荐用于少量数据）
1. 从 Sanity 导出博客文章
2. 手动创建 WordPress 文章
3. 保持 URL slug 一致

### 选项 2: 脚本自动迁移

**scripts/migrate-blog-to-wordpress.ts**
```typescript
import { sanityFetch } from "@/sanity/lib/fetch";
import { blogPostListQuery } from "@/sanity/lib/queries";
import axios from 'axios';

const WORDPRESS_API = 'http://localhost:8080/wp-json/wp/v2';
const WP_USERNAME = 'admin';
const WP_PASSWORD = 'your-app-password'; // 使用应用密码

async function migrateBlogPosts() {
  // 1. 从 Sanity 获取所有博客文章
  const posts = await sanityFetch({ query: blogPostListQuery });

  // 2. 逐个迁移到 WordPress
  for (const post of posts) {
    try {
      const wpPost = {
        title: post.title,
        content: convertBlockContentToHTML(post.body), // 需要实现转换函数
        excerpt: post.excerpt,
        status: 'publish',
        slug: post.slug.current,
        date: post.publishDate,
        // 添加其他字段...
      };

      const response = await axios.post(
        `${WORDPRESS_API}/posts`,
        wpPost,
        {
          auth: {
            username: WP_USERNAME,
            password: WP_PASSWORD,
          },
        }
      );

      console.log(`✅ Migrated: ${post.title}`);
    } catch (error) {
      console.error(`❌ Failed to migrate: ${post.title}`, error);
    }
  }
}

// 运行迁移
migrateBlogPosts();
```

运行迁移脚本：
```bash
tsx scripts/migrate-blog-to-wordpress.ts
```

---

## 潜在问题与解决方案

### 1. 数据模型差异

**问题**: WordPress 和 Sanity 的数据结构不同

**解决方案**:
- 创建适配器层统一接口
- 使用 TypeScript 类型确保类型安全
- 在迁移时保持关键字段（slug、title、date）一致

### 2. 富文本格式转换

**问题**: Sanity 使用 Block Content，WordPress 使用 Gutenberg Blocks 或 HTML

**解决方案**:
```typescript
// 选项 1: 使用 @sanity/block-content-to-html 转换
import blocksToHtml from '@sanity/block-content-to-html';

// 选项 2: 在 WordPress 中使用 Classic Editor 接收 HTML
// 选项 3: 使用 WPGraphQL 返回原始 HTML
```

### 3. 作者关联

**问题**: Sanity 中的作者是 user 引用，WordPress 有独立的用户系统

**解决方案**:
- 在 WordPress 中创建对应的用户账号
- 迁移时映射作者 ID
- 或简化为仅存储作者名称和头像 URL

### 4. 图片迁移

**问题**: Sanity 和 WordPress 的图片管理方式不同

**解决方案**:
```typescript
// 1. 下载 Sanity 中的图片
// 2. 上传到 WordPress 媒体库
// 3. 更新文章中的图片引用

async function migrateImage(sanityImageUrl: string): Promise<string> {
  // 下载图片
  const response = await fetch(sanityImageUrl);
  const buffer = await response.arrayBuffer();

  // 上传到 WordPress
  const formData = new FormData();
  formData.append('file', new Blob([buffer]));

  const wpResponse = await axios.post(
    `${WORDPRESS_API}/media`,
    formData,
    { auth: { username: WP_USERNAME, password: WP_PASSWORD } }
  );

  return wpResponse.data.source_url;
}
```

### 5. SEO 和 URL 保持

**问题**: 迁移后需要保持 URL 结构不变

**解决方案**:
- 确保 WordPress 文章的 slug 与 Sanity 完全一致
- 设置 WordPress permalink 结构为 `/blog/%postname%/`
- 添加 301 重定向（如果 URL 结构改变）

### 6. 性能考虑

**问题**: WordPress 可能比 Sanity CDN 慢

**解决方案**:
- 使用 Next.js ISR（Incremental Static Regeneration）
- 启用 WordPress 对象缓存（Redis/Memcached）
- 使用 CDN 缓存 WordPress API 响应
- 考虑使用 WPGraphQL 减少请求次数

### 7. 认证和安全

**问题**: WordPress API 需要认证

**解决方案**:
```typescript
// 对于公开内容，不需要认证
// 对于管理操作，使用应用密码或 JWT

// JWT 方式（需要安装插件）
const JWT_TOKEN = process.env.WORDPRESS_JWT_TOKEN;

export const wpClient = new GraphQLClient(endpoint, {
  headers: {
    Authorization: `Bearer ${JWT_TOKEN}`,
  },
});
```

---

## 成本收益分析

### 优势 ✅

1. **WordPress 生态系统强大**
   - 丰富的插件生态
   - 大量主题和扩展
   - 成熟的社区支持

2. **用户熟悉度高**
   - 大多数内容编辑熟悉 WordPress
   - 降低培训成本

3. **独立的博客管理**
   - Blog 系统与主系统解耦
   - 可以独立升级和维护

4. **SEO 优化**
   - WordPress 有众多 SEO 插件（Yoast SEO、Rank Math）
   - 更好的 SEO 工具支持

### 劣势 ❌

1. **增加系统复杂度**
   - 需要维护两个 CMS（WordPress + Sanity）
   - 增加基础设施成本

2. **性能考虑**
   - WordPress 比 Sanity CDN 慢
   - 需要额外的缓存策略

3. **开发成本**
   - 需要时间进行迁移
   - 需要维护两套数据层代码

4. **类型安全性降低**
   - WordPress API 不如 Sanity 的类型生成强大
   - 需要手动维护 TypeScript 类型

### 总体评估

| 评估维度 | Sanity Blog | WordPress Blog |
|---------|-------------|----------------|
| 开发体验 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 编辑体验 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 性能 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| 可扩展性 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| SEO 工具 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 维护成本 | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 学习曲线 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

---

## 推荐决策

### 建议继续使用 Sanity 如果：
- 团队熟悉 Sanity 和 GROQ
- 重视性能和开发体验
- 博客内容不多，不需要复杂的 SEO 插件
- 希望保持系统简洁统一

### 建议迁移到 WordPress 如果：
- 内容团队更熟悉 WordPress
- 需要使用特定的 WordPress 插件
- 计划大规模扩展博客内容
- 希望博客系统完全独立管理

---

## 实施时间表

### 第 1 周: 准备和搭建
- [ ] 搭建 WordPress 环境（Docker）
- [ ] 安装必需插件（WPGraphQL 等）
- [ ] 配置 WordPress 设置

### 第 2 周: 开发集成
- [ ] 创建 WordPress 数据层
- [ ] 实现 GraphQL 查询
- [ ] 更新 Next.js 页面组件

### 第 3 周: 数据迁移
- [ ] 开发迁移脚本
- [ ] 迁移分类和标签
- [ ] 迁移文章和图片
- [ ] 验证数据完整性

### 第 4 周: 测试和优化
- [ ] 功能测试
- [ ] 性能优化
- [ ] SEO 检查
- [ ] 上线部署

---

## 附录

### A. WordPress REST API vs WPGraphQL 对比

```typescript
// REST API 方式
const posts = await fetch('http://localhost:8080/wp-json/wp/v2/posts?per_page=10');
const categories = await fetch('http://localhost:8080/wp-json/wp/v2/categories');
const author = await fetch(`http://localhost:8080/wp-json/wp/v2/users/${authorId}`);
// 需要 3 个请求

// WPGraphQL 方式
const { posts } = await wpClient.request(GET_POSTS_WITH_CATEGORIES_AND_AUTHORS);
// 只需 1 个请求，包含所有关联数据
```

### B. 示例 WordPress 站点配置

**.htaccess** (如果使用 Apache)
```apache
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress
```

**wp-config.php** 额外配置
```php
// 启用调试（开发环境）
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);

// 设置 WP_HOME 和 WP_SITEURL
define('WP_HOME', 'https://your-domain.com');
define('WP_SITEURL', 'https://your-domain.com');

// 启用 CORS（如果需要）
define('REST_API_CORS', true);
```

### C. 相关资源

- [WPGraphQL 文档](https://www.wpgraphql.com/)
- [WordPress REST API 手册](https://developer.wordpress.org/rest-api/)
- [Next.js + WordPress 示例](https://github.com/vercel/next.js/tree/canary/examples/cms-wordpress)
- [Headless WordPress 最佳实践](https://developer.wordpress.org/apis/headless-wordpress/)

---

## 结论

**将 Blog 系统迁移到 WordPress 在技术上是完全可行的**，推荐使用 **Headless WordPress + WPGraphQL** 方案。

**关键建议**:
1. 使用 Headless WordPress 保持 Next.js 前端优势
2. 采用 WPGraphQL 提供更好的查询性能
3. 保持 URL 结构不变确保 SEO
4. 使用 ISR 优化性能
5. 其他功能（Directory、Auth）继续使用 Sanity

**最终决策应基于**:
- 团队技术栈偏好
- 内容团队熟悉度
- 长期维护成本
- 功能需求复杂度

本文档提供了完整的技术方案，可根据实际需求进行调整和实施。
