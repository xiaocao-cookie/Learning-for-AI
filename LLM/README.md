# LLM

## 01_tokenizer_and_embedding.ipynb

本 notebook 主要介绍大语言模型中的 **分词器（Tokenizer）** 和 **嵌入（Embedding）**。

内容从 LLM 如何把文本拆分成 token 开始，依次讲解词级、子词级、字符级和字节级等不同分词方式，并对比了 BERT、GPT-2、FLAN-T5、GPT-4、StarCoder2、Galactica、Phi-3 等模型的分词器特点，包括分词方法、词表大小和特殊词元的作用。

随后介绍了词元嵌入的基本概念：模型会先把 token id 转换成向量，再结合上下文生成更有语义的信息表示。基于这些向量，可以进一步用于命名实体识别、文本摘要、文本相似度计算等任务。

最后， notebook 还扩展到句子级文本嵌入、Word2Vec 词嵌入，以及推荐系统中的嵌入应用，展示了 Embedding 不仅可以用于语言模型，也可以用于相似度计算、语义检索和内容推荐等场景。


## 02_looking_inside_transformer_LLMs.ipynb

本 notebook 主要介绍 **Transformer 大语言模型的内部结构和文本生成过程**。

内容以 `microsoft/Phi-3-mini-4k-instruct` 为例，演示如何使用 Hugging Face Transformers 加载模型和分词器，并通过文本生成 Pipeline 完成文本续写任务。

随后逐层分析 Phi-3 模型的架构，包括词元嵌入层、Decoder Layer、Self-Attention、MLP、RMSNorm、旋转位置编码以及 `lm_head`，并展示模型如何将输入 token 转换为上下文表示，再映射为整个词表中各个 token 的预测分数。

最后介绍了 **KV-Cache** 的基本作用，通过对比启用和关闭 KV-Cache 时的文本生成速度，说明它如何复用已经计算过的 Key 和 Value，从而减少重复计算并提升自回归生成效率。


## 03_text_classification.ipynb

本 notebook 主要介绍 **大语言模型与表示模型在文本分类任务中的应用**，并以电影评论情感分类为主要案例，对比不同分类方法的实现方式和效果。

内容首先使用 `rotten_tomatoes` 数据集作为实验数据，并介绍 **BERT、RoBERTa、DistilBERT、ALBERT 和 DeBERTa** 等常见 Transformer 表示模型及其主要特点。随后使用针对情感分析微调过的 `cardiffnlp/twitter-roberta-base-sentiment-latest` 模型直接进行分类，并通过 Precision、Recall、F1-score 和 Accuracy 等指标评估模型性能。

接着介绍如何使用 `sentence-transformers/all-mpnet-base-v2` 将文本转换为 **Embedding 向量**，并基于这些向量完成不同形式的文本分类，包括使用 Logistic Regression 的**有监督分类**、通过计算类别中心向量和 Cosine Similarity 的**无监督分类**，以及根据类别文本描述进行匹配的 **Zero-shot Classification（零样本分类）**。

最后介绍如何使用 **生成模型进行文本分类**，通过 `google/flan-t5-small` 将情感分类问题转换为文本生成任务，让模型直接生成 `positive` 或 `negative` 作为分类结果。通过这些实验，本 notebook 展示了文本分类的几种主要思路：**任务专用模型、Embedding + 分类器、Embedding 相似度分类、Zero-shot 分类以及生成式分类**，并比较了不同方法在同一情感分析任务上的表现。


## 04_text_clf_and_topic_modeling.ipynb

本 notebook 主要介绍 **Transformer Embedding 在无监督文本学习中的应用**，重点讲解 **文本聚类（Text Clustering）和主题建模（Topic Modeling）** 的基本原理与实现流程。

内容首先以 ArXiv 的 `cs.CL` 论文摘要数据集为例，介绍文本聚类的通用流程：使用 `thenlper/gte-small` 将文本转换为 **Embedding 向量**，再使用 **UMAP** 对高维嵌入进行降维，最后利用 **HDBSCAN** 根据文本之间的语义关系完成聚类。同时系统介绍了 **K-Means、DBSCAN、HDBSCAN 和 GMM** 等常见聚类算法，以及 Homogeneity、Completeness、V-measure、ARI 和 Silhouette Coefficient 等聚类评价指标。

