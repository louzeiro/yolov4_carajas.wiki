# Extração de frames em vídeos

Este tutorial faz parte do processo de confecção de um conjunto de dados personalizado. Neste caso, será considerada tarefa da criação de um conjunto de treino e teste a partir de vídeos. Assim será ensinado uma das formas de extração dos frames desse vídeo. Na pasta util desse reposítório há um notebook com a codificação.

## Instalação das bibliotecas
```
pip install opencv
```
## Carregamento das bibliotecas
```
import os
import cv2
```
## Carregamento do video
```
pastaVideo = 'pasta_dos_videos/'
nomeVideo = 'video1.mp4'
caminhoVideo = os.path.sep.join([pastaVideo,nomeVideo])
vidcap = cv2.VideoCapture(caminhoVideo)
success, image = vidcap.read()

if (success):
    print("O video foi carrregado com Sucesso!")
else:
    print("O vídeo não foi carregado. Favor verificar o caminho do video.")
```

## Extraindo os frames
```
count = 0
while success:
    cv2.imwrite(nomeVideo+'_%d.jpg' % count, image)  
    success, image = vidcap.read()
    count += 1
    
    if not (success):                           
        print('Frames Extraidos')
```

## Movendo os frames para uma pasta
```
!mkdir framesGerados

!mv *.jpg framesGerados
```
