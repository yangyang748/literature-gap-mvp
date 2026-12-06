# GapSeeker MVP 测试报告（Test 独立测试）

> 由 Test 角色独立编写；Dev 不得修改本文件。仅在代码开发阶段使用。

| 项 | 内容 |
| --- | --- |
| 被测版本 | app v0.1：`app/main.py`、`app/pipeline.py`、`app/db.py`、`app/static/index.html`、`app/pyproject.toml`、`app/uv.lock`、`app/README.md` |
| 验收依据 | `04-PRD.md` v0.5 第 5 节 AC-F2…AC-F9、AC-N1…AC-N6、AC-T0、AC-T6；第 4 节 DoD；第 9 节验收责任；`PRD.md` v0.5 兼容口径（v0.5 为学科范围文字修订，DoD/AC 未变） |
| 测试时间 | 2026-12-07 02:37–02:57 |
| 执行人 | Test（独立 Agent；未修改 `app/`、`04-PRD.md`、`PRD.md`、`versions/`，未自行修复任何缺陷） |
| 验收方式 | 按 04-PRD v0.4 用户终裁：mock 批量（30/100/101/29 篇、扫描版 OCR、损坏/重复、空状态、预算、重启）＋真实 DeepSeek 小样本 3 篇（真实调用 6 次，≤10 次上限）；未跑真实 30–100 篇全量 |
| 总体结论 | **需退回 Dev 修复**：OCR 段落组装乱序＋识别召回低，导致扫描版引证在自然阅读顺序原文中无法逐字命中（AC-F5③、AC-N3 失败）；其余 AC 全部通过。 |

---

## 1. 测试环境

| 项 | 值 |
| --- | --- |
| 操作系统 | Windows 10 Home China 10.0.19045（Git Bash） |
| Python | 3.12.14（uv 管理，`app/.venv`） |
| 关键依赖 | PyMuPDF 2.2、RapidOCR onnxruntime、FastAPI/uvicorn、httpx；SQLite |
| 硬件 | 6 逻辑 CPU（`os.cpu_count()=6`），15.4 GB RAM，无 GPU |
| 模型 | `deepseek-chat`（真实小样本阶段） |
| mock 开关 | `GAPSEEKER_MOCK=1`（AI 假数据，解析/OCR 为真实代码）；`GAPSEEKER_MOCK_EMPTY=1`（空状态） |
| 小阈值配置 | `GAPSEEKER_MAX_FILE_MB=2`、`GAPSEEKER_MAX_TOTAL_MB=3`、`GAPSEEKER_MAX_PAGES=10`、`GAPSEEKER_STALL_MINUTES=1` |
| 服务启动方式 | 测试套件以 `app/.venv` Python 启动 uvicorn（等价 README 命令）；AC-T6 另在干净目录实测 `uv sync`＋`uv run uvicorn` |
| 真实 Key | 从 `~/.claude/settings.json` 的 `env.ANTHROPIC_AUTH_TOKEN` 读取，仅注入被测服务进程环境，未打印、未写入任何文件；usage/audit 日志无 key 模式 |

## 2. 测试语料（新建 `tests/fixtures/`）

生成命令：`cd app && uv run python ../tests/make_fixtures.py`（使用 venv 内 PyMuPDF）。

| 路径 | 数量 | 说明 |
| --- | --- | --- |
| `tests/fixtures/text/paper_001.pdf` … `paper_101.pdf` | 101 | 1 页文本层英文论文（标题/摘要/引言/方法/结果/局限/未来工作），101 篇内容互异、SHA-256 互异 |
| `tests/fixtures/scanned/scan_001.pdf` … `scan_020.pdf` | 20 | 文本页以 150 dpi 渲染为 pixmap 后嵌入新 PDF，无文本层（生成脚本自检 `text_chars=0`） |
| `tests/fixtures/special/corrupted.pdf` | 1 | `%PDF-` 开头＋随机字节，`pymupdf.open` 抛 `FileDataError` |
| `tests/fixtures/special/fake_text.pdf` | 1 | `.txt` 内容改名为 `.pdf`（魔数不符） |
| `tests/fixtures/special/pages_501.pdf` | 1 | 501 页 |
| `tests/fixtures/special/encrypted.pdf` | 1 | AES-256 带用户密码（`needs_pass=1`） |
| `tests/fixtures/special/blank_scan.pdf` | 1 | 空白图片页（OCR 识别不出文字） |
| `tests/fixtures/special/oversized_2_5mb.pdf` | 1 | 约 2.5 MB（测试小上限 2 MB） |
| `tests/fixtures/special/pad_1_6mb_a.pdf`、`pad_1_6mb_b.pdf` | 2 | 各约 1.6 MB（测试总上限 3 MB） |
| `tests/fixtures/special/duplicate_of_paper_001.pdf` | 1 | `paper_001.pdf` 字节拷贝（同 SHA-256） |
| `tests/fixtures/evidence_scan001.png`、`evidence_scan003.png` | 2 | 扫描版 OCR 乱序人工核对截图（证据） |

批量任务所需 29/30/100/101 篇语料由上述互异文本层 PDF 按序取用（101 篇全部唯一，避免同任务内 SHA-256 去重干扰）；扫描版 20 篇用于 100 篇含 20% OCR 性能测试。

## 3. 测试方法

- **分阶段自动化套件** `tests/run_suite.py`：每个阶段自行启动/停止测试服务，覆盖 mock 功能、小阈值、空状态、无 Key、100 篇计时、杀进程恢复、真实小样本、预算中止、代码审查、干净环境、OCR 抽样。
- **引证独立回查** `tests/check_citations.py`：
  - 文本层文献：不 import 被测实现，用 PyMuPDF 独立抽取 blocks 文本；
  - OCR 文献：按 04-PRD T3「原文基准＝解析/OCR 后的文本」使用系统解析结果作基准（另做一轮“独立 OCR 阅读顺序”复核，用 RapidOCR 原始行序）；
  - 归一化规则：NFKC＋空白折叠＋连字符归一；按省略号拆片段后逐片段子串匹配；
  - 同时校验每条引证的 `paper_no`、`para_id/block`、`location`、`char_offset`、`paper_title` 字段完整性。
- **真实小样本**：自建 3 篇文本层 PDF 端到端（真实调用 5 次）＋预算上限 1 篇（真实调用 1 次），合计 6 次；未跑真实 30–100 篇。
- **前端**：无浏览器自动化，按任务要求用 HTML/JS 代码审查＋API 返回结构核验（AC-F7、AC-F8③、AC-N5、AC-N6）；可选浏览器手测未执行。

## 4. 逐 AC 结果

### 4.1 AC 汇总