随后从文本聚类进一步过渡到 **BERTopic 主题建模**。BERTopic 延续了 `Embedding → UMAP → HDBSCAN` 的聚类流程，然后利用 **词袋模型和 c-TF-IDF** 从每个聚类中提取具有代表性的关键词，从而将语义相近的文档簇转换为可以解释的主题。Notebook 还展示了主题查询、主题搜索以及文档分布、主题热力图和主题层次关系等多种可视化方法。

最后进一步介绍 BERTopic 的 **模块化主题表示机制**。通过 `KeyBERTInspired` 利用 Embedding 相似度重新排序主题关键词，并使用 **Maximal Marginal Relevance（MMR）** 在关键词相关性与多样性之间进行权衡，从而减少主题词之间的语义冗余。在此基础上，还使用 `Flan-T5` 生成模型作为 BERTopic 的表示模块，根据主题关键词和代表性文档直接生成更加自然的**主题标签**。

通过这些实验，本 notebook 展示了一条完整的无监督文本分析流程：**文本 Embedding → 降维 → 聚类 → BERTopic 主题建模 → c-TF-IDF 主题表示 → KeyBERT/MMR 优化 → 生成模型生成主题标签**，说明了如何从大量未标注文本中自动发现语义结构和潜在主题。

## 05_prompt_engineering.ipynb

本 notebook 主要介绍 **生成式大语言模型的使用方式以及 Prompt Engineering（提示词工程）**，重点讲解如何通过模型参数、提示词结构、推理方法和输出约束来提升文本生成质量与可控性。

内容首先以 `microsoft/Phi-3-mini-4k-instruct` 为例，介绍如何使用 Hugging Face Transformers 加载文本生成模型，并通过 `apply_chat_template()` 查看聊天消息在模型内部使用的 Prompt 模板。随后介绍 `temperature` 和 `top_p` 等生成参数，说明它们如何影响 Token 采样过程以及生成文本的随机性和多样性。

接着系统介绍 **Prompt Engineering 的基本组成与高级设计方法**。基础提示词通常由 Instruction、Data 和 Output Indicator 构成，在此基础上进一步扩展出 **Persona、Context、Format、Audience、Tone 和 Data** 等模块，并通过论文总结案例展示不同提示词组合对生成结果的影响。同时介绍 **In-context Learning（上下文内学习）**，包括 Zero-shot、One-shot 和 Few-shot，以及通过 **Prompt Chaining（提示词链）** 将复杂任务拆分成多个连续步骤的方法。

随后进入生成式模型的**推理提示技术**，介绍 **Chain-of-Thought（CoT）**、Zero-shot CoT、**Self-Consistency（自洽性）** 和 **Tree-of-Thought（ToT，思维树）**。这些方法通过增加中间推理步骤、重复采样并选择一致答案，或者并行探索多种解决路径，使模型能够在复杂任务中获得更好的输出结果。

最后介绍 **LLM 输出验证与约束**。Notebook 从 Structured Output、有效性、安全性和准确性等角度说明为什么需要验证模型输出，并比较通过示例、Grammar 和 Fine-tuning 控制输出的方法。随后使用 `llama-cpp-python` 加载 Phi-3 的 GGUF 模型，并利用 **JSON Grammar / `response_format`** 在 Token 生成阶段约束模型，使其稳定生成符合 JSON 格式的结构化结果。

通过这些实验，本 notebook 展示了一条完整的生成式模型使用流程：**模型加载与生成参数控制 → Prompt 基础结构 → 高级 Prompt Engineering → In-context Learning → Prompt Chaining → CoT / Self-Consistency / ToT 推理 → 输出验证与结构化约束**，说明了如何通过提示词和生成控制技术提升 LLM 输出的质量、推理能力与可控性。


## 06_advanced_text_generation_tech_and_tools.ipynb

本 notebook 主要介绍 **如何使用 LangChain 和 LangGraph 将单独的大语言模型扩展为具有 Chain、Memory 和 Agent 能力的完整 LLM 应用系统**，重点从模型调用逐步过渡到多步骤工作流、对话记忆以及工具调用。

内容首先介绍 **GGUF 与模型量化（Quantization）**，以 Phi-3-mini 为例说明如何使用较低精度的量化模型减少模型所需的内存和 VRAM，并通过 `llama-cpp-python` 与 LangChain 的 `LlamaCpp` 加载 GGUF 模型。在此基础上使用 `PromptTemplate` 构建 Phi-3 所需要的提示词格式，实现 LangChain 中基本的 Model I/O。

