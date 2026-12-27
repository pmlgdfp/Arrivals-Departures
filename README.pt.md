# Arrivals Departures

As listas CDM de chegadas e partidas.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Arrivals-Departures-Manual-PT.pdf)

![Arrivals Departures](images/cover.png)

## Instalar e usar, em resumo

1. Descarrega [`Arrivals-Departures.exe`](download/Arrivals-Departures.exe?raw=true) e abre-o. Não precisa de instalação.
2. Para ele seguir o aeroporto em que estás ligado, copia [`Arrivals-Departures.dll`](download/Arrivals-Departures.dll?raw=true) para a pasta **Plugins** da tua vACC e liga-o em **OTHER SET** > **Plug-ins...** > **Load**.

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

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Arrivals-Departures-Setup.exe`](download/Arrivals-Departures-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Arrivals-Departures.zip`](download/Arrivals-Departures.zip?raw=true) | Tudo numa pasta, com este manual e as licenças. |
| [`Arrivals-Departures.exe`](download/Arrivals-Departures.exe?raw=true) | O programa. Abre numa janela do Edge ou do Chrome. |
| [`Arrivals-Departures.html`](download/Arrivals-Departures.html?raw=true) | A mesma página, para abrir no browser. |
| [`Arrivals-Departures.dll`](download/Arrivals-Departures.dll?raw=true) | Plugin pequeno que diz em que aeroporto estás. |

### Passo a passo

1. Abre **Arrivals-Departures-Setup.exe** e carrega em **Install**, ou descarrega só o **Arrivals-Departures.exe** para onde quiseres.
2. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Para ele seguir o teu aeroporto, copia **Arrivals-Departures.dll** para a pasta **Plugins** da tua vACC e liga-o em **OTHER SET** > **Plug-ins...** > **Load**.

### Tirar

Apaga a pasta do programa, ou usa **Desinstalar** nas aplicações do Windows. Não mexe nos ficheiros do EuroScope.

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

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
