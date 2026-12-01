# 谱里 / Puli

**年轻人的第一份家谱。** 谱里是面向普通家庭的公益开源项目。一个人就能从自己和一位家人开始，逐步把家族关系、老照片和长辈讲述整理成孩子也能读懂的家庭档案。

[产品官网](https://tree.tatababa.top/) · [开始建谱](https://tree.tatababa.top/app) · [浏览穆氏示范家谱](https://tree.tatababa.top/app/demo) · [参与共建](#参与共建)

## 哪些家庭可以用谱里

| 场景                   | 怎么开始                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| 家里没有现成家谱       | 先填写自己，再连接一位父母或长辈。知道多少记多少，姓名还不确定时可以先保留「待考」关系。               |
| 家里已有纸谱或老照片   | 从空白家谱上传纸谱照片，核对识别出的姓名、代际和关系后再保存。可打开穆氏示范谱，看看跨代世系如何浏览。 |
| 想把长辈的故事留给孩子 | 打开一位家人的人物志，记下一段求学、工作、迁徙或家庭生活的经历。文字、录音和照片可以作为原始材料保留。 |

## 产品模块

### 视频介绍

这段约 13 分钟的演示介绍了谱里的起点，并现场展示如何浏览示范家谱、查看人物志和用语音记录家人的故事。

[![谱里官网首页截图，点击播放产品介绍视频](./assets/readme/product-video-cover.png)](https://tree.tatababa.top/assets/readme/puli-product-intro.mp4)

[播放产品介绍](https://tree.tatababa.top/assets/readme/puli-product-intro.mp4) · [从仓库获取 MP4](./public/assets/readme/puli-product-intro.mp4)

### 看家谱 · 从全家到一个人

家谱图支持缩放、搜索和按代数筛选。点开节点即可查看家人资料。穆氏示范家谱免登录、只读，适合先体验多代世系和代际展开。

![穆氏示范家谱的世系图、搜索框和主要导航](./assets/readme/view-family-tree.jpg)

### 续家谱 · 补关系，也补故事

从本人和一位长辈建立第一条关系，再逐步补录其他家人。纸谱照片识别只用于初始化空白家谱，候选内容须人工确认后才能保存。人物志可以独立记录生平，语音和 AI 整理的结果先保存为草稿，经人工确认后发布。

![人物志的语音记录界面，按谁、何时何地、发生了什么、后来怎样四步引导](./assets/readme/record-family-story.jpg)

### 管家谱 · 按对象决定分享什么

家谱空间默认私密，敏感字段按权限显示，家谱设置提供 JSON 导出。面向朋友圈，可以生成隐藏家谱名称和人物姓名的匿名成果图。面向家人，所有者可以主动发布一份 7 天有效、可提前撤销的只读快照，展示姓名和世系关系，照片、联系方式和人物志仍留在私密家谱里。

## 参与共建

项目处于种子用户共创阶段。单人建谱、人物补录和限时分享已可体验。成员邀请、多人补录和审核、复杂亲属关系、历史版本恢复仍是后续建设方向。

- **体验并反馈**。试着完成「录入本人 → 连接一位家人 → 回到家谱图」这条路径，或带着一份旧谱尝试整理。通过 [GitHub Issues](https://github.com/yipengmu/family_tree/issues) 提供设备、复现步骤、实际表现和预期结果。用虚构或脱敏的数据、截图和日志说明问题。
- **参与种子用户共创**。在微信关注「塔塔爸爸」，回复「家谱」加入共创，或回复「开源」获取部署指引与交流支持。[共创入口与公众号二维码](https://tree.tatababa.top/#wechat)
- **贡献代码**。认领 Issue，或先用 Issue 说明目标用户、使用场景和可验证的完成条件。首次贡献可从移动端浏览、搜索、人物补录、空状态和文档入手。提交 PR 时附影响范围、验证命令和界面截图或复现步骤。

修改租户读写时，同时检查当前用户、租户和成员角色。涉及家谱事实时保留原始来源和人工确认流程，保留对历史 `FamilyData` 的兼容读取。长期产品边界和工程协作要求见 [SPEC.md](./SPEC.md) 与 [AGENTS.md](./AGENTS.md)。

## 本地开发

准备 Node.js 20 或更新的版本、npm 和一个用于开发的 PostgreSQL 数据库。复制 [环境变量模板](./.env.example) 后，填写应用连接 `DATABASE_URL`、迁移直连 `DATABASE_URL_UNPOOLED` 和 `JWT_SECRET`。使用同一个本地 PostgreSQL 实例时，两个数据库 URL 可指向同一开发库。

```bash
git clone https://github.com/yipengmu/family_tree.git
cd family_tree
npm install --legacy-peer-deps
cp .env.example .env
# 编辑 .env 后再运行迁移和开发服务
npm run db:migrate:deploy
npm run dev
```

| 本地入口                                                  | 用途             |
| --------------------------------------------------------- | ---------------- |
| [localhost:3000](http://localhost:3000/)                  | 产品官网         |
| [localhost:3000/app](http://localhost:3000/app)           | 建谱及应用入口   |
| [localhost:3000/app/demo](http://localhost:3000/app/demo) | 只读示范家谱     |
| [localhost:3003/health](http://localhost:3003/health)     | Express 健康检查 |

联调手机号注册和找回密码时，需配置阿里云短信认证凭据、签名和模板，变量见 [短信认证配置](./lib/aliyunSmsAuth.js)。邮件、媒体上传、图片解析和语音识别的配置见 [环境变量模板](./.env.example) 和 [系统架构说明](./SPEC.md#7-系统架构)。服务端密钥保存在 `.env` 或部署环境，避免使用 `REACT_APP_*` 前缀。

### 代码入口

| 目录                                                          | 内容                                               |
| ------------------------------------------------------------- | -------------------------------------------------- |
| [`src/`](./src/)                                              | React、Ant Design 页面和 React Flow / Dagre 家谱图 |
| [`api/`](./api/) · [`lib/api-handlers/`](./lib/api-handlers/) | API 入口与共享业务处理                             |
| [`server/`](./server/)                                        | 本地 Express 适配层，复用生产 API handler          |
| [`prisma/`](./prisma/)                                        | PostgreSQL 数据模型与迁移                          |
| [`tests/`](./tests/)                                          | 服务端单元、集成和端到端检查                       |

生产环境由 Vercel 托管前端和 Serverless API。生产构建入口 `npm run vercel-build` 会执行 Prisma 迁移。结构化数据保存在 PostgreSQL，媒体保存在私有 COS 桶。

### 提交前验证

```bash
npm run lint
npm run format:check
npm run test:unit
CI=true npm test -- --watchAll=false
npm run build
```

界面改动请在本地真实路由复核。涉及权限或数据的改动请用测试账号和虚构资料验证租户隔离、隐私裁剪及版本冲突。

## 许可证

采用 [MIT License](./LICENSE)。