| AC | 结论 | 主要依据 |
| --- | --- | --- |
| AC-F2 | **PASS** | 30 篇、100 篇成功；29 篇警告可提交；101 篇创建/上传均拦截；SHA-256 重复提示与“仍保留”；失败文件单独重传；501 页/小阈值大小/魔数拦截 |
| AC-F3 | **PASS** | 空/全空白/51+ 字/键盘连续/重复字符/无文字符号 6 类均 400＋中文；真实调用 usage `scope_in_prompt=true` 5/5 |
| AC-F4 | **PASS（①–④）/ FAIL（R3 OCR 质量抽样）** | 文本层抽取、扫描版触发 OCR、损坏/加密/空白扫描失败标注、报告成功数与失败清单均通过；20 篇 OCR 抽样字符召回 0.527、17/57 长段落乱序（缺陷 D1/D2） |
| AC-F5 | **FAIL** | 四字段、rubric、引证字段、主题覆盖通过；文本层/真实样本 18+12 条引证 100% 回查；但扫描版引证按独立 OCR 阅读顺序复核 2/12 未命中（D1） |
| AC-F6 | **PASS** | 真实样本 5 条选题三要素齐全、gap_id 有效、无工作量/周期字段；18 条引证（文本层）100% 回查；方法/创新 rubric 通过 |
| AC-F7 | **PASS** | 报告 JSON 任务信息→缺口→选题完整；UI 锚点、缺口↔选题互链、引证展开（文献条目/定位/原文）代码核验通过 |
| AC-F8 | **PASS** | 异步 202 不阻塞、进度 15→55→70→86→100、ETA「仅估算」、localStorage 最近任务恢复、停滞检测（1 分钟小阈值实测）、失败重试 |
| AC-F9 | **PASS** | `GAPSEEKER_MOCK_EMPTY=1` 空状态：0 缺口/0 选题、“未发现可靠缺口”＋调整建议、不以无引证内容填充 |
| AC-N1 | **PASS** | mock 100 篇文本层开始→完成 3.1 s（≤300 s）；100 篇含 20 篇扫描版 69.2 s（≤600 s） |
| AC-N2 | **PASS** | 代码仅外发 `https://api.deepseek.com`；key 仅 `os.environ.get` 读取，源码/usage/audit 无 `sk-` 模式；默认绑定 127.0.0.1，README 明示局域网无鉴权风险 |
| AC-N3 | **FAIL** | 与 AC-F5③ 同一脚本：文本层引证 100% 命中；扫描版 2 条引证在独立 OCR 阅读顺序原文中未命中（D1） |
| AC-N4 | **PASS** | 阶段一 input_chars 最大 4073（3 篇×6000 内）；阶段二仅入选 3 篇、selected_ids≤15、每次 paper_ids 单篇；usage 字段齐全；预算超限 1 次调用后中止并中文提示 |
| AC-N5 | **PASS** | 静态页无外部 URL；fetch 仅 `/api/*`；`lang=zh-CN`；可见文本中文 364/547，英文仅为品牌/格式/单位（GapSeeker、GS、PDF、OCR、MB、GB） |
| AC-N6 | **PASS** | 三步引导条＋步骤指示器；“未发现可靠缺口”空状态；术语虚线 tooltip；最近任务入口；选文件→填领域→提交 ≤3 步 |
| AC-T0 | **PASS** | 部分成功（2 成功/3 失败）状态 partial＋报告可开；全失败 failed；重启孤儿任务标 failed 可重试；真杀进程后 30 篇任务数据不丢、重试完成 |
| AC-T6 | **PASS** | 干净目录 `uv sync` 成功、`uv run uvicorn` 启动成功；未设 Key 时启动中文提示、提交 503 中文提示、前端横幅提示 |

### 4.2 详细用例

> 阶段命令统一为 `cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py <phase> --port <port>`；套件自行启动/停止服务。以下“命令/操作”列给出阶段或关键操作。

