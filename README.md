# 耳机电商客服自动回复 Agent

一个专业的电商客服自动回复系统，针对耳机行业优化。通过NLP技术自动判断客户意图、识别问题类型、评估优先级，并生成专业的客服回复。

## 功能特性

✨ **智能意图识别**
- 自动判断客户问题类型（物流、退换货、商品咨询等）
- 支持多轮对话上下文理解

🎯 **优先级评估**
- 自动识别高优先级问题（投诉、纠纷、订单丢失等）
- 确定是否需要人工介入

📊 **关键信息提取**
- 自动提取订单号、商品名称、联系方式等关键信息
- 识别缺失信息并引导补充

💬 **专业回复生成**
- 生成礼貌、耐心、专业的客服回复
- 针对耳机行业的定制化话术
- 支持多种回复模板

## 项目结构

```
.
├── README.md                          # 项目文档
├── requirements.txt                   # 依赖包
├── config/
│   └── config.yaml                   # 配置文件
├── src/
│   ├── __init__.py
│   ├── intent_classifier.py           # 意图分类器
│   ├── priority_evaluator.py          # 优先级评估器
│   ├── entity_extractor.py            # 实体提取器
│   ├── reply_generator.py             # 回复生成器
│   ├── agent.py                       # 主Agent类
│   └── utils.py                       # 工具函数
├── templates/
│   ├── reply_templates.yaml           # 回复模板
│   ├── intent_keywords.yaml           # 意图关键词库
│   └── entity_patterns.yaml           # 实体识别规则
├── tests/
│   ├── test_intent_classifier.py
│   ├── test_priority_evaluator.py
│   ├── test_agent.py
│   └── test_data.py
└── examples/
    └── demo.py                        # 使用示例
```

## 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

### 基础使用

```python
from src.agent import CustomerServiceAgent

# 初始化Agent
agent = CustomerServiceAgent()

# 处理客户咨询
customer_input = "我的订单什么时候能到？已经等了一周了"
result = agent.process(customer_input)

print(f"问题类型: {result['intent_type']}")
print(f"优先级: {result['priority']}")
print(f"客服回复: {result['reply']}")
```

## 问题类型说明

| 类型 | 描述 | 示例 |
|------|------|------|
| 物流查询 | 物流信息、配送进度 | "订单什么时候能到?" |
| 退货退款 | 退货/退款申请 | "我要退货" |
| 换货咨询 | 换货/替换商品 | "能换个颜色吗?" |
| 尺码/规格 | 尺码、型号、参数咨询 | "这款耳机有线吗?" |
| 商品信息 | 功能、参数、使用方法 | "这款支持降噪吗?" |
| 优惠活动 | 优惠券、折扣、活动 | "有优惠吗?" |
| 订单异常 | 订单异常、缺货、卡单 | "订单显示待发货" |
| 投诉/差评 | 产品质量问题、不满意 | "产品质量很差!" |
| 其他问题 | 其他咨询 | 其他 |

## 优先级说明

- **High**: 投诉、差评、退款纠纷、订单丢失、客户情绪强烈
- **Medium**: 退换货、订单异常、物流延迟
- **Low**: 尺码咨询、商品信息、优惠活动、普通售前问题

## 核心模块

### 1. 意图分类器 (Intent Classifier)
使用关键词匹配和NLP模型识别客户意图

### 2. 优先级评估器 (Priority Evaluator)
根据问题类型、关键词、语境判断处理优先级

### 3. 实体提取器 (Entity Extractor)
提取订单号、商品名称、时间等关键信息

### 4. 回复生成器 (Reply Generator)
基于问题类型和关键信息生成专业回复

## 输出格式

```
问题类型: 物流查询
优先级: Medium
是否需要人工介入: False
关键信息:
  - 客户关心: 订单配送进度
  - 缺失信息: 订单号
  - 订单时间: 无
  
客服回复: 感谢您的耐心等待！为了快速为您查询订单，请提供订单号或购买时的手机号码...
```

## 配置文件

见 `config/config.yaml` - 支持自定义回复模板、关键词库等

## 示例

运行示例代码：

```bash
python examples/demo.py
```

## 测试

```bash
pytest tests/
```

## 许可证

MIT

## 贡献

欢迎提交Issue和Pull Request！
