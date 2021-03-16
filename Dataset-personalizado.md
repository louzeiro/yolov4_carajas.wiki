Tutorial para a anotação do conjunto de dados personalizado.


De posse das imagens a serem utilizadas será feita a anotação das classes com a ferramenta **LabelImg**. Conforme os passos a seguir:

### Passo 1 - Clone o repositório 
$ git clone https://github.com/tzutalin/labelImg.git

### Passo 2 - Acesse o diretório da ferramenta
$ cd labelImg/

### Passo 3 - Instale as bibliotecas 
sudo apt-get install pyqt5-dev-tools
sudo pip3 install -r requirements/requirements-linux-python3.txt
make qt5py3

### Executando a ferramenta
python3 labelImg.py
python3 labelImg.py [pasta com as imagens] [classes.txt]

### Exemplo de uso ferramenta




