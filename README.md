# PDF法语翻译工具

一个专门用于翻译大型法语PDF文档的Python工具。支持断点续传、逐段翻译、双语对照输出。

## 功能特点

- 📄 **智能文本提取**: 直接从PDF提取文本，无需OCR（如果PDF本身是可搜索的）
- ✂️ **智能分段**: 自动将文本分割成适合翻译的段落
- 🔄 **断点续传**: 支持中断后继续翻译，不会重复翻译已完成的内容
- 📊 **进度跟踪**: 实时显示翻译进度
- 📝 **双输出**: 同时生成纯译文和双语对照两个版本
- ⚙️ **灵活配置**: 支持自定义模型、API端点等

## 安装

```bash
# 进入项目目录
cd /Users/changhao/Desktop/pdf_translate

# 安装依赖
pip install -r requirements.txt
```

## 配置API密钥

创建 `.env` 文件：

```bash
# OpenAI API配置
OPENAI_API_KEY=your_api_key_here

# 可选：使用其他兼容API
# OPENAI_BASE_URL=https://api.openai.com/v1

# 可选：指定默认模型
# MODEL_NAME=gpt-4o-mini
```

### 使用 OpenRouter（推荐）

OpenRouter 支持多种模型，配置方式：

```bash
OPENAI_API_KEY=your_openrouter_key
OPENAI_BASE_URL=https://openrouter.ai/api/v1
MODEL_NAME=deepseek/deepseek-chat
```

**OpenRouter 推荐模型（按性价比排序）：**

| 模型 | OpenRouter模型名 | 特点 |
|------|-----------------|------|
| DeepSeek V3 | `deepseek/deepseek-chat` | 💰 最便宜，中文好 |
| Claude 3.5 Haiku | `anthropic/claude-3.5-haiku` | ⚡ 快速，性价比高 |
| GPT-4o-mini | `openai/gpt-4o-mini` | 🔧 稳定可靠 |
| Claude 3.5 Sonnet | `anthropic/claude-3.5-sonnet` | 🏆 质量最好，适合哲学文本 |
| GPT-4o | `openai/gpt-4o` | 📚 质量好但较贵 |

## 使用方法

### 基本用法

```bash
# 翻译整本PDF
python pdf_translator.py your_book.pdf

# 翻译指定页面范围（适合先测试几页）
python pdf_translator.py your_book.pdf --start 1 --end 10
```

### 高级选项

```bash
# 使用不同的模型
python pdf_translator.py book.pdf --model gpt-4o

# 调整每段字符数（默认2000）
python pdf_translator.py book.pdf --max-chars 3000

# 调整API调用间隔（防止限流）
python pdf_translator.py book.pdf --delay 1.0

# 指定输出目录
python pdf_translator.py book.pdf --output my_translations

# 使用其他API端点
python pdf_translator.py book.pdf --base-url https://api.deepseek.com/v1 --model deepseek-chat
```

### 完整参数列表

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `pdf_path` | PDF文件路径 | 必需 |
| `--start` | 起始页码 | 第1页 |
| `--end` | 结束页码 | 最后一页 |
| `--model` | 使用的模型 | gpt-4o-mini |
| `--max-chars` | 每段最大字符数 | 2000 |
| `--delay` | API调用间隔(秒) | 0.5 |
| `--output` | 输出目录 | output |
| `--api-key` | API密钥 | 从.env读取 |
| `--base-url` | API基础URL | OpenAI默认 |

## 输出文件

翻译完成后，会在 `output` 目录生成两个文件：

1. `{书名}_translated.txt` - 纯中文译文
2. `{书名}_bilingual.txt` - 法中双语对照

## 断点续传

如果翻译中断（Ctrl+C 或其他原因），程序会自动保存进度到 `output/{书名}_progress.json`。

下次运行相同命令时，会自动从上次中断的位置继续翻译。

## 费用估算

对于600页的PDF：
- 假设每页约500个单词
- 总计约30万tokens输入 + 30万tokens输出
- 使用 gpt-4o-mini（最便宜）：约 $3-5
- 使用 gpt-4o：约 $30-50
- 使用 DeepSeek：约 ¥5-10

建议：
1. 先用 `--start 1 --end 5` 测试5页效果
2. 确认翻译质量满意后再翻译全书

## 常见问题

### Q: PDF无法提取文本怎么办？

如果PDF是扫描版（图片），需要先进行OCR。可以使用：
- Adobe Acrobat的OCR功能
- 在线OCR工具（如smallpdf.com）
- 本地OCR工具（如Tesseract）

### Q: 翻译速度太慢？

可以尝试：
1. 减小 `--delay` 参数（但注意不要触发API限流）
2. 增大 `--max-chars` 参数减少API调用次数

### Q: 如何使用国内API？

DeepSeek示例：
```bash
python pdf_translator.py book.pdf \
  --base-url https://api.deepseek.com/v1 \
  --model deepseek-chat \
  --api-key your_deepseek_key
```

## 许可证

MIT License
