# Clash 个人规则

维护个人 AI 分流规则，通过 Git 记录修改，并在云端托管后供 Clash Verge 拉取。

## 初始内容

2026-11-12 从本机 Clash Verge 当前生效配置及其规则缓存提取。

- `rules/ai-global.yaml` 保存当前使用的全部 349 条 AI 规则，保留原始顺序及注释。
- `profiles/ai-only.yaml` 是订阅级扩展覆写配置模板，沿用 `RULE-SET,ai-global,节点选择` 和 `MATCH,DIRECT`。
- 当前订阅名称为 `SakuraCat - HK`，规则绑定的策略组名称为 `节点选择`。

规则初始来源为 VPSDance/ai-proxy-rules，原订阅地址如下。

```text
https://cdn.jsdelivr.net/gh/VPSDance/ai-proxy-rules@main/rules/clash/global.yaml
```

本仓库使用当前缓存的快照。后续规则由你在 `rules/ai-global.yaml` 中维护。上游项目的许可保存在 `LICENSE.upstream`。

## 修改规则

编辑 `rules/ai-global.yaml` 的 `payload` 列表，可按现有格式增删条目。

```yaml
payload:
  - DOMAIN-SUFFIX,example.com
  - DOMAIN,api.example.org
```

以上两个域名用于展示格式。规则命中后走 `节点选择`，其余流量由 `MATCH,DIRECT` 直连。

在仓库根目录记录修改。

```sh
git diff
git add rules/ai-global.yaml
git commit -m "Update AI routing rules"
```

## 托管到 GitHub

1. 在 GitHub 创建空仓库，公开仓库可通过 Raw 地址直接提供规则文件。
2. 将 `profiles/ai-only.yaml` 中的 `YOUR_GITHUB_USER` 和 `YOUR_REPOSITORY` 替换为实际用户名和仓库名。
3. 运行以下命令，将占位地址替换为该仓库的 Git 地址。

```sh
git add profiles/ai-only.yaml
git commit -m "Configure hosted rules URL"
git remote add origin https://github.com/YOUR_GITHUB_USER/YOUR_REPOSITORY.git
git push -u origin main
```

4. 确认 Raw 地址可打开，并显示包含 `payload` 的 YAML 文件。
5. 在 Clash Verge 中右键目标订阅，打开订阅级扩展覆写配置，粘贴 `profiles/ai-only.yaml` 的内容并保存生效。

该扩展会整体替换目标订阅的规则列表。请确认当前订阅包含名为 `节点选择` 的策略组。云端规则每 86400 秒检查更新一次。

接入后，每次修改规则并提交，再运行 `git push` 发布更新。

## 香港配置 ai-hk

`rules/ai-hk.yaml` 基于原始 349 条规则，移除 Adobe Firefly、ElevenLabs、Perplexity、Poe、Hugging Face 和 Grammarly 的 15 条规则，以及香港可用的 Gemini 网页版、Flow、Jules、Antigravity 专属规则和已停用的 Opal 规则，共移除 36 条，保留 313 条规则。Google AI 组内保留 AI Studio、Gemini API、NotebookLM 等规则，命中后走 `节点选择`。文件内注释标明各组已核实的香港可用范围及待核实状态。两份规则文件可分别维护。

`profiles/ai-hk.yaml` 引用本仓库 main 分支的香港规则集。命中后走 `节点选择`，其余流量直连。

将新文件提交并推送到 GitHub 后，在 Clash Verge 的目标订阅中打开订阅级扩展覆写配置，粘贴 `profiles/ai-hk.yaml` 的内容并保存。该配置会整体替换目标订阅的规则列表。

后续修改香港规则时，编辑 `rules/ai-hk.yaml`，提交并推送即可。两份配置使用独立的规则缓存路径。
