# AI Product Development Producedure 
## 1. Business Understanding including PRD Creation

> 第一步：（理解业务需求，业务痛点）**Epic级别**
>>  例如，在一个社交化的电子购物网站中，业务部门通过不能潜在需求的优略势分析，得出潜在的产品战略方向为用户推荐可以为好友购买的商品，促进订单增长.这个可以汇总为一个Epic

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

> 2. 数据标注。收集上来的原始的数据（Row data）可以不符合模型训练的格式等要求，所以需要Data annotation，Data annotation就是给机器学习模型使用的给数据打标签的过程
> 数据标注可以包括

> > 1. Tagging(打标签，例如标注图片中哪些是猫)

> > 2. Categorizing（分类）

> > 3. Adding metadata（为原始数据如图片、视频等添加数据的额外信息和描述）



### 第二步 Pre-Processing（预处理）可以通过手动或者自动的方式进行。 including 

> Combine

> Normalization（例如， 如果一个温度随时间的预测模型，温度的数据既有摄氏度，又有华氏度，需要先转化成同样单位的数据）

> Cleansing（目的时消除数据中的噪声、错误、重复和缺失等）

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
> > ### regressive model evaluation - 方差（Variance）
> > > * 方差 (Variance): 在统计学中，方差是用来衡量一组数据离散程度（即数据分散的程度）的指标。方差越大，数据波动越大；方差越小，数据波动越小。
> > > * 个体层面 (Individual basis): 指的是针对单个个体或数据点的变异性进行衡量。例如，在生物学研究中，我们可以测量一个个体的身高、体重等特征的变异程度。
> > > * 残差误差 (Residual error): 通常在统计模型（例如线性回归模型）中使用。模型是对实际数据的近似，模型预测值和实际观测值之间的差异称为残差。残差的方差反映了模型未能解释的数据变异性。也就是说，模型预测得越准，残差的方差就越小。
> > > * 总体层面 (Aggregate): 指的是针对整个数据集或总体的变异性进行衡量。这是最常见的方差概念，例如计算一个班级学生的身高方差。
> > > * 举例说明：
> > > * 假设我们正在研究某学校学生的数学成绩。
> > > * 个体层面： 我们可以观察每个学生每次考试成绩的波动情况，例如某个学生这次考了80分，下次考了90分，再下次考了85分，我们可以计算这个学生成绩的方差，以了解其成绩的稳定性。
> > > * 残差误差： 我们可以建立一个模型来预测学生的数学成绩，例如根据学生的学习时间、智力水平等因素进行预测。模型预测的成绩与学生实际成绩之间的差异就是残差。残差的方差可以用来评估模型的预测准确性。
> > > * 总体层面： 我们可以计算整个学校或某个年级学生数学成绩的方差，以了解学生整体成绩的离散程度。
