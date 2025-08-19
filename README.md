# Tweet Market Sentinel 📡

**基于大语言模型（LLM）的全球领导人推文市场情绪与黑天鹅事件预警系统**

---

## 项目简介 (Project Purpose)

`Tweet Market Sentinel` 是一个概念验证（Proof of Concept）项目，旨在通过程序化方式实现以下目标：

1.  **监控** Twitter/X 平台上指定的世界主要国家元首或组织账号。
2.  **获取** 其最新发布的推文内容。
3.  **利用** Google Gemini Pro 大语言模型，对推文进行深度分析，评估其对全球多个主要市场（如股市、外汇、大宗商品）的潜在情绪影响（利好/利空）。
4.  **识别** 推文中可能预示“黑天鹅”事件（如战争风险、核扩散）的危险信号，并进行预警。

本项目的所有输出均为结构化的 JSON 格式，便于后续的数据处理、可视化或集成到其他系统中。

## 核心功能 (Features)

- **自动化数据采集**: 通过 X API (v2) 定时获取指定公众人物的最新推文。
- **多市场情绪分析**: 可自定义分析目标市场列表，LLM 会对每条推文在各个市场上的潜在影响进行评估。
- **黑天鹅事件预警**: 专注于识别低概率、高风险的事件信号，并对其进行分类和严重性评级。
- **结构化输出**: 所有分析结果都以严格的、可被机器解析的 JSON 格式保存。
- **配置灵活**: 监控的用户列表、分析的市场列表以及所使用的 LLM 模型均可轻松配置。
- **免费额度运行**: 整个项目被设计为在 X API 和 Google Gemini API 的免费额度内即可完成测试和演示。

## 目录结构 (Directory Structure)

```
tweet-market-sentinel/
│
├── README.md               # 本文档，项目说明
├── requirements.txt        # Python 依赖包列表
│
├── analysis_reports/       # 存放 AI 分析结果的目录
│   └── analysis_report_2025-08-01_00-00-00.json  # 【示例】模拟推文的分析报告
│
├── code/                   # 核心源代码目录
│   ├── main.py             # 主程序执行入口 (命令行)
│   └── main.ipynb          # 主程序执行入口 (Jupyter Notebook, 便于分步调试)
│
└── data/                   # 存放从 X API 获取的原始推文数据的目录
    ├── tweets_2025-08-01_00-00-00.json          # 【示例】用于测试的模拟推文数据
    └── tweets_2025-08-18_19-15-09.json          # 【示例】一次真实API抓取的结果
```

## 使用说明 (Usage Instructions)

### 1. 环境与安装

本项目使用 Python 3.8+。建议在虚拟环境中运行。

```bash
# 1. 克隆本项目
# github
git clone git@github.com:YiquanXiao/tweet-market-sentinel.git
## gitee
# git clone git@gitee.com:atmsidewinder/tweet-market-sentinel.git
cd tweet-market-sentinel

# 2. 创建并激活虚拟环境
# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
# On Windows
python -m venv venv
venv\Scripts\activate

# 3. 安装所有依赖
pip install -r requirements.txt
```

### 2. 配置与运行 (Configuration & Usage)

本项目的所有关键配置项都集中在 `code/main.py` 文件中，无需设置环境变量。请按照以下步骤配置并运行程序。

#### 步骤 1: 修改配置文件

打开 `code/main.py` 文件，找到 `if __name__ == '__main__':` 代码块，您会看到如下内容：

```python
if __name__ == '__main__':
    # TODO: Twitter 的 Bearer Token 以及 Google Gemini 的 API Key
    my_bearer_token = "YOUR_BEARER_TOKEN"
    my_google_api_key = "YOUR_GOOGLE_API_KEY"

    # TODO: 定义一个想要监控的领导人列表
    leaders_to_monitor = ["POTUS"]
    ## 举例：五常
    # leaders_to_monitor = ["MFA_China", "POTUS", "10DowningStreet", "EmmanuelMacron", "KremlinRussia_E"]
    
    # ... (函数调用代码) ...
    
    # TODO: 定义需要分析的市场列表
    markets = ["US Equities (S&P 500)", "Euro/USD Exchange Rate", "Gold"]

    # ... (函数调用代码) ...
```

请根据 `TODO` 提示，直接在此文件中修改以下三个部分：

1.  **API 密钥**:

      * 将 `my_bearer_token` 变量的值 `"YOUR_BEARER_TOKEN"` 替换为您自己的 **X (Twitter) API Bearer Token**。
      * 将 `my_google_api_key` 变量的值 `"YOUR_GOOGLE_API_KEY"` 替换为您自己的 **Google Gemini API Key**。

2.  **监控用户列表**:

      * 修改 `leaders_to_monitor` 列表，填入您希望监控的一个或多个 Twitter 用户名（不带 `@`）。代码中已提供了一个监控五常账号的示例供您参考。

3.  **分析市场列表**:

      * 修改 `markets` 列表，填入您希望 LLM 进行分析的金融市场名称。

#### 步骤 2: 运行主程序

完成上述配置后，保存文件。然后在项目根目录下打开终端，运行 `main.py` 脚本：

```bash
python code/main.py
```

程序将自动执行以下步骤：

1.  读取您在 `main.py` 中配置的监控用户和市场列表。
2.  调用 X API 获取最新推文，并将结果保存到 `data/` 目录下。
3.  调用 Google Gemini API 对刚获取的推文进行分析。
4.  将分析结果保存到 `analysis_reports/` 目录下，文件名与原始数据文件一一对应。

您也可以使用 `code/main.ipynb` 在 Jupyter 环境中加载并分步骤执行这些核心函数，便于进行更深入的调试和数据探索。

## 输出示例

分析报告将严格按照预设的 JSON 格式输出，示例如下：
<details>
<summary>点击展开/折叠分析报告示例</summary>

```json
{
  "analysis_results": [
    {
      "tweet_id": "182510101010101010",
      "author_username": "USTreasury",
      "tweet_text": "BREAKING: The latest US jobs report far exceeds expectations, with unemployment dropping to a historic low. This is a clear sign of a robust and resilient American economy. Confidence is high.",
      "market_impact": [
        {
          "market": "US Equities (S&P 500)",
          "sentiment": "利好",
          "reasoning": "强劲的就业报告是经济健康的直接指标，通常会提振股市信心。"
        },
        {
          "market": "Euro/USD Exchange Rate",
          "sentiment": "利空",
          "reasoning": "强劲的美国经济会推高美元价值，导致欧元兑美元汇率承压。"
        },
        {
          "market": "Gold",
          "sentiment": "利空",
          "reasoning": "经济繁荣时期，投资者倾向于风险资产而非黄金等避险资产，同时强势美元也对金价不利。"
        }
      ],
      "black_swan_alert": {
        "is_alert": false,
        "category": null,
        "severity": null,
        "alert_reason": null
      }
    }
  ]
}
```

</details>

## 注意事项 (Important Notes)

-   **API 额度限制**: X API 的免费版（Free Tier）对读取操作有**极其严格**的限制（例如，每月100次读取）。本项目仅用于功能演示，请勿用于高频监控，否则会迅速耗尽额度。
-   **API 成本**: 超出免费额度后，调用 X API 和 Google Gemini API 均可能产生费用。请密切关注您的使用量。
-   **分析结果的非决定性**: 大语言模型的分析结果具有概率性，可能存在偏差或错误。本项目的输出**不应作为任何投资决策的唯一依据**，仅供参考和研究。
-   **项目定位**: 这是一个技术演示和学习项目，而非一个生产级的金融交易工具。