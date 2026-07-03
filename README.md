# Tool Shed · 免费工具仓

拿来就用的AI工具集。**免费开源，不会用找我们教。**

## 目录

```
tool-shed/
├── search/        # 搜索工具集
├── video/         # 视频生成管线
├── publish/       # 内容发布工具
├── ai-workflow/   # AI 编排工作流
├── office/        # 办公自动化
└── docs/          # 使用教程
```

## 工具列表

### 🔍 搜索
| 工具 | 说明 |
|------|------|
| [元宝搜索](./search/yuanbao_search.py) | 腾讯元宝联网搜索，中文最佳 |
| [豆包搜索](./search/doubao_search.py) | 豆包网页搜索，自动降级DeepSeek |
| [DeepSeek搜索](./search/deepseek_search.py) | DeepSeek API搜索 |

### 🎬 视频
| 工具 | 说明 |
|------|------|
| [VideoFast](./video/) | 输入文章→自动出片，3分钟生成口播视频 |

### 📢 发布
| 工具 | 说明 |
|------|------|
| [多平台发布](./publish/publish.py) | 一键分发到知乎/掘金/公众号/即刻等 |
| [公众号一键发文](./publish/publish_one.py) | AI选题→搜索→起草→发布全自动 |

### 🤖 AI工作流
| 工具 | 说明 |
|------|------|
| [三AI编排](./ai-workflow/content_orchestrator.py) | 豆包搜热点→Gemini出稿→DeepSeek补文献 |

### 📄 办公
| 工具 | 说明 |
|------|------|
| [docx生成](./office/) | 表格防断、TOC目录、批量提取到Excel |
| [Excel分析](./office/) | 数据处理脚本 |

## 使用方式

```bash
# 克隆
git clone https://github.com/zhao818/tool-shed.git

# 装依赖
pip install -r requirements.txt

# 以搜索为例
cd tool-shed/search
python yuanbao_search.py "你的问题" -r
```

## 付费服务

工具免费，但如果你：

- 🤔 **不会用** → 录播教程 ¥19.9/套
- 🙋 **需要带** → 一对一陪跑 ¥99/小时
- 🛠️ **想要定制** → 专属工作流搭建 按复杂度报价

详情 → [docs/services.md](./docs/services.md)

## 关联

- [knowledge-hub](https://github.com/zhao818/knowledge-hub) — 知识库，我们写深度科普的地方
