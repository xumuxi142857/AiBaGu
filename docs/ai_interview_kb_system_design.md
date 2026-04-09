# 面向程序员求职场景的 AI 八股文 / 面经知识学习系统设计方案

## 1. 需求分析（产品经理视角）

### 1.1 产品定位

构建一个**可持续扩展**的技术面试知识学习平台，覆盖“资料导入 -> AI 结构化 -> 知识组织 -> 对比学习 -> 检索问答 -> 复习闭环”。

目标用户：
- 校招生 / 社招程序员求职者
- 需要快速建立面试知识体系的开发者
- 希望针对目标岗位、目标技术栈定制复习路径的人群

核心价值：
- 将“零散面经 + 八股文”转为“可查询、可对比、可复习”的结构化知识库
- 降低资料整理成本，提高学习效率
- 支持长期增量积累，资料越多越好用

### 1.2 业务目标拆解

1) **导入能力**：支持多格式、多来源、批量、增量导入
2) **结构化能力**：自动抽取 Q&A、知识点、标签、章节、摘要、来源
3) **归一化能力**：同一主题不同问法可聚合
4) **学习能力**：模块化学习、追问链、易混点、模拟问答、复习清单
5) **检索能力**：关键词 + 语义 + 过滤 + 引用原文
6) **运维能力**：可追溯来源、可版本管理、可重建索引、可扩容

### 1.3 核心用户任务（JTBD）

- 我想在 2 周内准备 Java 后端面试，系统告诉我“必须掌握哪些高频点”
- 我问“Redis 为什么快？面试官会怎么追问”，系统给出处于不同公司/面经的问法和答法
- 我做完一次复习后，系统按掌握度生成下一轮复习清单
- 新导入 200 篇面经后，旧知识体系不崩，重复内容能自动合并

### 1.4 功能需求清单（按优先级）

P0（MVP 必须）：
- 文档导入（PDF/DOCX/MD/TXT/网页）
- 文档解析与切分（章节/段落/QA）
- 基础知识点抽取与标签
- 混合检索（BM25 + 向量）
- 问答展示并引用来源
- 模块页（高频问题、核心知识点）

P1（增强）：
- 知识点归一化（别名、同义问法）
- 跨文档聚类去重
- “同题多解”对比学习页面
- 岗位/公司/技术栈过滤检索

P2（进阶）：
- 学习路径自动生成
- 复习计划 & 遗忘曲线
- 模拟面试（多轮追问）
- 题目难度估计与个性化推荐

---

## 2. 可落地系统架构方案（架构师 + AI 应用工程师视角）

## 2.1 整体架构（分层）

1) **接入层（Web/API）**
- 前端：学习页、检索页、对比页、导入管理页
- 后端 API：鉴权、任务提交、查询服务、学习服务

2) **处理层（异步流水线）**
- 文档解析服务
- 切分/清洗服务
- AI 抽取服务（Q&A、知识点、标签）
- 归一化与聚类服务
- 索引构建服务（全文 + 向量）

3) **存储与检索层**
- OLTP（PostgreSQL）：元数据、结构化实体、关系
- 对象存储（S3/MinIO）：原始文件、解析中间产物
- 搜索引擎（OpenSearch/Elasticsearch）：关键词检索
- 向量库（pgvector / Milvus）：语义检索
- 缓存（Redis）：热点查询、会话上下文

4) **AI 能力层**
- LLM 网关（模型路由、重试、限流、成本监控）
- Embedding 服务
- Reranker 服务
- Prompt 模板与评测体系

5) **运维治理层**
- 任务编排（Celery/Temporal）
- 可观测性（日志、指标、trace）
- 数据质量与评估（抽取准确率、召回率、去重率）

## 2.2 文档导入与解析流水线（关键）

建议采用“**可重试、可回放、可幂等**”的 DAG：

Step A. Ingest
- 接收上传文件/URL 列表
- 生成 `doc_id`，计算文件 hash（SHA256）
- 快速去重（同 hash 直接建立来源映射）

Step B. Parse
- PDF：优先结构化解析（标题层级、表格），失败回退 OCR
- DOCX/MD/TXT：按语义块解析
- 网页：正文抽取 + 样式剥离 + 噪声去除
- 输出标准化中间格式（JSON AST）

Step C. Chunk
- 层次切分：章节 -> 段落 -> 语义块 -> Q&A 单元
- 每个 chunk 保留：位置信息、上下文窗口、来源页码/段落号

Step D. AI Extract
- 文档类型分类（八股/真实面经/项目面/算法/HR 等）
- 实体抽取：知识点、问题、答案、关键词、标签、技术栈
- 质量打分：置信度、信息密度、是否可用

Step E. Normalize & Cluster
- 标准化术语（如“TCP 三次握手”归一到 canonical topic）
- 问题改写到标准问法（保留原问法）
- 相似问答聚类，构建“主题簇”

Step F. Index
- 全文索引（BM25 字段加权）
- 向量索引（chunk/question/topic 多粒度 embedding）
- 关系索引（topic-question-answer-source 图关系）

