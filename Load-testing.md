In its default configs, [the turnkey stack](https://demo.avalonmediasystem.org) compared favorably to a [single-VM installation](https://pawpaw.dlib.indiana.edu).

## The test
Was done in Neoload, it simulates a real user browsing, searching and streaming. Users are launch in succession, 

## Turnkey load test
### Specs
* EC2: t2.xlarge
* RDS: t2.micro + t2.small
* ElastiCache: cache.t2.small
### Result
![](https://i.imgur.com/veNrUNX.png)
* Avalon performs generally well with 105 concurrent users. 
* 2.5% of requests failed around adaptive m3u8 (to be improved by caching) and item view page.
* Average throughput of 403Mbps and response time climbed to 13s at its worst.

## Single VM load test
### Specs
* Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz
* 16GB RAM
### Result
![](https://camo.githubusercontent.com/9c35964f222f5323b095f8decfcdc477b114401d/68747470733a2f2f696d616765732e7a656e68756275736572636f6e74656e742e636f6d2f3563633163373964306365356630376463633932656562642f64616466363139332d323961662d346262312d393166302d646661323031643833356565)
* With 55 users, response time steadily climbed up to 60s
* Average throughput of 11Mbps
