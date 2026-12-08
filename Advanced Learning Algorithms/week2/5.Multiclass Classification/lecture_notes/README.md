# 多分类问题（Multiclass Classification）无删减图文精读讲义

- **对应课程**：吴恩达 2022 机器学习专项 · Course 2 `Advanced Learning Algorithms` · Week 2 · 第 5 节
- **对应 B 站合集**：[BV19B4y1W76i](https://www.bilibili.com/video/BV19B4y1W76i)（`P64` – `P68`，总时长约 36 分钟）
- **制作标准（方案三：原汁原味不丢细节）**：
  - 全程基于原声逐字转录与视频高清板书对照整理，**不做二手博客式压缩删减**；
  - 完整保留吴恩达老师的课堂举例、随堂小测、符号细节说明、Jupyter 现场演示与工程提醒；
  - 关键板书截图（含手写标注）按时间轴嵌入对应段落，每节附带可折叠的 **100% 英文原话逐字稿**。

---

## 目录（按 B 站分 P 顺序）

| 分 P | 讲义文件 | 时长 | 核心板书数 | 课堂包含的关键细节 |
| :--- | :--- | :---: | :---: | :--- |
| P64 | [9.1 多类（Multiclass）](P64_9.1_多类_Multiclass.md) | 03:29 | 2 张 | 邮编手写数字、疾病诊断、工厂药片缺陷检测 3 个例子；二分类 vs 四分类决策边界 |
| P65 | [9.2 Softmax 回归](P65_9.2_Softmax.md) | 11:33 | 4 张 | 逻辑回归改写铺垫、2 道随堂小测、分母改用下标 $k$ 的原因、$N=2$ 退化关系、交叉熵损失曲线直觉 |
| P66 | [9.3 神经网络的 Softmax 输出](P66_9.3_神经网络的Softmax输出.md) | 07:25 | 2 张 | Softmax 非逐元素激活的独特性质、`SparseCategoricalCrossentropy` 逐词拆解、先别用直观版代码的伏笔警告 |
| P67 | [9.4 Softmax 的改进实现](P67_9.4_softmax的改进实现.md) | 09:13 | 6 张 | Jupyter 浮点舍入误差演示、`from_logits=True` 原理、可读性 vs 精度权衡、预测阶段必须手动加 `tf.nn.softmax` / `tf.nn.sigmoid` |
| P68 | [9.5 多个输出的分类（选修）](P68_9.5_多个输出的分类_Multi-label.md) | 04:20 | 2 张 | 自动驾驶街景多标签示例、Multi-label vs Multi-class 本质区别、3 独立网络 vs 单网络 3 个 Sigmoid 输出 |

---

## 配套本地实验与测验

学完文字讲义后，可以直接在编辑器里配合以下本地文件巩固（全程无需看视频）：

1. **Optional Lab 1**：[C2_W2_SoftMax.ipynb](../C2_W2_SoftMax.ipynb)（Softmax 函数、交叉熵代价、`from_logits=True` 数值稳定性实操）
2. **Optional Lab 2**：[C2_W2_Multiclass_TF.ipynb](../C2_W2_Multiclass_TF.ipynb)（TensorFlow 搭建多分类神经网络与各层可视化解析）
3. **课后测验（Practice Quiz）**：[quiz.md](../../6.Practice%20quiz%20Multiclass%20Classification/quiz.md)
