# AI Product Lifecycle(CRISP-DM Process) 
## 1. Problem Definition and AI Feasibility: Clearly defining the problem and assessing AI’s potential to solve it
## 2. Data Acquisition and Preparation: Gathering, cleaning, and preparing data for model development
## 3. Model Development and Training: Creating and refining AI models through iterative processes
## 4. Model Evaluation and Refinement: Testing models with unseen data and making necessary adjustments
## 5. Deployment: Integrating the AI model into the product environment
## 6. Monitor and Measure: Continuously monitoring model performance and updating it based on new data and user feedback
## Reference including examples: https://www.datascience-pm.com/ai-lifecycle/

# AI Product Development Producedure 
## 1. Business Understanding including PRD Creation

> 第一步：（理解业务需求，业务痛点）**Epic级别**
>>  例如，在一个社交化的电子购物网站中，业务部门通过不能潜在需求的优略势分析，得出潜在的产品战略方向为用户推荐可以为好友购买的商品，促进订单增长.这个可以汇总为一个Epic

> 第二步：Prioritization **AI Initiative 优先级排序**
> > 根据RICE框架进行优先级排序（Reach, Impact, Confidence, Effort）
> > > RICE Acronym
> > > Reach measures how many people a feature will impact within a specific timeframe. This helps predict the number of users or customers who will benefit from the project.
> > > Impact evaluates the potential benefit of a feature, predicting how much it will help end-users by solving problems or improving their experience.
> > > Confidence assesses how certain you are that the feature will deliver the expected benefits based on data, expertise, and past experiences.
> > > Effort estimates the amount of work required to implement the feature, including time, cost, and resources.
> > > > Calculating the RICE Score
> > > > We calculated the RICE score using the formula:
> > > > RICE Score
=
(
Reach
×
Impact
×
Confidence
)
Effort
RICE Score= 
Effort
(Reach×Impact×Confidence)
​
 
> > > > Each component is rated on a scale of 1 to 10, and the resulting score helps determine which features should be prioritized on the product roadmap.

> > > > Note that there are variations of RICE scoring that use different number scales, as well as variations where the Effort score is calculated differently, causing the formula to be 
R
×
I
×
C
×
E
R×I×C×E instead of the formula we used. Clear communication will help to ensure that you and your team are aligned on your prioritization technique.

> 第二步：Product Requirements(产品需求)。**Feature级别**
> > 作为AI产品经理，抓住为用户推荐好友可能喜欢的商品这个核心点，引申出更加细节的用户需求，比如user-based collaborative filtering(基于用户的协同过滤。)基于用户的协同过滤 是一种推荐算法，通过分析用户之间的相似性来推荐物品。其核心思想是：
> > > 相似用户的行为相似：如果用户A和用户B在过去对一些物品有相似的评分或行为，那么用户A喜欢的物品，用户B也可能会喜欢，反之亦然。
推荐策略：根据目标用户的“邻居”——那些与其兴趣相似的其他用户——的偏好，来推荐物品。

> 第三步：寻找不能满足上一步feature描述的产品需求的算法模型 **Story级别**
> > 找到具体的满足上一步的算法，以user-based collaborative filtering举例，.
> > > 杰卡德相似度（Jaccard Similarity）
说明： 杰卡德相似度用于衡量两个用户在共同评分的物品上的重合程度，适用于二元评分数据（如是否购买、是否喜欢）。​
 https://www.cnblogs.com/BlogNetSpace/p/18265441
应用： 适用于电商平台中基于购买行为的推荐系统。

> 第四步：寻找这个算法所需的数据

> 第五步：根据数据类型进行分类（例如回归算法中要找出是auto-regressive 类型的数据还是Exgonous类型的数据），理解每种数据如何contribute 算法模型的输出结果

> 第六步：根据贡献度的大小，拆分数据的优先级（MVP）

## 2.Data Preparation
### 第一步 Data Collection including new data annotation（标注）
> 1. 对于Supervised learning model, 收集数据时需要考虑
> > **Data Quality。** 包括

> > > Suitable（Relevant）

> > > Accurate

> > > complete

> > > Reliable

> > **Data Quantity** (Diversity)

> 2. 数据标注。收集上来的原始的数据（Row data）可以不符合模型训练的格式等要求，所以需要Data annotation，Data annotation就是给机器学习模型使用的给数据打标签的过程。注释后的数据被称为“真实数据”（ground truth data）。要创建注释指南：清晰的注释指南确保一致性，良好的说明应包括示例，以减少混淆，包括对EDGE case(极端情况)的guidance
> 数据标注可以包括

