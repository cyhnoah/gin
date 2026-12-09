# FIX_PLAN — gin-gonic/gin open issues 分析与修复计划

> 生成时间：2026-12-09 ｜ 数据来源：`gh issue list`（300 条 open issues）× 全部 300+ 开放 PR 标题/正文交叉比对
> 贡献者：cyhnoah ｜ Fork：cyhnoah/gin

## 状态说明

- 认领状态：`无PR` = 无任何开放PR引用，可放心做；`有PR` = 已被占用，重复提交大概率被拒
- 难度：⭐ 简单 / ⭐⭐ 中等 / ⭐⭐⭐ 困难

## 一、可修复 Issue 分析表

| # | Issue | 标题摘要 | 涉及文件(估计) | 难度 | 认领状态 | 可行性 | 修复思路 |
|---|-------|---------|----------------|------|----------|--------|----------|
| 1 | [#3786](https://github.com/gin-gonic/gin/issues/3786) | BindHeader 大小写敏感，违反 RFC 7230（非规范化header map绑不上） | `binding/header.go` | ⭐ | **无PR** | ✅ 可修 | TrySet 先查规范化键，未命中做 EqualFold 回退扫描 |
| 2 | [#4309](https://github.com/gin-gonic/gin/issues/4309) | ~~Go 1.23+ 告警分支无测试覆盖~~ | `debug_test.go` | ⭐ | **master已含修复**（`TestDebugPrintWARNINGDefaultWithUnsupportedVersion`），issue未关闭 | ❌ 已完成 | 可去issue评论提示关闭 |
| 2 | [#4443](https://github.com/gin-gonic/gin/issues/4443) | PRISMA-2022-0393/0394 路径穿越（多重编码/通配符递归解码） | `tree.go`, `routeregistry` 相关 | ⭐⭐⭐ | 已有社区PR在等review | ⚠️ 有风险 | 安全语义重大，需维护者先定性；可参与review而非重复提PR |
| 3 | [#4280](https://github.com/gin-gonic/gin/issues/4280) | SSE `data:` 字段后缺空格违反W3C规范 | `gin-contrib/sse`（独立仓库） | ⭐ | 上游已有PR gin-contrib/sse#58 | ❌ 不改主仓 | 修复位置在 gin-contrib/sse，不在 gin 主仓库；可转战该仓库 |
| 4 | [#4944](https://github.com/gin-gonic/gin/issues/4944) | CI: golangci-lint 在 go1.26 下加载包 panic | `.github/workflows/`, lint配置 | ⭐⭐ | 有PR引用 | ⚠️ 有风险 | CI基建改动敏感，等维护者方向 |
| 5 | [#4897](https://github.com/gin-gonic/gin/issues/4897) | Run 与路由注册之间 route tree 数据竞争 | `gin.go` | ⭐⭐⭐ | 已有PR #4898 | ❌ 已被占 | — |
| 6 | [#4928](https://github.com/gin-gonic/gin/issues/4928) | Batch JSON 校验报告错误的输入索引 | `binding/validate.go` | ⭐⭐ | 已有PR #4929 | ❌ 已被占 | — |
| 7 | [#4890](https://github.com/gin-gonic/gin/issues/4890) | 通配符+同前缀静态路由时 RedirectTrailingSlash 返回404 | `tree.go` | ⭐⭐⭐ | 已有4个PR | ❌ 严重撞车 | — |
| 8 | [#4899](https://github.com/gin-gonic/gin/issues/4899) | DataFromReader 写调用方 headers map 导致脏数据/竞争 | `render/reader.go` | ⭐⭐ | 已有2个PR | ❌ 已被占 | — |
| 9 | [#4759](https://github.com/gin-gonic/gin/issues/4759) | BSON/Protobuf binding 无大小限制读全body | `binding/*` | ⭐⭐ | 已有3个PR | ❌ 已被占 | — |
| 10 | [#4926](https://github.com/gin-gonic/gin/issues/4926) | 提案：支持 encoding/json/v2 | `internal/json` 等 | ⭐⭐⭐ | 无PR | ⚠️ 需提案批准 | proposal未获maintainer背书，先评论讨论 |

## 二、执行计划

1. ~~主攻 #4309~~ → 复核发现 master 已含修复测试，改选 **#3786**（已完成，见 PR #4968）。
2. **第二目标 #3495**（query/form 解析错误缺字段名，零撞车）：
   - 分支：`fix/3495-parse-field-error`
   - 改动：`binding/form_mapping.go` 新增 `ParseFieldError` 包装 + `form_mapping_test.go`
   - 已提交 PR：#4969
3. 备选战场：`gin-contrib/sse` 的 #4280（若其PR停滞可跟进改进）。
4. 每完成一个PR，回本文件更新 PR Status 列。

### 二次核查结论（2026-12-09，均经代码/评论验证）

| Issue | 核查结果 | 决定 |
|-------|---------|------|
| #4032 | 与 #3919 同类，修复PR #3933 已合并 | 放弃 |
| #4218 | 根因在上游 go-playground/validator#1315，非 gin bug | 放弃 |
| #3747 | 社区方向是"用户侧加错误处理中间件"，改动争议大 | 放弃 |
| #3768 | 用户tag拼写错误（from/form），gin无法感知 | 放弃 |
| #4944 | 已有PR #4945 待review；本机PR的lint失败均为该存量CI问题 | 不重复提PR，已在自己PR下留言说明 |

## 三、进度追踪

| Issue | 分支 | PR | CI | PR Status |
|-------|------|----|----|-----------|
| #3786 | fix/3786-header-case-insensitive | [PR #4968](https://github.com/gin-gonic/gin/pull/4968) | lint/Trivy=存量CI故障(#4944) | 🔄 MR中 |
| #3495 | fix/3495-parse-field-error | [PR #4969](https://github.com/gin-gonic/gin/pull/4969) | 同上预期 | 🔄 MR中 |

- 2026-12-09：本地 `go test ./binding/...`（go1.27.4）全绿；`go vet`、`gofmt` 干净；因 github.com 直连被重置，分支与提交通过 Contents API 推送。
