    $ ab -n 2000 -c 500 http://localhost:8090/default/1/1/0.png
    This is ApacheBench, Version 2.3 <$Revision: 1528965 $>
    Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
    Licensed to The Apache Software Foundation, http://www.apache.org/
    
    Benchmarking localhost (be patient)
    Completed 200 requests
    Completed 400 requests
    Completed 600 requests
    Completed 800 requests
    Completed 1000 requests
    Completed 1200 requests
    Completed 1400 requests
    Completed 1600 requests
    Completed 1800 requests
    Completed 2000 requests
    Finished 2000 requests
    
    
    Server Software:        Erlang-Tile-Server
    Server Hostname:        localhost
    Server Port:            8090
    
    Document Path:          /default/1/1/0.png
    Document Length:        9873 bytes
    
    Concurrency Level:      500
    Time taken for tests:   0.674 seconds
    Complete requests:      2000
    Failed requests:        0
    Total transferred:      19924000 bytes
    HTML transferred:       19746000 bytes
    Requests per second:    2967.53 [#/sec] (mean)
    Time per request:       168.490 [ms] (mean)
    Time per request:       0.337 [ms] (mean, across all concurrent requests)
    Transfer rate:          28869.63 [Kbytes/sec] received
    
    Connection Times (ms)
                  min  mean[+/-sd] median   max
    Connect:        0    0   2.1      0      21
    Processing:     0    3  11.3      1     207
    Waiting:        0    2  11.2      1     206
    Total:          0    3  11.5      1     207
    
    Percentage of the requests served within a certain time (ms)
      50%      1
      66%      2
      75%      2
      80%      2
      90%      5
      95%      9
      98%     14
      99%     20
     100%    207 (longest request)