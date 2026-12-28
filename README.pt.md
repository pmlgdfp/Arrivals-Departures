# Arrivals Departures

As listas CDM de chegadas e partidas.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest) · [Manual em PDF](manual/Arrivals-Departures-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Arrivals-Departures/total?label=downloads)

![Arrivals Departures](images/cover.png)

## Instalar e usar, em resumo

1. Descarrega [`Arrivals-Departures-Quick.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. O programa abre e fica no ambiente de trabalho. Segue sozinho o aeroporto em que estás ligado no EuroScope.
3. Sem instalar nada: descarrega só o [`Arrivals-Departures.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.exe) e abre-o.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Arrivals Departures** mostra as chegadas e as partidas do aeroporto em duas listas, com as horas CDM.

### Para que serve

- Seguir as horas de cada voo num segundo ecrã.

### O que é preciso

- Windows 10 ou 11 e ligação à internet.
- O EuroScope 3.2 só é preciso para seguir o teu aeroporto sozinho.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Arrivals-Departures-Quick.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Arrivals-Departures-Setup.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Arrivals-Departures.zip`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.zip) | Tudo numa pasta, com este manual e as licenças. |
| [`Arrivals-Departures.exe`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.exe) | O programa. Abre numa janela do Edge ou do Chrome. |
| [`Arrivals-Departures.html`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.html) | A mesma página, para abrir no browser. |
| [`Arrivals-Departures.dll`](https://github.com/pmlgdfp/Arrivals-Departures/releases/latest/download/Arrivals-Departures.dll) | Plugin pequeno que diz em que aeroporto estás. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Arrivals-Departures-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, o programa abre. Fica no ambiente de trabalho e no menu Iniciar, e segue o aeroporto em que estás ligado no EuroScope.

> [!TIP]
> Para tirar, abre outra vez o **Arrivals-Departures-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal e à mão

1. Abre **Arrivals-Departures-Setup.exe** e carrega em **Install**, ou descarrega só o **Arrivals-Departures.exe** para onde quiseres.
2. Para ele seguir o teu aeroporto, copia **Arrivals-Departures.dll** para a pasta **Plugins** da tua vACC e liga-o em **OTHER SET** > **Plug-ins...** > **Load**.

### Tirar

Abre outra vez o **Arrivals-Departures-Quick.exe** e responde **Sim**, ou usa **Desinstalar** nas aplicações do Windows.

## A janela

### As duas listas

![As duas listas](images/arrivals-departures-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de cima: aeroporto, pista e estado. |
| **2** | Chegadas: em rota em cima, aterradas em baixo. |
| **3** | Partidas por sair. |
| **4** | Partidas que já saíram. |

## Passo a passo

### Usar

1. Abre o **Arrivals-Departures.exe**.
2. Clica no nome do aeroporto para escolher outro.
3. <kbd>F11</kbd> põe em ecrã inteiro.

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| O Windows não deixa abrir o ficheiro. | Botão direito no ficheiro > **Propriedades** > visto em **Desbloquear** > **OK**. |
| Mostra outro aeroporto. | Clica no nome do aeroporto e escolhe **Automatic**, ou o que quiseres. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Arrivals-Departures/issues).

## Código

O programa está em [`src`](src) (`python3 build.py` faz o `.exe` e o `.html`, com `pip install ziglang`) e o plugin pequeno em [`plugin`](plugin).

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
