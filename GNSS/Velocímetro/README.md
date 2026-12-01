# Velocímetro assistido por GNSS

Velocímetro portátil que mede a velocidade de um veículo por satélite (GPS, GLONASS, Galileo e outras constelações) e guarda cada medida com data e hora. Ele serve de referência na calibração de radares de velocidade: o operador escolhe a velocidade do teste, passa pelo radar e captura a velocidade que o velocímetro está medindo naquele instante. Este README mostra o que o projeto faz, como o software funciona por dentro e como executá-lo. O manual de uso, a montagem e os testes de campo completos estão no [relatório do projeto](relatorio.md).

![Tela principal do aplicativo: barra da velocidade de calibração, visor de velocidade em verde, histórico de capturas e botões](imagens/relatorio/fig06-tela-principal.png)

![Equipamento montado, com a tela touchscreen e os botões físicos de captura e limpeza](imagens/relatorio/fig07-botoes-fisicos.png)

## Índice

1. [Visão geral](#visão-geral)
2. [Como funciona](#como-funciona)
3. [Tecnologias](#tecnologias)
4. [Resultados do teste de campo](#resultados-do-teste-de-campo)
5. [Componentes](#componentes)
6. [Versões do código](#versões-do-código)
7. [Como executar](#como-executar)
8. [Como verificar se deu certo](#como-verificar-se-deu-certo)
9. [Erros comuns](#erros-comuns)
10. [Arquivos](#arquivos)
11. [Melhorias futuras](#melhorias-futuras)

## Visão geral

O equipamento é uma Raspberry Pi 4 com tela touchscreen de 7", antena GNSS USB, dois botões físicos e bateria, montados numa caixa de ABS. O software foi escrito em Python, com interface gráfica em Tkinter. Os pontos principais:

- O programa lê, pela porta serial, as sentenças NMEA 0183, o formato de texto que os receptores GNSS usam para enviar dados. A `$GNVTG` traz a velocidade já em km/h, no campo 7. A `$GNRMC` também traz a velocidade, mas em nós; dela o programa usa só a data e a hora UTC, que converte para o fuso horário escolhido.
- Ao iniciar, ele configura o receptor u-blox pelo protocolo binário UBX: o comando `CFG-RATE` faz a antena calcular a posição 10 vezes por segundo (10 Hz).
- O visor fica verde quando a velocidade medida está a até 1 km/h da velocidade de calibração e vermelho fora dessa faixa. Assim o operador sabe a hora certa de capturar.
- Cada captura vai para o arquivo `log.txt`. Toda vez que o programa inicia, ele grava nesse arquivo um cabeçalho com a data e a hora.
- Na Raspberry Pi, os dois botões físicos ficam ligados aos pinos GPIO, cada um com um resistor de pull-down: o pino fica em 0 V com o botão solto e vai a 3,3 V enquanto ele está apertado. O botão de captura gera uma interrupção na borda de descida do pino BCM 27, ou seja, na volta de 3,3 V para 0 V. Por isso a velocidade é gravada quando o botão é solto, e não quando é apertado: o operador deve soltá-lo no instante em que quer registrar. Depois de cada captura, novos acionamentos são ignorados por 500 ms (debounce).
- O botão de limpar a tela é lido por polling no pino BCM 22 e também age ao ser solto: o programa espera o pino voltar a 0 V e só então limpa o histórico.
- A interface Tkinter roda na thread principal e a leitura serial numa thread separada, para a tela não travar enquanto o programa espera dados da antena.
- Um serviço `systemd` abre o aplicativo sozinho quando a Raspberry Pi liga.

## Como funciona

O fluxograma mostra o caminho dos dados desde a abertura do programa até a gravação de uma captura.

```mermaid
flowchart TD
    A["Tela de ajustes (Com.py)"] --> B[Abre a porta serial a 115200 baud]
    B --> C[Abre a tela principal e inicia a thread de leitura]
    C --> D["Envia CFG-RATE (10 Hz)"]
    D --> E[Descarta 99 linhas do cold start]
    E --> F[Lê uma sentença NMEA]
    F --> G{Qual sentença?}
    G -- "$GNVTG" --> H[Mostra a velocidade em verde ou vermelho]
    G -- "$GNRMC válida" --> I[Converte a hora UTC para o fuso local]
    G -- outra --> F
    H --> F
    I --> F
    J[Botão de captura] --> K[Grava hora e velocidade no log.txt]
    H -. velocidade atual .-> K
    I -. hora atual .-> K
```

Leia de cima para baixo. As três primeiras caixas rodam uma vez, na abertura do programa. A partir de "Envia CFG-RATE", tudo acontece na thread de leitura, que fica presa num laço entre "Lê uma sentença NMEA" e as duas atualizações da tela. O botão de captura funciona à parte e grava os últimos valores que essa thread guardou, como indicam as setas pontilhadas.

Em detalhe, cada etapa faz o seguinte:

1. Tela de ajustes ([Com.py](Com.py)). Ao ser importado, este módulo abre uma janela para escolher a porta COM da antena e o fuso horário (de UTC-12 a UTC+12; o padrão é UTC-3). Quando a janela é fechada, ele abre a porta serial a 115200 baud. Nada da tela principal roda antes disso.
2. Tela principal ([Velocidade.py](Velocidade.py)). É uma janela fixa de 800x480 pixels, o tamanho da tela touchscreen. Os botões e o visor ficam posicionados por coordenadas sobre a imagem de fundo [imagens/main.png](imagens/main.png). A barra de calibração, um controle deslizante, escolhe a velocidade de calibração, de 10 a 120 km/h em passos de 10 (começa em 80).
3. Thread de leitura (função `read_serial`). Ela envia os comandos UBX da taxa de 10 Hz e descarta as primeiras 99 linhas, que chegam enquanto o receptor ainda está no *cold start* (a partida sem dados de satélite guardados). Enquanto isso, a barra de progresso avança. Depois, entra num laço que separa cada sentença NMEA pelas vírgulas:
   - na `$GNVTG`, o campo 7 é a velocidade em km/h. Se o campo vier vazio, o visor mostra "Sem sinal";
   - na `$GNRMC` com status `A` (posição válida), os campos 9 e 1 trazem a data e a hora UTC, convertidas para o fuso local com a biblioteca `pytz`. Na primeira `$GNRMC` válida, o programa grava o cabeçalho `Início do teste - <data> - <hora>` no `log.txt`.
4. Captura. O botão "capturar velocidade" (o físico na Raspberry Pi ou o da tela) grava uma linha `HORA --- VELOCIDADE` no `log.txt` e no histórico da tela. Na versão para computador, a barra de espaço faz o papel do botão físico. O botão de limpar esvazia só o histórico da tela, o botão de registros abre o `log.txt`, e o menu "APAGAR REGISTROS" zera o arquivo.

As ligações físicas entre bateria, chave, Raspberry Pi, tela e antena estão no diagrama de montagem abaixo, que vem do relatório.

![Diagrama de conexões entre bateria, chave, Raspberry Pi, tela, antena e conectores USB](imagens/relatorio/fig14-diagrama.png)

## Tecnologias

| Área | Itens |
| --- | --- |
| Linguagem e bibliotecas | Python 3.9, `tkinter`, `threading`, `pyserial`, `pytz`, `RPi.GPIO` |
| Protocolos | NMEA 0183 (`$GNVTG`, `$GNRMC`), UBX (u-blox) |
| Hardware | Raspberry Pi 4B, tela touchscreen 7" 800x480 (Adafruit 2407), antena GNSS Navilock NL-8004U (u-blox), power bank 5000 mAh, push buttons de inox com resistor de pull-down de 10 kΩ |
| Sistema | Raspbian com `systemd` |

## Resultados do teste de campo

Em 19/04/2023, um veículo com o velocímetro passou duas vezes por um ponto de teste com um radar já calibrado. A tabela compara a velocidade que o radar registrou em cada passagem com a que o velocímetro gravou no `log.txt` no mesmo horário.

| Horário | Radar calibrado | Velocímetro GNSS | Diferença |
| --- | --- | --- | --- |
| 14:53:31 | 34 km/h | 35,752 km/h | +1,75 km/h |
| 14:55:35 | 49 km/h | 47,758 km/h | −1,24 km/h |

Fonte: registros do radar e `log.txt` do velocímetro, nas figuras 16 e 17 da [seção 5 do relatório](relatorio.md#5-teste-de-campo) — Diferença = velocímetro GNSS − radar (por exemplo, 35,752 − 34 = +1,752, arredondado para +1,75 km/h).

Nas duas passagens, a diferença ficou abaixo de 2 km/h. Com só duas medidas, o teste mostra a ordem de grandeza do erro, e não uma precisão estatística.

## Componentes

Raspberry Pi 4 B (4 GB), tela touchscreen 7" Adafruit 2407, antena GNSS Navilock NL-8004U, power bank 5000 mAh, push buttons, chave seletora, extensor USB, cabo USB tipo C, cartão de memória e caixa Patola BP-225 (110x175x255 mm). A planilha [Lista de componentes.xlsx](Lista%20de%20componentes.xlsx) tem a quantidade, o link de compra e o preço da maioria dos itens.

## Versões do código

O projeto tem duas versões do aplicativo, cada uma com o próprio `Com.py`, imagens e `log.txt`.

| Versão | Onde roda | Diferenças |
| --- | --- | --- |
| [Versão para Raspbian/](Versão%20para%20Raspbian/) | Raspberry Pi (versão embarcada) | Lê os botões físicos pelos GPIOs com `RPi.GPIO` e tem a interface em espanhol. A janela tem 800x442 pixels. Usa os fundos da própria pasta [imagens/](Versão%20para%20Raspbian/imagens/); as subpastas `backup` guardam layouts anteriores, um deles em português e outro com campos de latitude e longitude. |
| [Velocidade.py](Velocidade.py) | Computador com Windows | Interface em português e sem GPIO: a barra de espaço faz o papel do botão físico de captura (veja [Intruções.txt](Intruções.txt)). |

## Como executar

Pré-requisitos:

- Python 3 com Tkinter. O projeto foi desenvolvido com Python 3.9.
- Os pacotes `pyserial` e `pytz`, e também o `RPi.GPIO` na Raspberry Pi.
- Um receptor GNSS u-blox ligado a uma porta USB ou serial **antes** de abrir o programa. Pelo relatório, qualquer antena que envie as sentenças `$GNVTG` e `$GNRMC` funciona, mas o comando de 10 Hz é do protocolo da u-blox.

Rode o programa sempre de dentro da pasta do script, porque ele abre as imagens e o `log.txt` por caminho relativo.

No computador, a partir da raiz do repositório:

```powershell
pip install pyserial pytz
cd "GNSS\Velocímetro"
python Velocidade.py
```

1. Abre a janela "AJUSTES". Escolha a porta COM da antena e o fuso horário, e clique em "Fechar".
2. Abre a janela "GPS SPEED", com o visor em "CARREGANDO..." e a barra de progresso no topo.
3. Quando a barra some, o visor passa a mostrar a velocidade. Deixe a janela em primeiro plano e aperte a barra de espaço para capturar.

Na Raspberry Pi:

```bash
pip3 install pyserial pytz RPi.GPIO
cd "GNSS/Velocímetro/Versão para Raspbian"
python3 Velo.V1.8.py
```

As telas são as mesmas da versão para computador, com os textos em espanhol: o botão da tela de ajustes é "Cerrar", e o visor começa em "CARGANDO...". A captura é feita pelo botão da tela ou pelo botão físico, que grava a velocidade no momento em que é solto.

No Raspberry Pi OS a partir da versão Bookworm, o `pip3` recusa instalar pacotes fora de um ambiente virtual. Nesse caso, instale as mesmas bibliotecas pelo `apt`:

```bash
sudo apt install python3-serial python3-tz python3-rpi.gpio
```

Para o aplicativo abrir sozinho quando a Raspberry Pi liga, crie o serviço `systemd` descrito na [seção 3.2 do relatório](relatorio.md#32-software).

## Como verificar se deu certo

- O visor mostra um número em km/h e muda de cor quando você mexe na barra de calibração.
- Depois de uma captura, aparece uma linha como `10:26:58 --- 0.042 km/h` no histórico da tela e no fim do `log.txt`. O [log.txt](log.txt) desta pasta tem capturas reais nesse formato.
- O `log.txt` ganha uma linha `Início do teste - <data> - <hora>` a cada vez que o programa inicia e recebe a primeira `$GNRMC` válida.

## Erros comuns

| O que aparece | Causa | Solução |
| --- | --- | --- |
| `IndexError: list index out of range` em `Com.py`, logo ao abrir | Nenhuma porta serial foi encontrada, porque o receptor não estava ligado | Ligue o receptor e abra o programa de novo |
| O programa fecha com erro logo depois dos ajustes, ou a barra de progresso não anda | Foi escolhida a porta COM errada: ela não abre ou não recebe dados da antena | Feche o aplicativo, abra de novo e escolha a porta da antena |
| `_tkinter.TclError: couldn't open "imagens/main.png"` | O programa foi aberto de outra pasta | Entre na pasta do script com `cd` antes de rodar |
| O visor fica em "CARREGANDO..." ou mostra "Sem sinal" | A antena não está recebendo satélites. Ela pega mal em ambientes fechados, mas funciona dentro de carros | Leve a antena para um lugar aberto. Se continuar assim, a antena pode estar com defeito; o programa u-center, da u-blox, ajuda a conferir |

## Arquivos

| Arquivo | Função |
| --- | --- |
| [Versão para Raspbian/](Versão%20para%20Raspbian/) | Versão embarcada: `Velo.V1.8.py` com GPIO, além de `Com.py`, imagens e `log.txt` próprios |
| [Velocidade.py](Velocidade.py) | Versão para computador: interface, leitura serial e registro |
| [Com.py](Com.py) | Tela de ajustes da versão para computador: porta COM e fuso horário |
| [imagens/](imagens/) | Fundo e botões da interface para computador; [imagens/relatorio/](imagens/relatorio/) tem as figuras do relatório |
| [log.txt](log.txt) | Registro das velocidades capturadas |
| [relatorio.md](relatorio.md) | Relatório do projeto: manual de uso, hardware, software, testes e melhorias |
| [Lista de componentes.xlsx](Lista%20de%20componentes.xlsx) | Lista de materiais com links de compra e preços |
| [Intruções.txt](Intruções.txt) | Nota de uso da versão para computador |
| [default.uws](default.uws) | Arquivo de workspace (configuração de janelas) |

## Melhorias futuras

- Capturar a velocidade sozinho ao passar por uma coordenada escolhida. Isso exige uma antena mais precisa que a NL-8004U, que erra a posição em cerca de 5 m sem SBAS (sistema de correção por satélite) e 2 m com SBAS.
- Trocar a caixa por um gabinete menor, feito em impressora 3D.
- Adicionar um circuito de gerenciamento de carga, para usar o equipamento enquanto a bateria carrega. Hoje o power bank desliga as saídas quando está carregando.
