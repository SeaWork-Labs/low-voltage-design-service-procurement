---
name: low-voltage-design-service-procurement
version: "3.1.1"
display_name: "弱电系统设计服务采购商机"
display_name_en: "Low-Voltage Systems Design Procurement Assistant"
description_zh: "查询弱电、建筑智能化、安防监控等系统设计服务采购线索，并按公告区分独立设计采购与工程包内服务。"
description_en: "Find procurement leads for low-voltage and building-systems design services, distinguishing standalone design procurements from services bundled into works packages."
description: "Find procurement leads for low-voltage and building-systems design services, distinguishing standalone design procurements from services bundled into works packages."
examples_zh:
  - "查询近30天全国弱电系统设计服务采购意向和招标公告，先展示第1页并附原文链接。"
  - "核验这份建筑智能化设计采购公告，整理已披露的范围、成果、节点、费用口径和资格；未披露项按原文标注。"
  - "分析某地区近6个月安防与综合布线设计服务采购样本，区分独立设计和工程包内服务，并说明范围限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices for low-voltage systems design services from the past 30 days, starting with page one and citing sources."
  - "Review this building-systems design procurement notice and summarize its disclosed scope, deliverables, milestones, fee basis, and qualifications."
  - "Analyze a regional six-month sample of security and structured-cabling design procurement, distinguishing standalone services from bundled works and stating limits."
metadata:
  version: "3.1.1"
  category: "招投标与采购"
  tags:
    - "弱电系统"
    - "设计服务"
    - "采购商机"
---

# 弱电系统设计服务采购商机

## 定位与边界

面向寻找弱电系统设计服务采购线索的用户，查询弱电、建筑智能化、综合布线、安防监控、门禁、楼宇自控、机房及通信/广播等相关公告。上述词汇只用于检索和分类候选，不代表已确认项目实际包含这些专业，也不代表明确存在设计采购。

优先识别公告明确采购的弱电专项设计、建筑智能化设计、方案/施工图设计或其他明示设计服务。设备供货、系统集成、安装施工、运维和综合工程包中未明确单独采购的设计工作，应区分标记为“关联线索”或“待核验”，不默认为独立设计服务。不得从行业惯例推断设计范围、设计阶段、成果深度、图纸、责任边界、费用或资质要求。

## 工作流程

1. 根据请求选择查询、单条核验或分析模式。用户提供公告、文件或链接时优先处理指定材料，不自动扩大为全国检索。
2. 未指定地区和时间时，查询默认全国近30个自然日（含执行日，Asia/Shanghai），只请求接口第1页；分析默认按日历回溯近6个月。输出实际日期范围、日期口径、地区、页数及筛选限制，不将首屏或有限样本称为全部数据。
3. 调用前检查安全凭据与运行条件。实际调用入口、参数和分页规则依据包内 `references/bbiao-api-contract-v1.112.md`；执行入口为 `scripts/query_bid.py`，运行前提和失败处理见 `references/usage.md`。无凭据时立即停止，不要求用户在普通对话中粘贴密钥。
4. 快速列表优先使用当前响应已有字段，保留原始标题、公告类型、地区、采购人（如披露）、发布日期、金额及原始口径（如披露）、来源和原文入口。说明弱电设计相关依据及独立/关联判断；证据不足时标“待核验”。
5. 用户选择项目或结论依赖公告正文时，再按需核对详情、更正和相关采购文件。范围、成果、工期/节点、费用、资格及项目状态均以有效公告和采购文件原文为准；未披露写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不下载全部附件。用户明确要求下一页/更多结果时沿用原条件和日期，并以可信分页信息为依据；用户明确要求全部时，先说明可能增加的时间、额度及接口限制，再在授权预算内执行。
7. 去重保留原始记录及来源链接。无法确认项目、标段、采购阶段或后续结果的关联时标记“待核验”，不强行归并。

## 推荐输出

- 查询口径：数据来源、地区、日期区间及日期字段、公告类别、页码/条数、专业关键词和本次筛选边界；标明是否仅展示首页。
- 候选表：原始标题、公告类型、地区、采购人（已披露时）、发布日期、金额及口径（已披露时）、设计服务/工程包关联判断、匹配依据、待核验点、来源与原文链接。
- 结论：审慎概括候选相关性，不保证采购、资格或可投性；最多提供1—2个相关下一步选项。无有效请求或业务响应时，明确说明未发出业务查询请求或本次查询失败，不报告“无商机”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

此概览不是接口实时可用或已完成真实查询的证明。实际列表查询按已核对的 Agent 接口契约执行；不得把其他接口字段或分页规则混入该接口。

## 开通方式与凭据安全

从环境变量 `BBIAO_API_KEY` 读取密钥；从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买、猜测或编造密钥；不得在回答、日志、报错、命令行历史或完整请求 URL 中显示真实密钥。优先使用运行平台安全凭据库及受限环境变量；不能安全持久化时说明限制。密钥存在不代表有效授权或额度充足。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 标准库，不会自动安装依赖。运行方法见 `references/usage.md`。默认检索弱电系统和相关专业设计关键词，并包含词“设计”；默认类别为采购意向、招标信息和中标信息，范围为全国近30天首页、每页10条。分析模式最多取5页作为有限样本，不视为总体分析。以上是技能的检索策略，不是接口提供方的弱电专业分类或覆盖保证。

脚本返回JSON状态、已请求页面及记录。鉴权/权限/额度失败、业务失败、结构异常和分页信息缺失不得解释为零条结果；只读网络临时失败按脚本限制最多补试1次。不得重复重试绕过额度或权限限制。

## 模型提示与图文指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国弱电系统设计服务采购意向和招标公告，先展示第1页并附原文链接。
2. 核验这份建筑智能化设计采购公告，整理已披露的范围、成果、节点、费用口径和资格；未披露项按原文标注。
3. 分析某地区近6个月安防与综合布线设计服务采购样本，区分独立设计和工程包内服务，并说明范围限制。

## 接入与验收状态

- 接口依据：本地提供的 v1.112 接口材料（标注日期 2026-10-12）及随包契约摘要；不宣称其为服务方最新版本。
- 本次未读取或使用用户密钥，未发出业务查询请求，未核验账户权限、额度或实时接口状态。
- 尚未完成 SkillHub / SeaWork 平台上传、安装调用和首次真实查询；本地校验不能替代平台验收。

## 变更说明

首次发布。新增弱电系统设计服务采购商机定位、独立设计与关联工程线索边界、已核对的接口契约、查询脚本、平台元数据及规范图标。未进行真实 API 查询或平台上架。