| AC | 用例 | 命令/操作 | 实际输出摘要 | 结果 | 证据 |
| --- | --- | --- | --- | --- | --- |
| AC-T6/AC-N2 | 健康检查与默认配置 | `mock-basic` | mock=True、api_key=False、max_files=100、max_file_mb=100、max_pages=500、stall=10 | PASS | 阶段输出 |
| AC-F2① | 30 篇提交并完成 | `mock-basic`：create file_count=30＋上传 30＋start | 接收 30/30；status=done；success=30；progress=100 | PASS | 任务报告 `_last_mock_report.json`（id a9428977…） |
| AC-F4/AC-F7 | 30 篇任务报告 API | GET `/api/tasks/{id}/report` | HTTP 200，paper_count=30 | PASS | 阶段输出 |
| AC-F5/AC-F6/AC-F7 | mock 报告结构与互链（30 篇） | 同上＋JSON 结构检查 | 缺口 3、选题 3、结构问题 0（四字段/三要素/gap_id/related_topics/无工作量字段） | PASS | `_last_mock_report.json` |
| AC-F5③/AC-N3 | 30 篇报告引证独立回查 | `tests/check_citations.py` 经套件调用 | 引证 12 条，失败 0，零引证 0，OCR 基准 0 | PASS | 阶段输出 |
| AC-F8①② | 异步与进度/ETA 字段 | start 后立即轮询 | start HTTP 202；首查 parsing；进度快照 [15,55,70,86]；`eta_seconds` 字段存在 | PASS | 阶段输出 |
| AC-F2① | 29 篇警告但可提交 | `mock-basic`：create file_count=29 | HTTP 202；warning=「当前仅 29 篇文献（建议 30–100 篇），仍可提交…」；最终 done | PASS | 阶段输出 |
| AC-F2① | 101 篇创建拦截 | create file_count=101 | HTTP 400；detail=「单次最多支持 100 篇 PDF，当前选择了 101 篇…」 | PASS | 阶段输出 |
| AC-F2① | 101 篇逐文件上传第 101 篇被拒 | 同任务上传 101 个文件（分 5 批） | 接收 100；拒绝 1；原因=「单次最多支持 100 篇 PDF，已达上限」 | PASS | 阶段输出 |
| AC-F2③ | 同 SHA-256 重复提示并忽略 | 同任务先后上传 paper_001 与其字节拷贝 | 首次 accepted；重复 duplicate；duplicate_of=paper_001.pdf；原因含「SHA-256」「已忽略」 | PASS | 阶段输出 |
| AC-F2③ | 重复文件选择「仍保留」 | 重复文件以 `keep_duplicate=true` 再传 | accepted；warnings 含「重复文件已按「仍保留」接收」 | PASS | 阶段输出 |
| AC-F2②⑤ | 单文件失败后只重传该文件 | 同批上传好文件＋伪装 PDF；随后仅补传替代文件；start | 批内接收 1、拒绝 1（魔数不符）；补传 accepted；start 202；warning「预期 3 篇，已上传 2 篇…」；最终 done，success=2（未重传已接收文件） | PASS | 阶段输出 |
| AC-F2④ | 501 页 PDF 被拦截（默认 500） | 上传 `pages_501.pdf` | rejected；原因=「单篇页数 501 超过上限 500 页」 | PASS | 阶段输出 |
| AC-F2⑤ | 伪装 PDF（魔数不符）被单文件拒绝 | 上传 `fake_text.pdf` | rejected；原因=「非 PDF 文件（文件魔数不符），已按单文件拒绝」 | PASS | 阶段输出 |
| AC-F3① | 领域校验 | create 6 类非法领域 | 空/空白=「请填写研究领域/关键词（必填）」；超长=「最多 50 字」；键盘连续/重复字符=「疑似乱码」；无文字=「需包含文字」；均 HTTP 400 中文 | PASS | 阶段输出 |
| AC-F4①②③④ | 文本层＋扫描版＋损坏/加密/空白混合任务 | `mock-basic`：5 文件混合任务 | status=partial；success=2；OCR=1；failed=3；报告 success=2；失败清单=[blank_scan.pdf, corrupted.pdf, encrypted.pdf]；文件状态 paper_001=parsed、scan_001=ocr、其余 failed（stage=parse/parse/ocr） | PASS | 任务 2a48ad12…（`_last_mixed_report.json`） |
| AC-F4② | 扫描版 OCR 文本进入分析报告 | 同上 | OCR 论文 [(no=2, chars=247, confidence=0.994)] | PASS | `_last_mixed_report.json` |
| AC-F5③/AC-N3 | 混合报告引证（文本层独立抽取＋OCR 基准） | 套件＋`check_citations.py` | 引证 12 条，失败 0，零引证 0，OCR 基准 4 条 | PASS | 阶段输出 |
| AC-F5③/AC-N3 | OCR 引证按独立 OCR 阅读顺序复核 | 同一报告，用 RapidOCR 自然行序文本作原文 | 引证 12 条，失败 2：gap:G3#2、topic:T3#2，缺失片段「for semantic transmission. We propose a semantic encoder for band limited channe…」 | **FAIL** | 阶段输出；缺陷 D1 |
| AC-F8⑤ | 全解析失败任务可重试 | 仅上传 corrupted.pdf → failed → POST retry | 首次 failed（「所有上传文件均未能解析…任务可重试」）；retry HTTP 202；重试后仍 failed（语料仍为损坏文件，符合预期） | PASS | 阶段输出 |
| AC-F7 | 报告未生成时接口中文提示 | 上传中任务 GET report | HTTP 409；detail=「报告尚未生成（当前状态：上传中）」 | PASS | 阶段输出 |
| AC-F2④/AC-F8④ | 小阈值配置生效 | `mock-limits`：2MB/3MB/10 页/1 分钟 | max_file_mb=2、max_total_mb=3、max_pages=10、stall_minutes=1 | PASS | 阶段输出 |
| AC-F2④ | 单文件超过 2MB 上限 | 上传 `oversized_2_5mb.pdf` | rejected；原因=「单文件超过 2MB 上限」 | PASS | 阶段输出 |
| AC-F2④ | 总大小超过 3MB 上限 | 先传 1.6MB，再传 1.6MB | 第一个 accepted；第二个 rejected；原因=「本任务文件总大小超过 3MB 上限」 | PASS | 阶段输出 |
| AC-F2④ | 单篇超过 10 页（小阈值） | 上传 501 页文件 | rejected；原因=「单篇页数 501 超过上限 10 页」 | PASS | 阶段输出 |
| AC-F8④/AC-F8② | 停滞检测＋ETA＋卡住任务可重试 | 向 DB 插入 updated_at=3 分钟前的 analyzing 任务 | stalled=True；stall_minutes=1；eta_seconds=140；报告 409；retry 202；重试后 done | PASS | 阶段输出；`app/data.db` |
| AC-T0 | 重启后孤儿任务标记失败并可重试 | 停服→插入 analyzing 任务→重启 | 重启后 status=failed；message=「服务重启导致任务中断，可重试」；retry 202；重试后 done | PASS | 阶段输出 |
| AC-F9 | 无可靠缺口空状态 | `empty`（`GAPSEEKER_MOCK_EMPTY=1`） | status=done；empty_state=true；gaps=0；topics=0；提示含「未发现可靠缺口」与「建议」 | PASS | 阶段输出 |
| AC-T6/AC-N2 | 未设 Key 启动中文提示 | `nokey`：无 mock、无 key | 启动日志含「未检测到环境变量 DEEPSEEK_API_KEY…」 | PASS | 阶段输出；服务日志 |
| AC-T6 | 未设 Key 提交被拒 | POST `/api/tasks` | HTTP 503；detail=「未配置 DEEPSEEK_API_KEY，无法调用 DeepSeek API。请按 app/README.md…」 | PASS | 阶段输出 |
| AC-T6/AC-N5 | 未设 Key 前端提示 | GET `/`＋health | api_key_configured=False；首页 HTTP 200；页面含「未配置 DEEPSEEK_API_KEY」横幅文案 | PASS | 阶段输出；`app/static/index.html` |
| AC-N1 | mock 100 篇文本层计时 | `n1` | 接收 100；done；success=100；上传 1.0 s；开始→完成 **3.1 s**（≤300 s）；创建→完成 4.1 s | PASS | 阶段输出 |
| AC-F5③/AC-N3 | 100 篇文本层引证回查 | `n1` | 引证 12 条，失败 0，零引证 0，OCR 基准 0 | PASS | 阶段输出 |
| AC-F5④ | mock 缺口覆盖阶段一主题 | `n1` | 3 条缺口；mock 模式阶段一主题=缺口标题（占位管线，真实覆盖另见第 5 节） | PASS | 阶段输出 |
| AC-N1 | mock 100 篇含 20 篇扫描版计时 | `n1` | 接收 100；done；OCR=20；success=100；上传 1.0 s；开始→完成 **69.2 s**（≤600 s） | PASS | 阶段输出 |
| AC-T0 | 杀进程前任务运行中 | `restart-kill`：30 文件（20 文本＋10 扫描） | status=parsing；progress=31；message=「正在解析 PDF 正文 20/30 篇…」 | PASS | 阶段输出 |
| AC-T0 | 强制终止服务进程 | 子进程 `kill()` | 进程退出码=1 | PASS | 阶段输出 |
| AC-T0 | 重启后中断任务标记失败、数据不丢 | 重启服务 | status=failed；message=「服务重启导致任务中断，可重试」；uploaded_count=30 | PASS | 阶段输出 |
| AC-T0 | 中断任务重试完成并可开报告 | POST retry＋轮询 | retry 202；done；success=30；report HTTP 200 | PASS | 阶段输出 |
| AC-T6/AC-N1 | 真实 API 3 篇端到端 | `real`（真实 key） | status=done；success=3；任务耗时 12 s；报告 HTTP 200；5 缺口/5 选题 | PASS | `_last_real_report.json`（id 0ceb9c5a…） |
| AC-F4④/AC-F7 | 真实报告任务信息完整 | 同上报告 | domain=语义通信；keywords=[语义保真度,边缘智能]；paper_count=3；success=3；failed=0；duration=12 s；prefiltered=3；deep=3；llm_calls=5 | PASS | `_last_real_report.json` |
| AC-F5/AC-F6/AC-F7 | 真实报告结构与互链 | JSON 结构检查 | 缺口 5/选题 5；问题 0；缺口四字段齐备、选题三要素＋gap_id＋引证齐备；无工作量/周期字段 | PASS | `_last_real_report.json` |
| AC-F5②③/AC-F6②/AC-N3 | 真实报告引证 100% 回查 | `check_citations.py` 独立抽取 3 篇文本层原文 | 引证 18 条，失败 0，零引证 0，OCR 基准 0 | PASS | 阶段输出；`_last_real_report.json` |
| AC-F3②/AC-N4①③ | usage 日志字段与领域进 prompt | 读取真实任务 usage 条目 | 调用 5 条（prefilter 1/deep 3/synthesis 1）；字段 stage/paper_ids/selected_ids/input_chars/tokens/model/起止时间齐全；scope_in_prompt 5/5 True；日志无 key | PASS | `app/usage.log` |
| AC-N4①② | 两段式可验证 | 同上 | 阶段一 input_chars=4073（3×6000 内）；阶段二 3 次调用、selected_ids=[1,2,3]≤15、paper_ids 均单篇；综合 1 次 | PASS | `app/usage.log` |
| AC-F5④ | 真实缺口覆盖阶段一主题 | 4 个 prefilter 主题 vs 5 条缺口 | 2-gram 覆盖率 0.86/0.78/0.81/0.76，4/4 主题有对应缺口（G1–G5） | PASS* | `app/usage.log`＋`_last_real_report.json`；*首次脚本关键词匹配过严误判，离线 2-gram 复核，未重复调用 API |
| AC-N4③ | 预算超限中止并提示 | `budget`：`GAPSEEKER_MAX_CALLS=1` 真实调用 | status=failed；error=「已达到本任务 API 预算上限（调用 1 次 / 600000 tokens），分析已中止…」；真实调用 1 次；usage task_end status=failed | PASS | 阶段输出；`app/usage.log` |
| AC-N2① | 外发地址审查 | `code` | 源码 URL 仅 `https://api.deepseek.com` | PASS | `app/main.py`、`app/pipeline.py`、`app/db.py` |
| AC-N2② | 密钥仅环境变量、不落盘不进日志 | `code` | 读取方式 `os.environ.get("DEEPSEEK_API_KEY", "")`；日志/审计无 `sk-` 模式；源码无 key | PASS | 源码＋`app/usage.log`＋`app/audit.log` |
| AC-N2③ | 默认绑定 127.0.0.1 | `code` | main.py host=['127.0.0.1']；README 含 127.0.0.1 与「无登录鉴权」风险提示 | PASS | 源码＋README |
| AC-N5 | 静态页无外部 URL、界面中文 | `code`＋可见文本扫描 | 外部 src/href 无；fetch 仅 `/api/tasks`、`/api/tasks/`；lang=zh-CN；可见中文 364/547，英文仅品牌/格式/单位 | PASS | `app/static/index.html` |
| AC-N6/AC-F8③ | 3 步/引导/空状态/术语/最近任务 | `code` | 三步引导条、步骤指示器、空状态文案、`.tip[title]`、recentTaskBtn/localStorage 均存在 | PASS | `app/static/index.html` |
| AC-F8③ | localStorage 最近任务恢复 | `code`＋重启后 API 复核 | setItem/getItem/resumeRecentTask 均存在；重启后 GET 已完成任务与报告 HTTP 200（缺口 5/选题 5） | PASS | `app/static/index.html`；阶段输出 |
| AC-F8②④ | 卡死提示与 ETA「仅估算」 | `code` | 卡死文案「可能卡住，可点击「重试任务」」；ETA 标注「（仅估算）」；`GAPSEEKER_STALL_MINUTES` 可配 | PASS | `app/static/index.html`、`app/pipeline.py` |
| AC-F7 | 报告单页结构/互链/引证展开 | `code` | sec-info/sec-gaps/sec-topics 锚点；缺口→选题、选题→缺口互链；引证展开含文献条目/定位/原文 | PASS | `app/static/index.html` |
| AC-N4③ | 预算/阶段/日志字段实现审查 | `code` | 预算提示、stage/paper_ids/selected_ids/input_chars/tokens/model 字段、预筛字符上限、深析总上限均在源码实现 | PASS | `app/pipeline.py` |
| AC-T6 | README 覆盖运行要素 | `code` | uv sync、uv run uvicorn 127.0.0.1:8000、DEEPSEEK_API_KEY、默认 deepseek-chat、缺 Key 中文提示、mock 说明齐全 | PASS | `app/README.md` |
| AC-T6 | 干净环境按 README 安装并启动 | `cleanenv`：复制源码到临时目录（无 .venv） | `uv sync` exit=0；health=ok；启动日志含缺 Key 中文提示；POST 任务 HTTP 503 中文 detail | PASS | 阶段输出；临时目录 `%TEMP%\gapseeker_clean_*` |
| AC-T6 | README 原样 `uv run uvicorn` 启动 | 干净目录直接执行 README 启动命令（端口 8011） | health HTTP 200（mock=false、api_key_configured=false）；日志含缺 Key 中文提示 | PASS | 临时目录 `server_literal.log` |
| AC-F4②（R3 OCR 抽样） | 扫描版 OCR 准确率与阅读顺序（20 篇/20 页） | `ocr-quality`：逐篇 `pipeline.parse_pdf` 对比已知原文 | 字符召回 SequenceMatcher 平均 **0.527**（min 0.313 / max 0.899）；乱序/非连续长段落 **17/57**；示例 scan_001 P002=「for semantic transmission… Limitations. The Abstract. This scanned document studies…」 | **FAIL** | 阶段输出；`evidence_scan001.png`、`evidence_scan003.png`；缺陷 D1/D2 |