随后介绍 **Chains（链）与 LCEL（LangChain Expression Language）**。通过 `Prompt | LLM | OutputParser` 的方式将多个组件组合起来，并进一步利用 `RunnablePassthrough.assign()` 将复杂任务拆分为多个顺序执行的子任务。例如先根据摘要生成故事标题，再生成角色描述，最后结合这些结果生成完整故事，从而展示 LLM 工作流的组合能力。

接着重点介绍 **Memory（记忆）机制**。Notebook 使用 LangGraph 的 `State`、`Checkpointer` 和 `thread_id` 实现对话状态持久化，并分别演示 **Conversation Buffer、Windowed Conversation Buffer 和 Conversation Summary** 三种经典记忆策略。同时进一步区分 **Short-term Memory（短期记忆）和 Long-term Memory（长期记忆）**，说明短期记忆主要通过 Checkpointer 保存同一会话中的状态，而长期记忆可以通过 Store 保存跨会话共享的语义记忆、情景记忆和程序性记忆。

最后介绍 **Agent 与 ReAct（Reasoning and Acting）框架**。Agent 不再按照固定流程执行任务，而是由 LLM 根据当前问题自行决定下一步需要调用什么工具。Notebook 使用 LangChain 的 `create_agent()` 创建 ReAct Agent，并为其提供 **Apple 官网 MacBook Pro 价格查询工具**和**美元兑换欧元工具**，让 Agent 根据用户需求自动完成信息获取、工具调用和结果整合。同时通过 LangGraph 的 `InMemorySaver` 为 Agent 增加短期记忆，并对比有记忆和无记忆情况下的多轮对话效果。

通过这些实验，本 notebook 展示了一条从基础 LLM 到 Agent 系统的完整扩展路径：**GGUF / Quantization → Model I/O → PromptTemplate → LCEL Chains → Memory → LangGraph State / Checkpointer → Tools → ReAct → Agent**，说明了如何利用 LangChain 和 LangGraph 将语言模型构建成能够执行多步骤任务、保持上下文并调用外部工具的智能应用。


## 07_semantic_search_and_RAG.ipynb

本 notebook 主要介绍 **语义搜索（Semantic Search）、重排序（Reranking）以及 RAG（Retrieval-Augmented Generation，检索增强生成）** 的基本原理与完整实现流程，重点说明如何通过检索外部知识减少 LLM 幻觉，并提升生成结果的事实准确性。

内容首先介绍 **Dense Retrieval（稠密检索）**。Dense Retrieval 利用 Embedding 将用户 Query 和文档映射到同一个向量空间，再根据向量距离寻找语义最接近的文档。Notebook 以 GLM-5.3 的介绍文档为例，使用智谱 `embedding-3` 生成文本向量，并利用 **FAISS** 构建向量搜索索引，完成 `Embedding → Index → Nearest Neighbor Search` 的语义检索流程。同时介绍 Flat、IVF 和 HNSW 等常见向量索引技术，并使用 **BM25** 实现关键词检索，对比语义搜索与传统关键词搜索之间的区别。

随后分析 **Dense Retrieval 的局限性与优化方法**。当知识库中不存在答案时，Dense Retrieval 仍然可能返回语义距离最近但实际上无关的内容；对于需要精确关键词匹配的场景，则更适合结合 BM25 构建 **Hybrid Search（混合检索）**。Notebook 进一步介绍固定长度、滑动窗口、递归、语义、文档结构和层次化等多种 **Chunking（文本切块）策略**，以及通过正负样本微调 Embedding 模型，使相关 Query 与文档在向量空间中更加接近。

接着介绍 **Reranking（重排序）**。初步检索负责从大量文档中快速召回候选结果，而 Reranker 再对这些候选文档进行更加精确的相关性评分。Notebook 重点介绍基于 **Cross-Encoder** 的重排序方式，即将 Query 和候选文档同时输入模型，计算两者之间的相关性分数，并通过智谱 Rerank API 演示候选文档重新排序的过程。

在检索效果评估部分，Notebook 系统介绍 **Precision@K、Recall@K、MRR、AP、MAP 和 NDCG@K** 等信息检索指标。其中 Precision 和 Recall 分别关注检索结果的准确程度与覆盖程度，MRR 关注第一个相关文档出现的位置，MAP 衡量多个相关文档的整体排序质量，而 **NDCG@K** 进一步考虑文档的多级相关性以及排名位置，尤其适合评估 Reranker 和 RAG 中的排序质量。

