1. the choice of open-source systems? Spark(streaming + scalability)+ ?
  
  Hbase(no streaming + no spatial + widely-used)
  Cassandra(streaming + no spatial)
  ...

2. find some potential applications, such as (自动停车服务、自动导航服务) . 应用必须具有实时性和空间性
自动停车服务：

 Stream1: ?car hasGeo ?cGeo

 Stream2: ?park hasState "Yes"

 Graph:   ?park hasGeo ?pGeo

 filter(Within(1k, ?cGeo, ?pGeo))


3. The formal definitions: