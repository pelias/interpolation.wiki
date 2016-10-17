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