随后从语义搜索进一步过渡到 **RAG**。RAG 在检索流程之后增加生成模型，将用户问题和检索得到的相关文档共同提供给 LLM，使模型基于外部知识回答问题。Notebook 使用 `Phi-3-mini-4k` 作为生成模型、`thenlper/gte-small` 作为 Embedding 模型，并通过 LangChain 的 **FAISS VectorStore、Retriever、PromptTemplate 和 LCEL** 构建完整的 RAG Pipeline，实现 **Query → Retriever → Context → Prompt → LLM → Answer** 的基本流程。

在基础 RAG 之上，Notebook 进一步介绍多种 **高级 RAG 技术**，包括通过 LLM 简化和优化用户问题的 **Query Rewriting（查询重写）**、将复杂问题拆分成多个搜索请求的 **Multi-Query RAG**、需要根据前一步结果继续检索的 **Multi-hop RAG**，以及根据问题类型将查询发送到不同知识库或业务系统的 **Query Routing（查询路由）**。

最后系统介绍 **RAG 评估体系**。除了前面介绍的检索和重排序指标之外，还从 Context Precision、Context Recall 等指标评价检索上下文质量；通过 Faithfulness、Answer Relevancy、Answer Correctness 等指标评价生成答案质量；通过 Citation Recall 和 Citation Precision 评价引用质量；并使用 Latency、TTFT、Throughput、Token Usage、Cost per Query 以及 P50/P95/P99 等指标评价 RAG 系统上线后的工程性能。

通过这些实验，本 notebook 展示了一条完整的 RAG 技术路线：**文本切块 → Embedding → FAISS 向量索引 → Dense Retrieval / BM25 → Hybrid Search → Reranking → 检索评估 → Retriever → Context → LLM → RAG → Query Rewriting / Multi-Query / Multi-hop / Routing → RAG 全链路评估**，说明了如何从基础语义搜索逐步构建一个具有较高检索质量、事实准确性和工程可评估性的 RAG 系统。


## 08_multimodal_large_language_model.ipynb

本 notebook 主要介绍 多模态大语言模型（Multimodal Large Language Model，MLLM）的核心架构与关键技术，重点讲解模型如何理解图像、文本等不同模态的信息，以及如何进一步生成文本、图像、视频和音频等内容。Notebook 将主流多模态模型架构划分为四个层级：模态编码层（Modality Encoder）→ 模态对齐层（Projector/Adapter）→ 多模态融合层（LLM）→ 多模态生成与输出层（Output），并围绕这四层展开详细分析。

内容首先介绍 Vision Transformer（ViT） 的基本原理，说明如何通过 Image Patches、Patch Embedding 和 Transformer Encoder 将图像转换为视觉特征。随后进入多模态编码与嵌入技术，重点介绍 CLIP、SigLIP、SigLIP2、DINOv2 和 DINOv3 等视觉编码模型。其中 CLIP 利用双编码器和对比学习实现图文语义对齐，并通过 Hugging Face Transformers 演示文本与图像 Embedding 的生成及相似度计算；SigLIP 使用 Sigmoid Loss 改进图文匹配训练，SigLIP2 进一步增强多语言理解、局部定位和密集视觉特征；DINOv2 则通过 Teacher-Student 自蒸馏、DINO Loss 和 iBOT Loss 学习通用视觉表示，DINOv3 进一步使用 Gram Anchoring 改善密集视觉特征的质量。

接着重点介绍 模态对齐层（Modality Alignment），说明如何将视觉编码器提取的特征转换为 LLM 能够理解和利用的表示。Notebook 将对齐技术划分为三类：投影映射（Linear Projection、MLP Projector）、查询对齐（Q-Former、Perceiver Resampler）以及空间压缩与重采样（Pixel Shuffle、Token Merging 等）。其中重点分析 BLIP-2 中的 Q-Former，讲解 Learnable Queries、Self-Attention、Cross-Attention 的工作机制，以及 BLIP-2 如何通过两个预训练阶段完成视觉语言表示学习和视觉到语言的生成学习。随后使用 Salesforce/blip2-opt-2.7b 演示图像预处理、图像描述生成、视觉问答和基于 ipywidgets 的交互式多模态 Chatbot，并进一步介绍 Flamingo 中的 Perceiver Resampler 如何利用固定数量的 Latent Queries 压缩视觉 Token。

随后介绍 多模态融合层（Multimodal Fusion），其核心任务是让图像、文本、音频和视频等不同模态的信息进行交互，使 LLM 能够完成联合理解与推理。Notebook 概述了 Token Concatenation/Interleaving、Self-Attention Fusion、Cross-Attention Fusion、Gated Fusion、Hierarchical Fusion 和 Spatiotemporal Fusion 等主要融合机制，说明不同模态的特征如何参与注意力计算，并建立跨模态语义关联。

