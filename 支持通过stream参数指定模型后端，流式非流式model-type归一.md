【需求描述】

1. aisbench支持通过模型配置参数stream指定调用服务端相同endpoint的流式和非流失接口

2.  兼容老版本配置model type的配置方式

变更详情：

VLLMCustomAPIChatStream -> VLLMCustomAPIChat + stream=True

VllmMultiturnAPIChatStream -> VLLMCustomAPIChat + stream=True

 VLLMCustomAPIStream -> VLLMCustomAPI + stream=True

VLLMFunctionCallAPIChat -> VLLMCustomAPIChat + stream=False

TritonCustomAPIStream ->  TritonCustomAPI + stream=True

TGICustomAPIStream -> TGICustomAPI + stream=True



【需求验证】

1. 模型：mindie服务化 qwen2-7b /vllm qwen3-32B （VLLMFunctionCallAPIChat）

2. 硬件条件：NPU/GPU

3. 验收标准：

VLLMCustomAPIChatStream 、VLLMCustomAPIStream 、TritonCustomAPIStream 、TGICustomAPIStream ：gsm8k数据集 新老接口对应配置模式下测评精度差异<1%

VLLMFunctionCallAPIChat ：bfcl simple数据集精度差异<1%

VllmMultiturnAPIChatStream :mtbench性能结果正常输出