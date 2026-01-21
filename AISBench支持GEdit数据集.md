【数据集描述】
该基准通过11个多样化类别的真实用户指令评估图像编辑模型，采用语义一致性（SQ）、感知质量（PQ）和综合得分（O）三项指标（分值范围均为0-10分）进行衡量


【评测描述】

1. 官网地址：https://github.com/stepfun-ai/Step1X-Edit

2. 评估指标

G_SC，G_PQ：使用GPT-4.1评估
Q_SC,Q_PQ,Q_O： 使用Qwen2.5-VL-72B评估


【验收标准】

1. 模型：Qwen-Imge

2. 硬件条件：NPU/GPU

3. 评估模型：支持配置评估模型的推理接口进行评估

4. 验收标准：输出精度评分，与Step1X-Edit的benchmark脚本精度对齐