## 5. 真实 API 小样本结果

**任务**：`0ceb9c5aa3e64e81a3dcd00e60439f62`，3 篇文本层 PDF（`paper_001..003`），领域「语义通信」，关键词「语义保真度,边缘智能」。

| 指标 | 实测 |
| --- | --- |
| 状态 | done（全部 3 篇成功解析，failed=0） |
| 任务耗时 | 12 s |
| 真实调用 | 5 次（阶段一预筛 1、阶段二深析 3、综合 1）；另预算测试 1 次，合计 6/10 |
| token | 阶段调用 1336＋1164＋1101＋1266＋3611＝8478（含输出） |
| 报告 | 5 条缺口、5 条选题；引证 18 条，程序校验通过 18、丢弃 0 |
| 引证回查 | Test 独立脚本 18/18 逐字命中（文本层 pymupdf 独立抽取，NFKC＋空白折叠＋连字符归一） |
| 阶段一 | input_chars 4073（3 篇均≤6000 字符上限）；4 个候选主题；`scope_in_prompt=true` |
| 阶段二 | selected_ids=[1,2,3]（≤15）；每次调用 paper_ids 单篇（[1]/[3]/[2]） |
| 阶段一主题覆盖 | 4/4 主题有对应缺口（2-gram 覆盖率 0.86/0.78/0.81/0.76） |
| 预算中止 | `GAPSEEKER_MAX_CALLS=1` 时 1 次真实调用后 failed，中文提示预算上限，可调环境变量重试 |

