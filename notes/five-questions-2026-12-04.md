# research-writing-skill 五问审计（2026-12-04）

- 审计对象：`research-writing-skill` @ `90356d0946e7`（审计前 HEAD；本轮修复后另提交）
- 环境：Linux / Python 3.12.3；全程本地 CPU，无联网、无长跑
- 验收基线：`python3 -m pytest -q` → `12 passed in 0.37s`；`python3 eval/run_cases.py` → `20/20 cases passed`
- 机器资源闸：`python3 scripts/resource-guard.py --check` → `exit=0`

## 1. 把性能提升 100 倍

**基线（审计前 HEAD 的 `parse_sections`，30k 行合成正文）**

```
old median 0.564s  new median 0.186s  speedup 3.03x
split+loop+join（同文本，正则全空转） median 0.0032s
```

**做了什么**：`scripts/pdf_parser.py:35-78` 的 6 节 × 23 条正则原本每行 `re.match(pattern_string, ...)`；
改为模块级一次性 `re.compile`（`scripts/pdf_parser.py:105-123`）并复用同一匹配器，`parse_sections` 与
`extract_abstract` 都走它。输出逐字相等（`equal=True`，30k 行）。

**真实倍数 3.03x，不是 100x。** 100x 目标 = 5.64 ms，而纯 `split+loop+join` 下限已是 3.2 ms
（53% 预算），剩余 0.186 s 中 96% 是「每行 23 条正则」；除非先判断「短行才可能是标题」这类
启发式，否则不可能再降两个数量级。裁决：**部分采纳**（3x 采用；100x 记为不可达，瓶颈
`scripts/pdf_parser.py:165-190`）。启发式短路未采纳：会把长标题论文判错，收益换正确性不划算。

## 2. 删掉一半代码，保留所有功能

**不采纳。** 证据：

```
 285 scripts/pdf_parser.py
 592 scripts/scholar_search.py
 160 eval/run_cases.py
  70 tests/test_repo_hygiene.py
  97 tests/test_scripts_and_repo.py
1204 total
```

- `scripts/*.py` 仅 877 行、15 个顶层函数；死代码扫描（逐 `def` 在整个仓库 `grep -w`）结果
  `UNREFERENCED?` 零条，删一半只能删功能：`scholar_search.py` 592 行里含 arXiv/Crossref/Semantic
  Scholar/OpenAlex 四源适配 + 三种引文格式，砍半必须砍源或砍格式（违反「保留所有功能」）。
- Markdown 11466 行是产品本体（19 个 skill + 14 个 legacy module），不是可删代码；`CLAUDE.md`
  明确 `modules/` 是兼容层，删了破坏平台入口。
- 裁决：**不采纳**，没有可删的死代码/重复抽象；强行凑 50% 只能靠删功能，按题面第 2 条作废。

## 3. 找出所有潜在边界条件和逻辑漏洞

按类枚举（每类给判据/复现）：

| 类别 | 查了什么 | 结论 |
|---|---|---|
| 输入域 | 裸标题、带编号标题、行内摘要、空文本、CRLF、中文标题 | **2 个真 bug，已修**（见下） |
| 并发 | 两个函数是否共享可变状态 | 纯函数、无全局可变状态；CLI 单进程，无并发面 |
| 失败注入 | 不存在文件、非 PDF 文件、加密 PDF | 不存在文件有 clean error；**非 PDF 直接抛 `pymupdf.FileDataError` traceback**（未修，见待办） |
| 资源上限 | 摘要 2000 字符 / 50 行、正文 10000 字符、summary 500 字符 | 均有硬上限，无 OOM 面 |
| 时序 | 是否有 sleep/重试/超时 | 脚本无重试；`scholar_search` 网络超时另仓审计 |
| 权限 | `--json`/`--output` 覆盖已有文件 | 静默覆盖；低风险，未改（写文件是显式参数） |

**真 bug 1（本轮头号发现）：标准裸 IMRaD 标题不被识别。**
修复前实测：`Methods -> ['other']`、`Results -> ['other']`、`Discussion -> ['other']`，
8 个标准标题里 3 个落进 `other`；`README.md` 承诺「Parse IMRaD sections」。
根因：`scripts/pdf_parser.py:35-78` 只写了 `^2\.?\s*methods?$` 这类带编号模式（Introduction 例外）。
修复：加 `^methods?$` / `^results?$` / `^discussions?$` 与 `^\d+\.?\s*(...)$`，测试
`tests/test_scripts_and_repo.py:86`。修复后同一探针：`{'Methods': ['methods'], 'Results': ['results'], 'Discussion': ['discussion'], '5 Conclusion': ['discussion']}`。

**真 bug 2：行内摘要整段丢失。**
`extract_abstract("Abstract: We study X and report Y.\n1 Introduction\nBody.")` 修复前返回 `''`
（把 `Abstract:` 当纯标题，`abstract_start = i+1` 跳过本行文本）；`parse_sections` 同样丢掉该行。
修复：`match_section_header` 返回标题行剩余文本（`scripts/pdf_parser.py:115-123`），两处调用方拼接。
测试 `tests/test_scripts_and_repo.py:78`。

**真 bug 3（未修）：重复节标题覆盖前文。**
`parse_sections("Results\nfirst\nResults\nsecond")` → `{'results': 'second'}`，`first` 丢失
（`scripts/pdf_parser.py:182` 直接赋值）。不修理由：合并语义（追加 vs 取最后）需产品决定，
且真实论文重复 Results 概率低；已列入待办。