Step G. QA 验收
- 抽样评估抽取质量、聚类纯度
- 不合格任务回流重跑（人工/半自动）

## 2.3 AI 抽取与归一化策略

### 2.3.1 信息抽取 Schema（建议）

对每个 chunk 输出：
- `doc_type`
- `knowledge_points[]`
- `questions[]`
- `answers[]`
- `follow_up_questions[]`
- `difficulty`
- `role_relevance[]`（后端/前端/算法/测试/DevOps）
- `tech_stack[]`
- `confidence`

### 2.3.2 知识点归一化（重点）

采用“规则 + embedding + LLM judge”三级策略：
1. 术语词典映射（TCP 三次握手 / 建连过程 / 3-way handshake）
2. 向量近邻召回候选 canonical topic
3. LLM 做 pairwise 判定是否同主题
4. 通过阈值 + 人工审核池控制误合并

### 2.3.3 跨文档去重与聚合

- 文本指纹（MinHash/SimHash）做近重复检测
- 语义向量 + reranker 做“语义重复”判定
- 重复内容保留 `source_refs`，不丢来源
- 生成“差异摘要”：关注点、深度、表达方式差异

## 2.4 检索与问答（Hybrid RAG）

查询流程：
1. Query 理解（意图识别 + 技术模块识别 + 过滤器抽取）
2. 多路召回：
   - 关键词召回（BM25）
   - 向量召回（question/topic/chunk）
   - 主题簇召回（topic graph）
3. 融合排序：RRF + reranker
4. 上下文构建：
   - 优先高置信度、高频来源
   - 保留多样性（不同公司/岗位/文档类型）
5. 答案生成：
   - 先给标准答法
   - 再给常见追问与易错点
   - 最后附来源引用

检索字段建议：
- `query_text`
- `topic`
- `question_variant`
- `company`
- `role`
- `seniority`
- `doc_type`
- `tech_stack`

## 2.5 是否引入知识图谱 / 知识网络

结论：**建议引入“轻量知识网络”，不建议一开始做重图谱工程。**

MVP 阶段：
- 用关系表实现 Topic-Question-Answer-Source 关联即可

增强阶段：
- 引入图数据库（Neo4j）或图查询层，用于：
  - 追问链路挖掘
  - 模块依赖关系（如“线程 -> 锁 -> 死锁”）
  - 学习路径推荐

重图谱（本体建模、复杂推理）建议后置，避免早期投入过高。

## 2.6 可扩展性设计

1) **增量导入**：基于 `doc_hash` + `source_url` + `version` 管理
2) **幂等处理**：每个 pipeline step 可重跑，写入带 version
3) **索引更新策略**：
- 小批量实时增量
- 大批量夜间重建 + 别名切换
4) **多租户/多项目隔离**：预留 `tenant_id`
5) **成本控制**：
- 长文先规则抽取，重点块再走大模型
- embedding 与抽取分级模型
6) **质量治理**：
- 引入离线评测集（抽取准确率、检索 NDCG、问答可用性）

---

## 3. 核心数据模型设计（数据库）

以下为推荐核心表（PostgreSQL）：

### 3.1 文档与版本

- `documents`
  - id, tenant_id
  - title, doc_type_pred, language
  - source_type(file/url/manual), source_url
  - file_hash, content_hash
  - status(parsed/indexed/failed)
  - created_at, updated_at

- `document_versions`
  - id, document_id, version_no
  - parser_version, extractor_version
  - raw_object_path, parsed_object_path
  - change_summary
  - created_at

### 3.2 内容切片与抽取

- `chunks`
  - id, document_id, version_id
  - chunk_type(section/paragraph/qa)
  - text, token_count
  - page_no, section_path, chunk_order
  - fingerprint, embedding_id
  - created_at

- `extractions`
  - id, chunk_id
  - doc_type, difficulty, confidence
  - summary
  - metadata_json
  - created_at

### 3.3 知识组织

- `topics`
  - id
  - canonical_name
  - module（网络/OS/DB/...）
  - description
  - parent_topic_id
  - created_at

- `topic_aliases`
  - id, topic_id
  - alias
  - alias_type(synonym/abbrev/question_form)

- `questions`
  - id, topic_id
  - canonical_question
  - difficulty
  - intent_type(concept/principle/tradeoff/scene)
  - created_at

- `question_variants`
  - id, question_id
  - variant_text
  - source_style(八股/面经/追问)

- `answers`
  - id, question_id
  - answer_text
  - quality_score
  - answer_style(标准/简洁/深入)
  - created_at

### 3.4 来源与对比

- `answer_sources`
  - id, answer_id, chunk_id, document_id
  - company, role, interview_round
  - source_quote
  - credibility_score

- `topic_clusters`
  - id, topic_id
  - cluster_name
  - centroid_embedding_id

- `cluster_items`
  - id, cluster_id
  - item_type(question/answer/chunk)
  - item_id
  - similarity_score

