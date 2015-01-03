# Basic Info
### Candidate Titles:
1. Large-scale real-time semantic spatial-temporal data processing model/engines for semantic web of everything(SWoE)

### Publishing Targets:
               Con                                         Deadline                      Notification
1. International Semantic Web Conference	            5月初	                     7月初
2. International Conference on Semantic Web and Web Services	June 5	                    June 14
3. IEEE/WIC/ACM International Conference on Web Intelligence and Intelligent Agent Technology	Apr 15	7月初
4. IEEE World Forum on Internet of Things	            Oct 11	                     Nov 30
5. IEEE International Conference on Internet of Things	    April 23	                     May 31
6. International Conference on Information Processing in Sensor Networks October 20	     January              
7. IEEE International Conference on Mobile Ad-hoc and Sensor Systems	May 2nd	             July 21
8. International Conference on Web Intelligence, Mining and Semantics	Mar 24	             Apr 27
9. European Semantic Web Conference	                    Jan 19	                     Mar 9

# Overview
## Motivation
第一段：数据采集发展（M2M）->许多传感器连接在一起或者web(列个数据)->这产生了大量的、动态的、结构各异和空间异构的数据（列个数据），除了传统的物理传感器之外，许多社交的传感器数据也十分有用，这可以统称为social sensor，除此之外，许多应用还需要额外的一些背景数据的支持（例如道路、地理等数据）-> Internet of everything
因此，this poses great challenges to 这些数据的集成和处理产生了极大的挑战。

第二段：Semantic web对于IOT十分重要 -> 一方面提供标准的词汇和本体来无缝的集成这些大数据（linked sensor network）， semantic web of thing(everything)->另一方面，提供了查询与推理多种方法帮助处理这些数据。

第三段： However，considering the characteristics of IOT data，很大一部分数据和应用都是spatial-temporal related和数据量很大的（例如） ->尽管semantic web 研究人员提出了一些方法，比如csparql cqels以及OGC提出的geosparql和欧盟的strabon， 但面对着这部分数据时，传统的语义技术本身还存在着一些限制，例如对大规模实时空间数据的查询与推理支持等等。

第四段： In fact,处理IOT数据的结构包含机器层、语义中间层、数据层、应用层等等。从语义方面的视角来说，（semantic oriented 将前面2个图合并起来，参考下m2m），按照时间维度，数据的来源主要包括流式数据和静态数据，按照空间维度，数据分为空间实体和非空间实体（spatial objects）

With the advances in sensor data collection and communication technologies, such as pervasive and embedded devices, RFID Technology and M2M paradigm have lead to a large number of connected smart devices along with the web and continuously transmit their data over time.  It is estimated that there will be around 25 billion devices connected to the Internet by 2015 and 50 billion by 2020 (Evans, 2011). Such a stunning number of highly distributed and heterogeneous devices will generate massive, dynamic, various, and highly-heterogeneous data. Besides, other large-scale background data also needs to be used to support all kinds of applications. This poses great challenges to the integration, process and analysis of data.  

The Semantic Web technologies are viewed as a key for the development of IOT. In specific, it serves as the following three purposes: First, it provide us with a good way to resolve the problems of inter-operability and integration within this heterogeneous world of IOT resources and devices by defining and reusing some standard semantic concepts. Much efforts have been put on the area. For example, ontologies such as the W3C’s SSN ontology (Lefort et al., 2011; Compton et al., 2012) have been developed, which offers a number of constructs to formally describe not only the sensor resources but also the sensor observation and measurement data. Thus, the Internet of Things will become a Semantic Web of Things(SWT) after encapsulating the semantically enriched descriptions to IOT data.

Secondly, the Semantic Web provides a seamless interface to facilitate the interactions of SWT and other existing non-IOT knowledge or services such as Linked Data, DBpedia, LinkedGeodata, various kinds of Web Services and so on. So the SWT, along with the background knowledge, will create a more widely connected world-Semantic Web of Everything(SWeT), which have billions of people, sensors, objects and ‘things’ connecting each other is changing the way organizations and consumers interact with each other and the environment around them.

At last, applying the semantic query and reasoning technologies can help us analyze and mine the SWeT data to have a better understanding about our physical world.

However, considering the another two characteristics of IOT data: dynamics and scale, current Semantic Web still exists many limitations:   

In fact, the overall architecture of SWeT can be summarized in figure 1, which including machine layer, communication layer, semantic 

## Major Contributions
### 1. We propose a elastic and scalable framework for processing large-scale real-time spatial-temporal data.
### 2. We give corresponding formal definitions and identify several typical application scenarios
### 3. We evaluate our system.
# Problems Specification
<Describe the problem using formal definitions>
Given a static background knowledge K(b) and set of real-time sensor data(both social and physical sensors) that comes from the heterogeneous environment, denoted as D(st)k, s represents the spatial location, t is the temporal notation, k represents the ids of the different sensors in a certain spatial location.   
![data model from the semantic perspective](https://raw.githubusercontent.com/wiki/hualichenxi/ST-RDF/images/data%20model%20from%20the%20semantic%20perspective.png)
Other definitions:
Window:
Valid Window:


# Approach & Solution
## General Description
## Methods or Models

# Experiment Design
## Data Insight & Expected Results
(Based on your commonsense, what kind of results you can expect based on current data and problem in hand?)
## Experiment 1
Compare the spatial performance of ST-RDF with other spatial RDF systems. 

### Goal
1. show the advantages of our spatial optimization strategies(naive system)
2. show the performance advantages of our system  
3. show the performance for different spatial operations
### Design
compared systems: Strabon、Parliament、spatial-rdf3x、naive system
data sets: refer to Strabon
queries: stSPARQL+spatial-rdf3x
### Results

## Experiment 2
VS. Streaming RDF Stores(CSparql、CQELS...)
### Goal
### Design
### Results
 
## Experiment 3
Combined spatial-temporal applications
### Goal
### Design
### Results

# Literature Survey & Related Work
1. A Native and Adaptive Approach for Unified Processing of Linked Streams and Linked Data
2. C-SPARQL: A CONTINUOUS QUERY LANGUAGE FOR RDF DATA STREAMS
3. Strabon: A Semantic Geospatial DBMS
4. Deep integration of spatial query processing into native RDF triple stores
Andreas

## (Sub domain 1)
1. (Article title): what has been done? what's the difference between their work and yours? 
2. 
## (Sub domain 2)