**真 bug 4（未修）：坏 PDF 抛原始 traceback。**
`printf 'not a pdf' > /tmp/fake.pdf && python3 scripts/pdf_parser.py /tmp/fake.pdf` →
`pymupdf.FileDataError` + 栈，exit 1。不修理由：需要定「加密/损坏」两种错误的退出码与提示语，列入待办。

**测试套自身漏洞：PP-01 把 bug 固化成 expected。**
`eval/cases.jsonl` PP-01 的问题是「裸 Methods 会不会被识别」，expected 却是 `1`（即修复前的
1 个 section）。本轮按题面语义改为 `2`，并在报告中标注：这是**纠正 characterization 断言**，
不是放宽门禁（题库仍 20 条全跑、无 skip）。TS-01 数测试函数的 expected 也随新增测试 6→8，属同一类
「快照断言」，已列入待办改成「关键测试名存在」而非计数。

裁决：**采纳**（2 个输入域 bug 已修 + 回归测试）；4 类无命中/无并发面已给判据；3 个未修项进待办。

## 4. 假设无限时间，重审技术方案

**如果今天重做**：不用「纯文本 + 正则逐行」切节，改为一次 `page.get_text("dict")` 读版面块，
用字号/加粗/居中判标题，正文只扫一遍；节边界与标题文本来自同一棵块树，行内摘要、重复标题、
无编号标题天然不需要特例。`parse_sections(text)` 保留为纯文本降级路径，供测试与无 PyMuPDF 场景。

**当前方案最贵的决定**：把「标题识别」建在扁平文本的正则表上（`scripts/pdf_parser.py:35-78`）。
它便宜，但把版面信息丢在 `extract_text`（`scripts/pdf_parser.py:81-88`）之前，后续每个边界
（裸标题/行内摘要/重复标题）都只能靠加正则补丁；正则表已 23 条，继续加会互相误伤。

**真该改 vs 只是优雅**：版面法对「无编号 Methods/Results/Discussion」是**真该改**（已实测 3/8
标题失效，正则补丁只是止血）；对「行内摘要」也是真该改。迁移成本：新增约 80-120 行块解析 +
保留旧路径，半天；回滚点 = 本 commit 前的 `git` 历史，旧函数不动即可回滚。
**与第 1/2 条交叉**：版面法会让本轮 3x 微优化失效（dict 解析更慢），但 Q2 的「无可删代码」结论不变；
因此本轮只做 3x 止血，不启动迁移。

裁决：**部分采纳**（方向记录在案；本轮不迁移，理由=收益集中在少数论文格式、成本半天且需真 PDF 样本验证）。

## 5. 以顶级工程师标准打磨

已做（可验证）：

| 项 | 现状证据 | 改法 | 验证 |
|---|---|---|---|
| 裸 IMRaD 标题 | `parse_sections("Methods\ntext")` → `['other']` | 补 6 条模式 | 新测试 + 探针全绿 |
| 行内摘要 | `extract_abstract("Abstract: X")` → `''` | 保留标题行剩余文本 | 新测试 |
| 正则重复编译 | 每行 23 次 `re.match(str)` | 模块级 `re.compile` | 0.564→0.186 s，输出相等 |

未做（有判据，进待办）：

1. `CLAUDE.md:106` 仍写「There is no dedicated unit-test framework」，但 `tests/` + `eval/` 已存在
   （`python3 -m pytest -q` → 12 passed）——文档漂移。
2. `Makefile:6-7` 的 `eval` 目标只跑 `pytest tests -q`，不跑 `eval/run_cases.py`；`.github/workflows/pr-checks.yml`
   也不跑这套 20 题（`grep -rn run_cases .github/ Makefile` 无命中）——CI 漏掉最像验收的套件。
3. `import fitz` 触发 `The fitz API is deprecated... Use import pymupdf`——依赖升级前先兼容双导入。
4. `summarize_text` 按 `[。.!?]` 切句会把小数切开：`"We had 0.5 mg"` → `"We had 0. 5 mg"`（实测），
   且中英句号混用 `. ` 拼接；修法需定输出口径，未动。
5. 坏 PDF/加密 PDF 的 clean error + 退出码。
6. `eval/cases.jsonl` 的 TS-01 是测试函数计数快照（本轮 6→8 两次改 expected），建议改成断言关键
   测试名存在。

裁决：**采纳**（3 项已改并验证）；6 项待办均带判据。

## 待办 / 未做

- [ ] `scripts/pdf_parser.py:81,91` 捕获 `pymupdf.FileDataError`/加密错误，给 `Error: cannot open PDF: ...` + exit 2，并加测试。
- [ ] 重复节标题合并语义（追加 vs 覆盖）定策略后修 `scripts/pdf_parser.py:182`。
- [ ] `summarize_text` 切句：保护小数/缩写，统一中英句末标点。
- [ ] `CLAUDE.md:106` 更新测试现状；`Makefile` 与 PR CI 接入 `python3 eval/run_cases.py`。
- [ ] `import fitz` → 兼容 `import pymupdf as fitz`（消除弃用警告）。
- [ ] TS-01 改为「关键测试函数名存在」断言，避免合法新增测试即红。
- [ ] 用真实 PDF（含无编号标题/行内摘要）回归；本轮只用合成文本，未测真实 PDF 版面。
- [ ] Q1 的 100x 只在 `parse_sections` 单函数上讨论；整条 CLI 还含 PDF 解码 I/O，未测端到端。

**一句话总结**：先修「标准裸 IMRaD 标题被归入 other」——它让 README 承诺的核心能力在常见论文格式上
静默失效，修复成本 6 行 + 1 条测试，已在本轮完成。
