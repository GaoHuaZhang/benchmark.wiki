【需求描述】

1. 支持用户指定评估模型的url，输出评估结果



【验收标准1】

1. 模型：Qwen-Image-Edit

2. 数据集: GEdit

3. 评估模型：Qwen2.5-VL-7B+VLLM 提供服务

4. 硬件条件：GPU

5. 验收标准：AISBench vs ImgEdit-Bench脚本（指定相同的评估模型） ，精度评分 < 1%