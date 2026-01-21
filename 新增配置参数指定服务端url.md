【需求描述】

1. aisbench支持通过配置模型配置文件中的url参数，指定ip和port

2. url优先级高于host_ip和host_port，配置url时，hostip和host_port失效



【需求验证】

1. 模型：虚拟服务

2. 硬件条件：NPU/GPU

3. 验收标准：指定url后能正常访问服务端完成推理任务