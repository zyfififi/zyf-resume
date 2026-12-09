<table>
<tr>
<td width="66%" valign="top">

<h1>翟一菲</h1>

<p><b>求职意向：大模型应用开发 / RAG 与知识库工程 实习生</b><br>
<sub>2027 年 1 月起可到岗 · 河南工业大学 · 数据科学与大数据技术 · 2024.09 – 2028.06</sub></p>

<p>
2004.12 · 河南省濮阳市 · 汉族 · 共青团员<br>
📱 13683937528 &nbsp;·&nbsp; ✉️ <a href="mailto:zyf13683937528@gmail.com">zyf13683937528@gmail.com</a>
</p>

</td>
<td width="34%" valign="top" align="center">
<img src="assets/photo.jpg" width="128" alt="翟一菲证件照">
</td>
</tr>
</table>

---

### 教育背景

**2024.09 – 2028.06** &nbsp;|&nbsp; **河南工业大学（本科一批）** &nbsp;|&nbsp; **数据科学与大数据技术**

- **主修课程**：Python 程序设计（97）、大数据采集与预处理（93）、数据结构（92）、数据仓库、数据挖掘、大数据技术原理与应用、Spark 编程基础、数据库系统原理、机器学习、云计算与虚拟化技术、NoSQL 数据库、数据可视化
- **英语能力**：大学英语四级（CET-4）通过，能阅读英文技术文档与论文

### 专业技能

| 方向 | 内容 |
| :--- | :--- |
| **编程语言** | 熟练 Python，熟悉 Java、Scala 与 SQL，能独立完成数据分析、脚本开发与后端接口实现 |
| **大模型与 RAG** | 熟悉 ChatGPT、Claude、DeepSeek 等主流模型的 API 调用与提示词工程，熟练使用 Dify 搭建工作流与智能体，了解 LangChain、LangGraph 的编排方式；掌握 RAG 全链路（文档解析、切分、Embedding、向量检索、重排）与向量库、图数据库选型 |
| **AI 工程化与部署** | 熟悉 Docker、Docker Compose 部署与 WSL2 环境排障；有 FastAPI、Vue3 前后端接口联调经验；能做性能基线采集、指标埋点与 Grafana 监控看板 |
| **大数据** | 掌握 Hadoop 集群部署（含 HA 高可用）与 MapReduce 编程、Spark 基础；熟练 MySQL 数据清洗与仓库建模；熟悉 Flume、DataX 数据采集与同步、FineBI 与 ECharts 可视化 |

### 项目经历

**《职引未来》岗位能力图谱演化分析平台** <sub>团队 5 人 · 协同开发 · 2026.08 – 2026.10</sub>

- **项目功能**：面向大学生职业规划的一站式智能体平台，覆盖新岗位发现、岗位与技能演化分析、岗位全景图谱（2D/3D）、简历解析、人岗匹配、学习路径规划、AI 面试与学习资源推荐，共 10 余个功能模块
- **数据与技术**：整合 25,000 条招聘数据，经清洗与技能聚类沉淀 39 类新兴岗位、328 个技能词条与 7.9 万条岗位—技能关联；Vue3 + FastAPI + LangGraph 构建智能体链路，PostgreSQL / MySQL 承载业务数据，Milvus 与 Neo4j 支撑向量检索与图谱查询，Docker Compose 上线 zhiyin.asia

**RAGFlow 多模态知识库性能优化与迭代** <sub>科大讯飞 · AI 算法开发实习 · 2026.07</sub>

- **项目功能**：基于 RAGFlow v0.26.4 搭建多模态知识库问答系统，支持 PDF、图片、表格等多格式文档解析、图像理解、知识图谱构建与检索增强问答；Docker Compose 编排 Elasticsearch、MySQL、Redis、MinIO，接入通义千问的 LLM、VLM 与 Embedding 模型
- **技术实现**：修复 Go/Python 双后端模型注册的三类缺陷（model_type 类型混用、embd_id 格式错配、tenant_model 记录缺失），恢复解析与检索链路；完成性能基线采集与瓶颈定位，落地图片前置过滤、任务分级调度、三级 Redis 缓存、意图感知检索剪枝 4 个模块，以 monkey patch 运行时注入、不改容器源码；补充线程池限流与 Grafana 监控
- **成果**：问答平均延迟 2.23s → 1.78s（**-20.2%**），长查询延迟 3.44s → 1.86s（**-45.9%**）；装饰图 VLM 调用 7 次 → 0 次，VLM 总调用量降 35%，容器内存占用降约 20%

**数聚商超：超市销售数据全链路分析与 BI 大屏** <sub>独立完成 · 课程设计 · 2026.06 – 2026.07</sub>

- **项目功能**：以 42,817 条超市销售明细为数据源，打通「上传 → Flume 实时采集 → Spark 清洗聚合 → DataX 同步 → SpringBoot 接口 → Vue3 大屏」全链路，产出 7 大业务维度、10 套统计结果与 7 个页面的 3D BI 大屏
- **技术实现**：搭建 3 节点 Hadoop 3.1.3 HA 集群（ZooKeeper + JournalNode + 双 NameNode）；Spark 3.4.2 on YARN 用 Scala 完成字段映射、脏数据过滤（42,817 → 42,726 条，有效率 99.79%）与七维度聚合；DataX 落库 MySQL 10 张表；SpringBoot + JPA 提供 7 组 RESTful 接口；Vue3 + ECharts / ECharts-GL 实现 3D 柱状、双轴趋势与月份筛选

### 竞赛与荣誉

- 国家励志奖学金（2026）· 校级奖学金（2025）
- “高教社杯”全国大学生数学建模竞赛 **省级二等奖**（队内编程手）· 全国大学生数学竞赛（非数学类）省级一等奖
- “正大杯”全国大学生市场调查与分析大赛省级三等奖（队内建模手）· 蓝桥杯全国软件和信息技术专业人才大赛 全国优秀奖

### 自我评价

- 数据与算法两条线都跑通过完整链路——Hadoop / Spark 离线数仓从采集做到可视化，多模态知识库的 RAG 链路改造与性能优化也能独立完成部署、排障与调优；数学建模打到国赛省级二等奖，做事以交付结果收尾

---

<div align="center">
<sub>

📄 <a href="resume.pdf">PDF 简历</a> &nbsp;·&nbsp; 📝 <a href="resume.docx">Word 版</a> &nbsp;·&nbsp; 🌐 <a href="https://zyfififi.github.io/zyf-resume/">在线版</a>

</sub>
</div>
