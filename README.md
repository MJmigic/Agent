# Agent

## [PROACT-Agent](./PROACT-Agent/)

研究智能体在工具返回后、下一次模型推理前，如何根据任务目标和交互历史判断是否继续执行。项目包含 PROACT-Bench 数据检查、Qwen2.5-7B 的 LoRA 监督微调、离线评测和 AgentDojo 接入示例。

[训练与评测指南](./PROACT-Agent/README.md) · [数据集说明](./PROACT-Agent/DATASET.md)

在仓库根目录运行以下命令可执行单元测试，无需模型或 GPU。

```bash
cd PROACT-Agent
bash run.sh test
```