在多模态生成与输出层，Notebook 从文本生成、图像/视频生成和音频生成三个方向介绍核心技术。文本生成部分重点讲解 LM Head 如何将 Transformer 输出的 Hidden States 映射为词表 Logits，再通过 Token 选择与解码生成文本。图像生成部分介绍两条主要技术路线：基于 Visual Tokenizer、VQ-VAE、Autoregressive Transformer 和 VQ Decoder 的离散视觉 Token 生成，以及基于 Diffusion、Flow Matching 和 VAE Decoder 的连续潜空间生成。其中进一步分析 DDPM 的前向加噪与反向去噪过程、DDIM 的加速采样机制，以及 Flow Matching 如何通过学习速度场实现从随机噪声到目标数据的生成。

最后进一步扩展到 视频生成与音频生成。视频生成重点介绍 3D VAE、Diffusion Transformer、Flow Matching、Spatial/Temporal Attention 和 Video VAE Decoder 等技术，说明视频模型如何同时处理空间结构、时间连续性和运动一致性。音频生成则介绍 Autoregressive、Diffusion 和 Hybrid 三条技术路线，以及 Mel-Spectrogram、Audio VAE、EnCodec、DAC、Conformer、Vocoder 和 Audio Decoder 等技术如何共同完成音频表示、声学特征生成与波形重建。

通过这些内容与实验，本 notebook 展示了一条完整的多模态大模型技术路线：ViT → CLIP / SigLIP / DINO 视觉编码 → Linear / MLP / Q-Former / Perceiver Resampler 模态对齐 → Self-Attention / Cross-Attention 多模态融合 → LM Head / Autoregressive / Diffusion / Flow Matching 内容生成 → VQ / VAE / Video VAE / Audio Decoder 模态解码，说明了多模态模型如何从原始图像、文本等输入中提取特征、建立跨模态关联，并最终完成多种模态内容的理解与生成。


## **09_create_text_embedding_model.ipynb**

本 notebook 主要介绍 **文本嵌入模型（Text Embedding Model）的基本原理、训练方法、损失函数、评估体系以及微调技术**，重点讲解如何利用对比学习优化向量空间中的语义分布，并通过不同的训练策略提升嵌入模型的语义表示能力和领域适应能力。

内容首先介绍 **Embedding 和 Contrastive Learning（对比学习）** 的基本思想，说明如何通过模型训练使语义相近的文本在向量空间中更加接近，而语义不相关的文本相互远离。随后介绍 **SBERT（Sentence-BERT）** 的模型架构，通过对比 Cross-Encoder 和 Bi-Encoder 的计算方式，说明 SBERT 如何利用共享权重的孪生网络（Siamese Architecture）和 Mean Pooling 生成固定维度的句子嵌入向量，从而降低大规模文本相似度计算的开销。

接着进入**嵌入模型的构建与训练**，介绍如何利用 NLI（Natural Language Inference，自然语言推理）数据集中的 Entailment、Neutral 和 Contradiction 构建训练样本，并从模型架构和预训练模型来源两个维度分析基础模型的选择，包括通用预训练语言模型、领域预训练语言模型和已经训练好的 Embedding 模型。

在损失函数部分，Notebook 系统介绍了九类嵌入模型训练损失，包括 **SoftmaxLoss、CosineSimilarityLoss、ContrastiveLoss、TripletLoss、MultipleNegativesRankingLoss（MNRL）、相似度排序损失、无监督表示学习损失、知识蒸馏损失和结构增强损失**，并对其数学原理和优化目标进行详细推导。其中，相似度排序损失重点介绍 CoSENTLoss 和 AnglELoss，说明如何通过相对排序和复数空间中的角度优化提升语义相似度学习能力；无监督表示学习部分介绍 Contrastive Tension 和 TSDAE，说明如何在缺少人工标注数据的情况下训练嵌入模型；知识蒸馏部分介绍 MSELoss、MarginMSELoss 和 DistillKLDivLoss，分别从向量表示、分数差值和概率分布三个层次实现知识迁移；结构增强部分介绍 MatryoshkaLoss 和 AdaptiveLayerLoss，使模型能够灵活调整输出向量维度和推理层数。

