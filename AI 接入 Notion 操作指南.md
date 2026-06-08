# 使用 AI 接入 Notion 进行操作的指南

## 对接

### 先决条件

#### 安装 Notion CLI

```bash
npm install --global ntn
```

检查版本和安装情况：

```bash
ntn --version
```

#### 配置 PATs（个人访问令牌）

1. 打开链接：https://www.notion.so/developers/tokens
2. 新建令牌，指定【令牌名称】和【工作空间】
3. 令牌需要配置 `NOTION_API_TOKEN` 环境变量，或由 `ntn login` 自动管理

#### 给 AI 授权访问 Notion

```bash
ntn login
```

会生成链接和验证码，在浏览器中打开 URL 完成登录，确认验证码匹配后运行：

```bash
ntn login poll
```

授权成功后，AI 即可使用 `ntn` 指令访问管理 Notion 笔记。

---

## 常用命令速查

### 基础命令

| 命令         | 作用                       |
| ------------ | -------------------------- |
| `ntn whoami` | 查看当前登录用户和工作空间 |
| `ntn login`  | 登录 Notion                |
| `ntn logout` | 登出                       |
| `ntn doctor` | 检查 CLI 配置健康状态      |

---

## 页面操作

### 读取页面

```bash
# 以 Markdown 格式读取页面（默认，含属性 frontmatter）
ntn pages get <page-id>

# 以 JSON 格式读取页面（可查看 unknown_block_ids 等元数据）
ntn pages get <page-id> --json
```

**页面 ID 获取方式**：

- 从 Notion 页面 URL 中提取：`https://www.notion.so/36473386743e8085a279e9dca6b6a3ee` → ID 为 `36473386743e8085a279e9dca6b6a3ee`
- 创建页面时返回的 ID

> **注意**：如果 Markdown 输出末尾提示内容被截断，可使用 `--json` 查看 `unknown_block_ids` 做后续获取。

### 创建页面

```bash
# 创建顶级页面（内联 Markdown）
ntn pages create --content '# 页面标题\n\n页面正文...'

# 创建子页（指定父页面）
ntn pages create --parent page:<parent-id> --content '# 子页标题\n\n...'

# 从文件创建（推荐用于长内容）
ntn pages create --parent page:<parent-id> < content.md

# 交互式创建（打开编辑器）
ntn pages create
```

### 更新页面

```bash
# 从文件更新页面内容
ntn pages update <page-id> < content.md

# 内联更新
ntn pages update <page-id> --content '# 新内容...'
```

---

## 页面标题管理

### 重要：Markdown frontmatter 不会自动设置页面标题

通过 `ntn pages create` 时，Markdown 文件中的 `---title: xxx---` frontmatter **可能不会**被解析为页面属性标题，而是被当作正文渲染。

**正确做法**：创建页面后，通过 API 单独设置标题：

```bash
# 方式 1：使用 ntn api PATCH（推荐）
ntn api v1/pages/<page-id> -X PATCH \
  -d '{"properties":{"title":{"title":[{"type":"text","text":{"content":"页面标题"}}]}}}'

# 方式 2：创建后再用 pages update 更新（会同时设置内容和标题）
ntn pages update <page-id> --content '# 页面标题\n\n...'
```

> **验证标题**：`ntn pages get <page-id> | head -5` 查看 frontmatter 中 title 字段。

---

## 子页管理

### 创建子页

```bash
# 在指定页面下创建子页
ntn pages create --parent page:<parent-page-id> --content '# 子页内容...'

# 从文件批量创建
ntn pages create --parent page:<parent-page-id> < child-page.md
```

### 在父页面中引用子页（使用 `<page>` 标签）

当更新父页面内容时，如果父页面下有子页，需要用 `<page>` 标签引用它们，否则子页引用会被移除：

```markdown
# 父页面标题

<page url="https://www.notion.so/<page-uuid>">子页标题</page>

<page url="https://www.notion.so/<page-uuid-2>">另一个子页</page>
```

**关键点**：

- `<page>` 标签中的 URL 使用 `https://app.notion.com/p/<slug>-<32位hex>` 或 `https://www.notion.so/<32位无破折号UUID>` 格式
- **`<page>` 标签独占一行**，不能在同行后面追加文字（会导致 `Failed to create block` 错误）。如需描述文字，放在下一行
- 如果不包含 `<page>` 标签，Notion API 会报错提示"此操作将删除 N 个子页"
- 可用 `ntn api v1/pages/<page-id> -X GET` 获取页面的 `url` 字段确认正确 URL

