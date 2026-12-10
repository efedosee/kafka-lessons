# Producer performance demo
# Configure batch size for producer
## Go into Docker Kafka container
```shell
docker debug kafka-producer-kafka-1-1
```
## Create topic
```shell
kafka-topics --create --topic test --replication-factor 3 --bootstrap-server kafka-1:29092
```
## With batch size 1 Kb
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=1024 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With batch size 5 Kb
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=5120 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With default batch size (16 Kb)
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property bootstrap.servers=kafka-1:29092 --print-metrics
 500000 records sent, 26279.827604 records/sec (25.66 MB/sec), 1110.03 ms avg latency, 3257.00 ms max latency, 892 ms 50th, 2330 ms 95th, 3006 ms 99th, 3227 ms 99.9th.
```
## With batch size 64 Kb (recommended by Amazon https://docs.aws.amazon.com/msk/latest/developerguide/bestpractices-kafka-client.html#bestpractices-kafka-client-performance)
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=65536 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With batch size 128 Kb (recommended by Amazon https://docs.aws.amazon.com/msk/latest/developerguide/bestpractices-kafka-client.html#bestpractices-kafka-client-performance)
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=131072 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With batch size 256 Kb
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=262144 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With batch size 500 Kb
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=512000 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With batch size 1Mb
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=1048576 bootstrap.servers=kafka-1:29092 --print-metrics
```
## With batch size 2Mb (greater than broker's message.max.bytes)
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=2097152 bootstrap.servers=kafka-1:29092 --print-metrics
```

# Configure producer compression type
## Default value
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=102400 bootstrap.servers=kafka-1:29092 
```
## Set compression.type to lz4
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=102400 compression.type=lz4 \
    bootstrap.servers=kafka-1:29092 
```
## Set compression.type to gzip
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=102400 compression.type=gzip \
    bootstrap.servers=kafka-1:29092 
```
## Set compression.type to zstd
```shell
kafka-producer-perf-test --topic test --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property batch.size=102400 compression.type=zstd \
    bootstrap.servers=kafka-1:29092 
```

# Acks all and min.insync.replicas 3
## Create topic with 3 replicas and min.insync.replicas=3
```shell
kafka-topics --create --topic test-2 --replication-factor 3 \
 --config min.insync.replicas=3 \
 --bootstrap-server kafka-1:29092
```
## Acks 1
```shell
kafka-producer-perf-test --topic test-2 --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property acks=1 \
    bootstrap.servers=kafka-1:29092
```
## Acks all
```shell
kafka-producer-perf-test --topic test-2 --num-records 500000 --record-size 1024 --throughput -1 \
 --command-property acks=-1 \
    bootstrap.servers=kafka-1:29092
```

# Clean up
```shell
cd env && docker-compose down
```
```shell
docker volume prune -f
```