随后介绍 **Embedding 模型的评估体系**，区分 Metric（评估指标）与 Benchmark（评估基准），并介绍 STS Benchmark、GLUE、SICK、BEIR、MTEB、C-MTEB 和 MMTEB 等代表性评估基准。其中重点分析 MTEB 中的文本分类、文本聚类、文本对分类、信息检索、重排序、语义文本相似度等评估任务，并从数学角度讲解 Pearson Correlation 和 Spearman Correlation，说明如何分别从线性相关性和等级排序相关性两个角度衡量模型预测的语义相似度。

在模型训练实践部分，Notebook 使用 GLUE 中的 **MNLI 数据集**作为训练数据，以 `bert-base-uncased` 作为基础模型，通过 `SentenceTransformerTrainer` 分别使用 SoftmaxLoss、CosineSimilarityLoss、MultipleNegativesRankingLoss 和 DenoisingAutoEncoderLoss 完成四组训练实验，并利用 STS-B 数据集和 `EmbeddingSimilarityEvaluator` 评估模型的语义表示能力。同时使用 MTEB 中的 Banking77Classification 任务进行进一步评估，说明仅依赖单一评估数据集不足以全面衡量嵌入模型的性能。

最后进入 **嵌入模型微调（Embedding Model Fine-tuning）**，重点介绍以下三种技术方向：

- **Augmented SBERT**：利用少量人工标注的 Gold Dataset 训练 Cross-Encoder，再由 Cross-Encoder 为新的句子对生成 Silver Dataset，最终结合金银数据集训练 Bi-Encoder，从而降低人工标注成本。
- **PEFT（Parameter-Efficient Fine-Tuning，参数高效微调）**：介绍 Adapter、BitFit、LoRA、AdaLoRA、DoRA、IA³、Prompt Tuning、Prefix Tuning 等方法，并重点推导 DoRA 的权重幅值与方向分解机制，以及 IA³ 对 Transformer 内部激活值的缩放机制。
- **Domain Adaptation（领域自适应）**：介绍 Source Domain、Target Domain 和 Domain Shift 等概念，说明如何将通用嵌入模型适配到特定领域，使向量空间更加符合目标领域的语义关系。

在微调实践中，Notebook 首先使用已经完成语义表示训练的 `sentence-transformers/all-MiniLM-L6-v2` 替换 `bert-base-uncased`，展示基于预训练 Embedding 模型进行进一步微调的优势。随后通过 Augmented SBERT 实验，使用 10,000 条人工标注样本构建 Gold Dataset，并利用微调后的 Cross-Encoder 为另外 40,000 条句子对生成伪标签，验证了数据增强方法在减少人工标注需求方面的有效性。

通过这些内容与实验，本 notebook 展示了一条完整的嵌入模型训练技术路线：**Embedding → Contrastive Learning → SBERT / Bi-Encoder → 训练样本构建 → 基础模型选择 → 损失函数设计 → 模型训练 → STS / MTEB 评估 → Augmented SBERT → PEFT → Domain Adaptation**，说明了如何从通用预训练语言模型出发构建文本嵌入模型，并通过损失函数优化、数据增强、参数高效微调和领域自适应等技术，进一步提升模型的语义表示能力及其在实际业务场景中的应用效果。

**这一章的核心主线：模型架构决定“如何生成向量”，训练数据决定“学习什么语义关系”，损失函数决定“如何优化向量空间”，评估体系负责“衡量向量表示的质量”，而微调技术则负责“让嵌入模型更好地适应特定任务和领域”。**

## BPE_with_Python.ipynb

使用 Python 实现 Byte Pair Encoding 算法。

本 notebook 从零实现了 BPE 的核心流程，包括初始化词表、统计相邻 token pair 的频率、选择最高频 pair、合并词表，并保存每一轮得到的 merge rules。

示例中先使用 `low`、`lower`、`lowest` 等简单语料演示 BPE 的合并过程，帮助理解子词是如何一步步生成的。随后使用 `names.txt` 中的英文名字数据进行训练，并展示训练得到的合并规则和最终词表。

最后，notebook 实现了 `encode_word` 方法，用训练好的 BPE merge rules 对新单词进行分词，从而完整演示了 BPE 从训练到编码的基本过程。




## hello_world.ipynb

LLM 入门示例，用于演示如何使用 Hugging Face `transformers` 加载本地大语言模型并完成文本生成。

该 Notebook 使用 `microsoft/Phi-3-mini-4k-instruct` 作为示例模型，包含依赖安装、模型加载、Tokenizer 初始化、文本生成 Pipeline 构建，以及中英文 Prompt 调用示例。

适合作为学习大语言模型调用流程的第一个 `Hello World` 案例。