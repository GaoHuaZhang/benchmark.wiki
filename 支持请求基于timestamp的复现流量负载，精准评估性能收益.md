【需求描述】

性能测评支持识别trace_example.jsonl文件，包含timestamp，hash_id，input_length, output_length，input_text字段。

性能测评支持按照timestamp精准发送请求

性能测评支持指定窗口范围，精准发送请求

性能测评输出性能指标

【验收标准】

模型：Qwen/Qwen2.5-7B-Instruct + vLLM

数据集：自定义数据集，也可直接选择mooncake论文中的FAST25生成环境trace数据集，https://raw.githubusercontent.com/kvcache-ai/Mooncake/refs/heads/main/FAST25-release/arxiv-trace/mooncake_trace.jsonl

验收标准：输出TTFT/TPOT，通过可视化实际请求的发送分布，比对与设置的timestamp，差异<100ms