# bcc666

我关注模型推理性能和数据质量。这两个项目分别记录了一次可复核的性能实验，以及一套可离线验证的数据处理流程。

- **单卡推理基准** · 在 RTX 2080 Ti 上测量 Qwen2.5-0.5B 的吞吐量、耗时和显存。固定每条请求生成 64 个 token，比较五档批大小。[实验代码与结果](https://github.com/bcc666/llm-inference-benchmark)
- **CrossFund Lab** · 从原始快照重建基金数据，结合净值、分红和份额拆分记录独立复算披露收益。[数据流水线与审计用例](https://github.com/bcc666/crossfund-lab)

[查看个人作品集](https://bcc666.github.io/)
