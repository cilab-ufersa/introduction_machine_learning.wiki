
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
  py -m pip install virtualenv

```

# 3. Criando o ambiente virtual

para criarmos o ambiente virtual deveremos executar o seguinte comando:

**Unix/Mac Os**
```python
   python3 -m venv cilab

```
**Windows**
```python
   py -m venv cilab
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
# 5. Instalando módulos python

```python
   python -m pip install pandas
```
este é um exemplo de como se instala módulos no python, nesse exemplo será instalado o pandas no seu ambiente virtual.

# 6. Desativando o ambiente virtual

```python
   deactivate
```

## Links úteis 📚

- [Python](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/): ambiente de desenvolvimento para Python
- [Google Colab](https://colab.research.google.com/): ambiente de desenvolvimento gratuito e em nuvem para Python. Permite a execução de código em Python, R, SQL e Markdown.
