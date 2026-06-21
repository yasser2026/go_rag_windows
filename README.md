# jfima — Windows 个人知识库助手

基于 **Go + Fyne + Eino + 火山 Ark** 的桌面应用：纯 LLM 对话、个人知识库 RAG（txt/pdf/docx/图片）、本地多用户、SQLite 持久化。

## 功能

- **对话**：纯 LLM / 知识库问答（流式输出）
- **知识库**：创建、上传、删除、索引（Ark Embedding + SQLite 向量）
- **我**：Ark API Key、模型名、数据目录

## 数据目录

默认：`%LOCALAPPDATA%\jfima\`

- `config.yaml` — 密钥与模型配置
- `jfima.db` — 用户、知识库、会话
- `vec/jfima_vec.db` — 文档向量
- `files/{user_id}/{kb_id}/` — 上传文件

## 开发构建

```powershell
cd go_rag_windows
$env:GOPROXY="https://goproxy.cn,direct"
go build -o jfima.exe ./cmd/jfima
```

首次运行会在用户数据目录生成 `config.yaml`，在 **我** 页填写 `ark.api_key`。

## 安装包

需安装 [Inno Setup 6](https://jrsoftware.org/isinfo.php) 与 [go-winres](https://github.com/tc-hib/go-winres)（可选，用于 exe 图标）：

```powershell
.\build.ps1
```

默认安装路径：`C:\Program Files\jfima`，安装时可修改；会创建桌面快捷方式。

## 依赖说明

- **无需** Milvus / Redis / MySQL
- 向量检索：SQLite 存 embedding + Go 余弦相似度（个人库规模足够）
- `third_party/golang.org_x_image`：离线构建时对 `golang.org/x/image` 的 replace（网络受限环境）

## 参考

业务逻辑参考仓库内 `test_rag` 的 Eino 解析与 Ark 流式模式。
