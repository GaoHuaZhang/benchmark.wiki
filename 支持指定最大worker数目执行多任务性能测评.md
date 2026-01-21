【需求描述】

1. aisbench支持通过命令行参数--max-num-workers指定并行worker数目，实现多性能任务并行

2. 多个性能测评任务独立，推理任务结束后统计输出多个性能结果



【需求验证】

1. 模型：虚拟服务

2. 硬件条件：NPU/GPU

3. 验收标准：

    --max-num-workers在debug模式下不生效

    同时指定多个models和datasets在性能模式下并行推理，并输出每个子任务的性能结果