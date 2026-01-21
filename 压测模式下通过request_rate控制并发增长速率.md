【需求描述】

1. 压测模式下request_rate定义为每秒创建并发的速率，不再需要单独配置

2. 兼容老版本通过ais_bench/benchmark/global_consts.py中配置CONNECTION_ADD_RATE的方式



【需求验证】

1. 模型：虚拟服务

2. 硬件条件：NPU/GPU

3. 验收标准：压测模式下并发按照模型配置文件中的request_rate增加并发连接数，并且可配置复用requestrate的并发策略