### 删除子页引用（保留子页本身）

目前 `ntn pages` 不支持直接解除父子关系。如需要重组页面结构，建议：

1. 先创建新的父页面结构
2. 在新父页面中用 `<page>` 标签引用子页
3. 手动归档旧页面

---

## API 直接调用

当 `ntn pages` 命令不满足需求时，可使用 `ntn api` 直接调用 Notion Public API：

```bash
# GET 请求
ntn api v1/pages/<page-id>

# PATCH 请求（带 JSON body）
ntn api v1/pages/<page-id> -X PATCH -d '{"properties":{...}}'

# 查看接口文档
ntn api v1/pages/<page-id> --docs

# 查看接口参数规范
ntn api v1/pages/<page-id> --spec

# 列出所有可用接口
ntn api ls
```

### API 常用操作

```bash
# 更新页面标题
ntn api v1/pages/<page-id> -X PATCH \
  -d '{"properties":{"title":{"title":[{"type":"text","text":{"content":"新标题"}}]}}}'

# 获取页面属性
ntn api v1/pages/<page-id> -X GET

# 设置页面图标
ntn api v1/pages/<page-id> -X PATCH \
  -d '{"icon":{"type":"emoji","emoji":"📝"}}'
```

---

## 常见问题与排错

### 1. 登录会话过期

```
error: Login session expired.
```

**解决**：重新运行 `ntn login`，在浏览器完成登录后立即运行 `ntn login poll`。

### 2. 未选择工作空间

```
error: No workspace selected.
```

**解决**：运行 `ntn login` 登录，或设置 `NOTION_WORKSPACE_ID` 环境变量。

### 3. 更新父页面提示"将删除子页"

```
error: This operation would delete N child page(s)
```

**解决**：在更新内容中添加 `<page url="...">` 标签引用所有子页。URL 格式为 `https://www.notion.so/<32位UUID（无破折号）>`。

### 4. 页面标题未设置（frontmatter 失效）

Markdown frontmatter `---title: xxx---` 在 `ntn pages create` 时不一定生效。需要创建后用 `ntn api PATCH` 单独设置标题。

### 5. API 请求超时（504 Gateway Timeout）

长内容更新可能导致超时。**解决**：

- 缩短单次更新内容
- 使用文件管道 `ntn pages update <id> < file.md`
- 分多次更新内容

### 6. UUID 格式问题

- API 接口使用带破折号的 UUID：`37873386-743e-8181-bf7f-ddc7dcf2243f`
- `<page>` 标签 URL 中使用无破折号的 32 位 hex：`37873386743e8181bf7fddc7dcf2243f`
- 完整 URL 格式：`https://www.notion.so/<32位hex>` 或 `https://app.notion.com/p/<slug>-<32位hex>`

---

## 环境变量

| 变量                  | 说明                                 |
| --------------------- | ------------------------------------ |
| `NOTION_API_TOKEN`    | API 令牌（覆盖 keychain 认证）       |
| `NOTION_WORKSPACE_ID` | 工作空间 ID                          |
| `NOTION_ENV`          | 环境：local / dev / stg / prod       |
| `NOTION_API_VERSION`  | API 版本号                           |
| `NOTION_KEYRING`      | 设为 0 使用文件认证代替系统 keychain |

---

## 实用工作流

### 新建笔记并添加子页

```bash
# 1. 创建主页面
MAIN_ID=$(ntn pages create --content '# 我的笔记' 2>&1)

# 2. 创建子页
ntn pages create --parent page:$MAIN_ID --content '# 子页 1\n\n内容...'

# 3. 设置子页标题
ntn api v1/pages/<child-id> -X PATCH \
  -d '{"properties":{"title":{"title":[{"type":"text","text":{"content":"子页 1"}}]}}}'
```

### 读取并备份整个页面树

```bash
# 读取主页（含子页引用）
ntn pages get <main-page-id> > backup.md

# 读取各个子页
ntn pages get <child-page-id> > child-backup.md
```

### 批量整理笔记结构

1. 先用 `ntn pages get <id> --json` 分析页面结构
2. 规划子页分类
3. 用 `ntn pages create --parent` 批量创建子页
4. 用 `ntn pages update` + `<page>` 标签更新主页面为导航目录

---

## 补充资源

- Notion API 文档：https://developers.notion.com
- Notion CLI 参考：`ntn help` 或 `ntn <command> --help`
- PATs 管理：https://www.notion.so/developers/tokens
