# Python

Este repositório reúne os projetos que desenvolvi em Python e o material dos cursos que fiz para aprender a linguagem. Os projetos vêm primeiro. Depois deles estão as anotações de estudo sobre sintaxe, programação orientada a objetos e as bibliotecas tkinter, pandas, win32com, MetaTrader5 e re. Elas partem do básico e servem para quem está começando em Python. Cada assunto tem link para os scripts de exemplo, que você pode executar seguindo a seção [Como executar os exemplos](#como-executar-os-exemplos).

## Índice

- [Conteúdo do repositório](#conteúdo-do-repositório)
- [Projetos](#projetos)
  - [Velocímetro assistido por GNSS](#velocímetro-assistido-por-gnss)
  - [Relatório de vendas por e-mail](#relatório-de-vendas-por-e-mail)
- [Como executar os exemplos](#como-executar-os-exemplos)
- [Sintaxe básica](#sintaxe-básica)
  - [Aulas do Curso em Vídeo](#aulas-do-curso-em-vídeo)
  - [Listas](#listas)
  - [Dicionários](#dicionários)
  - [Funções](#funções)
  - [Arquivos](#arquivos)
- [Programação orientada a objetos](#programação-orientada-a-objetos)
  - [A evolução dos métodos de programação](#a-evolução-dos-métodos-de-programação)
  - [Vantagens da POO](#vantagens-da-poo)
  - [Classes e objetos](#classes-e-objetos)
  - [Encapsulamento e modificadores de acesso](#encapsulamento-e-modificadores-de-acesso)
  - [Herança e polimorfismo](#herança-e-polimorfismo)
- [Bibliotecas](#bibliotecas)
  - [tkinter](#tkinter)
  - [pandas](#pandas)
  - [win32com](#win32com)
  - [MetaTrader5](#metatrader5)
  - [re: expressões regulares](#re-expressões-regulares)

## Conteúdo do repositório

Cada pasta é independente: os scripts de uma não usam os de outra.

| Pasta | Conteúdo |
| --- | --- |
| [GNSS](https://github.com/marcospontoexe/Python/tree/main/GNSS/Veloc%C3%ADmetro) | Projeto: velocímetro assistido por satélite, feito com Raspberry Pi, Tkinter e NMEA. Veja [Projetos](#projetos). |
| [exercícios_curso em vídeo](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo) | Exercícios do Curso de Python 3 do Curso em Vídeo: [Mundo 1](https://www.youtube.com/watch?v=S9uPNppGsGo&list=PLHz_AreHm4dlKP6QQCekuIPky1CiwmdI6), [Mundo 2](https://www.youtube.com/watch?v=nJkVHusJp6E&list=PLHz_AreHm4dk_nZHmxxf_J0WRAqy5Czye) e [Mundo 3](https://www.youtube.com/watch?v=0LB3FSfjvao&list=PLHz_AreHm4dksnH2jVTIVNviIMBVYyFnH). |
| [POO](https://github.com/marcospontoexe/Python/tree/main/POO) | Exemplos do curso [Python POO: Programação Orientada a Objetos](https://www.youtube.com/watch?v=Mim6nnkdOto&list=PLHz_AreHm4dn_RXXoa3Ameh77f95Hgwv3), do Curso em Vídeo. |
| [tkinter](https://github.com/marcospontoexe/Python/tree/main/tkinter) | Um script para cada gerenciador de layout, widget ou evento da biblioteca tkinter. |
| [Pandas](https://github.com/marcospontoexe/Python/tree/main/Pandas) | Exercícios com pandas: criar, abrir, explorar, ordenar, filtrar e agrupar DataFrames. |
| [Pandas_BR](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR) | Notebooks Jupyter e bases de dados do curso gratuito de pandas do canal Zurubabel no YouTube, vindos do repositório [Zurubabel/Pandas_BR](https://github.com/Zurubabel/Pandas_BR). Veja [Curso de Pandas do Zurubabel](#curso-de-pandas-do-zurubabel). |
| [Pandas e e-mail](https://github.com/marcospontoexe/Python/tree/main/Pandas%20e%20e-mail) | Relatório de faturamento por loja, calculado com pandas e enviado por e-mail pelo Outlook. Veja [Projetos](#projetos). |
| [MT5](https://github.com/marcospontoexe/Python/tree/main/MT5) | Exemplos do curso [Python e MetaTrader5 - MQL5](https://www.youtube.com/watch?v=RRj2wqtf-tY&list=PLNJN8eyDzxuMmVeyllbZYC1SJBkRHXq0c): ativos, ticks, candles e preços em tempo real. |

## Projetos

### Velocímetro assistido por GNSS

Velocímetro portátil que mede e registra a velocidade de um veículo por satélite (GPS, GLONASS, Galileo e outras constelações). Ele serve de referência na calibração de radares de velocidade. O equipamento é uma Raspberry Pi 4 com tela touchscreen de 7", antena GNSS u-blox, botões físicos e bateria. O software em Python lê pela porta serial as sentenças NMEA `$GNVTG` (velocidade) e `$GNRMC` (data e hora UTC), mostra a velocidade numa interface Tkinter e pinta o visor de verde quando ela está a até 1 km/h da velocidade de calibração escolhida. No teste de campo, nas duas passagens por um radar calibrado, a velocidade medida ficou a +1,75 km/h e a −1,24 km/h da registrada pelo radar; o README do projeto mostra a origem desses números.

Tecnologias: Python, Tkinter, threading, pyserial, pytz, RPi.GPIO, NMEA 0183, UBX, Raspberry Pi e systemd.

![Tela principal do velocímetro](https://github.com/marcospontoexe/Python/blob/main/GNSS/Veloc%C3%ADmetro/imagens/relatorio/fig06-tela-principal.png)

- [README do projeto](https://github.com/marcospontoexe/Python/tree/main/GNSS/Veloc%C3%ADmetro): como funciona, resultados e como executar.
- [Relatório do projeto](https://github.com/marcospontoexe/Python/blob/main/GNSS/Veloc%C3%ADmetro/relatorio.md): manual de uso, hardware, software, diagrama de montagem, testes de campo e melhorias futuras.

### Relatório de vendas por e-mail

O [script](https://github.com/marcospontoexe/Python/blob/main/Pandas%20e%20e-mail/main.py) lê a planilha `Vendas.xlsx` com pandas, calcula três números para cada loja e envia as tabelas por e-mail pelo Microsoft Outlook. Os números são:

- faturamento: a soma da coluna `Valor Final` das vendas da loja;
- quantidade vendida: a soma da coluna `Quantidade`;
- ticket médio: faturamento ÷ quantidade vendida.

```mermaid
flowchart LR
    A[Vendas.xlsx] --> B[Agrupa as vendas por loja]
    B --> C[Faturamento e quantidade]
    C --> D[Ticket médio]
    C --> E[Tabelas em HTML]
    D --> E
    E --> F[E-mail pelo Outlook]
```

O fluxo vai da esquerda para a direita. O pandas agrupa as linhas da planilha pela coluna `ID Loja` com `groupby()`, e as três tabelas resultantes viram o corpo do e-mail em HTML, com os valores em reais. O envio usa o pacote pywin32, explicado em [win32com](#win32com).

Para rodar, você precisa de Windows com o Outlook instalado e configurado. **Antes de executar, troque o endereço de `mail.To` no [main.py](https://github.com/marcospontoexe/Python/blob/main/Pandas%20e%20e-mail/main.py)**, porque o script envia um e-mail de verdade para o endereço que estiver lá. Depois, a partir da raiz do repositório:

```powershell
pip install pandas openpyxl pywin32
cd "Pandas e e-mail"
python main.py
```

Se tudo der certo, o terminal mostra `planilha importada com sucesso` e, no fim, `e-mail enviado com sucesso`.

## Como executar os exemplos

Os exemplos são scripts soltos: não há pacote para instalar nem `requirements.txt`. Você precisa do Python 3 e dos pacotes de cada pasta, listados na tabela abaixo. Rode cada script de dentro da pasta dele, porque muitos abrem arquivos ou importam módulos vizinhos pelo nome, sem o caminho completo. Por exemplo, no PowerShell, a partir da raiz do repositório:

```powershell
cd POO
python main.py
```

A saída esperada é:

```text
Hello, my name is  ObiWan
Hello, my name is  Anakin
```

| Pasta | O que instalar | Observações |
| --- | --- | --- |
| exercícios_curso em vídeo | `pytz`, só para a aula 03-bilioteca | A maioria dos exercícios pede dados pelo teclado com `input()`. |
| POO | Nada | Os scripts só imprimem resultados no terminal. |
| tkinter | Nada no Windows, porque o tkinter vem com o instalador do Python. No Linux, pode ser preciso instalar o pacote `python3-tk` do sistema | Cada script abre uma janela. |
| Pandas | `pandas` e `openpyxl` (para arquivos `.xlsx`) | Veja a nota sobre o NumPy 2 em [Exercícios com pandas](#exercícios-com-pandas). |
| Pandas_BR | `pandas` e um programa que abra notebooks, como o VS Code ou o Jupyter | Veja [Curso de Pandas do Zurubabel](#curso-de-pandas-do-zurubabel). |
| Pandas e e-mail | `pandas`, `openpyxl` e `pywin32` | Precisa do Outlook e envia um e-mail de verdade. |
| MT5 | `MetaTrader5` e `pandas`; também `cufflinks` para a aula 08 e `matplotlib` para o exemplo 02 da pasta numerofobia | Só funciona no Windows, com o MetaTrader 5 instalado e uma conta conectada. |
| GNSS | `pyserial` e `pytz`, além do `RPi.GPIO` na Raspberry Pi | Precisa de um receptor GNSS. Veja o [README do projeto](https://github.com/marcospontoexe/Python/tree/main/GNSS/Veloc%C3%ADmetro). |

## Sintaxe básica

Os exemplos desta parte são do Curso de Python 3 do Curso em Vídeo ([Mundo 1](https://www.youtube.com/watch?v=S9uPNppGsGo&list=PLHz_AreHm4dlKP6QQCekuIPky1CiwmdI6), [Mundo 2](https://www.youtube.com/watch?v=nJkVHusJp6E&list=PLHz_AreHm4dk_nZHmxxf_J0WRAqy5Czye) e [Mundo 3](https://www.youtube.com/watch?v=0LB3FSfjvao&list=PLHz_AreHm4dksnH2jVTIVNviIMBVYyFnH)). Cada aula tem uma pasta em [exercícios_curso em vídeo](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo), com o script da aula e os exercícios.

![Tabela de operadores de atribuição: =, +=, -=, *=, /= e %=](https://github.com/marcospontoexe/Python/blob/main/imagens/operadores.png)

A imagem mostra os operadores de atribuição. Cada um faz a conta com o valor atual da variável e guarda o resultado nela mesma: `x += 3` é o mesmo que `x = x + 3`.

### Aulas do Curso em Vídeo

1. [Variáveis](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/01-vari%C3%A1veis): entrada de dados pelo teclado e saída pela tela, com variáveis `int`, `float` e `str`.
2. [Strings](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/02-string): manipulação de textos.
3. [Bibliotecas](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/03-bilioteca): uso de módulos como `math` e `datetime`, e conversão de data e hora UTC para o horário local com `pytz`.
4. [`if` e `elif`](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/04-if): blocos condicionais e operador ternário (`valor_1 if condição else valor_2`).
5. [Cores no terminal](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/05-cores): códigos ANSI, como `\033[1;35m`, que mudam a cor e o estilo do texto impresso.
6. [`for`](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/06-for): laço que percorre uma sequência, como `range(10)` ou uma lista.
7. [`while`](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/07-while): laço que se repete enquanto uma condição for verdadeira.
8. [Controle de fluxo](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/08-break): comandos que mudam o andamento de um laço.
   - `break` interrompe o laço na hora, e o programa segue na primeira linha depois dele.
   - `continue` pula o resto da volta atual e começa a próxima.
   - `pass` não faz nada. Serve para preencher um bloco que precisa existir mas ainda não tem código, como uma função em construção.
9. [Tuplas](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/09-tupla): sequências que não podem ser alteradas depois de criadas.
10. [Listas](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/10-lista): sequências que podem ser alteradas. Os métodos estão em [Listas](#listas).
11. [Dicionários](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/11-dicion%C3%A1rio): pares de chave e valor. Os métodos estão em [Dicionários](#dicionários).
12. [Funções](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/12-fun%C3%A7%C3%B5es): parâmetros, retorno e documentação, resumidos em [Funções](#funções).
13. [Modularização](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/13-modulariza%C3%A7%C3%A3o): divisão de um programa em módulos (arquivos `.py`) e pacotes (pastas de módulos). Em [02-pacote(biblioteca)](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/13-modulariza%C3%A7%C3%A3o/02-pacote%28biblioteca%29), o `main.py` importa o pacote local `biblioteca`, com os módulos `interface`, `arquivo` e `trat_erros`.
14. [Tratamento de erros](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/tratamento%20de%20erros): `try`, `except`, `else` e `finally`, para o programa não fechar quando algo dá errado, como uma divisão por zero.

### Listas

Os métodos são chamados a partir da lista, como `lista.append(5)`:

| Método | O que faz |
| --- | --- |
| `append(x)` | Adiciona `x` ao fim da lista. |
| `extend(outra)` | Adiciona ao fim todos os elementos de outra lista. |
| `insert(i, x)` | Insere `x` na posição `i`. |
| `remove(x)` | Remove a primeira ocorrência de `x`. |
| `pop(i)` | Remove e devolve o elemento da posição `i`. Sem o `i`, remove o último. |
| `clear()` | Remove todos os elementos. |
| `index(x)` | Devolve a posição da primeira ocorrência de `x`. |
| `count(x)` | Conta quantas vezes `x` aparece. |
| `sort()` | Ordena a própria lista em ordem crescente. Com `sort(reverse=True)`, em ordem decrescente. |
| `reverse()` | Inverte a ordem dos elementos. |
| `copy()` | Devolve uma cópia da lista. |

Outras operações comuns são funções do Python que recebem a lista, como `len(lista)`:

| Função | O que faz |
| --- | --- |
| `len(lista)` | Devolve a quantidade de elementos. |
| `min(lista)` e `max(lista)` | Devolvem o menor e o maior valor. |
| `sum(lista)` | Devolve a soma dos elementos. |
| `sorted(lista)` | Devolve uma lista nova em ordem crescente, sem mudar a original. Com `sorted(lista, reverse=True)`, em ordem decrescente. |

A diferença entre `sort()` e `sorted()` aparece neste exemplo:

```python
notas = [7, 3, 9]
ordenadas = sorted(notas)  # ordenadas é [3, 7, 9], e notas continua [7, 3, 9]
notas.sort()               # agora a própria notas é [3, 7, 9]
```

### Dicionários

| Método | O que faz |
| --- | --- |
| `get(chave)` | Devolve o valor da chave. Se a chave não existir, devolve `None` em vez de dar erro. |
| `keys()` | Devolve as chaves. |
| `values()` | Devolve os valores. |
| `items()` | Devolve os pares, cada um como uma tupla `(chave, valor)`. |
| `update(outro)` | Adiciona ou atualiza pares a partir de outro dicionário. |
| `pop(chave)` | Remove a chave e devolve o valor dela. |
| `popitem()` | Remove e devolve o último par inserido. |
| `setdefault(chave, valor)` | Devolve o valor da chave. Se ela não existir, insere a chave com `valor`. |
| `dict.fromkeys(chaves, valor)` | Cria um dicionário novo com as chaves dadas, todas com o mesmo valor. |
| `copy()` | Devolve uma cópia do dicionário. |
| `clear()` | Remove todos os pares. |

```python
pessoa = {"nome": "Ana", "idade": 30}
print(pessoa.get("cidade"))  # None
for chave, valor in pessoa.items():
    print(chave, valor)      # imprime "nome Ana" e depois "idade 30"
```

### Funções

Uma função é um bloco de código com nome, que recebe valores pelos parâmetros e pode devolver um resultado com `return`. Os exemplos estão em [12-funções](https://github.com/marcospontoexe/Python/tree/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/12-fun%C3%A7%C3%B5es).

- Parâmetros com valor padrão ficam no fim da lista. Com `def soma(a, b, c=0)`, quem chama pode passar só dois valores, e `c` vale 0.
- Um parâmetro com asterisco recebe quantos valores forem passados, empacotados numa tupla. Com `def contador(*num)`, a chamada `contador(1, 3, 6, 5)` deixa `num` igual a `(1, 3, 6, 5)`. Por convenção, esse parâmetro costuma se chamar `*args`.
- Uma função pode devolver vários valores separados por vírgula. A última versão de `soma` da aula, `def soma(*num)`, termina com `return num, soma`: devolve os valores recebidos e o total deles. Os dois chegam juntos numa tupla, e você lê cada um pelo índice (`res[0]`, `res[1]`) ou desempacota de uma vez: `valores, total = soma(2, 3, 5)`.
- Python não tem sobrecarga de funções: se duas funções tiverem o mesmo nome, a segunda substitui a primeira. É o que acontece no próprio script da aula, que define `soma` três vezes: cada chamada usa a versão definida por último antes dela. Para aceitar formas diferentes de chamada, use valores padrão ou `*args`.
- A documentação de uma função vai numa docstring, o texto entre aspas triplas logo abaixo do `def`, e o comando `help(funcao)` mostra esse texto. O formato está na PEP 257. As PEPs (Python Enhancement Proposals) são os documentos que definem as boas práticas da linguagem.

```python
def delta(a: int, b: int, c: int) -> int:
    """
    Calcula o delta usado para achar as raízes de um polinômio de segundo grau.

    :param a: Coeficiente do termo de segundo grau.
    :param b: Coeficiente do termo de primeiro grau.
    :param c: Termo independente.
    :return: O valor de delta, b² - 4ac.
    """
    return b*b - 4*a*c
```

As anotações `: int` e `-> int` indicam os tipos esperados dos parâmetros e do retorno. O Python não confere esses tipos ao rodar; eles servem para quem lê o código e para os editores.

Algumas dicas para escrever funções:

- Evite variáveis globais. Tudo o que a função precisa deve entrar pelos parâmetros, e tudo o que ela produz deve sair pelo `return`. Uma função que depende de estado global é mais difícil de entender e de testar.
- Cada função deve fazer uma coisa só. Funções pequenas são mais fáceis de ler, testar e reaproveitar.
- Escolha nomes que digam o que a função faz, mesmo que fiquem longos: `calcular_media` diz mais que `cm`.
- Se a função precisa de muitos parâmetros, agrupe os que andam juntos numa tupla ou num dicionário.
- Não altere variáveis globais nem os argumentos recebidos, a não ser que esse seja o objetivo da função.
- Comente as partes difíceis e documente o que a função faz, o que recebe e o que devolve.
- Se algum `return` da função devolve um valor, faça todos devolverem algo: escreva `return None` em vez de um `return` vazio, como recomenda a PEP 8.

### Arquivos

O comando `with` abre um arquivo e o fecha sozinho no fim do bloco, mesmo se acontecer um erro no meio. Por isso não é preciso chamar `close()`. O segundo argumento do `open()` é o modo: `"r"` lê, `"w"` cria o arquivo (ou apaga o que havia nele) e escreve, e `"a"` escreve no fim do que já existe.

Arquivo de texto:

```python
with open("dados.txt", "w", encoding="utf-8") as arquivo:
    arquivo.write("Counter-Strike é melhor do que Valorant.\n")
    arquivo.write("O correto é 'bolacha'.\n")

with open("dados.txt", "r", encoding="utf-8") as arquivo:
    linhas = arquivo.readlines()

print(linhas)  # ['Counter-Strike é melhor do que Valorant.\n', "O correto é 'bolacha'.\n"]
```

Há três formas de ler: `readline()` lê uma linha por vez, `read()` lê o arquivo inteiro numa única string e `readlines()` devolve uma lista com uma string por linha. O módulo [arquivo](https://github.com/marcospontoexe/Python/blob/main/exerc%C3%ADcios_curso%20em%20v%C3%ADdeo/13-modulariza%C3%A7%C3%A3o/02-pacote%28biblioteca%29/biblioteca/arquivo/__init__.py) do pacote `biblioteca` usa essas funções para cadastrar pessoas num arquivo de texto.

JSON é um formato de texto para guardar dados estruturados em pares de chave e valor. Ele tem dois tipos de estrutura:

- objetos, entre chaves `{}`: pares chave-valor separados por vírgulas, em que cada chave é uma string única. Em Python, viram dicionários;
- arrays, entre colchetes `[]`: listas ordenadas de valores, que podem ser strings, números, objetos ou outros arrays. Em Python, viram listas.

```python
import json

dados = {
    "nome": "João",
    "idade": 25,
    "cidade": "Curitiba",
    "frutas_favoritas": ["maçã", "banana", "laranja"],
}

# encoding="utf-8" grava corretamente letras como "ã" e "ç"
with open("pessoa.json", "w", encoding="utf-8") as arquivo:
    # ensure_ascii=False mantém os acentos, em vez de trocá-los por códigos como \u00e3
    # indent=4 deixa o arquivo legível, com 4 espaços de recuo
    json.dump(dados, arquivo, ensure_ascii=False, indent=4)

with open("pessoa.json", "r", encoding="utf-8") as arquivo:
    dados_lidos = json.load(arquivo)  # converte o JSON de volta para um dicionário

print(dados_lidos)
# {'nome': 'João', 'idade': 25, 'cidade': 'Curitiba', 'frutas_favoritas': ['maçã', 'banana', 'laranja']}
```

O módulo `pickle` grava e lê variáveis Python em arquivos binários, sem converter para texto. Ele guarda quase qualquer objeto: listas, tuplas, conjuntos, dicionários e objetos de classes criadas por você.

```python
import pickle

dados = [1, 2, 3, 4, 5]

with open("dados.pickle", "wb") as arquivo:  # "wb": escrita em modo binário
    pickle.dump(dados, arquivo)

with open("dados.pickle", "rb") as arquivo:  # "rb": leitura em modo binário
    variavel_lida = pickle.load(arquivo)

print(variavel_lida)  # [1, 2, 3, 4, 5]
```

Só abra arquivos pickle de fontes confiáveis: carregar um pickle pode executar código.

## Programação orientada a objetos

O material e os [exemplos desta parte](https://github.com/marcospontoexe/Python/tree/main/POO) são do curso [Python POO: Programação Orientada a Objetos](https://www.youtube.com/watch?v=Mim6nnkdOto&list=PLHz_AreHm4dn_RXXoa3Ameh77f95Hgwv3), do Curso em Vídeo. A programação orientada a objetos (POO) organiza o programa em objetos que imitam coisas do mundo real, cada um com as próprias características e ações.

### A evolução dos métodos de programação

Nos primeiros computadores, na década de 1940, a programação era feita em baixo nível: os engenheiros que construíam as máquinas escreviam as instruções em binário ou decimal, a chamada linguagem de máquina. Depois vieram as linguagens de alto nível, mais fáceis de ler, mas ainda com programação linear: os comandos rodavam um após o outro, sem rotinas internas.

No fim da década de 1960 surgiu a programação estruturada, que permitiu executar trechos do programa fora da ordem natural. Quando os sistemas cresceram, veio a programação modular, que divide o programa em partes menores e independentes, os módulos. Cada módulo tem uma responsabilidade definida e conversa com os outros por uma interface clara, o que facilita reaproveitar código, fazer manutenção e aumentar o sistema. A programação orientada a objetos nasceu a partir dessas ideias.

Alan Kay, considerado o pai da POO, era formado em biologia e matemática e se inspirou na forma como os seres vivos se organizam. Nas palavras dele:

> O computador ideal deve funcionar como um organismo vivo, isso é, cada célula se relaciona com outras a fim de alcançar um objetivo, mas cada uma funciona de forma autônoma. As células poderiam também reagrupar-se para resolver um outro problema ou desempenhar outras funções.

### Vantagens da POO

Segundo o curso, um software orientado a objetos é:

- confiável, porque as partes ficam isoladas e mudar uma não afeta as outras;
- oportuno, porque, com o sistema dividido em partes, várias delas podem ser desenvolvidas ao mesmo tempo;
- manutenível, já que uma correção num objeto vale para todas as partes que o usam;
- extensível: o software pode crescer sem ser reescrito;
- reutilizável, pois um objeto criado para um sistema pode ser usado em outro;
- natural de entender, porque você pensa no que cada parte faz, e não nos detalhes de implementação.

### Classes e objetos

Um objeto é uma coisa, concreta ou abstrata, descrita por três aspectos. Um carro, por exemplo, tem:

- características, chamadas de atributos, como a cor e o modelo;
- comportamentos, chamados de métodos, como acelerar e frear;
- um estado atual, que é o valor dos atributos num dado momento, como ligado ou desligado.

A classe é o molde que define quais atributos e métodos um objeto terá. Criar um objeto a partir de uma classe se chama instanciar. Antes de ser instanciado, o objeto não existe e, por isso, não tem estado.

Em Python:

- Todo método recebe como primeiro parâmetro o `self`, que é o próprio objeto que chamou o método. É por ele que o método acessa os atributos daquele objeto.
- Os atributos são criados com o prefixo `self.`, como em `self.jedi_name = name`. Eles ficam guardados no objeto e podem ser usados por qualquer método da classe, sem a bagunça das variáveis globais.
- O construtor é o método `__init__`, chamado automaticamente quando o objeto é instanciado. Ele define os atributos iniciais, para o objeto já nascer num estado válido. Se a classe não tiver um `__init__`, o Python usa um construtor padrão, sem parâmetros. Uma classe tem um único construtor, mas ele pode ter parâmetros com valor padrão.
- Em linguagens como Java, o estado costuma ser lido e alterado por métodos getter (que leem um atributo) e setter (que o alteram). Em Python isso é menos comum: em geral se acessa o atributo diretamente.

A classe `Jedi`, de [Classe.py](https://github.com/marcospontoexe/Python/blob/main/POO/Classe.py), junta essas peças:

```python
class Jedi:
    def __init__(self, name):  # construtor
        self.jedi_name = name  # atributo

    def say_hi(self):  # método
        print('Hello, my name is ', self.jedi_name)
```

O [main.py](https://github.com/marcospontoexe/Python/blob/main/POO/main.py) importa essa classe e cria dois objetos, `Jedi('ObiWan')` e `Jedi('Anakin')`. A saída está em [Como executar os exemplos](#como-executar-os-exemplos).

### Encapsulamento e modificadores de acesso

Encapsular é esconder os dados internos de um objeto, para que só os métodos dele possam alterá-los. Em linguagens como Java, palavras como `public`, `private` e `protected` controlam quem acessa cada atributo e método. Python não tem essas palavras, mas tem duas convenções:

- Um sublinhado no início do nome, como `_saldo`, avisa que o atributo é de uso interno. O Python não impede o acesso; é só um aviso para quem lê o código.
- Dois sublinhados no início, como `__saldo`, tornam o atributo privado: o Python troca o nome dele internamente, e o acesso direto de fora da classe (`objeto.__saldo`) dá erro. O mesmo vale para métodos, como `__imprimir()`.

Com atributos privados, quem está fora da classe só mexe no estado pelos métodos públicos. A classe [Televisao](https://github.com/marcospontoexe/Python/blob/main/POO/Televisao.py) faz isso: o canal e o volume são privados (`__canal` e `__volume`) e só mudam por `trocar_canal()`, `aumentar_volume()` e `diminuir_volume()`. Esses métodos aplicam as regras da TV: o volume fica entre 0 e 10, o canal entre 1 e 15, e um canal inválido volta para o 1. Ao rodar `python Televisao.py`, a tentativa de ir para o canal 20 cai nessa regra e imprime:

```text
Televisão
Volume: 2 - Canal: 1
```

### Herança e polimorfismo

Herança é quando uma classe, a filha, recebe os atributos e métodos de outra, a mãe. Em Python, a classe mãe vai entre parênteses: `class Circulo(Forma)`. A filha não precisa reescrever os métodos da mãe; o que ela não reescreve, herda como está. Polimorfismo é quando cada classe filha reescreve um método da mãe com o próprio comportamento, mantendo o mesmo nome.

```mermaid
classDiagram
    Forma <|-- Circulo
    Forma <|-- Retangulo
    class Forma {
        +calcular_area()
        +calcular_perimetro()
    }
    class Circulo {
        +raio
        +calcular_area()
        +calcular_perimetro()
        +redimensionar_raio(novo_raio)
    }
    class Retangulo {
        +base
        +altura
        +calcular_area()
        +calcular_perimetro()
        +redimensionar_base(nova_base)
        +redimensionar_altura(nova_altura)
    }
```

O diagrama mostra as classes de [Polimorfismo.py](https://github.com/marcospontoexe/Python/blob/main/POO/Polimorfismo.py). Cada caixa é uma classe, com os atributos em cima e os métodos embaixo, e a seta com triângulo sai da classe filha e aponta para a mãe.

Em [Heranca.py](https://github.com/marcospontoexe/Python/blob/main/POO/Heranca.py), as mesmas classes existem, mas `Circulo` reescreve só o `calcular_perimetro()` e `Retangulo` não reescreve nenhum dos dois. As chamadas que não foram reescritas usam o método da mãe, que só devolve um aviso:

```python
circulo1 = Circulo(3)
retangulo1 = Retangulo(10, 2)

print(circulo1.calcular_area())         # Ainda não tenho uma lógica implementada para calcular esta área.
print(circulo1.calcular_perimetro())    # 18.84955592153876
print(retangulo1.calcular_perimetro())  # Ainda não tenho uma lógica implementada para calcular este perímetro.
```

Em [Polimorfismo.py](https://github.com/marcospontoexe/Python/blob/main/POO/Polimorfismo.py), as duas filhas reescrevem os dois métodos, e cada uma calcula do seu jeito:

```python
print(circulo1.calcular_area())         # 28.274333882308138 (π × 3²)
print(circulo1.calcular_perimetro())    # 18.84955592153876 (2 × π × 3)
print(retangulo1.calcular_area())       # 20 (10 × 2)
print(retangulo1.calcular_perimetro())  # 24 (2 × (10 + 2))
```

## Bibliotecas

### tkinter

O tkinter é a biblioteca padrão do Python para criar interfaces gráficas, com janelas, botões e caixas de texto. Ela usa o kit gráfico Tcl/Tk e funciona no Windows, no macOS e na maioria dos sistemas Unix. Os exemplos estão na pasta [tkinter](https://github.com/marcospontoexe/Python/tree/main/tkinter), e cada script abre a própria janela.

#### Gerenciadores de layout

Um gerenciador de layout decide onde cada widget (botão, rótulo, caixa de texto e outros elementos da tela) fica dentro de um container, como uma janela ou um frame. Use um só gerenciador por container. Se você misturar `pack` e `grid` na mesma janela, o tkinter recusa e mostra o erro `TclError: cannot use geometry manager grid inside . which already has slaves managed by pack`. Um container pode ficar dentro de outro, e cada um pode ter o seu gerenciador.

- [place](https://github.com/marcospontoexe/Python/tree/main/tkinter/01-gerenciador%20de%20layout/01-place): posiciona cada widget por coordenadas (x, y), em pixels.
- [pack](https://github.com/marcospontoexe/Python/tree/main/tkinter/01-gerenciador%20de%20layout/02-Pack): empilha os widgets na vertical ou na horizontal, conforme o parâmetro `side` (`TOP`, `BOTTOM`, `LEFT` ou `RIGHT`). Os scripts mostram também os parâmetros `anchor`, `fill` e `expand`.
- [grid](https://github.com/marcospontoexe/Python/tree/main/tkinter/01-gerenciador%20de%20layout/03-grid): organiza os widgets em linhas e colunas, como uma planilha. Os scripts mostram também o alinhamento com `sticky` e a mesclagem de células com `rowspan` e `columnspan`.

#### Widgets

- [Menu](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/01-menu): barra de menus no topo da janela, com submenus.
- [Radiobutton](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/02-radio_button): botões de opção, dos quais só um fica marcado.
- [OptionMenu](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/03-option_menu): lista suspensa para escolher uma opção.
- [messagebox](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/04-message_box): caixas de diálogo com avisos ou com perguntas de sim e não.
- [Frame](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/05-frame): container para agrupar widgets.
- [LabelFrame](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/06-label%20frame): frame com um título na borda.
- [Image](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/07-image): mostra uma imagem na janela.
- [Checkbutton](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/08-checkButton): caixas de seleção. Ao contrário do Radiobutton e do OptionMenu, permite marcar várias opções.
- [Entry](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/09-senha): caixa de texto de uma linha. O exemplo é um campo de senha, que mostra `*` no lugar do que é digitado.
- [Combobox](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/10-comboBox): lista suspensa em que o usuário escolhe uma opção ou digita outra.
- [Listbox](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/11-listBox): lista com todas as opções visíveis ao mesmo tempo. No exemplo, um botão acrescenta à lista o que o usuário digitou.
- [Spinbox](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/12-spinbox): campo com setas para escolher entre valores predefinidos.
- [Scale](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/13-scale): barra deslizante para escolher um número.
- [Notebook](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/14-notebook): abas, cada uma com o próprio conteúdo.
- [Progressbar](https://github.com/marcospontoexe/Python/tree/main/tkinter/02-WidGets/15-progressBar): barra de progresso.

#### Eventos

O método [`bind()`](https://github.com/marcospontoexe/Python/tree/main/tkinter/03-eventos/01-bind) liga uma função a um evento, como um clique do mouse ou uma tecla. No exemplo, `janela.bind("<Button-1>", botaoEsquerdo)` chama a função a cada clique com o botão esquerdo, e ela imprime as coordenadas do clique. O velocímetro do projeto GNSS usa `bind("<space>", ...)` para capturar a velocidade com a barra de espaço.

### pandas

O pandas é uma biblioteca para manipular e analisar dados em forma de tabela. A tabela do pandas se chama DataFrame, e cada coluna dela é uma Series:

- uma Series é uma sequência de valores com um índice, como uma coluna de planilha. Em geral, todos os valores de uma coluna são do mesmo tipo (`int`, `float`, `bool` ou texto);
- cada linha do DataFrame é chamada de registro ou amostra e pode misturar tipos, porque cada coluna tem o seu;
- os nomes das colunas também são chamados de features, atributos ou variáveis.

![Duas Series, Macas e Laranjas, que juntas formam um DataFrame de duas colunas](https://github.com/marcospontoexe/Python/blob/main/Pandas/Nova%20pasta/pandas-componentes-principais.png)

Na figura, as Series `Macas` e `Laranjas` se juntam num DataFrame. DataFrames e Series aceitam muitas das mesmas operações, como preencher valores nulos ou calcular a média.

O repositório tem dois conjuntos de material sobre pandas: os exercícios da pasta [Pandas](https://github.com/marcospontoexe/Python/tree/main/Pandas), em scripts Python, e o curso da pasta [Pandas_BR](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR), em notebooks Jupyter.

#### Exercícios com pandas

- [Criando DataFrames](https://github.com/marcospontoexe/Python/tree/main/Pandas/01-gerando%20arquivos): cria um DataFrame a partir de um dicionário e de Series, troca o índice, insere e apaga colunas e linhas com `insert()` e `drop()`, e salva o resultado em `.csv` e `.xlsx`.
- [Abrindo arquivos](https://github.com/marcospontoexe/Python/tree/main/Pandas/02-abrir_arquivos): abre `.xlsx` com `read_excel()`, escolhendo a página da planilha, e `.csv` com `read_csv()`, escolhendo codificação, separador, cabeçalho, colunas e número de linhas. `ExcelFile().sheet_names` lista as páginas de uma planilha.
- [Explorando o DataFrame](https://github.com/marcospontoexe/Python/tree/main/Pandas/03-explorando%20o%20arquivo): conta valores com `value_counts()` e `unique()`, acha células vazias com `isnull()`, seleciona linhas e colunas com `loc` (pelo nome) e `iloc` (pela posição), percorre as linhas com `iterrows()`, renomeia colunas com `rename()`, converte colunas com `to_datetime()` e `to_numeric()` e descarta linhas incompletas com `dropna()`. Alguns desses trechos estão comentados nos scripts.
- [Ordenando e criando colunas](https://github.com/marcospontoexe/Python/tree/main/Pandas/04-manipulando%20valores): ordena por uma ou mais colunas com `sort_values()` e cria uma coluna nova juntando nome e sobrenome.
- [Filtrando colunas](https://github.com/marcospontoexe/Python/tree/main/Pandas/05-filtrando%20valores): seleciona colunas com `filter()`, pela lista de nomes (`items`), por um trecho do nome (`like`) ou por expressão regular (`regex`).
- [Agrupando dados](https://github.com/marcospontoexe/Python/tree/main/Pandas/06-agrupamento): filtra as linhas de pessoas casadas, calcula a idade média delas e usa `groupby()` para calcular a idade média de cada combinação de estado civil e escolaridade.

Com o NumPy 2, a última conversão de [open_csv.py](https://github.com/marcospontoexe/Python/blob/main/Pandas/02-abrir_arquivos/csv/open_csv.py) falha com `TypeError: only 0-dimensional arrays can be converted to Python scalars`. Para corrigir, troque `int(dadosCSV.loc[[0], ["open"]].values)` por `int(dadosCSV.loc[0, "open"])`.

#### Curso de Pandas do Zurubabel

A pasta [Pandas_BR](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR) reúne os notebooks e as bases de dados do curso gratuito de pandas do canal Zurubabel no YouTube. O material é do autor do curso e veio do repositório [Zurubabel/Pandas_BR](https://github.com/Zurubabel/Pandas_BR). O [índice do curso](https://github.com/marcospontoexe/Python/blob/main/Pandas_BR/README.md) tem o link do vídeo e um resumo de cada aula.

Cada parte tem uma pasta por aula, com o notebook (`.ipynb`) e os arquivos de dados usados só naquela aula.

| Parte | Aulas | Conteúdo |
| --- | --- | --- |
| [Parte 1 - Introdução a estrutura de dados](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/Parte%201%20-%20Introdu%C3%A7%C3%A3o%20a%20estrutura%20de%20dados) | 1.1 a 1.12 | O que é o pandas; abrir arquivos CSV no Jupyter com `os` e `pathlib`; `Series` e `DataFrame`; renomear colunas com `rename` e `columns`; adicionar colunas com `assign` e `lambda`. |
| [Parte 2 - Indexação e Seleção](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/Parte%202%20-%20Indexa%C3%A7%C3%A3o%20e%20Sele%C3%A7%C3%A3o) | 2.1 a 2.4 | Índice e atributos, seletores `loc` e `iloc`, seleção booleana, `head` e `sample`. |
| [Parte 3 - Arquivos e Conexões](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/Parte%203%20-%20Arquivos%20e%20Conex%C3%B5es) | 3.1 a 3.3 | Caminhos relativos e absolutos com `os`, `pathlib` e `sys.path`; `read_csv`, `to_csv`, `read_excel` e `to_excel`. |
| [Parte 4 - Iniciando a Análise Exploratória de Dados](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/Parte%204%20-%20Iniciando%20a%20An%C3%A1lise%20Explorat%C3%B3ria%20de%20Dados) | 4.1 a 4.3 | Primeira análise da base, dicionário de dados, tipos de dados e consumo de memória. |
| [Parte 5 - Análise Exploratória de Dados](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/Parte%205%20-%20An%C3%A1lise%20Explorat%C3%B3ria%20de%20Dados) | 5.1 a 5.4 | Análise exploratória da base de aluguéis; correção da coluna `floor` e dos valores monetários com `applymap`. |
| [Parte 0 - Vídeos Antigos](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/Parte%200%20-%20V%C3%ADdeos%20Antigos) | 0.1 a 0.10 | Vídeos de 2019: `read_csv`, `read_excel`, leitura do SQL Server, seleção com `loc` e `iloc`, `sort_values`, `filter`, operadores lógicos, `isin` e `groupby`. |

As partes 1 a 5 usam a base de imóveis para alugar no Brasil, do Kaggle, que fica em [bases/alugueis](https://github.com/marcospontoexe/Python/tree/main/Pandas_BR/bases/alugueis). As aulas carregam o `houses_to_rent.csv`, com 6.080 imóveis. Nele, os valores em dinheiro vêm como texto (`R$1,234`) e a coluna `floor` tem `-` em vez de número; a parte 5 corrige essas colunas. O `houses_to_rent_v2.csv`, com 10.692 imóveis e o nome das cidades, já traz os valores em formato numérico.

Os notebooks foram escritos com Python 3.8 e pandas 1.x. A função `importar_base()`, de [funcoes_curso/funcoes.py](https://github.com/marcospontoexe/Python/blob/main/Pandas_BR/funcoes_curso/funcoes.py), abre os arquivos de `bases/alugueis` e só funciona no Windows, com o notebook rodando na pasta da própria aula. Com versões recentes das bibliotecas, algumas aulas precisam de ajustes:

- As aulas das partes 4 e 5 importam `importar_base` de uma pasta do computador do autor (`D:\videos\Pandas\arquivos\funcoes_curso`). Troque pela forma relativa usada nas aulas 1.10 a 1.12 e 2.4: `sys.path.append("../../")` e depois `from funcoes_curso.funcoes import importar_base`.
- `DataFrame.append` (aulas 1.10 e 1.11) foi removido no pandas 2: use `pd.concat`. `DataFrame.applymap` (aula 5.4) foi removido no pandas 3: use `DataFrame.map`. `np.object` (aula 4.1) não existe mais no NumPy: use `object`.
- `read_excel` e `to_excel` precisam do pacote `openpyxl`. A aula 0.3 precisa de um SQL Server e do pacote `pyodbc`.
- Alguns erros salvos nos notebooks fazem parte da aula: o `TypeError` da aula 1.10 é um desafio deixado para quem assiste, e os `ModuleNotFoundError` da aula 3.2 mostram como o `sys.path` funciona.

### win32com

O pacote pywin32 dá ao Python acesso a funções do Windows. O módulo `win32com`, que faz parte dele, usa a tecnologia COM (Component Object Model), a forma como o Windows deixa um programa controlar outro. Com ele, um script consegue abrir o Excel, o Word ou o Outlook e trabalhar neles como um usuário faria.

No [Relatório de vendas por e-mail](#relatório-de-vendas-por-e-mail), o `win32com` abre o Outlook, cria uma mensagem com `CreateItem(0)`, preenche o destinatário, o assunto e o corpo em HTML e envia com `Send()`.

### MetaTrader5

O pacote `MetaTrader5` conecta um script Python ao MetaTrader 5, uma plataforma de negociação na bolsa, para obter informações de ativos, ticks (cada mudança de preço registrada) e candles (o resumo de preços de um período: abertura, máxima, mínima e fechamento). Ele só funciona no Windows, com o MetaTrader 5 instalado e uma conta conectada. Os exemplos são do curso [Python e MetaTrader5 - MQL5](https://www.youtube.com/watch?v=RRj2wqtf-tY&list=PLNJN8eyDzxuMmVeyllbZYC1SJBkRHXq0c):

- [Conectando](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/01-conectando): inicia a conexão com `initialize()` e mostra as informações do terminal com `terminal_info()`.
- [Adquirindo preço](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/02-adquirindo%20pre%C3%A7o): coleta 50 ticks de um ativo a partir de uma data com `copy_ticks_from()` e os transforma em DataFrame.
- [Listando ativos](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/03-adquirindo%20ticks): lista o nome de todos os ativos disponíveis com `symbols_get()`.
- [Informações de um ativo](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/04-info%20de%20ticks): mostra as propriedades de um ativo com `symbol_info()`, também num DataFrame.
- [Coletando candles](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/05-coletando%20candle): coleta os últimos 100 candles de uma hora com `copy_rates_from()` e salva em `dados.csv`.
- [Preço em tempo real](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/06-preco_tempo_real): a cada 2 segundos, mostra o preço de abertura do candle mais recente.
- [Inserindo ativo no MT5](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/07-inserindo%20ativo%20no%20mt5): adiciona um ativo à janela de observação do mercado com `symbol_select()`.
- [Plotando gráfico](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/08-plotando%20grafico): gera um gráfico de candles com a biblioteca cufflinks, num script e num notebook Jupyter.
- [Lendo CSV](https://github.com/marcospontoexe/Python/tree/main/MT5/analista%20quant/09-lendo_csv): lê com pandas um histórico de candles salvo em CSV separado por tabulação (`WIN$_H1.csv`).

Na pasta [numerofobia](https://github.com/marcospontoexe/Python/tree/main/MT5/numerofobia) há mais dois exemplos, baseados [nesta playlist](https://www.youtube.com/watch?v=FqDE4OKdAm8&list=PLNmM068iM_p79qkUW7APi0hHj1iHvafhi&index=3): a contagem e a listagem dos ativos disponíveis e a coleta do preço de fechamento diário de um ativo.

Os scripts usam códigos de contratos futuros de mini índice que já venceram, como `WINJ23`. Para testar, troque pelo código do contrato em vigor.

### re: expressões regulares

O módulo `re`, que já vem com o Python, trabalha com expressões regulares (regex): padrões de texto usados para buscar, conferir, extrair, substituir e dividir trechos de uma string. Elas servem, por exemplo, para achar todos os CEPs de um texto ou os preços de uma lista de produtos. As expressões regulares nasceram como uma notação matemática para descrever conjuntos de textos e depois foram adotadas por linguagens como Perl, Python, PHP e JavaScript, e por muitos editores de texto.

Escreva os padrões como raw strings, com o prefixo `r`. Assim o Python não interpreta as barras invertidas, e o `\d` chega ao `re` do jeito que foi escrito:

```python
import re

re.search(r"\d+", "ano 2025")  # <re.Match object; span=(4, 8), match='2025'>
```

Para testar um padrão antes de usá-lo no código, o site [Pythex](https://pythex.org/) mostra na hora o que ele encontra.

#### Funções do módulo re

| Função | O que faz |
| --- | --- |
| `re.search(padrão, texto)` | Procura a primeira ocorrência em qualquer ponto do texto. |
| `re.match(padrão, texto)` | Confere se o padrão aparece logo no início do texto. |
| `re.findall(padrão, texto)` | Devolve uma lista com todas as ocorrências. |
| `re.sub(padrão, novo, texto)` | Troca todas as ocorrências por outro texto. |
| `re.split(padrão, texto)` | Divide o texto em cada ocorrência. |

`search` e `match` devolvem um objeto `Match` quando encontram o padrão e `None` quando não encontram. Por isso dá para usá-los direto num `if`:

```python
texto = "clássico é clássico e vice-versa"

if re.search(r"clássico", texto):
    print("Encontrou")
else:
    print("Não encontrou")
```

O objeto `Match` guarda o trecho encontrado e a posição dele no texto:

```python
match = re.search(r"clássico", texto)
print(match)                       # <re.Match object; span=(0, 8), match='clássico'>
print(match.group())               # clássico
print(match.start(), match.end())  # 0 8
```

Um exemplo de cada função:

```python
re.search(r"\d+", "Hoje é dia 01 de agosto")    # encontra '01'
re.match(r"\d+", "2025 é o ano")                 # encontra '2025'
re.match(r"teste", "Este é um teste de regex.")  # None: o texto não começa com "teste"
re.findall(r"\d+", "Dias: 01, 02, 03")           # ['01', '02', '03']
re.sub(r"\d+", "XX", "Dia 01 de agosto")         # 'Dia XX de agosto'
re.split(r",\s*", "maçã, banana, uva")           # ['maçã', 'banana', 'uva']
re.split(r"/", "10/05/1999")                     # ['10', '05', '1999']
```

#### Metacaracteres

Metacaracteres são caracteres com significado especial num padrão. Em vez de representar a si mesmos, eles representam uma regra, como "qualquer dígito" ou "repita uma ou mais vezes". A imagem resume os mais usados, e as tabelas abaixo os separam em quatro grupos.

![Tabela de referência de expressões regulares](https://github.com/marcospontoexe/Python/blob/main/imagens/regex-cheat-sheet.png)

Classes de caracteres definem quais caracteres podem aparecer numa posição:

| Metacaractere | Nome | O que faz | Exemplo |
| --- | --- | --- | --- |
| `.` | Ponto | Qualquer caractere, exceto a quebra de linha (`\n`). | `c.sa` encontra "casa", "cosa", "cisa" e "c#sa". |
| `[]` | Lista | Qualquer um dos caracteres entre os colchetes. | `gr[ae]y` encontra "gray" e "grey", mas não "groy". |
| `[^]` | Lista negada | Qualquer caractere que não esteja na lista. | `[^abc]` encontra "d", "x" e "5", mas não "a", "b" ou "c". |
| `\w` | Caractere de palavra | Uma letra (inclusive acentuada), um dígito ou `_`. | `\w\w\w` encontra "Rua", "123" e o "gat" de "gato", mas nada em "R$!". |
| `\d` | Dígito | Um dígito de 0 a 9. | `CEP: \d\d\d\d\d-\d\d\d` encontra "CEP: 12345-678". |
| `\s` | Espaço em branco | Espaço, tabulação (`\t`) ou quebra de linha (`\n`). | `Olá\sMundo` encontra "Olá Mundo". |

As versões em maiúscula invertem o sentido: `\W`, `\D` e `\S` aceitam tudo o que `\w`, `\d` e `\s` recusam. Dentro dos colchetes, o hífen marca uma faixa de caracteres:

```python
re.findall(r"[aeiou]", "Sentença para obter vogais.")
# ['e', 'e', 'a', 'a', 'a', 'o', 'e', 'o', 'a', 'i']

re.findall(r"[0-9]", "Hoje, dia 26/11/2019 o dólar alcançou o valor de R$ 4,20 perante o real.")
# ['2', '6', '1', '1', '2', '0', '1', '9', '4', '2', '0']

re.findall(r"[A-Z]", "AFV-5631")  # ['A', 'F', 'V']

# O ^ logo depois do [ nega a lista: aqui, tudo o que não for letra minúscula de a a z
re.findall(r"[^a-z]", "Lucas Oliveira\nMurilo Silva\nDiego Prudêncio\nRodrigo Rezende")
# ['L', ' ', 'O', '\n', 'M', ' ', 'S', '\n', 'D', ' ', 'P', 'ê', '\n', 'R', ' ', 'R']

# O ponto aceita qualquer caractere antes de "ato", inclusive o espaço
re.findall(r".ato", "O rato é amigo do pato que presenciou o ato no meio do mato.")
# ['rato', 'pato', ' ato', 'mato']

re.findall(r"\s", "Conseguimos pegar o que não é espaço?")  # [' ', ' ', ' ', ' ', ' ', ' ']
```

Quantificadores dizem quantas vezes o item anterior pode se repetir. Eles nunca aparecem sozinhos: sempre modificam o caractere, a classe ou o grupo que vem logo antes.

| Metacaractere | Nome | O que faz | Exemplo |
| --- | --- | --- | --- |
| `*` | Asterisco | Zero ou mais vezes. | `go*l` encontra "gl", "gol" e "goooool". |
| `+` | Mais | Uma ou mais vezes. | `go+l` encontra "gol" e "goooool", mas não "gl". |
| `?` | Interrogação | Zero ou uma vez, o que deixa o item opcional. | `honou?r` encontra "honor" e "honour". |
| `{n}` | Chaves | Exatamente n vezes. | `\d{3}` encontra "123" e "987", mas nada em "12". |
| `{n,}` | Chaves com mínimo | n vezes ou mais. | `\d{2,}` encontra "12", "123" e "1234", mas nada em "1". |
| `{n,m}` | Chaves com intervalo | De n a m vezes. | `\w{3,5}` encontra "gato" e "cinco", mas nada em "eu". |

Um padrão encontra trechos, e não precisa cobrir o texto inteiro: `\d{3}` dentro de "1234" encontra "123". Para exigir o texto inteiro, use as âncoras `^` e `$`, explicadas mais abaixo, ou a função `re.fullmatch()`.

```python
texto = "João tem 5 laranjas, enquanto Maria tem 25. Já Henrique possui 10000."

re.findall(r"[0-9]{2}", "João tem 5 laranjas, enquanto Maria tem 25.")  # ['25']
re.findall(r"[0-9]{1,5}", texto)  # ['5', '25', '10000']
re.findall(r"[0-9]{1,}", texto)   # ['5', '25', '10000']
re.findall(r"[0-9]+", texto)      # ['5', '25', '10000'], o mesmo que {1,}

# x* aceita nenhum, um ou vários "x" entre os nomes dos times
re.findall(r"[a-zA-Z]{1,} x* [a-zA-Z]{1,}", "Vasco x Palmeiras - Corinthians x Santos - Portuguesa xxx Guarani")
# ['Vasco x Palmeiras', 'Corinthians x Santos', 'Portuguesa xxx Guarani']

# 9 dígitos, um hífen opcional e mais 2 dígitos: o CPF com e sem hífen
re.findall(r"[0-9]{9}-?[0-9]{2}", "RG: 8122691-8 CPF: 064555874-90 / RG: 81623338 CPF: 06454357320 ")
# ['064555874-90', '06454357320']
```

Âncoras não correspondem a um caractere, e sim a uma posição no texto:

| Metacaractere | Nome | O que faz | Exemplo |
| --- | --- | --- | --- |
| `^` | Circunflexo | Início do texto. | `^Olá` encontra "Olá" em "Olá mundo", mas não em "Diga Olá mundo". |
| `$` | Cifrão | Fim do texto. | `mundo$` encontra "mundo" em "Olá mundo", mas não em "mundo cruel". |
| `\b` | Borda de palavra | A fronteira entre um caractere de palavra (`\w`) e um que não é (`\W`). | `\bato\b` encontra "ato" em "um ato de coragem", mas não em "gato" nem em "trator". Serve para achar palavras inteiras. |

Com a opção `re.MULTILINE`, `^` e `$` passam a valer também para o início e o fim de cada linha.

```python
re.findall(r"^clássico", "clássico é clássico e vice-versa")  # ['clássico']
re.findall(r"^clássico", "Este jogo é um clássico")           # []
re.findall(r"clássico$", "Este jogo é um clássico")           # ['clássico']
re.findall(r"clássico$", "clássico é clássico e vice-versa")  # []
```

Grupos, alternativas e escape montam padrões compostos:

| Metacaractere | Nome | O que faz | Exemplo |
| --- | --- | --- | --- |
| `()` | Parênteses | Agrupa parte do padrão, para aplicar um quantificador ao grupo todo, e captura o trecho encontrado. | `(ha)+` encontra "ha", "haha" e "hahaha". Sem os parênteses, `ha+` encontra "ha", "haa" e "haaa". |
| `\|` | Barra vertical | Funciona como "ou": aceita o padrão da esquerda ou o da direita. | `gato\|cachorro` encontra "gato" ou "cachorro". |
| `\` | Barra invertida | Escape: tira o significado especial do metacaractere seguinte. | `site\.com` encontra "site.com", mas não "siteXcom". |

```python
re.findall(r"(Lucas|Rodrigo)", "Lucas Oliveira\nMurilo Silva\nDiego Prudêncio\nRodrigo Rezende")
# ['Lucas', 'Rodrigo']
```

#### Exemplo: extrair e-mails de um texto

Um primeiro padrão para e-mails pega as letras antes e depois do `@`:

```python
texto = "Lucas Oliveira: lucas.oliveira@pucpr.br \n maria-silva@gmail.com \n jobs@apple.com "
re.findall(r"[a-z]+@[a-z]+", texto)  # ['oliveira@pucpr', 'silva@gmail', 'jobs@apple']
```

Ele corta os endereços no ponto e no hífen, porque `[a-z]` só aceita letras. Acrescentar esses dois caracteres à lista resolve: dentro dos colchetes, o ponto vale como caractere comum, e o hífen logo depois de uma faixa também.

```python
re.findall(r"[a-z-.]+@[a-z-.]+", texto)  # ['lucas.oliveira@pucpr.br', 'maria-silva@gmail.com', 'jobs@apple.com']
```

Com parênteses, cada parte do padrão vira um grupo, e o `findall` devolve uma tupla por e-mail, com o usuário e o servidor separados:

```python
re.findall(r"([a-z-.]+)@([a-z-.]+)", texto)
# [('lucas.oliveira', 'pucpr.br'), ('maria-silva', 'gmail.com'), ('jobs', 'apple.com')]
```

Para esconder os e-mails por questão de privacidade, troque cada um por um aviso:

```python
re.sub(r"[a-z-.]+@[a-z-.]+", "-CONFIDENCIAL-", texto)
# 'Lucas Oliveira: -CONFIDENCIAL- \n -CONFIDENCIAL- \n -CONFIDENCIAL- '
```

Os grupos também servem nas substituições. No texto novo, `\1` é o que o primeiro grupo encontrou (o usuário) e `\2`, o que o segundo encontrou (o servidor). Para trocar só o servidor e manter o usuário:

```python
re.sub(r"([a-z-.]+)@([a-z-.]+)", r"\1@regex.com", texto)
# 'Lucas Oliveira: lucas.oliveira@regex.com \n maria-silva@regex.com \n jobs@regex.com '
```

#### Caractere de escape

Para procurar um caractere que já é um metacaractere, como o ponto final ou o ponto de interrogação, coloque uma barra invertida antes dele. Por exemplo, para separar as perguntas de um texto:

```python
texto = """Este é um texto de exemplo.
Mas será que ele é confiável?
Além dos questionamentos acima há outras questões a serem levantadas.
Você está gostando de aprender expressões regulares?
PLN é uma área de seu interesse?"""

re.findall(r".+", texto)  # cada linha do texto, porque o ponto não aceita a quebra de linha
# ['Este é um texto de exemplo.',
#  'Mas será que ele é confiável?',
#  'Além dos questionamentos acima há outras questões a serem levantadas.',
#  'Você está gostando de aprender expressões regulares?',
#  'PLN é uma área de seu interesse?']
```

Sem a barra, o `?` seria lido como quantificador. Com `\?`, ele vale como o caractere comum, e só as linhas que terminam em interrogação entram no resultado:

```python
re.findall(r".+\?", texto)
# ['Mas será que ele é confiável?',
#  'Você está gostando de aprender expressões regulares?',
#  'PLN é uma área de seu interesse?']
```
