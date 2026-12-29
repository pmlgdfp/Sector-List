# Sector List

Todos os voos do teu setor numa lista.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Sector-List/releases/latest) · [Manual em PDF](manual/Sector-List-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Sector-List/total?label=downloads)

![Sector List](images/sector-list.png)

## Instalar e usar, em resumo

1. Descarrega [`Sector-List-Quick.exe`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRSECT` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

A **Sector List** mostra os voos que estão no teu setor e os que estão a chegar.

### Para que serve

- Ver o que tens e o que vem a seguir.
- Dar STAR e pista a partir da lista.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Sector-List/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Sector-List-Quick.exe`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Sector-List-Setup.exe`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Sector-List.zip`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Sector-List.dll`](https://github.com/pmlgdfp/Sector-List/releases/latest/download/Sector-List.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Sector-List-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Sector List** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Sector-List-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Sector-List-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Sector-List.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### A lista que lá estava

O rápido e o instalador fecham a lista igual que o pacote da vACC abre. À mão, fecha-a tu no canto dela: o EuroScope lembra-se.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Sector-List.dll**.
3. Clica em **Sector List** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Sector-List-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Sector-List-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Sector List**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A Sector List

![A Sector List](images/sector-list-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de título: arrasta-a para mudar a janela de sítio. O quadrado da direita fecha. |
| **2** | **ALL Flts** é o filtro. **RE-ENTRY (n)** são voos já entregues que voltam a entrar no setor. |
| **3** | Cabeçalho das colunas. |
| **4** | Um voo por linha. As cores estão na tabela. |

### As colunas

| Nome | Significado |
|---|---|
| **C/S** | Indicativo. |
| **ETN / PEL** | Hora e nível de entrada. |
| **COPN** | Ponto de coordenação de entrada. |
| **ATYP** | Tipo de avião. |
| **CFL** | Nível autorizado. |
| **SID / ADES** | Saída (ou **RWY HDG**) e destino. |
| **N1** | Setor seguinte. |
| **ETA** | Hora prevista de chegada. |
| **STAR / ARWY** | Chegada e pista. |
| **OP_TEXT / TEXT2** | Textos do voo. |

### As cores

| Cor | Significado |
|---|---|
| Branco | O voo é teu. |
| Verde claro | Está coordenado contigo. |
| Verde escuro | Está só avisado. |
| STAR e pista a verde vivo | Ainda ninguém as deu. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRSECT` e carrega em <kbd>Enter</kbd>. A lista aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Dar STAR e pista

1. Clica na coluna **STAR** ou **ARWY** do voo.
2. Escolhe na lista. O verde vivo passa à cor do voo.

### Mexer na lista

1. **View** escolhe se o cabeçalho aparece e que colunas se veem. **Default** volta ao início.
2. **Font** muda o tamanho da letra: **Small**, **Medium** ou **Large**.
3. A palavra a seguir é a ordem. Clica nela para escolher outra.
4. **Reduced** mostra a lista curta.
5. Uma palavra a azul quer dizer que o filtro ou a ordem não é o normal.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRSECT` | Abre ou fecha a lista. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Sector-List/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Sector-List
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
