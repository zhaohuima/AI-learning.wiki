# GenAI产品需要考虑的方面：Generative AI Product needs
## Text Processing
## Operational Cost
## Privacy and Security
## License Flexibility
## LLMops
## Measurement & Metrics
### Metrics

To measure the impact of AI products, product managers should focus on defining clear key performance indicators (KPIs) that align with the product's goals and user needs. These KPIs should consider both performance metrics (e.g., accuracy, precision, recall) and fairness metrics (e.g., demographic parity, equalized odds).

#### Traditional Metrics

Metrics like engagement, ROI, satisfaction, and retention are insufficient for measuring AI products such as language models and RAG systems. They don't capture non-deterministic AI behaviors and far-reaching consequences of AI outputs.

#### New Metrics

AI-specific metrics are needed to evaluate the accuracy of generated content, relevance to user intent and context, and fairness of language and outputs. Key metrics for a RAG system include:

- **Context Precision**: accuracy of retrieved information
- **Context Recall**: comprehensiveness of responses
- **Bias metrics**:
  - **Geographical Bias**: avoiding preferential treatment based on e.g., mango origin or customer location
## Implementing Bias Mitigation Techniques

> > ***Practical techniques for bias mitigation:

> > - **Diverse Data Collection**: Assembling wide-ranging datasets is crucial for building inclusive AI systems.
> > - **Bias Detection and Regular Audits**: Implementing processes to identify and examine biases within AI systems.
> > - **Bias Mitigation Algorithms**: Applying specific algorithms to reduce bias in traditional AI products.
> > - **Evaluation Metrics for Language Models**: Using metrics like recall and precision to assess and mitigate bias in language generation and retrieval processes.

- **Use case-specific metrics**:
  - "Mango Recipe Accuracy"
  - "Mango Variety Coverage"

example 
#### 可考虑的度量标准

| 类别       | 度量标准          | 描述                                                               |
|------------|-------------------|--------------------------------------------------------------------|
| 检索       | 上下文精度        | 测量聊天机器人在检索与客户查询芒果相关的相关信息的准确性          |
| 检索       | 上下文召回率      | 评估聊天机器人在其回答中是否全面涵盖了所有相关信息                |
| 生成       | 真实性            | 评估聊天机器人回答的准确性，以及是否反映了事实数据和客户意图     |
| 生成       | 答案相关性        | 确保聊天机器人的回答能够直接回应客户提出的问题                  |
| 产品特定   | 芒果食谱准确性    | 测量聊天机器人回答中提供的准确且相关的芒果食谱的百分比            |
| 产品特定   | 芒果品种覆盖度    | 测量聊天机器人回答中提到至少三种不同芒果品种的百分比              |
| 其他       | 偏见              | 监控聊天机器人回答中的性别、种族、政治或地理偏见                 |
| 其他       | 流畅度            | 检查聊天机器人沟通中的清晰度和语法正确性                          |
| 其他       | 多样性            | 确保涵盖广泛的芒果相关主题，并且回答包括多种芒果品种和食谱        |
| 其他       | 效率              | 测量聊天机器人的响应速度和资源效率          
## Enhance Accuracy

#### LLM Performance Optimization Chart

**Y-Axis: LLM Optimization**  
(Model Improvement, Fine-Tuning, Parameter Optimization)

↑  
│  
│         High Context, High Optimization  
│         (Best Performance)  
│             [🟢]  
│  
│                [⚪] High Optimization, Low Context  
│  
│  
│  
│------------------------------------------→ **X-Axis: Context Optimization**  
                                (Prompt Engineering, Context Injection)  
│  
│  
│                [⚪] Low Optimization, High Context  
│  
│         Low Context, Low Optimization  
│         (Baseline Performance)  
│             [⚪]  
│  
0


### Fine tuning
> LLM + Topic - Specific Data = better Performing LLM
> Fine-Tuning  is good for 
> > Emphasizing Knowledge that already exists in the model
> > customizing the structure or tone of responses
> > teaching a model very complex instructions

### Retrieval Augmented Generation
> https://www.youtube.com/watch?v=4PdQ_7sCFYY
> What RAG is good for ?
> > introducing new information to the model to update its knowledge
> > reducing hallucinations by controlling content
> What RAG is not good for?
> > Embedding understanding of a broad domain
> > Teaching the model to learn a new language, format or style
> > Reducing token usage


