1. The overall problem definition and processing framework:


2. identify some potential applications, such as (自动停车服务、自动导航服务、（区域）紧急事件监控) . 应用必须具有实时性和空间性
     
    自动停车服务：

    Stream1: ?car hasGeo ?cGeo（Now）

    Stream2: ?park hasState "Yes"（range 10 step 1）

    Graph:   ?park hasGeo ?pGeo

    filter(Within(1k, ?cGeo, ?pGeo))

3.  the choice of open-source systems? Spark(streaming + scalability)+ ?
  
  Hbase(no streaming + no spatial + widely-used)
  Cassandra(streaming + no spatial)
  ...

4.  工程性比较强，Academic thinking比较弱




