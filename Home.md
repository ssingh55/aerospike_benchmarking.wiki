# Benchmark documentation using go

##### Pre-requisites
 
> Install go if not installed
> Set-up the aerospike node for benchmarking
[link to setup the aerospike node and cluster ](https://sites.google.com/a/exotel.in/tech/setting-aerospike-in-obelixcalls-twilixcalls-cluster)
> If setup of cluster is required for aerospike then follow above documentation 

##### Benchmarking doc
* Get the benchmarking tool
>go get github.com/aerospike/aerospike-client-go
* Goto the below path 
> cd $GOPATH/src/github.com/aerospike/aerospike-client-go/tools/benchmark
* Run build command to get the binary file
>go build .
* Test it by 
> ./benchmark -u

Once things are done you are ready for benchmarking

##### Examples how to run

Example 1 :
Task is to run the benchmark test 
on host 10.0.2.151 and port 3000 
for 10000000 number of keys
using namespace prefix
50 character of string values
and 10% read and 90% write of the time using 64 goroutines
>./benchmark -h 10.0.2.151 -p 3000 -n prefix -k 10000000 -o S:50 -w RU,10 -c 64

Here ,
    -h host to specify where aerospike is setup or running
    -p port on which aeropsike is running
    -n namespace for aerospike cluster
    -k number of keys specified
    -o bin object type and length specification (default is integer)
    -w workload that need to be specified 
     here RU,10 specify read 10% and write 90%
     (default is I:100 which is 100% of keys to be insert workload type)
     -c number of concurrent operation you want to do (number of goroutines to be specified)
    
Example 2:
Task is to run the benchmark test 
on host 10.0.2.149 and port 3000 
for 10000000 number of keys
using namespace prefix
2000 character of string values
and 50% read and 50% write of the time using 128 goroutines
print the latency information
>./benchmark -h 10.0.2.149 -p 3000 -n prefix -k 10000000 -o S:2000 -w RU,50 -c 128 -L 5,1

Here,
    -L print the latency information where 1st specify number of column to be displayed and second specify power of 2 multiple between each range
    
Example 3:
    Task is to run the benchmark test in
    debug mode on host localhost and port number 3000
>./benchmark -h localhost -p 3000 -d

Here,
    -d specify to run the benchmark in debug mode for example to see the timeout or error
    
Example 4:
    Task is to run the benchamrk test
    on host 10.0.2.149 and port 3000 
    for 10000000 number of keys
    using namespace prefix
    2000 character of string values
    and 50% read and 50% write of the time using 32 goroutines
    with maximum number transaction per second to 100
>./benchmark -h 10.0.2.149 -p 3000 -k 10000000 -n prefix -o S:2000 -w RU,50 -c 32 -g 100

Here,
    -g specify throttle transactions per second to a maximum value of 100