> > 1. Tagging(打标签，例如标注图片中哪些是猫)
> > > 1. 文本标注。例如在自然语言处理中，
> > > > * 在文本中标注entity（实体可以是人名、地名、组织机构名，品牌名（e.g. Coca-cola可以被标注为品牌名），事件名称（e.g.奥运会）等,）； 
> > > > * sentiments 情感，（通常用来指人们对某事物、某事件或某人的态度、看法和感受）； 
> > > > * speech (要在文本中标注每一个词的词性，例如名词动词副词连词等)，这种对speech文本中每个词性的标注可以帮助自然语言模型理解句子的语法结构；
> > > > * Intent Recognition（意图识别）也是标注的一种，经常用于chatbot 虚拟助手的开发中，例如针对不同的语句，需要识别出句子的意图是1.set a reminder 2. send an email 3. make a phone call 4. display the time 5. send a text message; 
> > > > * Other Types of Text Classification: Labeling text as containing categories such as political content, hate speech, safety, spam, urgency, or sarcasm
> > > 2. 图片标注。
> > > > * Bounding Box（边界框，矩形框），就是用矩形来框住图像中的特定物体，以便于机器学习模型进行对象检测和识别。示例：在一张包含多辆汽车和行人的街景图像中，边界框可以围绕每辆汽车和每个行人，帮助模型学习如何识别和定位这些对象。
> > > > * Polygons（多边形）是一种图像标注技术，用于精确地轮廓描绘图像中的对象或感兴趣区域。这种技术通常用于需要高精度标注的场景，例如：医学影像，在医学影像分析中，多边形可以用来标注肿瘤或其他病变区域。
> > > > * Pixel segmentation（像素分割）是一种图像标注技术，它通过为图像中的每个像素分配一个类别标签来实现对图像的详细理解。例如：医学影像：在医学影像分析中，像素分割可以用于识别和标注肿瘤或其他病变区域，帮助医生进行诊断。
> > > 3. 视频标注。
> > > > * single frame 标注
> > > > * multi frame 标注
> > > > * Polylines 多线段标注。例如医学影像：在医学图像分析中，用于动态标注器官呼吸中的病变的边界。
> > > 4. Audio 标注（音频标注）
> > > > * Verbatim transcription（逐字转录）是一种将口语或音频内容逐字记录下来的技术。在这种转录方式中，转录者会尽可能准确地捕捉说话者所说的每一个字，包括填充词、停顿、重复和口语中的其他特征。应用于法律领域、学术研究等
> > > > * 情感标注。标注语气的情感

> > 2. Categorizing（分类）

> > 3. Adding metadata（为原始数据如图片、视频等添加数据的额外信息和描述）



### 第二步 Pre-Processing（预处理）可以通过手动或者自动的方式进行。 including 

> Combine

> Normalization（例如， 如果一个温度随时间的预测模型，温度的数据既有摄氏度，又有华氏度，需要先转化成同样单位的数据）

> Cleansing（目的时消除数据中的噪声、错误、重复和缺失等）。例如，在图片数据中剔除模糊不清或者无法打开的图片

### 第三步 Splitting。把数据集分成子集分别用于，training（80%）, validation（10%）, test（10%）

## 3.Training Model preparation(Algirithms)

> ### 在supervised training model中，有3中典型的针对regression的算法，这三种模型使用的feature sets范围从小到大，

> > 3.1.1 线性回归

> > 3.1.2. 决策树

> > 3.1.3. 神经网络（适用于极度复杂的数据）

> ### 在supervised training model中，有3中典型的针对classification的算法

> > 3.2.1. Logistic Regression

> > 3.2.2. Decision Tree

> > 3.2.3. Neural Networks

> ## 4.Training Model Evaluation
> > ### regressive model evaluation 
> > > ### RMSE（Root Mean Squared Error）
> > > * 误差 (Error): 这是最基本的概念，指的是单个预测值与真实值之间的差异。误差可以是正的（预测值偏大）或负的（预测值偏小）。
> > > * 均方误差 (MSE, Mean Squared Error): 为了综合衡量所有预测值的误差，我们通常会计算误差的平方的平均值。这就是均方误差。平方的目的是为了消除正负误差相互抵消的影响，并放大较大的误差。
> > > * 均方根误差 (RMSE): 由于 MSE 对误差进行了平方，导致其量纲（单位）与原始数据的量纲不同。为了保持量纲的一致性，并使误差更易于解释，我们对 MSE 取平方根，就得到了 RMSE。RMSE 的计算公式如下：
> > > * **RMSE = √(∑(预测值 - 真实值)² / n)**, 其中：
> > > * ∑ 表示求和。
> > > * 预测值 指的是模型预测的结果。
> > > * 真实值 指的是实际观测到的数据。
> > > * n 指的是样本数量。
> > > * 举例说明：
> > > ### R^2. R² 的计算公式是：R² = 1 - (残差平方和 / TSS)
> > > * R^2 在0到1之间，越接近于1，模型预测的越准确
> > ### Classification model evaluation 
> > > ### Accuracy (True Positives + True Negatives)/All predictions
> > > ### Precision AKA Positive Predictive Value(PPV) True Positives/(True Positives + False Positives)
> > > ### Recall True Positves/(True Positives + True Negatives)
> > ### 注意model不要overfitting 或者underfitting
> > > * Overfitting. 现象是在测试数据集中model表现差，但在训练测试集中表现好；原因可能是测试数据过拟合（可能是因为没有剔除脏数据）；
> > > * Underfitting. 在测试集和训练数据集中都表现差