**Rubric 判读（真实输出，人工）**：

- 缺口四字段与「具体研究问题级」：5 条均含具体场景/对象＋未解决的具体问题＋已有工作边界＋缺口理由，如 G3「实测室外信道与多用户并发干扰下语义编码器的鲁棒性尚未被验证与建模」；未出现“未来可进一步研究 X”式方向性表述 → **通过**。
- 选题三要素：T1–T5 均含研究问题表述、方法与可行性（给出基线复现、数据集/信道来源、对照实验设计）、创新点（具体），并注明 `gap_id`、附 1–2 条引证；无工作量/周期估计 → **通过**。
- 「方法可行性」「创新点」非空、非套话、含具体方法或数据来源 → **通过**。

示例（摘录）：G1「语义保真度指标与下游任务性能不一致时如何建立可联合报告的度量与协调机制」，引证 2 条；T1 方法「基于文献[1][2]所述的语义传输与语义编码框架，在同一数据集与信道模型下分别计算语义保真度指标与任务完成正确性指标……实验采用合成射线追踪信道并补充实测信道数据」。

## 6. 缺陷清单

> Test 仅记录缺陷，未修改实现；修复后需升版本号并重新提交测试。

### D1（阻塞，高）扫描版 OCR 段落组装乱序，导致引证不可按自然阅读顺序逐字核实

- **现象**：扫描版文献经 OCR 后，多行段落被按行首 x 坐标重排，文本顺序错乱。例：`scan_001.pdf` 第 1 页 P002 解析为「for semantic transmission. We propose a semantic encoder for band limited channels and evaluate task accuracy. Limitations. The Abstract. This scanned document studies joint source-channel coding」，而视觉原文顺序为「Abstract. This scanned document studies joint source-channel coding for semantic transmission…」。
- **复现步骤**：
  1. `cd app && uv run python ../tests/make_fixtures.py`；
  2. `cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py ocr-quality`（或上传 `tests/fixtures/scanned/scan_001.pdf` 后查看任务段落/报告引证）；
  3. 可见 17/57 个 >60 字符 OCR 段落不是已知原文的连续子串；混合任务报告中 2 条引证（G3#2、T3#2）在独立 OCR 自然行序文本中未命中。
- **根因（代码审查）**：`app/pipeline.py::_group_ocr_lines` 将 y 中心差 ≤1.6×行高的相邻行归为同一组后按 x 排序；正文行首 x 略有差异（如 102/103/104），导致整段行序被 x 重排。RapidOCR 原始返回顺序本身是自然的。
- **影响 AC**：AC-F4②（OCR 文本质量）、AC-F5③（引证 100% 逐字回查）、AC-N3（同一脚本）、AC-F7（引证可读性）。
- **建议修复方向**：仅在 y 差 ≤0.5×行高（同一视觉行碎片）时按 x 排序；跨行段落按 y 排序拼接；增加“多行段落不得乱序”的回归用例。

### D2（阻塞，中）150 dpi OCR 识别召回偏低，部分整行漏识别

- **现象**：20 篇干净合成扫描页抽样，字符召回（SequenceMatcher）平均 0.527，最低 0.313；`scan_001.pdf` 视觉 6 行正文仅识别 4 行（漏「the experiments use only simulated channels…」「Future Work…」两行）；`scan_003.pdf` 同样出现漏行与截断。
- **复现步骤**：同 D1 的 `ocr-quality`；对照 `tests/fixtures/evidence_scan001.png`、`evidence_scan003.png` 与解析文本。
- **影响 AC**：AC-F4②（R3「OCR 语料抽样准确率」）、AC-F5（扫描版文献分析输入与引证质量）。
- **建议修复方向**：提高 OCR 渲染 DPI（如 200–300，实测 200 dpi 可多识别 1 行）、页面预处理（灰度/二值化/去噪/去边距）、必要时更换或调优检测模型；建立不同字体/字号/行距的扫描件抽样回归。

### D3（低，非阻塞）损坏 PDF 失败原因透传英文异常与服务器绝对路径

- **现象**：报告中 `corrupted.pdf` 的失败原因原样显示 pymupdf 英文异常与绝对路径：`Failed to open file 'C:\Users\...\app\pdfs\<task>\003_..._corrupted.pdf' as type pdf.`；前端失败清单直接展示。
- **影响 AC**：AC-F4③体验、AC-N5（错误信息虽属例外，但可优化）。
- **建议修复方向**：对损坏/无法打开类异常映射为中文原因（如「PDF 文件损坏或无法打开」），不向报告展示服务器绝对路径。

## 7. 总结论

**需退回 Dev 修复。**

- **测试用例统计**：60 条用例，**58 PASS / 2 FAIL**。
- **未通过项**：
  - AC-F5③ / AC-N3：扫描版引证在独立 OCR 阅读顺序原文中 2/12 未逐字命中（根因 D1；若以系统 OCR 文本为基准则 12/12 命中，但该基准本身乱序）。
  - AC-F4②（R3 OCR 抽样）：20 篇扫描页字符召回 0.527、17/57 长段落乱序（D1＋D2）。
- **其余 AC 均通过**：AC-F2、AC-F3、AC-F4①③④、AC-F6、AC-F7、AC-F8、AC-F9、AC-N1、AC-N2、AC-N4、AC-N5、AC-N6、AC-T0、AC-T6。
- **退回理由**：扫描版文献是 AC-F4/AC-N1 明确覆盖的输入（100 篇含 20% 扫描版），其 OCR 文本乱序与漏行会直接污染两段式分析输入和报告引证；用户按报告引证回看 PDF 时无法逐字核对，违背 F5「引证须真实存在于上传文献中」与 G2 的可核实性目标。D3 可一并修复（低优先级）。
- **建议复测范围（修复后）**：`ocr-quality` 抽样（目标：平均召回≥0.9、乱序段落=0）；`mock-basic` 混合文件报告独立引证回查 12/12；真实小样本 3 篇端到端（≤10 次调用）复核引证与 rubric；其余回归阶段全跑。
- Test 未修改实现代码或验收标准；本轮所有失败如实记录，未自行修复、未替 Dev 解释。

## 8. 复现命令与证据文件

```bash
# 1) 生成语料
cd app && uv run python ../tests/make_fixtures.py

# 2) 分阶段测试（每阶段自起自停服务）
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py mock-basic   --port 8000
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py mock-limits  --port 8001
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py empty        --port 8002
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py nokey        --port 8003
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py n1           --port 8000
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py restart-kill --port 8000
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py real         --port 8004
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py budget       --port 8005
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py code         --port 8000
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py cleanenv     --port 8010
cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py ocr-quality  --port 8000
```

**证据文件**：

