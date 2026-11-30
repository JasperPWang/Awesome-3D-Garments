[English](README.md)<br>**简体中文 · English–Chinese**

> 本中英对照版从上游 `README.md` 派生；原始英文版保持不变，以便后续同步。

# Awesome-3D-Garments 三维服装精选资源

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curation of research papers and datasets related to 3D garment digitization and simulation

三维服装数字化与仿真相关研究论文与数据集精选列表

## Table of Contents 目录

- [Courses 课程资源](#courses-课程资源)
- [Papers 论文列表](#papers-论文列表)
  - [Classical Cloth Simulation 经典布料仿真](#classical-cloth-simulation-经典布料仿真)
  - [Collision Handling and Contact Friction Modeling 碰撞处理与接触摩擦建模](#collision-handling-and-contact-friction-modeling-碰撞处理与接触摩擦建模)
  - [Neural Cloth Simulation 神经布料仿真](#neural-cloth-simulation-神经布料仿真)
  - [DL for Simulation 用于仿真的深度学习](#dl-for-simulation-用于仿真的深度学习)
  - [Inverse Cloth Simulation 逆向布料仿真](#inverse-cloth-simulation-逆向布料仿真)
  - [Avatar Generation 虚拟化身生成](#avatar-generation-虚拟化身生成)
  - [Garment Generation 服装生成](#garment-generation-服装生成)
  - [Dynamic Human Reconstruction from Multiview Video 基于多视角视频的动态人体重建](#dynamic-human-reconstruction-from-multiview-video-基于多视角视频的动态人体重建)
  - [Dynamic Human Reconstruction from Monocular Video 基于单目视频的动态人体重建](#dynamic-human-reconstruction-from-monocular-video-基于单目视频的动态人体重建)
  - [Garment Reconstruction from Monocular Video 基于单目视频的服装重建](#garment-reconstruction-from-monocular-video-基于单目视频的服装重建)
  - [Garment Reconstruction from Multiview Images or Videos 基于多视角图像或视频的服装重建](#garment-reconstruction-from-multiview-images-or-videos-基于多视角图像或视频的服装重建)
  - [Panel Based Garment Representation 基于衣片的服装表征](#panel-based-garment-representation-基于衣片的服装表征)
  - [Clothed Human Reconstruction from Monocular Image/Video 基于单目图像或视频的穿衣人体重建](#clothed-human-reconstruction-from-monocular-imagevideo-基于单目图像或视频的穿衣人体重建)
  - [Learning Clothed Human Deformation from 3D scans 从三维扫描学习穿衣人体形变](#learning-clothed-human-deformation-from-3d-scans-从三维扫描学习穿衣人体形变)
  - [Garment Retargetting 服装重定向](#garment-retargetting-服装重定向)
  - [Virtual Try On 虚拟试衣](#virtual-try-on-虚拟试衣)
- [Datasets 数据集](#datasets-数据集)
  - [Draped Garment Dataset 垂坠服装数据集](#draped-garment-dataset-垂坠服装数据集)
  - [Garment Manipulation Dataset 服装操作数据集](#garment-manipulation-dataset-服装操作数据集)
  - [Clothed Human Dataset 穿衣人体数据集](#clothed-human-dataset-穿衣人体数据集)

# Courses 课程资源

- [Physics Based Animation](https://github.com/dilevin/CSC417-physics-based-animation?tab=readme-ov-file)<br>基于物理的动画
- Cloth Simulation: [1](https://graphics.stanford.edu/~mdfisher/cloth.html#EquationsOfMotion) [2](https://cg.informatik.uni-freiburg.de/course_notes/sim_03_cloth1.pdf)<br>布料仿真：[1](https://graphics.stanford.edu/~mdfisher/cloth.html#EquationsOfMotion) [2](https://cg.informatik.uni-freiburg.de/course_notes/sim_03_cloth1.pdf)
- [Linear Implicit Solver](https://people.engr.tamu.edu/sueda/courses/CSCE489/2021F/assignments/A5/index.html)<br>线性隐式求解器
- FEM Simulation of 3D Deformable Solids: [1](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) [2](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf)<br>三维可变形固体的有限元方法（FEM）仿真：[1](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf) [2](https://viterbi-web.usc.edu/~jbarbic/femdefo/barbic-courseNotes-modelReduction.pdf)

# Papers 论文列表

## Classical Cloth Simulation 经典布料仿真
- **Multi-Layer Thick Shells**<br>**多层厚壳结构仿真**<br>[Paper](https://dl.acm.org/doi/pdf/10.1145/3588432.3591489)
- **Numerical Methods in Cloth Simulation**<br>**布料仿真中的数值方法**<br>[Paper](https://www.wuwayne.com/files/clothsim/report.pdf)
- **Adaptive Anisotropic Remeshing for Cloth Simulation**<br>**面向布料仿真的自适应各向异性重网格划分**<br>[Paper](http://graphics.berkeley.edu/papers/Narain-AAR-2012-11/Narain-AAR-2012-11.pdf)
  - **Implementations 实现**
    - [ArcSim](https://github.com/DanielTakeshi/ARCSim-Installation-Instructions)
    - [Argus](https://github.com/lijieumn/argus-distribution)
- **Cloth simulation and collision detection using geometry images**<br>**基于几何图像的布料仿真与碰撞检测**<br>[Paper](https://ujcontent.uj.ac.za/esploro/outputs/graduate/Cloth-simulation-and-collision-detection-using/9910105707691/filesAndLinks?index=0)
- **Position Based Dynamics**<br>**基于位置的动力学方法（PBD）**<br>[Paper](https://matthias-research.github.io/pages/publications/posBasedDyn.pdf)
  - **Implementations 实现**
    - [PBD](https://carmencincotti.com/2022-07-11/position-based-dynamics/)
    - [Velvet](https://github.com/vitalight/Velvet)
- **Implicit and Explicit Methods of Cloth Simulation**<br>**布料仿真中的隐式与显式数值积分方法**<br>[Paper](https://www.cs.ru.ac.za/research/groups/vrsig/pastprojects/052cloth/paper03.pdf)
- **Large Steps in Cloth Simulation**<br>**布料仿真中的大步长积分方法**<br>[Paper](https://www.cs.cmu.edu/~baraff/papers/sig98.pdf)

## Collision Handling and Contact Friction Modeling 碰撞处理与接触摩擦建模
#### 2022
- **DiffCloth: Differentiable Cloth Simulation with Dry Frictional Contact**<br>**DiffCloth：支持干摩擦接触的可微布料仿真**<br>[Paper](https://people.csail.mit.edu/liyifei/uploads/Li-liyifei-SM-EECS-2022-thesis.pdf) [Project](https://people.csail.mit.edu/liyifei/publication/diffcloth/) [Code](https://github.com/omegaiota/DiffCloth)<br>Yifei Li, Tao Du, Kui Wu, Jie Xu, Wojciech Matusik<br>ACM TOG, 2022
#### 2020
- **Incremental Potential Contact: Intersection- and Inversion-free, Large-Deformation Dynamics**<br>**增量势能接触（IPC）：无穿透与无反转的大形变动力学**<br>[Paper](https://dl.acm.org/doi/pdf/10.1145/3386569.3392425) [Code](https://github.com/ipc-sim/IPC)<br>Minchen Li, Zachary Ferguson, Teseo Schneider, Timothy Langlois, Denis Zorin, Daniele Panozzo, Chenfanfu Jiang, Danny M. Kaufman<br>SIGGRAPH, 2020
#### 2018
- **An Implicit Frictional Contact Solver for Adaptive Cloth Simulation**<br>**面向自适应布料仿真的隐式摩擦接触求解器**<br>[Paper](https://www-users.cse.umn.edu/~lixx4611/files/clothNodalContactSolver.pdf) [Project](https://www-users.cselabs.umn.edu/~lixx4611/contact_friction.html) [Code](https://github.com/lijieumn/argus-distribution)<br>Jie Li, Gilles Daviet, Rahul Narain, Florence Bertails-Descoubes, Matthew Overby, George Brown, Laurence Boissieux<br>SIGGRAPH, 2018
- **Inverse Elastic Shell Design with Contact and Friction**<br>**考虑接触与摩擦的逆向弹性壳设计**<br>[Paper](https://inria.hal.science/hal-01883655/file/inverseShellModeling.pdf)<br>Mickaël Ly, Romain Casati, Florence Bertails-Descoubes, Mélina Skouras, Laurence Boissieux<br>SIGGRAPH Asia, 2018
- **I-Cloth: Incremental Collision Handling for GPU-Based Interactive Cloth Simulation**<br>**I-Cloth：面向 GPU 交互式布料仿真的增量碰撞处理**<br>[Paper](https://min-tang.github.io/home/ICloth/files/icloth.pdf) [Project](https://min-tang.github.io/ICloth/)<br>Min Tang , Tongtong Wang, Zhongyuan Liu, Ruofeng Tong, and Dinesh Manocha<br>SIGGRAPH Asia, 2018
#### 2009
- **Implicit Contact Handling for Deformable Objects**<br>**可变形物体的隐式接触处理**<br>[Paper](https://media.disneyanimation.com/uploads/production/publication_asset/32/asset/EG2009_implicit_contact.pdf)<br>Miguel A. Otaduy, Rasmus Tamstorf, Denis Steinemann, Markus Gross<br>EUROGRAPHICS, 2009
#### 2002
- **Robust Treatment of Collisions, Contact and Friction for Cloth Animation**<br>**布料动画中碰撞、接触与摩擦的鲁棒处理**<br>[Paper](https://graphics.stanford.edu/papers/cloth-sig02/cloth.pdf)<br>Robert Bridson, Ronald Fedkiw, John Anderson<br>SIGGRAPH, 2002

## Neural Cloth Simulation 神经布料仿真
#### 2024
- **Bayesian Differentiable Physics for Cloth Digitalization**<br>**用于布料数字化的贝叶斯可微物理模型**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Gong_Bayesian_Differentiable_Physics_for_Cloth_Digitalization_CVPR_2024_paper.pdf) [Project](https://drhewang.com/pages/BDP.html) [Code](https://github.com/realcrane/Bayesian-Differentiable-Physics-for-Cloth-Digitalization)<br>Deshan Gong, Ningtao Mao, He Wang<br>CVPR, 2024
- **A Neural-Network-Based Approach for Loose-Fitting Clothing**<br>**面向宽松服装的神经网络仿真方法**<br>[Paper](https://arxiv.org/pdf/2404.16896)<br>YONGXU JIN, DALTON OMENS, ZHENGLIN GENG, JOSEPH TERAN, ABISHEK KUMAR, KENJI TASHIRO, RONALD FEDKIW<br>ArXiv, 2024
#### 2023
- **NeuralClothSim: Neural Deformation Fields Meet the Kirchhoff-Love Thin Shell Theory**<br>**NeuralClothSim：结合 Kirchhoff-Love 薄壳理论的神经形变场**<br>[Paper](https://arxiv.org/pdf/2308.12970.pdf) [Project](https://4dqv.mpi-inf.mpg.de/NeuralClothSim/) [Code](https://github.com/navamikairanda/neuralclothsim)<br>Navami Kairanda, Marc Habermann, Christian Theobalt and Vladislav Golyanik<br>NeurIPS, 2024
- **Data-Free Learning of Reduced-Order Kinematics**<br>**降阶运动学的无数据学习**<br>[Paper](https://nmwsharp.com/media/papers/neural-physics-subspaces/neural_physics_subspaces.pdf) [Project](https://nmwsharp.com/research/neural-physics-subspaces/) [Code](https://github.com/nmwsharp/neural-physics-subspaces)<br>Nicholas Sharp, Cristian Romero, Alec Jacobson, Etienne Vouga, Paul Kry, David I.W. Levin, Justin Solomon<br>SIGGRAPH '23: ACM SIGGRAPH 2023 Conference Proceedings

## DL for Simulation 用于仿真的深度学习
#### 2026
- **UNIC: Neural Garment Deformation Field for Real-Time Clothed Character Animation**<br>**UNIC：用于实时穿衣角色动画的神经服装形变场**<br>[Paper](https://arxiv.org/abs/2603.25580) [Project](https://igl-hkust.github.io/UNIC/) [Code](https://github.com/IGL-HKUST/UNIC)<br>Chengfeng Zhao, Junbo Qi, Yulou Liu, Zhiyang Dou, Minchen Li, Taku Komura, Ziwei Liu, Wenping Wang, Yuan Liu<br>Arxiv 2026
#### 2024
- **SENC: Handling Self-collision in Neural Cloth Simulation**<br>**SENC：神经布料仿真中的自碰撞处理**<br>[Paper](https://arxiv.org/abs/2407.12479) [Project](https://zycliao.com/senc/) [Code](https://github.com/zycliao/senc-codes)<br>Zhouyingcheng Liao, Sinan Wang, Taku Komura<br>ECCV 2024
- **ContourCraft: Learning to Resolve Intersections in Neural Multi-Garment Simulations**<br>**ContourCraft：学习求解神经多层服装仿真中的穿模交叉**<br>[Paper](https://dl.acm.org/doi/pdf/10.1145/3641519.3657408) [Project](https://rtur.io/contourcraft/) [Code](https://github.com/dolorousrtur/ContourCraft)<br>Artur Grigorev, Giorgio Becherini, Michael Black, Otmar Hilliges, Bernhard Thomaszewski<br>SIGGRAPH, 2024
- **Neural Garment Dynamics via Manifold-Aware Transformers**<br>**基于流形感知 Transformer 的神经服装动力学**<br>[Paper](https://arxiv.org/abs/2407.06101) [Project](https://peizhuoli.github.io/manifold-aware-transformers/) [Code](https://github.com/PeizhuoLi/manifold-aware-transformers)<br>Peizhuo Li, Tuanfeng Y. Wang, Timur Levent Kesdogan, Duygu Ceylan, Olga Sorkine-Hornung<br>EUROGRAPHICS 2024
- **GAPS: Geometry-Aware, Physics-Based, Self-Supervised Neural Garment Draping**<br>**GAPS：几何感知、基于物理的自监督神经服装垂坠仿真**<br>[Paper](https://arxiv.org/pdf/2312.01490.pdf) [Code](https://github.com/simonhfls/gaps)<br>Ruochen Chen, Liming Chen, Shaifali Parashar<br>3DV, 2024
- **HOOD: Hierarchical Graphs for Generalized Modelling of Clothing Dynamics**<br>**HOOD：面向服装动力学通用建模的层次化图网络**<br>[Paper](https://arxiv.org/pdf/2212.07242.pdf) [Code](https://github.com/Dolorousrtur/HOOD/tree/main)<br>Artur Grigorev, Bernhard Thomaszewski, Michael J. Black, Otmar Hilliges<br>CVPR, 2024
- **DiffusedWrinkles: A Diffusion-Based Model for Data-Driven Garment Animation**<br>**DiffusedWrinkles：基于扩散模型的数据驱动服装动画**<br>[Paper](https://bmva-archive.org.uk/bmvc/2024/papers/Paper_352/paper.pdf)<br>Raquel Vidaurre, Elena Garcés, Dan Casas<br>BMVC, 2024
#### 2023
- **Towards Multi-Layered 3D Garments Animation**<br>**面向多层三维服装的动画生成方法**<br>[Paper](https://arxiv.org/pdf/2305.10418) [Project](https://www.mmlab-ntu.com/project/layersnet/index.html) [Code](https://github.com/ftbabi/LayersNet_ICCV2023)<br>Yidi Shao, Chen Change Loy, Bo Dai<br>ICCV, 2023
- **GenSim: Unsupervised Generic Garment Simulator**<br>**GenSim：无监督通用服装仿真器**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2023W/DLGC/papers/Tiwari_GenSim_Unsupervised_Generic_Garment_Simulator_CVPRW_2023_paper.pdf)<br>Lokender Tiwari Brojeshwar Bhowmick Sanjana Sinha<br>CVPR Workshop, 2023
#### 2022
- **Neural Cloth Simulation**<br>**神经布料仿真**<br>[Paper](https://dl.acm.org/doi/pdf/10.1145/3550454.3555491) [Project](https://hbertiche.github.io/NeuralClothSim/) [Code](https://github.com/hbertiche/NeuralClothSim/)<br>HUGO BERTICHE, MEYSAM MADADI, and SERGIO ESCALERA<br>SIGGRAPH Asia 2022
- **SNUG: Self-Supervised Neural Dynamic Garments**<br>**SNUG：自监督神经动态服装建模**<br>[Paper](https://arxiv.org/pdf/2204.02219.pdf) [Project](http://mslab.es/projects/SNUG/) [Code](https://github.com/isantesteban/snug/tree/main)<br>Igor Santesteban, Miguel A. Otaduy, and Dan Casas<br>CVPR, 2022
#### 2019
- **Learning-Based Animation of Clothing for Virtual Try-On**<br>**面向虚拟试衣的基于学习的服装动画**<br>[Paper](https://arxiv.org/pdf/1903.07190) [Project](https://dancasas.github.io/projects/LearningBasedVirtualTryOn/) [Code](https://github.com/isantesteban/vto-learning-based-animation)<br>Igor Santesteban, Miguel A. Otaduy, Dan Casas<br>EUROGRAPHICS, 2019

## Inverse Cloth Simulation 逆向布料仿真
#### 2025
- **SAFT: Shape and Appearance of Fabrics from Template via Differentiable Physical Simulations from Monocular Video**<br>**SAFT：利用可微物理仿真从单目视频中基于模板重建织物形状与外观**<br>[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Stotko_SAFT_Shape_and_Appearance_of_Fabrics_from_Template_via_Differentiable_ICCV_2025_paper.pdf) [Project](https://cg.cs.uni-bonn.de/publications/stotko-2025-saft) [Code](https://github.com/vc-bonn/saft)<br>David Stotko, Reinhard Klein<br>ICCV, 2025
- **Thin-Shell-SfT: Fine-Grained Monocular Non-rigid 3D Surface Tracking with Neural Deformation Fields**<br>**Thin-Shell-SfT：基于神经形变场的精细单目非刚性三维表面跟踪**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Kairanda_Thin-Shell-SfT_Fine-Grained_Monocular_Non-rigid_3D_Surface_Tracking_with_Neural_Deformation_CVPR_2025_paper.pdf) [Project](https://4dqv.mpi-inf.mpg.de/ThinShellSfT/)<br>Navami Kairanda, Marc Habermann1, Shanthika Naik, Christian Theobalt, Vladislav Golyanik<br>CVPR, 2025
#### 2023
- **DiffXPBD : Differentiable Position-Based Simulation of Compliant Constraint Dynamics**<br>**DiffXPBD：柔顺约束动力学的可微基于位置仿真**<br>[Paper](https://arxiv.org/pdf/2301.01396.pdf)<br>Tuur Stuyck, Hsiao-yu Chen<br>ACM- Computer Graphics and Interactive Techniques, 2023
#### 2022
- **Φ-SfT: Shape-from-Template with a Physics-Based Deformation Model**<br>**Φ-SfT：结合物理形变模型的模板恢复形状方法**<br>[Paper](https://arxiv.org/abs/2203.11938) [Project](https://4dqv.mpi-inf.mpg.de/phi-SfT/) [Code](https://github.com/navamikairanda/phi_sft/tree/main)<br>Navami Kairanda, Edith Tretschk, Mohamed Elgharib, Christian Theobalt, Vladislav Golyanik<br>CVPR, 2022
#### 2019
- **Differentiable Cloth Simulation for Inverse Problems**<br>**面向逆向问题的可微布料仿真**<br>[Paper](http://cs.umd.edu/~liangjb/docs/NIPS2019.pdf) [Project](https://gamma.umd.edu/researchdirections/virtualtryon/differentiablecloth) [Code](https://github.com/williamljb/DifferentiableCloth/tree/master?tab=readme-ov-file)<br>Junbang Liang, Ming C. Lin, Vladlen Koltun<br>NeurIPS, 2019

## Avatar Generation 虚拟化身生成
#### 2024
- **GAvatar: Animatable 3D Gaussian Avatars with Implicit Mesh Learning**<br>**GAvatar：结合隐式网格学习的可驱动三维高斯虚拟化身**<br>[Paper](https://arxiv.org/abs/2312.11461) [Project](https://nvlabs.github.io/GAvatar)<br>Ye Yuan, Xueting Li, Yangyi Huang, Shalini De Mello, Koki Nagano, Jan Kautz, Umar Iqbal<br>CVPR, 2024 (Highlight)
#### 2022
- **Dressing Avatars: Deep Photorealistic Appearance for Physically Simulated Clothing**<br>**Dressing Avatars：面向物理仿真服装的深度照片级逼真外观建模**<br>[Paper](https://arxiv.org/pdf/2206.15470.pdf)<br>Donglai Xiang, Timur Bagautdinov, Tuur Stuyck, Fabian Prada, Javier Romero, Weipeng Xu, Shunsuke Saito, Jingfan Guo, Breannan Smith, Takaaki Shiratori, Yaser Sheikh, Jessica Hodgins, and Chenglei Wu<br>ACM Transactions on Graphics (TOG), 2022

## Garment Generation 服装生成
#### 2026
- **DiffGI: Differentiable Geometry Images for High-Fidelity Thin-Shell 3D Generation**<br>**DiffGI：用于高保真薄壳三维生成的可微几何图像**<br>[Paper](https://arxiv.org/abs/2607.13365) [Project](https://ejshim.github.io/diffgi/)<br>Eungjune Shim, Hansol Lee, and Eunjung Ju<br>ECCV, 2026
#### 2024
- **GarmentDreamer: 3DGS Guided Garment Synthesis with Diverse Geometry and Texture Details**<br>**GarmentDreamer：3DGS 引导的多样化几何与纹理细节服装合成**<br>[Paper](https://arxiv.org/pdf/2405.12420) [Project](https://xuan-li.github.io/GarmentDreamerDemo/) [Code](https://github.com/boqian-li/GarmentDreamer)<br>Boqian Li, Xuan Li, Ying Jiang, Tianyi Xie, Feng Gao, Huamin Wang, Yin Yang, Chenfanfu Jiang<br>ArXiv, 2024
- **Garment3DGen: 3D Garment Stylization and Texture Generation**<br>**Garment3DGen：三维服装风格化与纹理生成**<br>[Paper](https://arxiv.org/abs/2403.18816) [Project](https://nsarafianos.github.io/garment3dgen) [Code](https://github.com/nsarafianos/Garment3DGen)<br>Nikolaos Sarafianos, Tuur Stuyck, Xiaoyu Xiang, Yilei Li, Jovan Popovic, Rakesh Ranjan<br>ArXiv, 2024
- **WordRobe: Text-Guided Generation of Textured 3D Garments**<br>**WordRobe：文本引导的带纹理三维服装生成**<br>[Paper](https://arxiv.org/pdf/2403.17541) [Project](https://wordrobe24.github.io/WordRobe_Page/)<br>Astitva Srivastava, Pranav Manu, Amit Raj, Varun Jampani, Avinash Sharma<br>ECCV, 2024
- **DressCode: Autoregressively Sewing and Generating Garments from Text Guidance**<br>**DressCode：基于文本引导的自回归缝纫与服装生成**<br>[Paper](https://arxiv.org/abs/2401.16465) [Project](https://ihe-kaii.github.io/DressCode/) [Code](https://github.com/IHe-KaiI/DressCode)<br>Kai He, Kaixin Yao, Qixuan Zhang, Jingyi Yu, Lingjie Liu, Lan Xu<br>SIGGRAPH, 2024
- **Design2Cloth: 3D Cloth Generation from 2D Masks**<br>**Design2Cloth：从二维掩码生成三维布料**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Zheng_Design2Cloth_3D_Cloth_Generation_from_2D_Masks_CVPR_2024_paper.pdf) [Project](https://jiali-zheng.github.io/Design2Cloth/) [Code](https://github.com/jiali-zheng/Design2Cloth)<br>Jiali Zheng, Rolandos Alexandros Potamias, Stefanos Zafeiriou<br>CVPR, 2024

## Dynamic Human Reconstruction from Multiview Video 基于多视角视频的动态人体重建
#### 2024
- **PhysAvatar: Learning the Physics of Dressed 3D Avatars from Visual Observations**<br>**PhysAvatar：从视觉观测中学习穿衣三维虚拟化身的物理属性**<br>[Paper](https://arxiv.org/pdf/2404.04421.pdf) [Project](https://qingqing-zhao.github.io/PhysAvatar) [Code](https://github.com/y-zheng18/PhysAvatar)<br>Yang Zheng, Qingqing Zhao, Guandao Yang, Wang Yifan, Donglai Xiang, Florian Dubost, Dmitry Lagun, Thabo Beeler, Federico Tombari, Leonidas Guibas, Gordon Wetzstein<br>ArXiv, 2024
- **Animatable and Relightable Gaussians for High-fidelity Human Avatar Modeling**<br>**面向高保真人体化身建模的可驱动与可重光照高斯表征**<br>[Paper](https://arxiv.org/pdf/2311.16096) [Project](https://animatable-gaussians.github.io/relight) [Code](https://github.com/lizhe00/AnimatableGaussians)<br>Zhe Li, Yipengjing Sun, Zerong Zheng, Lizhen Wang, Shengping Zhang, Yebin Liu<br>CVPR, 2024<br>NOTE: Map to Canonical<br>注：映射至规范空间（Canonical Space）
#### 2022
- **ARAH: Animatable Volume Rendering of Articulated Human SDFs**<br>**ARAH：关节化人体有向距离场的可驱动体渲染**<br>[Paper](https://arxiv.org/abs/2210.10036) [Project](https://neuralbodies.github.io/arah/) [Code](https://github.com/taconite/arah-release)<br>Shaofei Wang, Katja Schwarz, Andreas Geiger, Siyu Tang<br>ECCV, 2022
- **TAVA: Template-free Animatable Volumetric Actors**<br>**TAVA：无模板的可驱动体积角色**<br>[Paper](https://doi.org/10.1007/978-3-031-19824-3_25) [Project](https://www.liruilong.cn/projects/tava/) [Code](https://github.com/facebookresearch/tava)<br>Ruilong Li,Julian Tanke, Minh Vo, Michael Zollhoefer, Jürgen Gall, Angjoo Kanazawa, Christoph Lassner<br>ECCV, 2022

## Dynamic Human Reconstruction from Monocular Video 基于单目视频的动态人体重建
#### 2024
- **GaussianAvatar: Towards Realistic Human Avatar Modeling from a Single Video via Animatable 3D Gaussians**<br>**GaussianAvatar：通过可驱动三维高斯从单目视频实现逼真人体化身建模**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Hu_GaussianAvatar_Towards_Realistic_Human_Avatar_Modeling_from_a_Single_Video_CVPR_2024_paper.html)<br>Liangxiao Hu, Hongwen Zhang, Yuxiang Zhang, Boyao Zhou, Boning Liu, Shengping Zhang, Liqiang Nie<br>CVPR, 2024<br>NOTE: Map to Canonical T-pose<br>注：映射至规范 T-pose（Canonical T-pose）
- **GaussianBody: Clothed Human Reconstruction via 3d Gaussian Splatting**<br>**GaussianBody：基于三维高斯泼溅的穿衣人体重建**<br>[Paper](https://arxiv.org/pdf/2401.09720)<br>Mengtian Li, Shengxiang Yao, Zhifeng Xie, Keyu Chen<br>ArXiv, 2024<br>NOTE: Map to Canonical T-pose<br>注：映射至规范 T-pose（Canonical T-pose）
- **ReLoo: Reconstructing Humans Dressed in Loose Garments from Monocular Video in the Wild**<br>**ReLoo：从野外单目视频中重建穿着宽松服装的人体**<br>[Paper](http://files.ait.ethz.ch/projects/reloo/resource/main.pdf) [Project](https://moygcc.github.io/ReLoo/) [Code](https://github.com/eth-ait/ReLoo)<br>Chen Guo, Tianjian Jiang, Manuel Kaufmann, Chengwei Zheng, Julien Valentin, Jie Song, Otmar Hilliges<br>ECCV 2024

## Garment Reconstruction from Monocular Video 基于单目视频的服装重建
#### 2025
- **NGD: Neural Gradient Based Deformation for Monocular Garment Reconstruction**<br>**NGD：面向单目服装重建的神经梯度形变方法**<br>[Paper](https://arxiv.org/abs/2508.17712) [Project](https://astonishingwolf.github.io/pages/NGD/) [Code](https://github.com/astonishingwolf/NGD)<br>Soham Dasgupta, Shanthika Naik, Preet Savalia, Sujay Kumar Ingle, Avinash Sharma<br>ICCV, 2025
#### 2023
- **REC-MV: REconstructing 3D Dynamic Cloth from Monocular Videos**<br>**REC-MV：从单目视频重建三维动态布料**<br>[Paper](https://doi.org/10.1109/cvpr52729.2023.00450) [Project](https://lingtengqiu.github.io/2023/REC-MV/) [Code](https://github.com/GAP-LAB-CUHK-SZ/REC-MV)<br>Lingteng Qiu1, Guanying Chen, Jiapeng Zhou, Mutian Xu, Junle Wang, Xiaoguang Han<br>CVPR, 2023<br>NOTE: Deformation of T-pose template mesh<br>注：T-pose 模板网格的形变
#### 2022
- **PERGAMO: Personalized 3D Garments from Monocular Video**<br>**PERGAMO：从单目视频重建个性化三维服装**<br>[Paper](https://arxiv.org/pdf/2210.15040) [Project](http://mslab.es/projects/PERGAMO/)<br>Andrés Casado-Elvira, Marc Comino Trinidad, Dan Casas<br>SIGGRAPH, 2022
#### 2021
- **Deep Physics-aware Inference of Cloth Deformation for Monocular Human Performance Capture**<br>**面向单目人体表演捕捉的深度物理感知布料形变推理**<br>[Paper](https://arxiv.org/pdf/2011.12866)<br>Yue Li, Marc Habermann, Bernhard Thomaszewski, Stelian Coros, Thabo Beeler and Christian Theobalt<br>3DV, 2021<br>NOTE: Temporal deformation<br>注：时序形变

## Garment Reconstruction from Multiview Images or Videos 基于多视角图像或视频的服装重建
#### 2025
- **PGC: Physics-Based Gaussian Cloth from a Single Pose**<br>**PGC：从单姿态重建基于物理的高斯布料**<br>[Paper](https://arxiv.org/abs/2503.20779) [Project](https://phys-gaussian-cloth.github.io/)<br>Michelle Guo, Matt Jen-Yuan Chiang, Igor Santesteban, Nikolaos Sarafianos, Hsiao-yu Chen, Oshri Halimi, Aljaz Bozic, Shunsuke Saito, Jiajun Wu, C. Karen Liu, Tuur Stuyck, Egor Larionov<br>CVPR, 2025
#### 2023
- **Drivable 3D Gaussian Avatars**<br>**可驱动三维高斯虚拟化身**<br>[Paper](https://arxiv.org/abs/2311.08581) [Project](https://zielon.github.io/d3ga/) [Code](https://github.com/facebookresearch/D3GA)<br>Wojciech Zielonka, Timur Bagautdinov, Shunsuke Saito, Michael Zollhöfer, Justus Thies, Javier Romero<br>ArXiv<br>NOTE: Map to Canonical T-pose, 2023<br>注：映射至规范 T-pose（Canonical T-pose），2023 年

## Panel Based Garment Representation 基于衣片的服装表征
#### 2025
- **GarmageNet: A Multimodal Generative Framework for Sewing Pattern Design and Generic Garment Modeling**<br>**GarmageNet：面向缝纫纸样设计与通用服装建模的多模态生成框架**<br>[Paper](https://dl.acm.org/doi/10.1145/3763271) [Project](https://style3d.github.io/garmagenet/) [Code](https://github.com/Style3D/garmagenet-impl)<br>Siran Li, Ruiyang Liu, Chen Liu, Zhendong Wang, Gaofeng He, Yong-Lu Li, Xiaogang Jin, Huamin Wang<br>ACM Transactions on Graphics (TOG), 2025
- **Dress-1-to-3: Single Image to Simulation-Ready 3D Outfit with Diffusion Prior and Differentiable Physics**<br>**Dress-1-to-3：结合扩散先验与可微物理的单图仿真就绪三维套装生成**<br>[Paper](https://arxiv.org/pdf/2502.03449) [Project](https://dress-1-to-3.github.io/)<br>Xuan Li, Chang Yu, Wenxin Du, Ying Jiang, Tianyi Xie, Yunuo Chen, Yin Yang, Chenfanfu Jiang<br>ArXiv
#### 2024
- **Inverse Garment and Pattern Modeling with a Differentiable Simulator**<br>**利用可微仿真器进行逆向服装与纸样建模**<br>[Paper](https://arxiv.org/pdf/2403.06841) [Code](https://github.com/MLMS-CG/IGPM)<br>Boyang Yu, Frederic Cordier, and Hyewon Seo<br>ArXiv, 2024
- **DiffAvatar: Simulation-Ready Garment Optimization with Differentiable Simulation**<br>**DiffAvatar：基于可微仿真的仿真就绪服装优化**<br>[Paper](https://arxiv.org/pdf/2311.12194#page=4.27) [Project](https://people.csail.mit.edu/liyifei/publication/diffavatar/)<br>Yifei Li, Hsiao-yu Chen, Egor Larionov, Nikolaos Sarafianos, Wojciech Matusik, Tuur Stuyck<br>CVPR, 2024
#### 2023
- **Towards Garment Sewing Pattern Reconstruction from a Single Image**<br>**从单张图像重建服装缝纫纸样**<br>[Paper](https://arxiv.org/abs/2311.04218) [Project](https://sewformer.github.io/) [Code](https://github.com/sail-sg/sewformer)<br>Lijuan Liu, Xiangyu Xu, Zhijie Lin, Jiabin Liang, Shuicheng Yan<br>SIGGRAPH ASIA, 2023
#### 2022
- **NeuralTailor: Reconstructing Sewing Pattern Structures from 3D Point Clouds of Garments**<br>**NeuralTailor：从三维服装点云重建缝纫纸样结构**<br>[Paper](https://dl.acm.org/doi/pdf/10.1145/3528223.3530179) [Code](https://github.com/maria-korosteleva/Garment-Pattern-Estimation)<br>Maria Korosteleva and Sung-Hee Lee<br>ACM Transactions on Graphics (TOG), 2022
#### 2021
- **Garment4D: Garment Reconstruction from Point Cloud Sequences**<br>**Garment4D：从点云序列重建服装**<br>[Paper](https://proceedings.neurips.cc/paper_files/paper/2021/file/eb160de1de89d9058fcb0b968dbbbd68-Paper.pdf) [Project](https://hongfz16.github.io/projects/Garment4D.html) [Code](https://github.com/hongfz16/Garment4D)<br>Fangzhou Hong, Liang Pan, Zhongang Cai, Ziwei Liu<br>NeurIPS, 2021

## Clothed Human Reconstruction from Monocular Image/Video 基于单目图像或视频的穿衣人体重建
#### 2024
- **GarVerseLOD: High-Fidelity 3D Garment Reconstruction from a Single In-the-Wild Image using a Dataset with Levels of Details**<br>**GarVerseLOD：利用多细节层次数据集从单张真实场景图像实现高保真三维服装重建**<br>[Paper](https://arxiv.org/abs/2411.03047) [Project](https://garverselod.github.io/) [Code](https://github.com/zhongjinluo/GarVerseLOD)<br>Zhongjin Luo, Haolin Liu, Chenghong Li, Wanghao Du, Zirong Jin, Wanhu Sun, Yinyu Nie, Weikai Chen, Xiaoguang Han<br>Siggraph Asia 2024
- **SiTH: Single-view Textured Human Reconstruction with Image-Conditioned Diffusion**<br>**SiTH：结合图像条件扩散的单视角带纹理人体重建**<br>[Paper](https://arxiv.org/abs/2311.15855) [Project](https://sith-diffusion.github.io/) [Code](https://github.com/SiTH-Diffusion/SiTH)<br>Hsuan-I Ho, Jie Song, Otmar Hilliges<br>CVPR, 2024
- **ANIM: Accurate Neural Implicit Model for Human Reconstruction from a single RGB-D image**<br>**ANIM：基于单帧 RGB-D 图像的精确神经隐式人体重建模型**<br>[Paper](https://marcopesavento.github.io/ANIM/ANIM_camera_ready.pdf) [Project](https://marcopesavento.github.io/ANIM/)<br>Marco Pesavento, Yuanlu Xu, Nikolaos Sarafianos, Robert Maier, Ziyan Wang, Chun-Han Yao, Marco Volino, Edmond Boyer, Adrian Hilton, Tony Tung<br>CVPR, 2024
- **Garment Recovery with Shape and Deformation Priors**<br>**结合形状与形变先验的服装恢复**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_Garment_Recovery_with_Shape_and_Deformation_Priors_CVPR_2024_paper.pdf) [Code](https://github.com/liren2515/GarmentRecovery)<br>Ren Li, Corentin Dumery, Benoît Guillard, Pascal Fua<br>CVPR, 2024
- **LayerNet: High-Resolution Semantic 3D Reconstruction of Clothed People**<br>**LayerNet：高分辨率语义化穿衣人体三维重建**<br>[Paper](https://www.iri.upc.edu/files/scidoc/2760-LayerNet:-high-resolution-semantic-3D-reconstruction-of-clothed-people.pdf)<br>Enric Corona, Guillem Alenyà, Gerard Pons-Moll, Francesc Moreno-Noguer<br>TPAMI, 2024
#### 2022
- **Layered-Garment Net: Generating Multiple Implicit Garment Layers from a Single Image**<br>**Layered-Garment Net：从单张图像生成多层隐式服装**<br>[Paper](https://personal.utdallas.edu/~xguo/ACCV2022.pdf) [Code](https://github.com/alakhag/lgn?tab=readme-ov-file)<br>Alakh Aggarwal, Jikai Wang, Steven Hogue, Saifeng Ni, Madhukar Budagavi, Xiaohu Guo<br>ACCV

## Learning Clothed Human Deformation from 3D scans 从三维扫描学习穿衣人体形变
#### 2023
- **CaPhy: Capturing Physical Properties for Animatable Human Avatars**<br>**CaPhy：为可驱动人体化身捕捉物理属性**<br>[Paper](https://suzhaoqi.github.io/assets/pdf/CaPhy.pdf) [Project](https://suzhaoqi.github.io/projects/CaPhy/)<br>Zhaoqi Su, Liangxiao Hu, Siyou Lin, Hongwen Zhang, Shengping Zhang, Justus Thies, Yebin Liu<br>ICCV, 2023
- **CloSET: Modeling Clothed Humans on Continuous Surface with Explicit Template Decomposition**<br>**CloSET：基于显式模板分解的连续表面穿衣人体建模**<br>[Paper](https://arxiv.org/pdf/2304.03167.pdf) [Project](https://zhanghongwen.cn/closet/)<br>Hongwen Zhang, Siyou Lin, Ruizhi Shao, Yuxiang Zhang, Zerong Zheng, Han Huang, Yandong Guo, Yebin Liu<br>CVPR, 2023
#### 2021
- **SCANimate: Weakly Supervised Learning of Skinned Clothed Avatar Networks**<br>**SCANimate：蒙皮穿衣化身网络的弱监督学习**<br>[Paper](https://openaccess.thecvf.com/content/CVPR2021/papers/Saito_SCANimate_Weakly_Supervised_Learning_of_Skinned_Clothed_Avatar_Networks_CVPR_2021_paper.pdf) [Project](https://scanimate.is.tue.mpg.de/) [Code](https://github.com/shunsukesaito/SCANimate)<br>Shunsuke Saito, Jinlong Yang, Qianli Ma, Michael J. Black<br>CVPR, 2021<br>NOTE: Map to canonical t-pose<br>注：映射至规范 T-pose（Canonical T-pose）
#### 2018
- **DeepWrinkles: Accurate and Realistic Clothing Modeling**<br>**DeepWrinkles：精确且逼真的服装褶皱建模**<br>[Paper](https://openaccess.thecvf.com/content_ECCV_2018/papers/Zorah_Laehner_DeepWrinkles_Accurate_and_ECCV_2018_paper.pdf)<br>Zorah Lahner, Daniel Cremers, Tony Tung<br>ECCV, 2018
#### 2017
- **ClothCap: Seamless 4D Clothing Capture and Retargeting**<br>**ClothCap：无缝四维服装捕捉与重定向**<br>[Paper](https://dl.acm.org/doi/pdf/10.1145/3072959.3073711)<br>Gerard Pons-Moll, Sergi Pujades, Sonny Hu, and Michael J. Black<br>ACM-TOG, 2017

## Garment Retargetting 服装重定向
#### 2026
- **LoBoFit: Flexible Garment Refitting via Local Bone Mapping Blending**<br>**LoBoFit：基于局部骨骼映射混合的灵活服装尺寸重配**<br>[Paper](https://arxiv.org/pdf/2605.07450v1)<br>Meng Zhang, Yu Xin, Feiya Guo, Kaizhang Kang, Mengyu Chu, Ruizhen Hu<br>Siggraph 2026
- **Dress Anyone: A Method and Dataset for 3D Garment Retargeting**<br>**Dress Anyone：三维服装重定向的方法与数据集**<br>[Paper](https://onlinelibrary.wiley.com/doi/10.1111/cgf.70507)<br>Shanthika Naik, Astitva Srivastava, Kunwar Maheep Singh, Amit Raj, Varun Jampani, Avinash Sharma<br>CGF, 2026
#### 2025
- **Progressive Outfit Assembly and Instantaneous Pose Transfer**<br>**渐进式套装装配与瞬时姿态迁移**<br>[Paper](https://dl.acm.org/doi/epdf/10.1145/3757377.3763868)<br>Dewen Guo, Zhendong Wang, Zegao Liu, Sheng Li, Guoping Wang, Yin Yang and Huamin Wang<br>Siggraph Asia 2025
- **LUIVITON: Learned Universal Interoperable VIrtual Try-ON**<br>**LUIVITON：学习的通用可互操作虚拟试衣**<br>[Paper](https://arxiv.org/pdf/2509.05030) [Project](https://cao-cong0.github.io/LUIVITON-Learned-Universal-Interoperable-VIrtual-Try-ON/)<br>Cong Cao, Xianhang Cheng, Jingyuan Liu, Yujian Zheng,Zhenhui Lin, Meriem Chkir, Hao Li<br>Arxiv, 2025
- **Intersection-free Garment Retargeting**<br>**无穿透服装重定向**<br>[Paper](https://huangzizhou.github.io/assets/img/research/cloth/paper.pdf) [Project](https://huangzizhou.github.io/research/cloth.html) [Code](https://github.com/Huangzizhou/cloth-fit)<br>Zizhou Huang, Chrystiano Araújo, Andrew Kunz, Daniele Panozzo, Denis Zorin, Victor Zordan<br>Siggraph 2025
#### 2023
- **ISP: Multi-Layered Garment Draping with Implicit Sewing Patterns**<br>**ISP：基于隐式缝纫纸样的多层服装垂坠仿真**<br>[Paper](https://arxiv.org/abs/2305.14100) [Project](https://liren2515.github.io/page/isp/isp.html) [Code](https://github.com/liren2515/ISP)<br>Ren Li, Benoit Guillard, Pascal Fua<br>NeurIPS, 2023
- **ClothCombo: Modeling Inter-Cloth Interaction for Draping Multi-Layered Clothes**<br>**ClothCombo：面向多层服装垂坠的层间交互建模**<br>[Paper](https://arxiv.org/pdf/2304.03492.pdf)<br>DOHAE LEE, Yonsei University, HYUN KANG, IN-KWON LEE<br>ACM TOG, 2023
- **DrapeNet: Garment Generation and Self-Supervised Draping**<br>**DrapeNet：服装生成与自监督垂坠仿真**<br>[Paper](https://arxiv.org/pdf/2211.11277.pdf) [Code](https://github.com/liren2515/DrapeNet)<br>Luca De Luigi, Ren Li, Benoit Guillard, Mathieu Salzmann, Pascal Fua<br>CVPR, 2023
#### 2022
- **DIG: Draping Implicit Garment over the Human Body**<br>**DIG：将隐式服装垂坠贴合至人体表面**<br>[Paper](https://arxiv.org/pdf/2209.10845) [Code](https://github.com/liren2515/DIG)<br>Ren Li, Benoît Guillard, Edoardo Remelli, Pascal Fua<br>ACCV, 2022
- **ULNeF: Untangled Layered Neural Fields for Mix-and-Match Virtual Try-On**<br>**ULNeF：用于混搭虚拟试衣的解耦分层神经场**<br>[Paper](https://dancasas.github.io/docs/santesteban_NeurIPS2022.pdf) [Project](http://mslab.es/projects/ULNeF/)<br>Igor Santesteban, Miguel A. Otaduy, Nils Thuerey, Dan Casas<br>NeurIPS 2022
#### 2021
- **M3D-VTON: A Monocular-to-3D Virtual Try-On Network**<br>**M3D-VTON：单目图像到三维的虚拟试衣网络**<br>[Paper](https://arxiv.org/pdf/2108.05126) [Code](https://github.com/fyviezhao/M3D-VTON)<br>Fuwei Zhao, Zhenyu Xie, Michael Kampffmeyer, Haoye Dong, Songfang Han, Tianxiang Zheng, Tao Zhang, Xiaodan Lian<br>ICCV, 2021
- **Self-Supervised Collision Handling via Generative 3D Garment Models for Virtual Try-On**<br>**基于生成式三维服装模型的虚拟试衣自监督碰撞处理**<br>[Paper](https://dancasas.github.io/docs/santesteban_CVPR2021.pdf) [Project](http://mslab.es/projects/SelfSupervisedGarmentCollisions/) [Code](https://github.com/isantesteban/vto-garment-collisions)<br>Igor Santesteban, Nils Thuerey, Miguel A. Otaduy, Dan Casas<br>CVPR, 2021
#### 2020
- **Fully Convolutional Graph Neural Networks for Parametric Virtual Try-On**<br>**用于参数化虚拟试衣的全卷积图神经网络**<br>[Paper](https://arxiv.org/pdf/2009.04592) [Project](http://mslab.es/projects/FullyConvolutionalGraphVirtualTryOn)<br>Raquel Vidaurre, Igor Santesteban, Elena Garces, Dan Casas<br>SIGGRAPH, 2020

## Virtual Try On 虚拟试衣
#### 2024
- **LayGA: Layered Gaussian Avatars for Animatable Clothing Transfer**<br>**LayGA：用于可驱动服装迁移的分层高斯虚拟化身**<br>[Paper](https://arxiv.org/pdf/2405.07319) [Project](https://jsnln.github.io/layga/index.html)<br>Siyou Lin, Zhe Li, Zhaoqi Su, Zerong Zheng, Hongwen Zhang, Yebin Liu<br>SIGGRAPH, 2024

# Datasets 数据集

## Draped Garment Dataset 垂坠服装数据集

### 1. [Cloth3D](https://chalearnlap.cvc.uab.cat/dataset/38/description/)
This dataset contains a large collection of synthetic garment data obtained via animation SMPL models wearing different garments. They contain 6 different categories: t-shirt, top, dress, trousers, skirts and jumpsuits; each with different variation in topology such as length of sleeves, torso, legs, distance from body etc.  They also provide UV mapping, allowing one to swap in any desired textures.

该数据集包含大规模通过驱动穿戴不同服装的 SMPL 模型获得的合成服装数据，涵盖 6 个不同类别：T 恤、上衣、连衣裙、长裤、半身裙和连体衣；每个类别在袖长、衣身长度、裤腿长度、与人体表面距离等拓扑结构上均有丰富变化。此外还提供 UV 映射，支持替换任意自定义纹理。

<img src="images/cloth3d.png" width="600">

### 2. [Deep Fashion3D](https://github.com/kv2000/deepFashion3D)
They provide a collection of 3D garments obtained from 3D reconstruction of images. It contains over 2000 3D garment models, spanning 10 different cloth categories. Colored 3D point cloud of garments, body pose of underlying human body, line annotations are provided.

该数据集提供了一组通过图像三维重建获得的三维服装模型，包含超过 2,000 个三维服装模型，跨越 10 个不同服装类别，并提供服装彩色三维点云、底层人体姿态以及线条标注。

<img src="images/deepfashion3d.png" width="600">

### 3. [MGN](https://virtualhumans.mpi-inf.mpg.de/mgn)
426 3D scans of people with various body shapes, poses and in diverse clothing, with garment segmentations provided.

包含 426 份涵盖多种体型、姿态及多样化服饰的人物三维扫描数据，并配有服装分割标注。

<img src="images/mgn.png" width="600">

### 4. [SIZER](https://virtualhumans.mpi-inf.mpg.de/sizer/)
Consists of 100 different subjects wearing casual clothing items in various sizes, totaling to approximately 2000 scans. This dataset includes the scans, registrations to the SMPL model, scans segmented in clothing parts, garment category and size labels.

由 100 位不同受试者穿着多种尺码日常服装的数据组成，总计约 2,000 份扫描结果。该数据集包含原始三维扫描、配准后的 SMPL 模型、按服装部位分割的扫描结果，以及服装类别与尺码标签。

<img src="images/sizer.jpg" width="600">

### 5. [Simulated garment dataset for virtual try-on 用于虚拟试衣的仿真服装数据集](https://github.com/isantesteban/vto-dataset)
The data is generated used a modified version of ARCSim and sequences from the CMU Motion Capture Database converted to SMPL format in SURREAL.

该数据集利用改进版 ARCSim 仿真器，结合 CMU 动作捕捉数据库中已转换至 SURREAL SMPL 格式的动作序列生成。

<img src="images/vto.gif" width="600">

### 6. [Generating Datasets of 3D Garments with Sewing Patterns 带缝纫纸样的三维服装生成数据集](https://github.com/maria-korosteleva/Garment-Pattern-Generator)
The dataset contains 23500 samples, with ach instance of the dataset is a garment design sample,  described as a sewing patterns, draped 3D models,  one clean,  one noisy imitating artifacts of 3D scanning process, and renders of the clean 3D model as draped over the body.  Every instance is a variation of one of the 19 base garment designs.

该数据集包含 23,500 个样本，每个样本对应一组服装设计，包含缝纫纸样、垂坠仿真三维模型（一份干净模型与一份模拟三维扫描伪影的含噪模型），以及干净三维模型穿戴在人体上的渲染图。每个样本均由 19 种基础服装设计演变而来。

<img src="images/sewing_patterns.png" width="600">

### 7. [GarmentCodeData](https://igl.ethz.ch/projects/GarmentCodeData/)
GarmentCodeData contains 115,000 data points that cover a variety of designs in many common garment categories: tops, shirts, dresses, jumpsuits, skirts, pants, etc., fitted to a variety of body shapes.

GarmentCodeData 包含 115,000 个数据样本，覆盖多种常见服装类别的丰富设计（上衣、衬衫、连衣裙、连体衣、半身裙、裤装等），并适配多种不同体型。

<img src="images/garment_code.png" width="600">

### 8. [GarmageSet](https://huggingface.co/datasets/Style3D/GarmageSet)
A large-scale professionally-curated garment dataset is introduced in the paper GarmageNet. GarmageSet comprises 14,801 professionally designed garments with detailed structural and style annotations.

论文 GarmageNet 引入的大规模专业整理服装数据集。GarmageSet 包含 14,801 件经过专业设计的服装，附带精细的结构与款式标注。

<img src="images/garmageset.png" width="600">

### 9. [ClothesNet](https://sites.google.com/view/clothesnet)
A large-scale dataset of 3D clothes objects with information-rich annotations. The dataset consists of around 4400 models covering 11 categories annotated with clothes features, boundary lines, and key points.

一个标注信息丰富的大规模三维服装物体数据集。该数据集包含约 4,400 个模型，覆盖 11 个类别，并标注了服装特征、边界线与关键点。

<img src="images/clothesnet.png" width="600">

### 10. [CLOTH4D](https://github.com/AemikaChow/CLOTH4D?tab=readme-ov-file)

## Garment Manipulation Dataset 服装操作数据集

### 1. [VR-Folding](https://huggingface.co/datasets/robotflow/vr-folding)

## Clothed Human Dataset 穿衣人体数据集

### 1. [ActorsHQ](https://github.com/synthesiaresearch/humanrf?tab=readme-ov-file)
ActorsHQ, consists of 39, 765 frames of dynamic human motion captured using multi-view video. We used a proprietary multi-camera capture system combined with an LED array for global illumination. The camera system comprises 160 12MP Ximea cameras operating at 25fps. Close-up details that are captured at this resolution are highlighted in the figures below. The lighting system provides a programmable lighting array of 420 LEDs that are time-synchronised to the camera shutter. All cameras were set to a shutter speed of 650us to minimise motion blur for fast actions.

ActorsHQ 包含通过多视角视频采集的 39,765 帧动态人体动作序列，采用专有相机阵列与 LED 阵列进行全局光照采集。相机系统由 160 台以 25fps 运行的 1,200 万像素 Ximea 相机组成，可捕捉下图所示的高分辨率特写细节；照明系统配备可编程的 420 颗 LED 阵列并与相机快门时间同步。所有相机快门速度均设为 650 微秒，以最大限度降低快速动作带来的运动模糊。

<img src="images/actorshq.png" width="600">

### 2. [UMA: Ultra-detailed Human Avatars via Multi-level Surface Alignment 基于多层次表面对齐的超精细人体化身数据集](https://vcai.mpi-inf.mpg.de/projects/UMA/)
A high-quality dataset featuring long, 6K multi-view videos captured on a light stage, with challenging motion-aware wrinkles and fine-grained appearance details.

一个高质量数据集，包含在光照舞台（Light Stage）上采集的长序列 6K 多视角视频，涵盖富有挑战性的运动相关褶皱与细腻外观细节。

<img src="images/uma.png" width="600">

### 3. [3D Humans 三维人体数据集](https://cvit.iiit.ac.in/research/projects/cvit-projects/3dhumans)
3DHumans dataset provides around 180 meshes of people in diverse body shapes in various garments styles and sizes. We cover a wide variety of clothing styles, ranging from loose robed clothing, like saree (a typical South-Asian dress) to relatively tight fit clothing, like shirts and trousers. Along with the high quality geometry (mesh) and texture map, we also provide registered SMPL's parameters.

3DHumans 数据集提供约 180 个人物三维网格模型，涵盖多种体型以及不同风格与尺码的服饰，从宽松长袍类服装（如印度传统纱丽 saree）到相对修身的衬衫与长裤均有覆盖。除高质量几何网格与纹理贴图外，还提供配准后的 SMPL 参数。

<img src="images/3dhumans.png" width="600">

### 4. [THuman](https://github.com/ytrock/THuman2.0-Dataset)
Dataset contains 500 high-quality human scans captured by a dense DLSR rig. For each scan, we provide the 3D model, the corresponding texture map and SMPL-X fitting parameters and corresponding meshes.

该数据集包含由高密度单反相机阵列采集的 500 份高质量人体扫描。每份扫描均提供三维模型、对应纹理贴图以及 SMPL-X 拟合参数与对应网格。

<img src="images/thuman.jpg" width="600">

### 5. [XHumans](https://github.com/Skype-line/X-Avatar)
Contains 233 sequences of high-quality textured scans from 20 participants, totalling about 35,500 data frames.

包含来自 20 位受试者的 233 段高质量带纹理三维扫描序列，总计约 35,500 帧数据。

<img src="images/xhumans.png" width="600">

### 6. [BUFF](https://buff.is.tue.mpg.de/)
BUFF consists of 6 subjects, 3 male and 3 female wearing 2 clothing styles: a) t-shirt and long pants and b) a soccer outfit. The sequence lengths range between 4 to 9 seconds (200-500 frames) totaling 13,632 3D scans.

BUFF 包含 6 位受试者（3 男 3 女）穿着 2 种服装风格的数据：a）T 恤与长裤；b）足球服。每段序列长度在 4 至 9 秒之间（200–500 帧），共计 13,632 帧三维扫描。

<img src="images/buff.png" width="600">

### 7. [4D-DRESS Dataset Subjects 四维着装人体受试者数据集](https://eth-ait.github.io/4d-dress/)
Contains captures dynamic motions of 4 dresses, 28 lower, 30 upper, and 32 outer garments. For each garment, we also provide its canonical template mesh to benefit the future human clothing study.

记录了 4 件连衣裙、28 件下装、30 件上衣和 32 件外套的动态运动采集数据。针对每件服装，还提供其规范模板网格（canonical template mesh），以助力未来的穿衣人体研究。

<img src="images/4d_dress.png" width="600">

### 8. [DNA-Rendering](https://dna-rendering.github.io/)
A Diverse Neural Actor Repository for High-Fidelity Human-centric Rendering

用于高保真以人为中心渲染的多样化神经演员资产库（Diverse Neural Actor Repository）

<img src="images/dna.gif" width="600">

### 9. [MultiHuman](https://github.com/y-zheng18/MultiHuman-Dataset)
Contains 453 high-quality 3D human scans with raw obj mesh files and texture maps. Each scan contains 1-3 persons.

包含 453 份高质量三维人体扫描及其原始 OBJ 网格文件与纹理贴图，每次扫描包含 1 至 3 人。

<img src="images/MultiHuman.jpg" width="600">

### 10. [4D Human Outfit 四维人体着装动态序列数据集](https://kinovis.inria.fr/4dhumanoutfit/)
4DHumanOutfit is a new dataset of 4D human motion sequences, sampled densely in space and time, with 20 actors, dressed in 7 outfits each, and performing 11 motions exhibiting large displacements in each outfit.

4DHumanOutfit 是一个在时空上密集采样的四维人体动作序列数据集，包含 20 位演员，每人穿着 7 套服装，并在每套服装下执行 11 组具有大位移的动作。

<img src="images/4DHumanOutfit.png" width="600">
