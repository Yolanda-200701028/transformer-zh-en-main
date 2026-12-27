# transformer-zh-en-main
纯手写实现 Transformer 论文《Attention Is All You Need》的中英机器翻译项目。多头注意力、正弦位置编码、掩码机制与编码器/解码器均基于基础算子手写，不依赖 nn.Transformer 与 nn.MultiheadAttention，每行代码都可对应论文公式。  中英文共享 32K 统一 BPE 词表（SentencePiece），打通从 WMT 原始 CSV 清洗、百万句对采样、分词器训练，到 AMP 混合精度训练、BLEU 评估、Greedy/Beam Search 推理与 FP16 量化导出的完整流水线，支持断点续训、TensorBoard 可视化与 DDP 多卡并行。  