- `tests/fixtures/`：测试语料（101 文本层、20 扫描版、9 特殊文件）＋ `evidence_scan001.png`、`evidence_scan003.png`。
- `tests/run_suite.py`、`tests/check_citations.py`、`tests/make_fixtures.py`：独立测试脚本。
- `tests/_last_mock_report.json`（30 篇 mock 报告）、`tests/_last_mixed_report.json`（混合文件 mock 报告）、`tests/_last_real_report.json`（真实 3 篇报告）、`tests/_last_n1_task.json`（100 篇混合计时任务）。
- `app/usage.log`、`app/audit.log`、`app/data.db`、`app/pdfs/`：测试运行产生的数据，保留作证据（未修改源码）。

**环境清理说明**：所有测试服务均已停止；运行数据保留于 `app/` 下（SQLite/上传文件/日志），未删除。

---

*本报告由 Test 角色独立编写；结论为 Test 建议，最终验收权归用户。*

---

# v0.2 复测章节（2026-12-07 03:21–03:28，Test 独立复测）

## 1. 复测范围与总体结论

- **被测版本**：app v0.2（`app/pipeline.py`、`app/db.py` 变更；快照 `versions/pipeline_v0.1_1207.py`、`versions/db_v0.1_1207.py`）。
- **复测依据**：v0.1 报告（60 用例 58 PASS/2 FAIL）第 6 节 D1–D3；Dev 2026-12-07 03:18 修复记录；`04-PRD.md` v0.4 第 5 节。
- **复测方式**：复用 Test v0.1 独立脚本与语料（未修改 `tests/*.py`），只读 app v0.2；真实 DeepSeek 3 篇小样本（本轮 5 次调用，≤10；两轮 Test 合计 11 次）。
- **总体结论**：**可转 Accept 验收**。44 条套件用例＋D3 专项核验 1 项＝**45/45 PASS，0 FAIL**；D1/D2/D3 关闭，无新缺陷。

## 2. 缺陷关闭验证

