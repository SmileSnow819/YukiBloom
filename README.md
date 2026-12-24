# YukiBloom（Yukiの小窝）

基于 [Astro](https://astro.build/) 与 [astro-koharu](https://github.com/cosZone/astro-koharu) 定制的个人静态博客（SSG），线上地址：[https://yuki-bloom.vercel.app/](https://yuki-bloom.vercel.app/)。

## 技术栈

- **框架**：Astro 5 + React 19 + TypeScript
- **样式与动效**：Tailwind CSS 4 + Motion + Three.js（圣诞飘雪可选）
- **内容与检索**：Astro Content Collections（Markdown/MDX）+ Pagefind 静态全站搜索
- **特色页面**：足迹地图（ECharts + 市界 GeoJSON）、实习时间线、周刊系列、音乐歌单、RSS / Sitemap

## 本地开发与构建

```bash
# 安装依赖
pnpm install

# 启动开发服务器 (http://localhost:4321)
pnpm dev

# 类型检查与代码格式检查
pnpm check
pnpm lint

# 生产构建（输出静态文件到 dist/）
pnpm build
pnpm preview

# 仅在新增本地 public/img/ 图片时更新 LQIP 占位数据
pnpm generate:lqips
```

## 写作工作流

1. 在 `src/content/blog/<分类>/` 下新建或编辑 `.md` 文章（本地可用 Typora 配合图床直接上传图片至腾讯云 COS，并在正文与 frontmatter `cover` 中直接使用 `https://...` 外链）。
2. 提交并推送代码即可触发静态构建发布；若修改了 `config/site.yaml`、`config/footprints.yaml` 或 `config/timeline.yaml`，重启开发服务或重新构建即可生效。

## Docker 部署（可选）

```bash
# 首次使用先准备根目录 .env（参考 .env.example）
pnpm docker:up

# 更新内容或配置后一键重建
pnpm docker:rebuild
```

## 目录结构

```plain
config/               # 站点、足迹、时间线、多语言内容配置
docs/features/        # 功能说明（足迹市界数据更新、链接嵌入）
public/               # 静态资源（字体、地理数据、本地图片）
scripts/              # 辅助脚本（如足迹市界数据更新）
src/
├── content/blog/     # Markdown/MDX 博文
├── components/       # Astro & React 组件
├── pages/            # 文件路由
├── layouts/          # 页面布局
├── lib/              # 内容处理、Markdown 插件、工具函数
└── scripts/          # 构建前资源脚本（LQIP）
tests/                # 足迹地图相关单元测试
```

## 致谢

主题视觉与基础架构基于 [cosZone/astro-koharu](https://github.com/cosZone/astro-koharu)，详见仓库内 [LICENSE](./LICENSE)。
