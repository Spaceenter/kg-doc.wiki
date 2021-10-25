# 知识图谱学习指南

本文的受众为信息相关专业高年级本科生、研究生以及初级或中级软件工程师。

知识图谱的概念自2012年被谷歌提出以后，已经大规模应用在搜索、推荐、社交网络、人机信息交互、知识工程等诸多领域。知识图谱本身涉及数学、计算机科学以及软件工程的诸多核心领域，是一个典型的综合性交叉学科与工具。因此，对知识图谱的掌握，核心在于掌握其所触及的各个学科的基础知识，并且深度结合软件工程实践，在实践中加深对理论的理解和运用。

知识图谱主要涉及以下方向：
* 知识表示与知识建模。
* 大数据技术与分布式计算。
* 机器学习与神经网络，尤其是自然语言处理相关的深度神经网络。
* 搜索系统与推荐系统。
* 互联网应用架构。

从知识图涉及的诸多方向可以看出，知识图谱的科研与工程基本涵盖了当今计算机科学与软件工程的各项前沿研究与工具，所以通过知识图谱的学习与实践，能够快速提升自身的多方面能力，无论是对自身未来的科研还是工程都有深刻的意义。

## 数据标准

### 知识图谱表示

知识图谱一般采用三元组表示，比较流行的数据标准有：
* [Resource Description Framework (RDF)](https://www.w3.org/RDF/)
  * 非常流行的标准，较为繁琐，但非常完备。  
* [JSON for Linking Data (JSON-LD)](https://json-ld.org/)
  * 大量应用在互联网行业，例如网页结构化数据标注。
* [Meta Content Framework (MCF)](https://github.com/datacommonsorg/data/blob/master/docs/mcf_format.md)
  * 比较简单直观，在谷歌新一代知识图谱Data Commons上应用。
* [Terse RDF Triple Language (Turtle)](https://www.w3.org/TR/turtle/)
  * 简化版的RDF。
* [N-Triples](https://www.w3.org/TR/n-triples/)
  * 简化版的Turtle。

### 知识图谱查询语言

* [SPARQL](https://www.w3.org/TR/rdf-sparql-query/)
  * 非常流行的查询语言。
  * 一个很好地学习练习SPARQL的地方是[Wikidata Query Service](https://query.wikidata.org/)，点击页面上的`Examples`查看例子。
* 除了SPARQL之外，很多图存储与图计算的工具也提供自己的查询语言，在下面的[图数据库](#图数据库)部分详述。所有的图查询语言虽然语法不一样，但基本逻辑都比较相似。

## 机器学习

### 传统机器学习模型

虽然近年来基于神经网络的机器学习模型成为主流，但是对传统机器学习模型的理解对于理解数据分析依然有不可替代的作用。此外，传统机器学习模型还有简单、直观、高效等优点。

在理解了这些模型的原理后，也要注重实际使用。有很多库已经实现了这些模型，比较流行的是[scikit-learn](https://scikit-learn.org/stable/)。

理解以下模型：

* Classification:
  * Naive Bayes
  * Decision Tree
  * Random Forest
  * Support Vector Machine (SVM)
  * Generalized Linear Models (GLM) Logistic Regression 
* Clustering:
  * K-Means
  * Orthogonal Partitioning Clustering 
  * Expectation Maximization
* Feature Selection and Extraction
  * Non-negative Matrix Factorization 
  * Principal Components Analysis (PCA)
  * Singular Vector Decomposition (SVD)

### 神经网络

神经网络是目前最流行的机器学习模型，工具、教程、论文数量非常多。对于神经网络的学习重点在于掌握基本原理、基本算法与基本工具。

掌握基本工具：

* [PyTorch](https://pytorch.org/)
  * 学术界最流行的框架，必须熟练使用。
* [Tensorflow](https://www.tensorflow.org/) 和 [Keras](https://keras.io/)
  * 工业界较为流行的框架，要有一定的了解。其中，Keras基于Tensorflow的更高层的工具。

对于基础概念，推荐以下教程：

* [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
  * 使用Tensorflow，不过基本概念与程序都可以轻松迁移到PyTorch。

理解以下神经网络算法：

* Convolutional Neural Network (CNN)
  * 大量用于计算机视觉，但是在知识图谱embedding等方向也有应用。
* Recurrent Neural Network (RNN)
* Long Short Term Memory (LSTM)
* Autoencoder
* Attention
  * [论文](https://arxiv.org/abs/1706.03762)
* BERT
  * [论文](https://arxiv.org/abs/1810.04805)
* GPT-3
  * [论文](https://arxiv.org/abs/2005.14165)

## 存储

### 数据库

虽然图数据库对图有原生的强大的支持，但是在知识图谱工程实践过程中，需要大量应用其他各种类型数据库，所以对于各类型的主流的数据库的使用和理解非常重要。

* 关系型数据库
  * 掌握MySQL，MariaDB，PostgreSQL等主流工具。
  * 熟练使用SQL语言。深入理解主要SQL操作背后的算法实现及其效率。
  * 理解数据库索引，分片，schema设计，数据库事物，一致性等基本概念。
  * 掌握主流编程语言与关系型数据库交互的库。
* NoSQL数据库
  * 掌握MongoDB，Redis，Apache Cassandra，Apache HBase等主流工具。
  * 理解NoSQL数据库与关系型数据库的区别，以及不同的使用场景。
  * 掌握主流编程语言与NoSQL数据库交互的库。
* 数据仓库
  * 掌握Snowflake，Google Bigquery，Amazon Redshift，Dremio等主流工具。
  * 理解数据仓库与关系型数据库的区别，理解OLAP和OLTP的区别。
  * 理解数据仓库的SQL查询后面的实现算法及效率，尤其是相关的分布式计算。
  * 理解大数据中的列式存储，尤其是其与行式存储的区别。

### 图数据库

熟悉使用以下几个较为流行的图数据库，并在使用过程中加深对图的数据结构、存储、操作、计算的理解。

* [Neo4j](https://neo4j.com/)
  * 有大量开源代码，单机版及本地版可以免费使用。
  * 使用[Cypher](https://neo4j.com/developer/cypher/)作为图查询语言。
* [Apache TinkerPop](https://tinkerpop.apache.org/)
  * 完全开源，是一整套存储于计算的框架。
  * 使用[Gremlin](https://tinkerpop.apache.org/gremlin.html)作为图查询语言。
* [TigerGraph](https://www.tigergraph.com/)
  * 有图存储与查询的云服务，有足够的免费使用额度。
  * 使用[GSQL](https://docs.tigergraph.com/dev/gsql-ref)作为图查询语言。
* [JanusGraph](https://janusgraph.org/)
  * 完全开源，[底层架构](https://docs.janusgraph.org/getting-started/architecture/)基于开源NoSQL数据库和搜索索引工具。
  * 使用[Gremlin](https://docs.janusgraph.org/getting-started/gremlin/)作为图查询语言。  

## 计算

知识图谱有天然的强扩展性，是典型的大数据应用。一般来说，知识图谱项目的各个阶段都需要用到大规模的计算资源。所以对于大数据、分布式计算都需要有深入的了解。

### 分布式计算理论

分布式计算在产业界的大规模应用的标志是以谷歌早期的三篇重要论文：
* [Google File System](http://static.googleusercontent.com/media/research.google.com/zh-CN/us/archive/gfs-sosp2003.pdf)
* [Bigtable](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf)
* [MapReduce](http://static.googleusercontent.com/media/research.google.com/zh-CN/us/archive/mapreduce-osdi04.pdf)

这三篇论文详细阐述了以大规模小型机为集群的分布式计算系统，在往后很多年里出现的很多分布式计算的工具的核心思想都能在这三篇文章里找到。

### 分布式计算工具

熟悉以下几个较为流行的分布式计算工具：
* Hadoop生态系统工具，包括：
  * MapReduce：计算框架。
  * HDFS：文件存储。
  * Hive：数据仓库。
  * HBase：NoSQL数据库。
* 其他类MapReduce的计算框架：
  * Spark：全内存的计算框架。
  * Spark Streaming：实时流数据计算框架。
  * Storm：实时流数据计算框架。
* 新一代分布式计算工具：
  * Apache Flink：流数据及批处理计算框架。
  * Apache Beam：新一代分布式计算编程模型。

其中，Hadoop生态已经存在很多年，虽然性能、易用性等很多方面已经不如新一代的工具，但是作为大数据的成熟生态系统，通过了解Hadoop生态，对分布式计算的理解很有帮助。同时，很多已经部署在生产环境的系统已经使用Hadoop系列工具。

面向未来，建议专注在Spark，Flink及Beam。

## 相关项目

非盈利：
* [Schema.org](https://schema.org/)
* [Data Commons](https://datacommons.org/)
* [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)
* [cnSchema.org](http://cnschema.org/)
* [OpenKG](http://openkg.cn/)

盈利：
* [Golden](https://golden.com/)
* [Google KG Search API](https://developers.google.com/knowledge-graph)
* [Ontotext](https://www.ontotext.com/)
* [Stardog](https://www.stardog.com/)

## 书籍推荐

* Artificial Intelligence: A Modern Approach 