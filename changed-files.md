# V4 变更清单

- 分支：`design/t1-15s-visual-director-v4-20261208`
- 基线提交：`22c901c2`（V3 方案，`design/t1-15s-visual-director-v3-20261207`）
- 提交日期：2026-12-08
- 性质：**纯文档交付。未渲染、未拍摄、未采购、未新增依赖、未改动生产代码。**

---

## 1. 新增文件

| 文件 | 说明 |
|---|---|
| `01-t1-15s-visual-director-v4.md` | V4 完整导演方案：四镜结构、开头三秒独立设计、逐秒分镜、事实与合规对照表、素材来源与许可、声音设计、配音时间轴匹配、验收标准；含 §5.5 金额口径修正、§5.7 四镜空间连续性 |
| `02-capability-and-automation-gaps-v4.md` | 现有能力（含实测证据）、8 项真实缺口、自动化可行性判定、5 项设计风险、验收证据边界、样片阶段产出清单 |
| `03-frame-by-frame-0-3s.md` | 0–3 秒 90 帧逐帧设计稿：纸张层次、两个数字的屏幕坐标与字号、机位距离与俯角、字幕出现帧；由参数曲线计算生成 |
| `changed-files.md` | 本文件 |
| `SHA256SUMS.txt` | 上述四份文档的 SHA-256 校验值 |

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

## 5. V4.1 修订记录（2026-12-08，回应独立验收意见）

| 验收意见 | 本次修订 |
|---|---|
| 43 倍不能当精确比例 | 删除全部比例上屏；文档写明 2,592,200 ÷ 60,000 = 43.2033…；张数只作厚度装置 |
| 两个金额性质不同，不能暗示因果 | 新增 §5.5：同屏性质标注（代理服务费 / 追缴税款 + 罚款）、禁止箭头与因果词、S2 补「滞纳金另计」 |
| 需要 0–3 秒逐帧设计稿 | 新增 `03-frame-by-frame-0-3s.md`，90 帧逐帧表 |
| 四镜要有连续空间与运动 | 新增 §5.7：单一空间、单机位、三次有物理动机的运镜转场 |
| SHA256/字体不能证明视觉效果 | `02` 新增 §6 证据边界、§7 样片阶段产出清单 |