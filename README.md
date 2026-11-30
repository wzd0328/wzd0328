<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,100:00C2FF&height=190&section=header&text=Multimodal%20%C2%B7%20VLM&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Representation%20Learning%20%7C%20Post-Training%20%7C%20Retrieval&descAlignY=60&descSize=16" width="100%" />

**多模态表征学习 · 视觉语言模型后训练 · 图文检索**

<img src="https://img.shields.io/badge/研究方向-多模态表征学习-6C63FF?style=flat-square" />
<img src="https://img.shields.io/badge/研究方向-VLM_后训练-00A0E9?style=flat-square" />
<img src="https://img.shields.io/badge/研究方向-跨语言图文检索-8A2BE2?style=flat-square" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=17&duration=3000&pause=800&color=00C2FF&center=true&vCenter=true&width=700&lines=Asymmetric+Dual-Tower+Retrieval+for+Cross-Lingual+Search;CLIP+Post-Training+without+Feature+Drift;Instruction-Guided+Visual+Modulation+for+VLM;Long-Sequence+Vision+Modeling" />

</div>

---

## 技术栈 | Tech Stack

<div align="center">

**语言与框架**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />

**方向关键词**

<img src="https://img.shields.io/badge/CLIP--Family-6C63FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/Contrastive_Learning-00A0E9?style=for-the-badge" />
<img src="https://img.shields.io/badge/Knowledge_Distillation-8A2BE2?style=for-the-badge" />
<img src="https://img.shields.io/badge/VLM_Fine--tuning-FF6B6B?style=for-the-badge" />
<img src="https://img.shields.io/badge/Benchmarking-F39C12?style=for-the-badge" />

**工程能力**

<img src="https://img.shields.io/badge/多卡训练-00C2FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/数据构建与清洗-2ECC71?style=for-the-badge" />
<img src="https://img.shields.io/badge/评测流水线-E67E22?style=for-the-badge" />

</div>

<br/>

<!-- <table align="center">
  <tr>
    <td align="center" width="25%"><b>Python / PyTorch</b><br/><sub>训练框架改造、自定义 Loss</sub></td>
    <td align="center" width="25%"><b>CLIP 系双塔</b><br/><sub>CLIP / SigLIP / LLM2CLIP</sub></td>
    <td align="center" width="25%"><b>VLM</b><br/><sub>LLaVA-1.5 训练与评测</sub></td>
    <td align="center" width="25%"><b>评测体系</b><br/><sub>检索 / 分类 / MMVP</sub></td>
  </tr>
</table> -->

---

## 项目 | Selected Projects

### 1. MobileFG-CLIP · 非对称规模双塔中英图文检索

> *Working paper · 在投* &nbsp;|&nbsp; 轻量化检索模型 / 跨语言对齐 / 领域适配

**动机**：通用图文检索模型在监控等垂直场景的中文检索上明显退化，而直接部署大模型又受限于推理成本。

**做法**
- **非对称双塔**：轻量视觉塔 + 冻结的强文本塔，仅训练视觉侧，大幅降低训练与推理开销；
- **两阶段训练**：先对齐投影层，再全解视觉塔微调，最后通过参数 merge（插值）融合通用与场景能力；
- 自建 **84 万**规模中英监控场景图文数据集，支持长/短描述双语检索。

**结果**：多项中英检索任务上超越同训练配置下的 LLM2CLIP；在参数量数量级更低的前提下逼近大模型表现。

<!-- TODO: 开源后替换为仓库链接 -->
<p><a href="#"><img src="https://img.shields.io/badge/代码-待开源-lightgrey?style=flat-square&logo=github" /></a></p>

<br/>

### 2. ComCLIP · CLIP 小数据后训练的统一框架

> *CCF-A（NeurIPS 2026）* &nbsp;|&nbsp; 后训练 / 特征对齐 / 视觉遗忘

**动机**：在小规模领域数据上继续训练 CLIP 时会出现三类失效——图文**对齐偏移**、**视觉特征遗忘**、**视觉盲视**（模型退化为只读文本）。

**做法**：三项损失协同
- 对比损失（**固定温度**），重新审视小数据下 InfoNCE 的有效性；
- 特征锚定损失（**MSE**），把视觉特征拉住原空间，抑制遗忘；
- 外部教师对齐损失（**RKD**），用更强教师约束关系结构。

**结果**：图像分类、图文检索、MMVP 等下游任务对比 CLIP-Refine、KUEA 取得 SOTA。

<!-- TODO: 开源后替换为仓库链接 -->
<p><a href="https://github.com/showstarpro/ComCLIP"><img src="https://img.shields.io/badge/代码-lightgrey?style=flat-square&logo=github" /></a></p>

<br/>

### 3. ITO · 跨模态多对齐与轻量图文融合

> *CCF-A（NeurIPS 2026）* &nbsp;|&nbsp; 底层表征 / 模态间隙

**动机**：传统双塔因特征空间分离存在明显的**模态间隙**，限制下游细粒度任务上限。

**做法**
- 多模态多对齐策略 + 轻量级图文融合模块，将图像与文本特征融合为**统一 token**；
- 配合数据增强与对比学习联合优化，几乎不增加参数即可缩小模态间隙。

**结果**：对比 CLIP、SigLIP 等基线，在图像分类、图文检测等任务取得 SOTA，特征空间鲁棒性显著改善。

<!-- TODO: 开源后替换为仓库链接 -->
<p><a href="https://github.com/showstarpro/ITO"><img src="https://img.shields.io/badge/代码-lightgrey?style=flat-square&logo=github" /></a></p>

<br/>

### 4. iGVLM · 指令指导的视觉特征调制

> *Working paper · 在投* &nbsp;|&nbsp; VLM 细粒度理解 / 幻觉缓解

**动机**：LLaVA 等模型使用**静态视觉编码**，同一张图在任意指令下得到相同视觉表示，导致细粒度信息丢失与多模态幻觉。

**做法**
- **即插即用、指令指导**的视觉调制训练范式：用 CLIP 文本编码器提取指令全局语义，作为条件动态调制视觉特征生成；
- 设计**量化多查询逻辑一致性 Benchmark**，评估模型在多问场景下的回答一致性。

**结果**：对比 LLaVA-1.5 等主流模型，多个评测取得 SOTA，对复杂指令更敏感。

<!-- TODO: 开源后替换为仓库链接 -->
<p><a href="#"><img src="https://img.shields.io/badge/代码-待开源-lightgrey?style=flat-square&logo=github" /></a></p>

<br/>

### 5. STAR · 多图长序列视觉自回归建模

> *Working paper · 在投* &nbsp;|&nbsp; Vision Mamba / 长依赖

**动机**：Vision Mamba 擅长长序列，但现有用法只喂单张图片的短序列，长序列优势未被真正利用。

**做法**：引入**分隔符**把多张图片拼接为一个长序列输入，进行自回归预测，学习跨图长程依赖。

**结果**：ImageNet-1K 分类准确率 **83.5%**，优于 Vision Mamba 系列对比方法。

<!-- TODO: 开源后替换为仓库链接 -->
<p><a href="#"><img src="https://img.shields.io/badge/代码-待开源-lightgrey?style=flat-square&logo=github" /></a></p>

<br/>

</div>
