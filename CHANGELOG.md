# Changelog

## Unreleased

### 变更

- `apps/qtcloud-org`：lite 部署链路接通（`deploy-lite.yml` + `manifests/terraform/lite.tf`/`cdn.tf`；OSS 桶 `qtcloud-org-lite`、CDN/DNS `lite.org.cloud.quanttide.com` 已建）——已首发 `lite/v0.1.0-alpha.1`，站点验证可用
- `apps/qtcloud-org` studio 新增架构编辑器（部门与岗位增改删 + 变更留痕），已发布 `studio/v0.1.0-alpha.3`
- `docs/gallery` 发布 `v0.1.1`（部门案例重构：删议事部门案例，新增部门入口并按立法 / 行政 / 司法排序）
- `docs/gallery` 发布 `v0.1.2`（新增议事机构案例：职权职责与汇报关系；各篇标题简化为纯主题）
- `apps/qtcloud-org` 新增 `src/lite`（量潮组织 Lite），已整体承接 qtorg 站点：页面/组件/数据全量迁入，发布 `lite/v0.1.0`；原 `org.quanttide.com` 下线（桶/CDN/DNS 销毁），`apps/qtorg` 子模块卸载、仓库迁 `quanttide-archive/qtorg` 归档
- `apps/qtcloud-org` 发布 `lite/v0.1.1`：站名改「量潮组织云 Lite」+ 手机端适配（≤ 640px 断点：站头与导航竖排、卡片单列、职级表与结构树自适应、人物详情头部竖排）
- 实验室子模块改名：`examples/default` → `examples/quanttide-org-lab`（仓 quanttide-laboratory-of-organization-management → quanttide-org-lab）


- 注册子模块：`data/library`（组织管理参考，quanttide-library-of-organization-management）
- 注册子模块：`apps/qtorg`（量潮组织中心，qtorg）
- 注册子模块：`data/brochure`（组织管理宣传册，quanttide-brochure-of-organization-management）
- 注册子模块：`docs/bylaw`、`docs/handbook`、`docs/specification`、`docs/tutorial`、`docs/essay`、`docs/gallery`（组织管理章程 / 手册 / 标准 / 教程 / 札记 / 案例集）
- 注册子模块：`data/history`（组织管理历史，quanttide-history-of-organization-management）

## 0.1.0 (2026-07-12)

- 初始化仓库
