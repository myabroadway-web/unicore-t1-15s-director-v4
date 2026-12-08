# V4 变更清单

- 分支：`design/t1-15s-visual-director-v4-20261208`
- 基线提交：`22c901c2`（V3 方案，`design/t1-15s-visual-director-v3-20261207`）
- 提交日期：2026-12-08
- 性质：**纯文档交付。未渲染、未拍摄、未采购、未新增依赖、未改动生产代码。**

---

## 1. 新增文件

| 文件 | 说明 |
|---|---|
| `01-t1-15s-visual-director-v4.md` | V4 完整导演方案：四镜结构、开头三秒独立设计、逐秒分镜、事实与合规对照表、素材来源与许可、声音设计、配音时间轴匹配、验收标准 |
| `02-capability-and-automation-gaps-v4.md` | 现有能力（含实测证据）、8 项真实缺口、自动化可行性判定、5 项设计风险 |
| `changed-files.md` | 本文件 |
| `SHA256SUMS.txt` | 上述三份文档的 SHA-256 校验值 |

## 2. 修改文件

无。本分支相对基线 `22c901c2` 只新增上述文件。

## 3. 生产代码零改动核查

执行命令与结果（2026-12-08，本机）：

```powershell
git status --short -- unicore-video/src unicore-video/scripts unicore-video/package.json
# 输出：仅 ?? unicore-video/scripts/__pycache__/（Python 运行缓存，非源码）

git diff --name-only 22c901c2 -- unicore-video/src unicore-video/scripts unicore-video/package.json
# 输出：（空）
```

结论：`unicore-video/src`、`unicore-video/scripts`、`package.json` 相对基线零差异。

## 4. 未做的事（明确声明）

- 未下载 ambientCG Paper001 / Wood051 贴图。
- 未新建纸张 2.5D 镜头组件。
- 未制作任何拟音、低频铺底或配乐。
- 未渲染任何帧、未导出任何视频。
- 未修改 `unicore-video` 生产工程任何文件。
- 未安装任何 npm 依赖，未下载或运行任何模型。