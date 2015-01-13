## Experiment 2
Compare the streaming performance of ST-RDF with other streaming RDF systems and show the throughput and scalability. 

### Goal
1. show the advantages of our streaming optimization strategies compared to naive system
  
 -cache optimization
 
 -query plan

2. show the performance advantages of our system  
3. show the performance for window joins of different sizes
4. show the scalability for increasing nodes

### Design
1. compared systems: CQELS、E-CQELS、C-SPARQL、 ETALIS
2. data sets: refer to CQELS
3. queries: refer to CQELS
### Results

##Problem
1.Which data sets and queries should be used?
    There is no standard benchmark data and query for sensor or M2M applications. CQELS provide two benchmark, one is quite simple and the other is about streaming social media. 

Related definition:
    S(mn): a set of sliding window whose range is m, step is n. m and n represent a logical time unit, such as one second. For the background knowledge, its m and n are approximate to infinity.
     
      