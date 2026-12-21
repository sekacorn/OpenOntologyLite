# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**轻量、可执行的语义契约工具包：让业务含义在模型、智能体、数据库和供应商之间可移植。**

> 本文是英文 [README](README.md) 的翻译摘要，内容以英文版为准。最后同步：2026-12-21。欢迎母语使用者改进译文。

Beta 版 · Apache-2.0 · Python 3.11–3.13 · 最新版本：[![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## 概述

OpenOntologyLite 用于定义和校验组织的实体、关系、操作、权限和 AI 工作负载。它要回答一个实际问题：组织能否在系统之间迁移业务知识，而无需重建业务含义？它只做确定性的校验和契约转换，不执行操作、不做授权决定，也不做通用推理。

本项目是 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 生态的一部分，可独立使用。Linux of AI 是独立的开源项目，与 Linux 基金会没有任何隶属、认可或赞助关系。

## 功能

- 使用安全解析器加载 YAML 和 JSON 本体；类型化的实体、属性、关系、操作、权限和前置条件
- 结构与语义校验，带稳定的机器可读代码；实体实例校验与不执行的操作契约检查
- 确定性的规范化 JSON 与 SHA-256 摘要；关系与引用属性的循环分析
- 无损的 JSON-LD 导出（OpenOntologyLite envelope），以及 JSON Schema 2020-12、Mermaid、Markdown 文档和差异导出
- AI 系统图（AI System Maps）：记录任务风险、允许的模型路由、人工审核、升级、审计和成本预期
- 完全本地运行：无遥测、无网络调用、无需数据库、服务器、云账户或 AI 模型

## 安装

```bash
python -m pip install openontologylite
```

## 快速开始

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## 局限与边界

- 不提供完整的 RDF 或 OWL 兼容性，也不支持 SPARQL 或通用推理引擎。
- 不执行操作，也不做最终授权或策略执行决定；前置条件只是声明性文本。
- AI 系统图记录预期的控制，但不执行路由、审核、审计或成本控制。
- JSON Schema 导出可能丢失本体特有的语义；差异分类基于规则且偏保守。
- 不是合规认证；1.0 之前格式可能变化。

## 安全

尚未发布任何安全公告。

报告漏洞：请在 Security 标签页使用 **Report a vulnerability**（GitHub 私密漏洞报告），不要提交公开 issue。详见 [SECURITY.md](SECURITY.md)。

## 完整文档（英文）

命令、配置、API 和全部局限说明请见英文 [README](README.md)。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
