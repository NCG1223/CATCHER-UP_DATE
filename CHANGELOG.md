# CATCHER 更新记录## 1.0.8.1 — 2026-12-15

### 旧库恢复后强制重建索引

- 旧库恢复/迁移写入 `index_needs_rebuild` 标记，SearchService 强制重建 02 索引，解决“数据已恢复但界面仍显示旧索引”。
- 保留 1.0.8 的旧库自动发现、“库目录”按钮和 1.0.7 定位修正。
## 1.0.8 — 2026-12-15

### 旧库自动恢复与库目录入口

- 启动时自动发现并恢复上一版本 `00_库`，支持旧安装目录、`UserData`、常见用户目录；只复制，不删除旧库。
- 使用稳定指针记录当前库位置，换安装目录后也能找回旧库。
- 新增顶部“库目录”按钮，直接打开资源管理器到当前 `00_库`。
- 保留 1.0.7 的内部采集筛选定位、中文按钮和数据质量报告。
## 1.0.7 — 2026-12-15

### 定位修正：评分回归内部采集筛选

- `score/grade` 回归内部采集筛选，不再作为用户可见的恶意度/关联等级。
- 主界面移除等级/分数徽章、详情评分、`#高关联样本` 快捷检索。
- 04 报告移除“结论：高危/中危/低危”，只保留静态线索与证据；说明不是安全结论。
- 02 不再生成高关联/高置信/高危结论等用户可见标签。
- `dataset.csv`/`dataset_v0` 字段改为 `selection_score/selection_grade/selection_confidence`，注明内部筛选。
- 03 说明内部采集筛选分，不是风险评级。
- 更新器增强：等待同一安装目录的所有 CATCHER 实例退出；安装器使用 `/FORCECLOSEAPPLICATIONS`；安装后最多等待 60 秒确认新 exe，避免因文件延迟替换/杀毒扫描误触发回滚。
## 1.0.6.2 — 2026-12-15

### 外部验证后调整采集阈值

- PE 外部 pilot：20 malware/20 benign，AUC 0.49（95% CI 0.31–0.675），无区分力。
- APK 外部 pilot：10/10，AUC 0.63（95% CI 0.36–0.88），仅弱信号。
- 不修改评分权重，避免 n=20/10 过拟合；保留低置信度结论。
- 默认采集 `min_score` 从 7.0 下调到 3.0，避免 7.0 下 APK/PE 全部被丢弃；等级阈值仍为 A≥8.5/B≥7/C≥5/D≥3/E<3。
- 新增 `docs/外部验证_2026-12-15.md`。
## 1.0.6.1 — 2026-12-15

### 数据导出修复

- 修复 1.0.6 数据按钮点击后 ImageFont 未定义导致 dataset_v0 生成失败。
- Pillow 仍按需导入；图表生成恢复正常。
- 保留 1.0.6 的中文按钮、数据质量报告、应用内更新。
## 1.0.6 — 2026-12-15

### 性能、界面汉化与数据质量

- 主界面右上角按钮全部改为中文：索引/设置/更新/批量/数据/封包/文档。
- Pillow 改为按需导入，降低主界面启动内存与加载时间。
- 聚合优先读取 01 metadata，修复 SCALE 家族字段退化。
- 新增 `data_quality.md`：SHA/等级一致性/家族字段/重复检查。
- 保留 1.0.5.1 的公开更新源、数据迁移、7z vault、Credential Manager、rekey。
- 论文级效度仍需 ground truth/人工标注；本版只提升数据一致性与可追溯性。
## 1.0.5.1 — 2026-12-15

### 更新源引导版

- 默认更新源指向公开更新库 NCG1223/CATCHER-UP_DATE 的 latest.json。
- 1.0.5 用户需手动升级一次 1.0.5.1，之后可应用内更新。
- 保持 1.0.5 的数据布局和 7z/迁移逻辑。
- 不再需要手动设置 CATCHER_UPDATE_URL。
## 1.0.5 — 2026-12-11

### 数据持续 + 应用内更新

- 程序目录与用户数据分离：新装/升级使用 `UserData`，更新只替换 `app`。
- 旧 1.0.1–1.0.4 的 `00_库` 自动复制迁移，旧库保留作回滚。
- 新增 HTTPS `latest.json` + Ed25519 验签 + SHA256 校验的更新客户端。
- 新增 `updater.ps1`：等待退出、替换 `app`、健康检查后删除旧版；失败回滚。
- 新增 UPDATE 按钮；1.0.4 用户需手动安装一次 1.0.5。
- 保持旧 vault、metadata、manifest、报告、dataset 可读。
- 不做 Authenticode；Windows 10/11 x64。


## 1.0.4 — 2026-12-10

### 安全加固版：Credential Manager / key_id / rekey / 临时清理

- Windows Credential Manager 存取 vault 密码，环境变量仍可用。
- manifest 增加 key_id；SCALE 回填 table_path/report_path/key_id。
- `vault --rekey` 支持批量换密码；先校验新 vault 再替换。
- SCALE 临时目录固定到 `00_库/.work`，启动清理残留；迁移改为两阶段删除。
- SCALE 增加阶段进度回传；保留 1.0.3 的 batch/FTS5/聚合。
- 仍未做 Authenticode；2000 provider 分页仍受 MalwareBazaar API 限制。

## 1.0.3 — 2026-12-10

### 2000 规模批处理 + 更新内容公告

- 新增本地“更新内容公告”：启动时展示当前版本变更，支持查看完整 CHANGELOG。
- 新增 01 `batch`：`--total/--batch/--resume`、manifest 状态、断点恢复、失败隔离。
- 新增每样本 7z AES-256 头加密 vault、`migrate-vault` CLI 与 `SCALE` 批处理入口。
- 新增 02 FTS5 检索（不可用时自动回退 LIKE），保持 `LibraryIndex.search()` 兼容。
- 新增去重/家族/聚合：`dataset.csv`、`batch_summary.md`、`duplicate_of`、`family_id`。
- 保留 1.0.2 的 VAULT、评级统一、双表、证据报告与 dataset_v0。
- provider 抓取仍受 MalwareBazaar 单次 50 条限制；2000 样本验收以本地分批/合成基准为准，文档不虚报。

## 1.0.2 — 2026-12-09

### 安全与交付修正版

- VAULT：00_库 AES-256 加密封包/解包，可删除明文。
- 评级统一：01 grade_for / 02 `#高关联样本` >=7.0 / 06 UI 同口径。
- 01 默认 min_score=7.0，多抓候选并丢弃低分样本。
- 03 同时生成 8-Sheet 技术版与 5-Sheet v0 交付版。
- 04 报告增加证据与置信度行。
- DATA：dataset_v0.csv、feature_distribution.png、dataset_v0_report.md。
- 签名密钥移出工作树，构建时外部注入。

## 1.0.1 — 2026-12-09

### 首个发行版

- CATCHER 桌面控制台、启动动画、内置说明书、关于本软件。
- EULA/NOTICE、Nuitka 原生编译、Inno Setup 安装包、权限与安全确认。










