烟雾和火焰数据集 yolo目标检测 烟雾火焰检测![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f551a69028c24b1e9fc22b8b8e355a68.png)


该数据集包含9848张图片，标签为fire,smoke![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e56d6e5009494bb5831db68193de0076.png)


为了使用YOLO（You Only Look Once）系列模型进行烟雾和火焰的目标检测，我们需要准备数据集、配置文件、训练脚本等。以下是如何设置和训练YOLO模型以识别烟雾和火焰的详细步骤。

### 1. 数据集准备

假设您的数据集目录结构如下：

```
smoke_fire_dataset/
├── images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

每个图像文件对应一个标签文件，标签文件是TXT格式，每一行表示一个目标，格式为`<class> <x_center> <y_center> <width> <height>`，其中`<class>`是类别索引（0表示火焰，1表示烟雾），坐标是归一化后的值。

### 2. 创建数据集配置文件

创建一个 `smoke_fire_data.yaml` 文件，内容如下：

```yaml
train: ../smoke_fire_dataset/images/train
val: ../smoke_fire_dataset/images/val

nc: 2  # 两个类别：火焰和烟雾
names: ['fire', 'smoke']
```

### 3. 准备YOLO配置文件

您需要一个YOLO配置文件来定义网络结构。这里我们以YOLOv5为例，因为它是目前较为流行且易于使用的版本之一。如果您还没有YOLOv5的代码库，可以通过以下命令克隆：

```bash
git clone https://github.com/ultralytics/yolov5
cd yolov5
pip install -r requirements.txt
```

在YOLOv5项目中，您可以找到预定义的配置文件，例如`models/yolov5s.yaml`。您可以根据需要选择合适的配置文件或自定义一个。

### 4. 训练模型

使用YOLOv5的训练脚本来训练模型。假设您已经安装了所有必要的依赖项，并且数据集和配置文件都已准备好，可以运行以下命令来开始训练：

```bash
python train.py --img 640 --batch 16 --epochs 100 --data smoke_fire_data.yaml --cfg models/yolov5s.yaml --weights yolov5s.pt --name smoke_fire_yolov5s
```

参数说明：
- `--img 640`：输入图像的大小。
- `--batch 16`：批量大小。
- `--epochs 100`：训练轮数。
- `--data smoke_fire_data.yaml`：数据集配置文件路径。
- `--cfg models/yolov5s.yaml`：模型配置文件路径。
- `--weights yolov5s.pt`：预训练权重文件。
- `--name smoke_fire_yolov5s`：实验名称，用于保存训练结果。

### 5. 评估模型

训练完成后，您可以使用以下命令来评估模型在验证集上的性能：

```bash
python val.py --data smoke_fire_data.yaml --weights runs/train/smoke_fire_yolov5s/weights/best.pt --img 640 --conf 0.5 --iou 0.5
```

参数说明：
- `--data smoke_fire_data.yaml`：数据集配置文件路径。
- `--weights runs/train/smoke_fire_yolov5s/weights/best.pt`：最佳权重文件路径。
- `--img 640`：输入图像的大小。
- `--conf 0.5`：置信度阈值。
- `--iou 0.5`：IOU阈值。

### 6. 推理和可视化

您可以使用以下命令来进行推理并可视化结果：

```bash
python detect.py --source smoke_fire_dataset/images/val --weights runs/train/smoke_fire_yolov5s/weights/best.pt --conf 0.5 --save-txt --save-conf --save-crop
```

参数说明：
- `--source smoke_fire_dataset/images/val`：测试图像的路径。
- `--weights runs/train/smoke_fire_yolov5s/weights/best.pt`：最佳权重文件路径。
- `--conf 0.5`：置信度阈值。
- `--save-txt`：保存预测结果到TXT文件。
- `--save-conf`：保存置信度信息。
- `--save-crop`：保存裁剪后的目标图像。

### 7. 总结

以上步骤展示了如何使用YOLOv5进行烟雾和火焰的目标检测。您可以根据需要调整配置文件和训练参数，以获得更好的性能。
