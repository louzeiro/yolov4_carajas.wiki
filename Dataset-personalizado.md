## Tutorial para a anotação do conjunto de dados personalizado.


De posse do conjunto de imagens que serão utilizadas, será feita a anotação das classes com a ferramenta **LabelImg**. Conforme os passos a seguir:

### Passo 1 - Clone o repositório 
```
git clone https://github.com/tzutalin/labelImg.git
```
### Passo 2 - Acesse o diretório da ferramenta
```
cd labelImg-master/
```
### Passo 3 - Instale as bibliotecas 
```
sudo apt-get install pyqt5-dev-tools 
sudo pip3 install -r requirements/requirements-linux-python3.txt 
make qt5py3
```

### Passo 4 - Executando a ferramenta
Abra a ferramenta e selecione a pasta e o arquivo com as classes 
```
python3 labelImg.py
```

ou chamando a ferramenta juntamente com a pasta e o arquivo que contém as classes a serem anotadas.

```
python3 labelImg.py [pasta com as imagens] [classes.txt]
```

#### Exemplo de uso ferramenta
```
python3 labelImg.py ../framesGerados  ../classes.txt
```

Observação: a pasta **framesGerados** e o arquivo **classes.txt** estão em um diretório acima do labelImg-master/

### Passo 5 - Selecione o formato YOLO.
Clique no botão PascalVOC (menu) de modo que seja alterado para YOLO.
![](https://img-a.udemycdn.com/redactor/raw/2020-10-14_14-40-10-78ccee9da57c6998bed73fc9715e27f3.jpg?eYrSEkIplgyfJISlOH9lbwIig9G5fj5JcvteGp8WvNmi2EGEViRGegW-X5BuWX1dzIA4A21wJn13fP2qqZ15jF1yJf5ryAtX1Av_7qDsDwo23O31sv8s9SMy0GfArUC3TEtfip52wEGKGRI99uERFfOcIZ1vNLbCsiZWF8OoFgKbNCfH)

### Passo 6 - Rotulagem da imagem
Clique no botão **Create RectBox** e faça a demarcação do objeto. Em seguida selecione sua classe correspondente, conforme as classes predefinidas no arquivo classes.txt. Para finalizar clique no botão **OK**.

![](https://img-a.udemycdn.com/redactor/raw/2020-10-14_14-40-40-ee3636ebf9c0c740bca77fcebcb581bb.jpg?bwZ1Xh1Hl1nhE8w8M2mM93Roj8OUGvAtbp0gOh6-3HsgY8xeb66Ifq3EazQgpJ1iWpwInRrHEBxofmDTAi7lPXC7ve3kwlE4V3JMKSJwAGaMzaMlVz3ApoSEybnme4RBHZV4S67fwGjwXWOqvXZC9i1vsGazng3hOUNMtOHrwltPCSXm)


Créditos da imagem: IA EXpert