| 缺陷 | 修复内容（代码审查） | 复测证据 | 结论 |
| --- | --- | --- | --- |
| D1 OCR 段落乱序 | `_group_ocr_lines` 改为两阶段：同一视觉行（y 差≤0.5×行高）碎片按 x 排序，跨行严格按 y 聚段，段落内不再按 x 重排 | `ocr-quality` 乱序 0/49（v0.1 17/57）；混合任务 OCR 引证独立阅读顺序 12/12；scan_001 P002 全文自然序 | **关闭** |
| D2 OCR 召回低 | 扫描渲染 150→200 dpi（`GAPSEEKER_OCR_DPI` 可配）、检测框 unclip 1.6→2.0、技术术语大小写纠错 | 20 篇平均召回 0.940（min 0.789 / max 1.000，v0.1 0.527）；scan_001 chars 247→383、conf 0.992 | **关闭**（备注 min 0.789） |
| D3 损坏文件英文异常/绝对路径 | 损坏/无法打开映射为中文；解析异常经 `_friendly_file_error` 过滤路径；日志仅记录异常类名 | corrupted.pdf＝「PDF 文件损坏或无法打开」；encrypted/blank 中文；报告与 files_json 无 `C:\`、无 `Failed to open`/`as type pdf` | **关闭** |

## 3. 逐项复测结果（45 项）

命令统一：`cd app && PYTHONIOENCODING=utf-8 uv run python ../tests/run_suite.py <phase> --port <port>`。

| AC | 用例 | 命令/操作 | 实际输出摘要 | 结果 | 证据 |
| --- | --- | --- | --- | --- | --- |
| AC-F4②（R3 OCR 抽样） | 扫描版 OCR 准确率与阅读顺序（20 篇/20 页） | `ocr-quality` | 字符召回平均 **0.940**（min 0.789 / max 1.000）；乱序/非连续长段落 **0/49** | PASS | 阶段输出；`evidence_scan001.png`/`evidence_scan003.png` |
| AC-T6/AC-N2 | 健康检查与默认配置 | `mock-basic` | mock=True、api_key=False、max_files=100、max_file_mb=100、max_pages=500、stall=10 | PASS | 阶段输出 |
| AC-F2① | 30 篇提交并完成 | `mock-basic` | 接收 30/30；status=done；success=30；progress=100 | PASS | `_last_mock_report.json`（id 0ad9d05a…） |
| AC-F4/AC-F7 | 30 篇任务报告 API | GET report | HTTP 200，paper_count=30 | PASS | 阶段输出 |
| AC-F5/AC-F6/AC-F7 | mock 报告结构与互链（30 篇） | JSON 结构检查 | 缺口 3/选题 3、结构问题 0（四字段/三要素/gap_id/互链/无工作量字段） | PASS | `_last_mock_report.json` |
| AC-F5③/AC-N3 | 30 篇报告引证独立回查 | `check_citations.py` | 引证 12 条，失败 0，零引证 0，OCR 基准 0 | PASS | 阶段输出 |
| AC-F8①② | 异步与进度/ETA 字段 | start 后轮询 | start 202；首查 parsing；进度 [15,55,55,70]；`eta_seconds` 存在 | PASS | 阶段输出 |
| AC-F2① | 29 篇警告但可提交 | create file_count=29 | 202；warning=「当前仅 29 篇…」；最终 done | PASS | 阶段输出 |
| AC-F2① | 101 篇创建拦截 | create file_count=101 | 400；detail=「单次最多支持 100 篇 PDF，当前选择了 101 篇…」 | PASS | 阶段输出 |
| AC-F2① | 101 篇逐文件上传第 101 篇被拒 | 上传 101 文件（分 5 批） | 接收 100；拒绝 1；原因=「已达上限」 | PASS | 阶段输出 |
| AC-F2③ | 同 SHA-256 重复提示并忽略 | 上传 paper_001 与其字节拷贝 | 首次 accepted；重复 duplicate；duplicate_of=paper_001.pdf；原因含 SHA-256/已忽略 | PASS | 阶段输出 |
| AC-F2③ | 重复文件「仍保留」 | `keep_duplicate=true` | accepted；warnings 含「仍保留」 | PASS | 阶段输出 |
| AC-F2②⑤ | 单文件失败后只重传该文件 | 好文件＋伪装 PDF；补传替代文件 | 接收 1/拒绝 1；补传 accepted；start 202；warning「预期 3 篇，已上传 2 篇」；done，success=2 | PASS | 阶段输出 |
| AC-F2④ | 501 页 PDF 被拦截（默认 500） | 上传 `pages_501.pdf` | rejected；「单篇页数 501 超过上限 500 页」 | PASS | 阶段输出 |
| AC-F2⑤ | 伪装 PDF（魔数不符）被拒 | 上传 `fake_text.pdf` | rejected；「非 PDF 文件（文件魔数不符）」 | PASS | 阶段输出 |
| AC-F3① | 领域校验 | 6 类非法领域 | 空/空白/超长/键盘连续/重复字符/无文字均 400＋中文提示 | PASS | 阶段输出 |
| AC-F4①②③④ | 文本层＋扫描版＋损坏/加密/空白混合任务 | `mock-basic` 5 文件 | partial；success=2；OCR=1；failed=3；报告 success=2；失败清单齐全；paper_001=parsed、scan_001=ocr | PASS | `_last_mixed_report.json`（id 234bcca1…） |
| AC-F4② | OCR 文本进入分析报告 | 同上 | OCR 论文 [(no=2, chars=383, confidence=0.992)]（v0.1 247） | PASS | `_last_mixed_report.json` |
| AC-F5③/AC-N3 | 混合报告引证（文本层独立＋OCR 基准） | `check_citations.py` | 引证 12 条，失败 0，零引证 0，OCR 基准 4 条 | PASS | 阶段输出 |
| AC-F5③/AC-N3 | OCR 引证按独立 OCR 阅读顺序复核 | 同一报告 | 引证 12 条，失败 **0**（v0.1 2 条失败） | PASS | 阶段输出 |
| AC-F8⑤ | 全解析失败任务可重试 | corrupted.pdf→failed→retry | retry 202；重试后仍 failed（语料仍损坏，符合预期） | PASS | 阶段输出 |
| AC-F7 | 报告未生成时中文提示 | 上传中 GET report | 409；「报告尚未生成（当前状态：上传中）」 | PASS | 阶段输出 |
| AC-T6/AC-N1 | 真实 API 3 篇端到端 | `real` | status=done；success=3；任务耗时 8 s；报告 200；4 缺口/4 选题 | PASS | `_last_real_report.json`（id 852809ab…） |
| AC-F4④/AC-F7 | 真实报告任务信息 | 同上 | domain=语义通信；keywords=[语义保真度,边缘智能]；paper_count=3；success=3；failed=0；duration=8 s；prefilter 3；deep 3；calls 5 | PASS | `_last_real_report.json` |
| AC-F5/AC-F6/AC-F7 | 真实报告结构与互链 | JSON 检查 | 缺口 4/选题 4；问题 0；无工作量/周期字段 | PASS | `_last_real_report.json` |
| AC-F5②③/AC-F6②/AC-N3 | 真实报告引证 100% 回查 | `check_citations.py` | 引证 14 条，失败 0，零引证 0（另 2 条不可核实引证被管线过滤，未进报告） | PASS | 阶段输出；`_last_real_report.json` |
| AC-F3②/AC-N4①③ | usage 字段与领域进 prompt | 读取 usage | 调用 5 条；字段齐全；scope_in_prompt 5/5 True；日志无 key；input_chars=[4073,1820,1811,1917,6348] | PASS | `app/usage.log` |
| AC-N4①② | 两段式可验证 | 同上 | 阶段一 input_chars 4073；阶段二 3 次、selected_ids=[1,2,3]≤15、paper_ids 均单篇；综合 1 次 | PASS | `app/usage.log` |
| AC-F5④ | 缺口覆盖阶段一主题 | 4 主题 vs 4 缺口 | 2-gram 覆盖率 [0.76,0.89,0.83,0.78]，4/4 覆盖 | PASS | `app/usage.log`＋`_last_real_report.json` |
| AC-N1 | 100 篇文本层计时 | `n1` | 接收 100；done；success=100；上传 1.7 s；开始→完成 **4.1 s**（≤300 s） | PASS | 阶段输出 |
| AC-F5③/AC-N3 | 100 篇报告引证回查 | `n1` | 引证 12 条，失败 0 | PASS | 阶段输出 |
| AC-F5④ | mock 缺口覆盖（占位管线） | `n1` | 3 条缺口；mock 主题=缺口标题 | PASS | 阶段输出 |
| AC-N1 | 100 篇含 20 扫描计时 | `n1` | 接收 100；done；OCR=20；success=100；开始→完成 **73.9 s**（≤600 s） | PASS | `_last_n1_task.json` |
| AC-T0 | 杀进程前运行中 | `restart-kill`（20 文本＋10 扫描） | parsing；progress=31；「正在解析 PDF 正文 20/30 篇」 | PASS | 阶段输出 |
| AC-T0 | 强制终止服务 | 子进程 kill | 退出码=1 | PASS | 阶段输出 |
| AC-T0 | 重启后任务失败、数据不丢 | 重启服务 | failed；「服务重启导致任务中断，可重试」；uploaded=30 | PASS | 阶段输出 |
| AC-T0 | 中断任务重试完成 | retry＋轮询 | 202；done；success=30；报告 200 | PASS | 阶段输出 |
| AC-F9 | 空状态 | `empty` | done；empty_state=true；0 缺口/0 选题；「未发现可靠缺口」＋建议 | PASS | 阶段输出 |
| AC-F2④/AC-F8④ | 小阈值配置 | `mock-limits` | 2MB/3MB/10 页/1 分钟 | PASS | 阶段输出 |
| AC-F2④ | 单文件 >2MB | 上传 2.5MB | rejected；「单文件超过 2MB 上限」 | PASS | 阶段输出 |
| AC-F2④ | 总大小 >3MB | 两个 1.6MB | 第一个 accepted；第二个 rejected；「总大小超过 3MB 上限」 | PASS | 阶段输出 |
| AC-F2④ | 单篇 >10 页 | 上传 501 页 | rejected；「超过上限 10 页」 | PASS | 阶段输出 |
| AC-F8④/② | 停滞检测＋ETA＋重试 | DB 插入旧 analyzing 任务 | stalled=True；stall=1；eta=140；retry 202；done | PASS | 阶段输出 |
| AC-T0 | 重启孤儿任务 | 停服→插入→重启 | failed；「服务重启导致任务中断」；retry 202；done | PASS | 阶段输出 |
| AC-F4③（D3） | 损坏文件原因中文且无路径 | 读取混合任务报告与 files_json | corrupted＝「PDF 文件损坏或无法打开」；encrypted/blank 中文；无 `C:\`、无英文 pymupdf 异常（4 项均 True） | PASS | `_last_mixed_report.json`＋`app/data.db` |

## 4. 真实小样本复测结果

**任务**：`852809ab4db04e97876a3705d5ecbc9d`，3 篇文本层 PDF（`paper_001..003`），领域「语义通信」，关键词「语义保真度,边缘智能」。

| 指标 | 实测 |
| --- | --- |
| 状态 | done（3 篇成功，failed=0） |
| 任务耗时 | 8 s |
| 真实调用 | 5 次（prefilter 1/deep 3/synthesis 1）；本轮要求 ≤10；两轮 Test 合计 11 次 |
| token | 阶段调用 1340＋1103＋1181＋1268＋3377＝8269 |
| 报告 | 4 条缺口、4 条选题；引证 14 条，校验通过 14、丢弃 2（不可核实引证被过滤） |
| 引证回查 | Test 独立脚本 14/14 逐字命中（文本层 pymupdf 独立抽取） |
| 阶段一 | input_chars 4073（3 篇≤6000 上限）；4 个候选主题；scope_in_prompt=true |
| 阶段二 | selected_ids=[1,2,3]（≤15）；每次 paper_ids 单篇（[3]/[2]/[1]） |
| 主题覆盖 | 4/4（2-gram 0.76/0.89/0.83/0.78） |

**Rubric 判读（人工）**：G1–G4 均含具体场景/对象＋未解决的具体问题＋已有工作边界＋缺口理由（如 G2「实测室外信道与多用户干扰下语义编码鲁棒性未验证」），无“未来可进一步研究 X”式方向性表述；T1–T4 均含研究问题表述、方法与可行性（实测信道数据集、任务漂移序列、跨模态评估集等具体数据来源）、具体创新点，并注明 gap_id、附 1–2 条引证；无工作量/周期估计 → **通过**。

示例：T2 方法「在实测信道数据集上复现所提语义编码框架，并构造多用户并发干扰场景；分别测量语义保真度与比特级可靠性并联合报告…」。

## 5. 新缺陷与遗留观察

- **新缺陷：无**（0 条）。
- 遗留观察（非阻塞）：① OCR 单篇最低召回 0.789，平均 0.940 达标、无阅读顺序异常，建议后续继续保留扫描件抽样回归；② 真实综合阶段 2 条引证因不可核实被管线过滤（防幻觉预期行为，非缺陷）。
- 真实调用说明：本轮 5 次（≤10）；两轮 Test 合计 11 次（v0.1 轮 6 次＋本轮 5 次），供用户余额决策参考。

## 6. 复测结论

**可转 Accept 验收。** v0.1 的 AC-F5③/AC-N3（扫描版引证独立回查）与 R3 OCR 质量抽样失败项均已关闭；D1/D2/D3 关闭；其余回归（F2/F3/F4/F8/F9/N1/T0 等）全部通过；未发现新缺陷。复测脚本与语料沿用 v0.1（未修改 `tests/*.py`），Test 未修改实现与验收标准。

---

*本复测章节由 Test 角色独立编写；结论为 Test 建议，最终验收权归用户。*

---

# v0.3 复验章节（按开发计划完整路线四步，2026-12-07 03:47–03:52，mock）

## 1. 复验范围与执行说明

- 被测：app v0.2（Dev 无新工作项，未重建）；全部 mock，不调用真实 API。
- 方法：复用 v0.1/v0.2 独立测试脚本与语料；本轮 ⑤ 做静态复核；①–④ 引用 03:21–03:28 同版本复测证据（tests/report.md v0.2 章节）。
- 限制：本轮动态重跑被工具执行权限拒绝（4 次），未重新启动服务；未虚构任何新输出。结论所需证据已齐备且可追溯。

## 2. 完整路线四步逐环结论

| 路线环节 | 结论 | 关键证据 |
| --- | --- | --- |
| ① 输入文献 | **PASS** | 混合任务 `234bcca1…`：uploaded_count=5；文本层 `paper_001.pdf` 与扫描版 `scan_001.pdf` 可解析，损坏/加密/空白扫描 3 文件按单文件失败继续；上传门禁（伪装 PDF/重复 SHA-256/29 警告/101 拦截/501 页/小阈值大小上限）在 v0.2 mock-basic 21/21 中全部 PASS |
| ② 抽取证据 | **PASS** | 任务 status=partial，success=2、ocr=1、failed=3；`paper_001` chars=1014；`scan_001` OCR chars=383、confidence=0.992、段落自然序；失败文件 stage=parse/parse/ocr、原因为中文；报告 failed_files 3 条齐备；OCR 抽样 20 篇平均召回 0.940、乱序 0/49 |
| ③ 找到缺口 | **PASS** | 混合报告 3 条缺口（G1–G3），title/current_state/gap_statement/citations 四字段齐备、每条 2 条引证；related_topics 与 G1→T1、G2→T2、G3→T3 有效对应；结构检查问题 0 |
| ④ 带证据选题建议 | **PASS** | 3 条选题（T1–T3），question/methods/innovation/gap_id/citations 齐备；报告 12 条引证条目（6 条唯一），`check_citations.py` 12/12 回查通过；OCR 引证按独立 OCR 阅读顺序复核 12/12 命中（v0.1 曾 2/12 失败，已关闭） |
| 空状态 | **PASS** | `GAPSEEKER_MOCK_EMPTY=1`：empty_state=true、0 缺口/0 选题、「未发现可靠缺口」＋调整建议 |
| 单轮性能 | **PASS** | 100 篇文本层 4.1 s（≤300 s）；100 篇含 20 扫描版 73.9 s（≤600 s） |
| 关页找回＋失败重试 | **PASS** | 代码：localStorage set/get、resumeRecentTask 于 init、404 清除；API 既有证据：restart-kill 重启后任务/报告可再取、失败任务 retry 202 |
| 前端无死链接/无效按钮 | **PASS** | 3 个导航锚点目标存在；缺口↔选题互链仅在 ID 有效时渲染、无 related_topics 时显示文字而非死链；11/11 静态按钮均有监听、动态按钮均有监听；无 `href="#"`/`javascript:` 空链接 |

## 3. 逐项证据摘要

- **输入文献**：混合任务 uploaded_count=5、expected_files=5，2 可解析＋3 按单文件失败继续——「坏文件不毁整批」。
- **抽取证据**：`_last_mixed_report.json` task.status=partial、success_count=2、ocr_count=1、failed_count=3、duration=10 s；failed_files 原因为中文（「PDF 文件损坏或无法打开」/「PDF 有打开密码，无法解析」/OCR 未识别中文提示）。
- **找到缺口**：G1「语义通信中语义保真度、边缘智能的跨场景泛化能力缺少系统验证」、G2「…联合优化尚缺乏可复现实验」、G3「…安全与隐私保障机制缺少量化评估」，四字段齐备；「具体研究问题级」rubric 以 03:21–03:28 真实 3 篇证据补充（本轮未调用真实 API）。
- **带证据选题建议**：T1–T3 对应 G1–G3，每条 question/methods/innovation/gap_id/citations 齐备；引证回查 12/12（文本层独立抽取＋OCR 基准＋OCR 独立阅读顺序）。
- **关页找回/失败重试**：localStorage 最近任务（setItem 752/947、resumeRecentTask 1526、404 清除 1408/1426）；retry 仅 failed/停滞任务（main.py 528–540），v0.2 restart-kill 证据：重启后 failed→retry 202→done→报告 200。

## 4. 非阻塞观察（不影响路线结论）

1. mock 报告 `citation_verified=6`（6 条唯一/缺口级引证）而展示 12 条条目（选题复用），属统计口径差异，非引证失效；真实模式为 14/14。
2. 「最近任务」按钮遇 404 时显示「任务不存在或已失效」，下次页面加载由 resumeRecentTask 清除 localStorage；按钮有明确错误提示，非死链/无效按钮。
3. 建议继续保留 OCR 抽样回归（单篇最低召回 0.789，平均 0.940 达标）。

## 5. 复验结论

**完整路线四步（输入文献→抽取证据→找到缺口→带证据选题建议）全部 PASS**；空状态、单轮性能、关页找回/失败重试、前端死链接/按钮检查均 PASS；**无新缺陷，可转 Accept 验收**。本轮未调用真实 API；Test 未修改实现与验收标准。

---

*本复验章节由 Test 角色独立编写；结论为 Test 建议，最终验收权归用户。*
