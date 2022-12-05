
# 1. Baixando Python na máquina

Caso você esteja usando um sistema operacional **Linux** ou **Mac Osx** o python já vem pré-instalado, porém se seu sistema operacional for **Windows**, precisa baixar o python. Acesse o [link](https://www.python.org/downloads/windows/) para baixar.

# 2. Configurando um ambiente virtual 

Primeiramente vamos instalar o venv,  para isso executaremos o seguinte comando:

**Unix/Mac Os**
```python
  python3 -m pip install virtualenv

```
**Windows**
```python
  py -m install virtualenv

```

# 3. Criando o ambiente virtual

para criarmos o ambiente virtual deveremos executar o seguinte comando:
```python
   python3 -m venv cilab

```
dessa forma irá criar um ambiente virtual chamado "cilab", podemos trocar esse nome para qualquer outro.

# 4. Ativando o ambiente virtual

uma vez criado o ambiente virtual, irémos executar:

**Windows**
```python
   cilab\Scripts\activate.bat

```

**Unix/Mac Os**
```python
   source cilab/bin/activate

```
# 5. Desativando o ambiente virtual

```python
   deactivate
```
