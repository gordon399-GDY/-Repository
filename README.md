# -Repository
Three_Dimensional_Reconstruction_2025_09_29_RL.py：
    本文提出的逆向求解方法的重建程序（核心方法）。
    【模型权重】无单独模型文件，权重见正文表1-表4。

OnlyBPNN_Global_Predict_2026_02_23_.py：
    三阶段优化MLP模型的预测程序（对比实验1——前沿智能方案）。
    【对应模型】Only_BPNN_model_Global_Optimum.pth

Fine_Tuning_Model_with_BN_Predict_2026_02_23.py：
    四阶段优化深度网络的预测程序（对比实验2——前沿智能方案）。
    【对应模型】Deep_Learning_based_3D_Reconstruction_Model.pth

OnlyBPNN_2025_11_09_4_36_3_Predict.py：
    基于多层感知器的三维重建程序（对比消融实验1——普通MLP）。
    【对应模型】only_bpnn_model.pth

Restructuring_NN_GA_2025_11_07.py：
    消融实验程序1（对比消融实验2——面向重组神经网络的输入调整）。
    【模型权重】程序内已包含局部最优权重（权重矩阵直接定义于代码中，对应正文表5-8），无需外部模型文件。

Restructuring_NN_GA_2025_11_30.py：
    消融实验补充程序2（对比消融实验2的补充实验）。
    【模型权重】程序内已包含局部最优权重（权重矩阵直接定义于代码中，对应正文表5-8），无需外部模型文件。

Restructuring_NN_GA_2025_12_01.py：
    消融实验补充程序3（对比消融实验2的补充实验）。
    【模型权重】程序内已包含局部最优权重（权重矩阵直接定义于代码中，对应正文表5-8），无需外部模型文件。

Three_Dimensional_Reconstruction_2025_09_28_PCB.py：
    PCB芯片引脚间距测量的重建程序（应用实验1）。
    【模型权重】使用本文方法权重（表1-表4），无单独模型文件。

Three_Dimensional_Reconstruction_2025_11_29_Gauge.py：
    量块深度检测的重建程序（应用实验2）。
    【模型权重】使用本文方法权重（表1-表4），无单独模型文件。

Coordinates_of_calibration_board.doc：
    标定板49个孔心在多个Z轴位置的原始坐标数据。

PCB_pin_coordinates.xlsx：
    PCB芯片引脚左右图像坐标及重建结果（表9、表10对应完整数据）。

Gauge_block_coordinates.xlsx：
    量块反光点中心左右图像坐标及重建结果（表11、表12对应完整数据）。

README.md：
    项目说明文件（包含环境配置、运行方法、文件说明等）。

requirements.txt：
    Python依赖包列表（如numpy, torch, opencv-python等）。
