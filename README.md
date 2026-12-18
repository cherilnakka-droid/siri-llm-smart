# Siri 大模型 · 智能路由

国行 iPhone Siri 智能路由模块（Shadowrocket），fork 自 [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm)（MIT），基于上游提交 0fd6af2 改造。

路由规则：手动指定 > 生图（Gemini nano-banana-3）> 非中文/翻译（Gemini）> 国内新闻（DeepSeek 联网）/ 海外新闻（Gemini 搜索接地）> 默认 DeepSeek。Gemini 故障自动降级 DeepSeek。邮件类关闭联网。

## 安装

Shadowrocket → 配置 → 模块 → + → 来自 URL，粘贴：

https://raw.githubusercontent.com/cherilnakka-droid/siri-llm-smart/main/Siri.LLM.smart.shadowrocket.sgmodule

然后在 iOS 设置 → 千问 → 反馈与申诉 → 模型，选择「智能路由」，分别填写 DeepSeek 与 Gemini 密钥。

版本 1.7.1。脚本在 dist/ 目录。
