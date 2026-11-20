# Appeal —— 对医疗保险拒赔提出申诉

[English](README.md) | 简体中文

**保险公司说“不”，Appeal 帮你写一封能换来“是”的申诉信。**

上传拒赔通知书的照片或 PDF，Appeal 会读取内容，查找保险公司自己的承保政策、相关临床证据以及适用的申诉规则，构建最有力且真实可信的论证，并起草一封可以直接寄出的申诉信。信中的每一条论点都附有引用来源并经过核验。同时你还会得到：申诉截止日期（附日历提醒）、证据清单，以及一份可交给医生填写的“医疗必要性证明信”模板。

> 参赛赛道：**最佳应用与智能体（Best Apps and Agents）** · Nebius × NVIDIA 全球 AI 黑客松
> 基于 **Nebius Token Factory** 上的 **NVIDIA Nemotron** 构建，证据检索由 **Tavily** 提供。

![结果页面](docs/screenshot-result.png)

## 为什么重要

保险公司每天都在拒赔，而大多数被拒的患者从未提出申诉——尽管申诉的成功率往往不低。患者放弃申诉并不是因为理由不充分，而是因为流程不透明：通知书晦涩难懂、政策用语陌生、截止日期隐蔽，也不知道哪些证据真正有用。Appeal 能在大约一分钟内，把一封令人困惑的信变成清晰的行动计划和一封专业的申诉信。

## 工作原理：每一步都使用“恰到好处”的 Nemotron 模型

| 步骤 | 做什么 | 模型（Nebius Token Factory） |
|---|---|---|
| 1. 读取 | 读取扫描件或照片，以结构化 JSON 提取保险公司、编码、拒赔原因原文、引用的政策和日期 | **Nemotron 3.5 Super VL**（视觉） |
| 2. 分诊 | 判断拒赔类型（医疗必要性、事先授权、网络外等），用通俗语言解释，并规划检索 | **Nemotron 3.5 Lightning**（快速、低成本） |
| 3. 检索 | 并行搜索保险公司的承保政策、临床指南（仅限权威域名）以及联邦/州申诉规则 | **Tavily Search API** |
| 4. 策略 | 最难的推理环节：患者是否满足保险公司自身的标准？拒赔在程序上有哪些漏洞？还缺少哪些证据？论点只能引用检索到的来源 | **Nemotron 3 Ultra** |
| 5. 起草 | 正式申诉信，以及医生用的医疗必要性证明信模板。未知信息一律写成 `[占位符]`，绝不编造 | **Nemotron 3 Super** |
| 6. 核验 | 逐条核对信中每个 `[n]` 引用与其来源是否一致，并标出缺乏依据的说法 | **Nemotron 3 Super** |

关键设计取舍：

- **Ultra 只在最关键处运行一次。** 读取、分诊和 JSON 修复都交给能胜任的最小模型。“How it was built”标签页会逐步展示所用模型、token 数和延迟。
- **从结构上保证有据可依。** 策略步骤只能看到编号的 Tavily 来源；引用不存在来源编号的内容会在代码中被直接删除，其余引用再由另一个模型核验。
- **截止日期安全。** 信中印明的截止日期始终优先；如未注明，Appeal 会按保险计划类型采用保守且明确标注的默认值，并建议提前一周寄出，同时生成 `.ics` 日历提醒。
- **默认保护隐私。** 上传内容只在单次请求的内存中处理，不写入磁盘，也不记录日志。
- **实时流式输出。** 每一步都通过服务器推送事件（SSE）实时显示在界面上，用户能看到智能体如何工作，而不是盯着加载动画。

## 运行方法

```bash
git clone <本仓库> && cd appeal
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # 填入 NEBIUS_API_KEY 和 TAVILY_API_KEY
export $(grep -v '^#' .env | xargs)
python -m app.check_models      # 确认你的账号可用的 Nemotron 模型 ID
uvicorn app.main:app --reload   # 打开 http://localhost:8000
```

点击 **Try a sample letter** 即可运行 `samples/sample_denial.png` 中的虚构示例。

如果没有配置密钥，应用会以**示例模式**启动，回放一次录制好的运行过程，方便浏览界面；界面上会明确标注为示例。设置 `DEMO_MODE=off` 可强制使用实时模式。

### Docker / Nebius 部署

```bash
docker build -t appeal . && docker run -p 8000:8000 --env-file .env appeal
```

部署到 Nebius AI Cloud 的说明见 [docs/DEPLOY.md](docs/DEPLOY.md)。

### 测试

```bash
pip install pytest && pytest -q
```

测试覆盖截止日期逻辑、对推理模型输出的稳健 JSON 解析、示例回放，以及在模拟网络调用下的完整实时流水线，并检查模型路由是否正确、指向不存在来源的引用是否被过滤。

## 项目结构

```
app/
  main.py        FastAPI 服务、SSE 流式输出、.ics 接口
  pipeline.py    六步智能体流水线
  llm.py         Token Factory 客户端、JSON 修复、按模型统计的用量账本
  research.py    Tavily 证据收集与来源编号
  prompts.py     全部提示词
  deadlines.py   截止日期规则与日历导出
  demo_data.py   录制的示例运行（虚构数据）
static/          Web 前端（无需构建）
samples/         用于演示的虚构拒赔通知书
tests/
```

## 技术栈

- 通过 **Nebius Token Factory**（兼容 OpenAI 的 API）调用 **NVIDIA Nemotron**（3.5 Super VL、3.5 Lightning、3 Super、3 Ultra）
- **Tavily** Search API：实时、可引用的证据
- FastAPI、PyMuPDF、原生 JS/CSS

## 免责声明

Appeal 不是律师或医生，不提供法律或医疗建议，只是帮助用户自行撰写申诉信。寄出前请仔细审阅每一封信。示例中的保险公司、投保人和各类编号均为虚构。

## 许可证

MIT，详见 [LICENSE](LICENSE)。
