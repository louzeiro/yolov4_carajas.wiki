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



