note: the first request will block while libpostal is loaded, a single request was send to the server before testing began in order to ensure we get realistic real-world performance measurements.

```
$ git log -1
commit bb6ee9d20b80d90c5a0927cf68f17abc95904584
Author: Peter Johnson <insomnia@rcpt.at>
Date:   Mon Oct 17 12:17:26 2016 +0200

    test: add search tests
```

```
$ l /data/address.db /data/planet.bak 
-rw-rw-r-- 1 peter peter  16G Okt 17 13:01 /data/address.db
-rw-rw-r-- 1 peter peter 5.6G Okt  6 18:32 /data/planet.bak
```

```
$ md5sum /data/address.db /data/planet.bak
5ce2a43121c470404ca4c57520b73a58  /data/address.db
b4522c6a351cac8f72d0bd741a411d4f  /data/planet.bak
```

```
$ ab -c1 -n1000 "http://localhost:3000/search/geojson?lat=-41.288788&lon=174.766843&number=16&street=glasgow%20street"
This is ApacheBench, Version 2.3 <$Revision: 1638069 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 100 requests
Completed 200 requests
Completed 300 requests
Completed 400 requests
Completed 500 requests
Completed 600 requests
Completed 700 requests
Completed 800 requests
Completed 900 requests
Completed 1000 requests
Finished 1000 requests


Server Software:        
Server Hostname:        localhost
Server Port:            3000

Document Path:          /search/geojson?lat=-41.288788&lon=174.766843&number=16&street=glasgow%20street
Document Length:        190 bytes

Concurrency Level:      1
Time taken for tests:   1.958 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      393000 bytes
HTML transferred:       190000 bytes
Requests per second:    510.63 [#/sec] (mean)
Time per request:       1.958 [ms] (mean)
Time per request:       1.958 [ms] (mean, across all concurrent requests)
Transfer rate:          195.97 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.0      0       0
Processing:     1    2   1.6      2      49
Waiting:        1    2   1.6      2      49
Total:          1    2   1.7      2      49

Percentage of the requests served within a certain time (ms)
  50%      2
  66%      2
  75%      2
  80%      2
  90%      3
  95%      3
  98%      4
  99%      4
 100%     49 (longest request)
```

```
$ ab -c100 -n1000 "http://localhost:3000/search/geojson?lat=-41.288788&lon=174.766843&number=16&street=glasgow%20street"
This is ApacheBench, Version 2.3 <$Revision: 1638069 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 100 requests
Completed 200 requests
Completed 300 requests
Completed 400 requests
Completed 500 requests
Completed 600 requests
Completed 700 requests
Completed 800 requests
Completed 900 requests
Completed 1000 requests
Finished 1000 requests


Server Software:        
Server Hostname:        localhost
Server Port:            3000

Document Path:          /search/geojson?lat=-41.288788&lon=174.766843&number=16&street=glasgow%20street
Document Length:        190 bytes

Concurrency Level:      100
Time taken for tests:   1.544 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      393000 bytes
HTML transferred:       190000 bytes
Requests per second:    647.66 [#/sec] (mean)
Time per request:       154.401 [ms] (mean)
Time per request:       1.544 [ms] (mean, across all concurrent requests)
Transfer rate:          248.57 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    1   1.8      0       9
Processing:    98  149  34.8    137     304
Waiting:       98  149  34.8    137     304
Total:        100  150  35.2    138     304

Percentage of the requests served within a certain time (ms)
  50%    138
  66%    155
  75%    164
  80%    169
  90%    214
  95%    226
  98%    254
  99%    259
 100%    304 (longest request)
```

```
$ ab -c1000 -n1000 "http://localhost:3000/search/geojson?lat=-41.288788&lon=174.766843&number=16&street=glasgow%20street"
This is ApacheBench, Version 2.3 <$Revision: 1638069 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 100 requests
Completed 200 requests
Completed 300 requests
Completed 400 requests
Completed 500 requests
Completed 600 requests
Completed 700 requests
Completed 800 requests
Completed 900 requests
Completed 1000 requests
Finished 1000 requests


Server Software:        
Server Hostname:        localhost
Server Port:            3000

Document Path:          /search/geojson?lat=-41.288788&lon=174.766843&number=16&street=glasgow%20street
Document Length:        190 bytes

Concurrency Level:      1000
Time taken for tests:   1.063 seconds
Complete requests:      1000
Failed requests:        0
Total transferred:      393000 bytes
HTML transferred:       190000 bytes
Requests per second:    940.46 [#/sec] (mean)
Time per request:       1063.307 [ms] (mean)
Time per request:       1.063 [ms] (mean, across all concurrent requests)
Transfer rate:          360.94 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0   25  18.0     29      54
Processing:   152  477 119.2    468     761
Waiting:      152  477 119.2    467     761
Total:        152  502 123.7    495     786

Percentage of the requests served within a certain time (ms)
  50%    495
  66%    541
  75%    569
  80%    635
  90%    684
  95%    700
  98%    715
  99%    720
 100%    786 (longest request)
```