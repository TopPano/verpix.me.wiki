# Elasticsearch (ES)
We'll choose 2 kind of ES instance node:

- master node:
  - responsible of cluster-wide operation, like create & delete index(table)
  - reserve some cluster metadata, like shard table
  - route search & indexing and other CRUD request to data node
- data node:
  - responsible of executing those requests routed by master node
  - I plan building 1 master node & 2 data node on 3 VMs.

The architecture overview is below:
![](https://github.com/TopPano/verpix.me/blob/master/docs/images/ELK_arch.png)