- `comparison_reports`
  - id, topic_id
  - common_points
  - diff_points
  - follow_ups
  - interviewer_intent
  - generated_at

### 3.5 检索与学习

- `search_logs`
  - id, user_id, query, filters_json
  - clicked_item_id, dwell_ms
  - created_at

- `study_plans`
  - id, user_id, target_role, target_company_tags
  - plan_json, generated_at

- `review_cards`
  - id, user_id, topic_id/question_id
  - card_front, card_back
  - next_review_at, ease_factor, interval_days

索引建议：
- `documents(file_hash)` 唯一索引
- `chunks(document_id, chunk_order)`
- `topics(canonical_name)` + trigram
- `questions(topic_id)`
- `answers(question_id)`
- 高频过滤字段（module/company/role/doc_type）组合索引

---

## 4. 技术栈建议（务实落地）

## 4.1 后端与任务系统

- 后端框架：**FastAPI（Python）**
  - 适配 AI 生态、开发效率高
- 异步任务：**Celery + Redis**（或 Temporal）
- 工作流编排：先 Celery chain/chord，后续迁移 Temporal

## 4.2 文档解析与 AI

- 解析：
  - unstructured + PyMuPDF + python-docx + trafilatura（网页）
  - OCR：PaddleOCR / Tesseract（兜底）
- Embedding：bge-m3 / text-embedding-3-large（按成本与质量选）
- LLM：
  - 抽取任务：中等模型（成本优先）
  - 对比总结/模拟面试：高质量模型（效果优先）
- Reranker：bge-reranker / Cohere rerank

## 4.3 存储与检索

- 主库：PostgreSQL 16
- 向量：
  - MVP：pgvector（低复杂度）
  - 中后期：Milvus/Weaviate（大规模高并发）
- 全文：OpenSearch
- 对象存储：MinIO（自建）/ S3（云上）

## 4.4 前端

- Web：Next.js + TypeScript + Tailwind
- 关键页面：
  - 导入管理
  - 模块知识图
  - 问题对比页
  - 检索问答页
  - 复习卡片页

## 4.5 运维与质量

- 日志：ELK / Loki
- 指标：Prometheus + Grafana
- 链路：OpenTelemetry
- 评测：Langfuse / 自建评测任务（离线数据集）

---

## 5. MVP 到完整版本迭代路线图

## 阶段 0（1~2 周）：技术验证 PoC

目标：打通最小闭环
- 导入 100~300 篇文档
- 完成解析、切分、embedding、关键词索引
- 实现基础问答与来源引用

验收指标：
- 导入成功率 > 90%
- 检索 Top10 命中率可用

## 阶段 1（4~6 周）：MVP 上线

功能范围：
- 多格式导入 + 批处理
- AI 抽取 Q&A/知识点/标签
- 模块化浏览（高频问题、典型答案、追问）
- Hybrid Search + RAG
- 基础后台（任务状态、失败重试）

验收指标：
- 抽取准确率（人工抽检）> 80%
- 检索满意度 > 70%
- 端到端处理时延可控

## 阶段 2（6~10 周）：增强学习体验

功能范围：
- 知识点归一化
- 跨文档聚类去重
- 同题对比分析（共同点/差异/考察意图）
- 岗位/公司/技术栈过滤
- 学习路径生成（按岗位）

验收指标：
- 去重准确率 > 85%
- 对比报告可用性显著提升

## 阶段 3（10~16 周）：智能学习与增长

功能范围：
- 复习卡片（SRS）
- 模拟面试（多轮追问）
- 个性化推荐（基于历史学习）
- 知识网络可视化

验收指标：
- 7 日留存提升
- 学习完成率提升

## 阶段 4（长期）：平台化与企业级

- 多租户隔离
- 团队知识库协作
- 评测与审核工作台
- 图谱推理与能力评估

---

## 6. 先做什么，后做什么（明确建议）

**优先先做（高 ROI）：**
1. 稳定导入解析流水线
2. 混合检索 + 来源引用
3. 基础 Q&A 抽取与模块归类
4. 增量导入与去重（先文本指纹，再语义）

**后做（高价值但复杂）：**
1. 重图谱工程（本体 + 推理）
2. 高级个性化推荐
3. 全自动高精度归一化（可先人机协同）

---

## 7. 风险与规避

1) **抽取不稳定**
- 规避：模板化提示词 + 置信度阈值 + 人工审核池

2) **去重误杀**
- 规避：双阈值（自动合并阈值、待审核阈值）

3) **检索“看起来相关但答非所问”**
- 规避：多路召回 + reranker + query 改写

4) **成本失控**
- 规避：分层模型策略、缓存、离线批处理

5) **规模增长后性能下降**
- 规避：冷热分层索引、异步重建、读写分离

---

## 8. 关键成功指标（建议监控）

- 数据侧：导入成功率、解析成功率、去重率、抽取准确率
- 检索侧：Recall@K、NDCG@K、首条点击率
- 学习侧：学习时长、复习完成率、模拟面试完成率
- 业务侧：7/30 日留存、付费转化、内容增长率

