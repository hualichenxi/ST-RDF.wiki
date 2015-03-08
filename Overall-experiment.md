# ![logical schema for the M2M applications](https://raw.githubusercontent.com/wiki/hualichenxi/ST-RDF/images/logical%20schema.png)


## Experiment 1
Compare the streaming performance of ST-RDF with other streaming RDF systems

### Goal
show the advantages of our streaming system in performance and scalability 
with varied data and varied nodes

### Design 1: single query comparison
1. implement in single node and clusters: CQELS、E-CQELS、C-SPARQL、ETALIS
2. data sets: our benchmark+auxiliary data

###Queries  A
Q1. Query a bus's location by giving the name.  
Q2. Query the name and location for the PM2.5 sensors having a value >= 100
Q3. Notify two people when they reach the nearby locations 
Q4. Notify two people when their friends and they reach the same locations
Q5. Query the taxis that is in the same locations with a given people 

### Results

## Experiment 2
We evaluate the throughout for different basic operators in the ST-RDF with varied nodes.

### Goal
1. show the throughout of operators
2. show the scalability of operators

### Design 2: operators
1. triple matching operator with 10k,100k... concurrent triple patterns: this is the basic function for streaming query
2. spatial range query operator with 10k, 100k... concurrent spatial within queries: this is the basic function for spatial query.
3. binary join: streaming+static(should specify the number of mappings)
4. spatial binary join: streaming+static(Q4)
5. spatial binary join: streaming1+streaming2(Q3)
6. Aggregation 

### Queries B
Q1: Given the id, query the GPS of numbers of people
Q2: Query the taxis within numbers of regions
Q3: Query the name and GPS of numbers of taxi drivers
Q4: Query the restaurants near a people
Q5: Query the taxis near a people
Q6: Count the number of taxis in the last 60 seconds.

### Results


## Experiment 3
We evaluate the throughout for different basic operators in the ST-RDF with varied nodes.

### Goal
1. show the throughout of operators
2. show the scalability of operators

### Design 2: operators
1. triple matching operator with 10k,100k... concurrent triple patterns: this is the basic function for streaming query
2. spatial range query operator with 10k, 100k... concurrent spatial within queries: this is the basic function for spatial query.
3. binary join: streaming+static
4. spatial binary join: streaming+static(Q4)
5. spatial binary join: streaming1+streaming2(Q3)
6. Aggregation 

### Results

Queries  

1. query the taxies(bus、people、friends) within a region

2. query the average of AQI/PM2.5 within a region

3. query the taxies/friends near a people 

4. query the parks/res near a people

5. query the parking lots/available bikes near a car/people

Query1:

Select ?t where {

?t type "taxi(bus、people、friends)"

Stream: ?t hasGeo ?g[T1]

Filter Within(?g, Polygon)

}


Query2:

Select Average(?t) where {

?t hasGeo ?g

?t type "PM2.5/AQI"

Stream: ?t hasValue ?v[T1]

Filter Within(?g, Polygon)

}


Query3:

Select ?t where {

?p name "Jack"

?t type "taxi"

Stream1: ?p hasGeo ?g1[T1]

Stream2: ?t hasGeo ?g2[T2]

Filter Distance(?g1, ?g2)<"2km"

}


Query4:

Select ?park where {

?people name "Jack"

?park type "park"

?park hasGeo ?g1

Stream: ?people hasGeo ?g2[T1]

Filter Distance(?g1, ?g2)<"1km"

}


Query5:

Select ?p where {

?car hasID "001"  

?p type "park"

?p hasGeo ?g1

Stream1: ?car hasGeo ?g2[T1]

Stream2: ?p hasSpots ?num 

Filter Distance(?g1, ?g2)<"1km"

Filter ?num>10

}


