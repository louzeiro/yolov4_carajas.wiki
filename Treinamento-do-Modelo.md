# Descrição
Este tutorial apresentará a metologia utilizada no treinamento do modelo de detecção de animais. 

## Clone do framework
```
!git clone https://github.com/AlexeyAB/darknet
```
## Configuração do framework para o uso da GPU do Colab

```
%cd darknet/

!sed -i 's/OPENCV=0/OPENCV=1/' Makefile
!sed -i 's/GPU=0/GPU=1/' Makefile
!sed -i 's/CUDNN=0/CUDNN=1/' Makefile

import os

os.system('make')
```

## Conectando ao Google Drive para acessar o conjunto de imagem e os arquivos de configuração do modelo
```
from google.colab import drive
drive.mount('/content/gdrive')
```
## Criando um link para acessar os arquivo
```
!ln -s /content/gdrive/MyDrive/diretorio/onde/foram/salvos/os/arquivo/ /yolo
```
## Acessando os arquivos através do link
### Descompactando o conjunto de treino e teste
```
os.system('unzip /content/yolo/obj.zip -d /content/darknet/data')
os.system('unzip /content/yolo/valid.zip -d /content/darknet/data/')
```
### Criando uma pasta no drive para salvar os pesos do treinamento
os.system('mkdir /yolo/backup')

### Copiando os arquivos de configuração do modelo para o framework
```
!cp /yolo/yolov4_drone.cfg /content/darknet/cfg
!cp /yolo/obj.names /content/darknet/data/
!cp /yolo/obj.data /content/darknet/data/
!cp /yolo/train.txt /content/darknet/data/
!cp /yolo/test.txt /content/darknet/data
```

## Treinamento
### Transferência de aprendizado - clone dos pesos pré treinados do modelo YOLOv4
```
!wget https://github.com/AlexeyAB/darknet/releases/download/darknet_yolo_v3_optimal/yolov4.conv.137
```
### Inicio do treinamento
```
!./darknet detector train data/obj.data cfg/yolov4_drone.cfg yolov4.conv.137 -dont_show -map
```
### Continuação do treinamento
```
!./darknet detector train data/obj.data cfg/yolov4_drone.cfg /yolo/backup/yolov4_drone_last.weights -dont_show -map
```
## Avaliação do modelo 

```
!./darknet detector map data/obj.data cfg/yolov4_drone.cfg /yolo/backup/yolov4_drone_last.weights
```

