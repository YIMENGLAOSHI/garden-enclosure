# G1 复合封装便携存储样机 · 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-enclosure/commits/main) · **千界花园 G1 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

给现成商用 USB/M.2 存储设备做**可拆换复合外壳**：抗摔、可控温、可拆卸迭代；不造存储芯片。

**规范文档**：[`docs/立项说明书.md`](docs/立项说明书.md)、[`docs/专利立项论文.md`](docs/专利立项论文.md)、[`docs/结项报告.md`](docs/结项报告.md)。模板：`templates/`；纪律：`docs/数据纪律.md`；复用：`docs/复用矩阵.md`；台账：`ledger/ledger.csv`。

> `patents/` 下的专利说明书草案为**公开模板**（供任何人申请专利参考），本账号不申请专利、不持有相关权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | G1 复合封装便携存储样机：合成热源法迭代热结构 + 分级跌落 + 数据哈希校验；含 HAMR 采购验证工作包 |
| 所属体系 | 千界花园 G1 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 28 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `garden-enclosure/` `ledger/` `patents/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `garden-enclosure/` | 工具子目录：`verify_drop.py`（SMART + SHA-256 校验并写台账） |
| `docs/` | 立项说明书、结项报告、专利立项论文、HAMR 采购验收清单 |
| `templates/` | 预注册模板、阶段门评审表 |
| `patents/` | 发明专利说明书草案 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 语法与台账自检（与 CI 一致）
python3 -m compileall -q .

# 对任意镜像文件做一次完整性校验（会追加一行台账，先用副本试跑）
cp ledger/ledger.csv /tmp/ledger.csv
python3 garden-enclosure/tools/verify_drop.py --image /tmp/img.bin \
  --project G1 --batch E3 --device-id SSD-001 --prereg test --operator tester \
  --ledger /tmp/ledger.csv
```

**未在本机验证**：
- 真实跌落/温循判据需要 SMART 可用块设备（`--device`）与真机批次；本机只用普通文件跑通了校验与写账路径，仪器侧结果记 **NOT_VERIFIED**。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-stage-gate](https://github.com/YIMENGLAOSHI/garden-stage-gate) | 预注册模板来源 |
| [garden-forecast-null](https://github.com/YIMENGLAOSHI/garden-forecast-null) | 预测基线 |
| [garden-archive-decision](https://github.com/YIMENGLAOSHI/garden-archive-decision) | 选型上游 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
