# KPlayer

**Um player de vídeo gratuito para Windows e macOS, limpo e sem anúncios.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · Português (Brasil) · [Français](README.fr.md)

> Este documento é uma tradução. Em caso de divergência, prevalece a [versão em coreano](README.ko.md).

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2011%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/kplayer?lang=pt)

![Captura de tela do KPlayer](images/kplayer-en.webp)

## Visão geral

O KPlayer é um player de vídeo e música sem anúncios e sem excessos. Ele é construído sobre o mecanismo de mídia de código aberto **libmpv**, então reproduz de imediato 38 formatos — 23 de vídeo, 12 de áudio e 3 de lista de reprodução — sem instalar nenhum codec.

A janela mostra apenas o vídeo; os controles aparecem na parte de baixo só quando você move o mouse. Solte um arquivo na janela e ele começa a tocar, e ao abrir um episódio de uma série, os episódios seguintes da mesma pasta entram na lista em ordem.

Todos os atalhos de teclado e ações do mouse podem ser alterados, e as legendas podem ser personalizadas em detalhes, até a fonte, a cor, o contorno e a posição.

## Recursos

- **38 formatos** — 23 formatos de vídeo, incluindo MP4, MKV, AVI, MOV, WMV, WebM, TS, M2TS, VOB e RM/RMVB; 12 formatos de áudio, incluindo MP3, FLAC, AAC, M4A, WAV, OGG, Opus, WMA, APE e DSF; e 3 formatos de lista de reprodução (M3U, M3U8, PLS).
- **Nenhum codec para instalar** — tudo o que é preciso para a reprodução já vem incluído.
- **Aceleração por hardware** — mantém fluidos até os vídeos de alta resolução.
- **Arrastar e soltar** — solte na janela principal para substituir a lista e tocar na hora, ou na janela da lista de reprodução para adicionar à lista. Solte uma pasta e apenas os arquivos de mídia dela são adicionados.
- **Próximos episódios adicionados automaticamente** — ao abrir um arquivo, os arquivos relacionados da mesma pasta (Episódio 1, Episódio 2…) entram na lista em ordem.
- **Lista de reprodução** — arraste para reordenar, repetição (todos ou um), ordem aleatória, e a lista é lembrada depois que você fecha o programa.
- **Legendas** — lê legendas SMI, SRT, ASS, SSA, VTT, SUB/IDX e SUP e carrega automaticamente os arquivos de legenda que contêm o nome do vídeo. Mostrar/ocultar, troca de faixa, fonte, tamanho, cor, negrito, contorno, sombra, posição e alinhamento, e escolha automática do idioma da legenda conforme o idioma da interface. Solte um arquivo de legenda na janela e ele é adicionado ao vídeo atual na hora.
- **Legendas automáticas** — transcreve a fala de vídeos e músicas sem legendas e salva como arquivo de legenda (SRT). Entrando com uma conta do ChatGPT, também traduz para o idioma que você quiser.
- **Controle da reprodução** — pular capítulos, avançar quadro a quadro, velocidade (0,25×–4,0×, passo ajustável, pode continuar no próximo arquivo), girar o vídeo, capturas de tela (JPG/PNG).
- **Continuar assistindo** — lembra a posição de cada arquivo, então ao abri-lo de novo ele continua de onde parou. Ao abrir o KPlayer outra vez, o último arquivo que você estava vendo também já vem selecionado.
- **Repetição A-B** — pressione `[` no início e `]` no fim para repetir só esse trecho. O trecho é marcado na barra de progresso, e você pode mover o início e o fim quadro a quadro.
- **Reproduzir de trás para frente** — ative no menu do botão direito e o vídeo corre ao contrário.
- **Teclas de mídia do teclado** — as teclas reproduzir/pausar, parar, próxima e anterior funcionam mesmo enquanto você usa outro programa.
- **Painel de informações** — pressione `TAB` para ver de relance os dados do arquivo, codec, resolução, quadros e áudio.
- **Normalização de volume** — reduz a diferença entre sons baixos e altos (intensidade ajustável). Você também pode escolher o dispositivo de saída de áudio.
- **Reprodução de música** — músicas sem capa aparecem como um disco girando com o título da faixa.
- **Super-resolução (VSR)** — em placas de vídeo NVIDIA RTX e Intel, amplia vídeos pequenos com nitidez até o tamanho da janela.
- **Atalhos e mouse personalizáveis** — defina teclas para 36 ações, adicione seus próprios atalhos para avançar ou mudar o volume ou a velocidade na quantidade que quiser, e escolha o que fazem o clique, o clique duplo, o botão do meio, a roda e os botões Voltar/Avançar.
- **Associação de arquivos** — registre os tipos de arquivo um a um nas configurações e abra direto o seletor de aplicativos padrão do Windows.
- **Visual limpo** — janela escura sem bordas, sempre visível, lembra a posição e o tamanho da janela. Você pode escolher em quanto tempo a barra superior e a barra de controle somem, deixá-las sempre à vista ou escondê-las de vez.
- **23 idiomas** — disponível em 23 idiomas, entre eles coreano, inglês, japonês e chinês (simplificado e tradicional); em árabe, a interface passa a ser da direita para a esquerda.

## Download / Instalação

| Pacote | Link |
|---|---|
| Instalador | [Baixar](https://down.kilho.net/kplayer?lang=pt) |
| Portátil (ZIP) | [Baixar](https://down.kilho.net/kplayer?lang=pt&nosetup) |
| macOS (dmg) | [Baixar](https://down.kilho.net/kplayer?lang=pt&mac) |

Para a versão portátil, descompacte o ZIP em qualquer lugar e execute `KPlayer.exe`. No macOS, abra o dmg e arraste o KPlayer para a pasta Aplicativos. As telas e os menus deste documento se baseiam na versão para Windows.

Ao terminar a instalação, o instalador associa ao KPlayer os arquivos mais comuns, como MP4, MKV, AVI, MOV, WMV, WebM, TS, MP3, FLAC, M4A e WAV. A versão portátil não mexe nas associações; registre as que quiser em Configurações → **Tipos de arquivo**.

## Como usar

### Primeiros passos

1. Ao iniciar o KPlayer, a tela inicial mostra o **logotipo do KPlayer** no centro.
2. Arraste um arquivo de vídeo ou de música para a janela. Você também pode clicar no logotipo ou pressionar `Ctrl+O` para escolher um arquivo.
3. A reprodução começa na hora. Mova o mouse e os controles aparecem na parte de baixo; deixe-o parado por um momento e eles somem.
4. `Space` pausa, `←` `→` pulam 5 segundos, `↑` `↓` ajustam o volume. `Enter` ou um clique duplo coloca em tela cheia, e `ESC` volta.
5. O botão da lista de reprodução, no canto inferior direito, abre a janela da lista, e o botão de engrenagem ao lado abre as configurações.

### A janela

**Janela do player**

| Elemento | O que faz |
|---|---|
| Barra superior | O arquivo em reprodução, no formato `nome da pasta > nome do arquivo [posição/total]`. À direita: alfinete (sempre visível) · minimizar · tela cheia · fechar |
| Barra de progresso | Clique ou arraste para ir a outro ponto. Passe o mouse para ver uma prévia da cena e o tempo daquele ponto em um balão; se o arquivo tiver capítulos, aparecem marcas de capítulo |
| ⏮ ▶ ⏭ | Arquivo anterior / reproduzir-pausar / próximo arquivo |
| Alto-falante | Clique para silenciar. Passe o mouse para abrir a barra de volume |
| Tempo | Posição atual / duração total |
| Legendas | Mostrar/ocultar legendas. Fica esmaecido em arquivos sem legendas; ao clicar, o KPlayer pergunta se você quer gerá-las |
| Engrenagem | Configurações |
| Lista | Abrir/fechar a janela da lista de reprodução |

Arraste qualquer ponto da janela para movê-la e arraste uma borda para redimensioná-la. Segure `Shift` ao arrastar uma borda para redimensionar mantendo a proporção do vídeo. Ao mudar o volume ou a velocidade, o novo valor aparece por um instante no centro da tela.

**Menu do botão direito**

| Menu | O que faz |
|---|---|
| Abrir arquivo / Abrir pasta | Escolher um arquivo ou pasta, adicionar à lista e reproduzir |
| Tamanho da tela | 50% · 100% · 150% · 200% do tamanho do vídeo, Tela cheia, Tela cheia (esticada) |
| Repetição A-B | Definir início A-B · Definir fim A-B · Remover repetição A-B |
| Girar vídeo | Gira o vídeo 90° no sentido horário |
| Reproduzir de trás para frente (experimental) | Reproduz o arquivo atual ao contrário (escolha de novo para voltar ao normal) |
| Lista de reprodução / Configurações | Abre a janela da lista de reprodução ou a janela de configurações |
| Criado por Kilho | Abre o site |
| Sair | Fecha o programa |

**Janela da lista de reprodução**

| Botão | O que faz |
|---|---|
| Repetir | Alterna entre Sem repetição → Repetir tudo → Repetir uma |
| Aleatório | Liga/desliga a ordem aleatória |
| + | Adicionar — Arquivo / Pasta |
| − | Remover — Arquivos selecionados / Arquivos não selecionados / Tudo / Arquivos ausentes |
| Lupa | Pesquisar na lista — mostra só os itens que contêm o que você digitar |

Dê um clique duplo em um item para reproduzi-lo; a tecla `Delete` tira os itens selecionados da lista (os arquivos em si não são excluídos). O item em reprodução aparece em outra cor. Assim que a janela da lista abre, você já pode escolher um item com as setas e reproduzi-lo com `Enter`.

### Como…

**Assistir a uma série em ordem a partir do episódio 1**
Basta abrir um episódio. O KPlayer procura na mesma pasta arquivos cujos nomes seguem uma numeração (`Episódio 1`·`Episódio 2`, `S01E01`·`S01E02` e assim por diante) e os coloca na lista em ordem numérica — `2` vem antes de `10`. Se você abrir o episódio 3, a lista começa no episódio 1, mas a reprodução começa no episódio 3.
- Mesmo sem número, arquivos cujo nome começa igual, como `Filme` e `Filme 2`, entram juntos.
- Abrir um vídeo não puxa os arquivos de música da mesma pasta, e abrir uma música não puxa os vídeos.
- Para adicionar todos os arquivos do mesmo tipo da pasta, defina Configurações → **Geral → Adicionar automaticamente arquivos da pasta** como **Todos os arquivos**; para adicionar só o arquivo que você abriu, defina como **Desativado**.

**Começar uma lista nova / adicionar ao final da lista**
Solte arquivos na **janela principal** e a lista atual é esvaziada e substituída pelos arquivos soltos, que começam a tocar na hora. Solte-os na **janela da lista de reprodução** e eles são adicionados ao fim da lista enquanto o vídeo atual continua tocando. Se nada estiver aberto, a reprodução começa pelo primeiro adicionado. Um arquivo que já está na lista nunca entra duas vezes.

**Adicionar uma pasta inteira**
Arraste uma pasta para a janela ou use o botão direito → **Abrir pasta**. O KPlayer procura também nas subpastas e adiciona apenas os arquivos que consegue reproduzir; imagens, documentos e outros arquivos são ignorados automaticamente.

**Abrir vários arquivos pelo Explorador de Arquivos**
Selecione vários arquivos no Explorador de Arquivos e pressione Enter: todos vão para uma única janela do KPlayer já aberta, o primeiro arquivo toca e os demais entram na lista. O que acontece quando o KPlayer já está aberto é definido em Configurações → **Geral → Se já estiver em execução**.
- **Reproduzir na janela aberta** (padrão) — o arquivo recém-aberto toca na janela que já está aberta.
- **Adicionar à lista da janela aberta** — continua tocando o que você estava assistindo e só adiciona à lista. Prático para juntar músicas enquanto ouve.
- **Permitir várias instâncias** — abre uma nova janela para cada arquivo. Use para comparar dois vídeos lado a lado.

**Abrir listas de reprodução M3U ou PLS**
Abra ou solte um arquivo de lista de reprodução e as faixas indicadas nele entram na lista e tocam a partir da primeira. Caminhos escritos em relação à pasta do arquivo de lista funcionam, assim como listas salvas no Bloco de Notas com nomes com acentos ou em outros alfabetos.

**Ouvir músicas em ordem aleatória**
Ative o botão **Aleatório** na janela da lista de reprodução. Nenhuma faixa se repete até a lista inteira tocar; depois de uma volta completa, a lista é embaralhada de novo e a reprodução continua. O botão anterior (⏮) volta pela ordem em que você realmente ouviu. Passe o mouse sobre o botão para ver a descrição do modo atual.

**Repetir uma faixa / repetir a lista sem parar**
Clique no botão **Repetir** da janela da lista de reprodução para mudar para **Repetir uma** ou **Repetir tudo**. Repetir uma tem prioridade mesmo com a ordem aleatória ligada. Com Sem repetição, a reprodução para no fim da lista, mantendo o último quadro na tela.

**Organizar os arquivos que você já assistiu**
Clique com o botão direito em um item na janela da lista → **Remover**. **Remover selecionados da lista**, **Limpar a lista** e **Remover arquivos inexistentes da lista** apenas tiram os itens da lista, enquanto **Excluir arquivo** manda o próprio arquivo para a Lixeira. **Excluir arquivo (com legendas)** manda também os arquivos de legenda com o mesmo nome. Antes aparece uma confirmação.
Para tirar do caminho o arquivo que está vendo, pressione `Delete` na janela de reprodução. Depois de confirmar, o arquivo vai para a Lixeira e o próximo começa a tocar. Os arquivos de legenda ficam onde estão.

**Reordenar a lista**
Segure um item e arraste para cima ou para baixo. Selecione vários itens com `Ctrl` ou `Shift` para movê-los juntos. Arraste até a borda de cima ou de baixo e a lista rola sozinha.

**Manter na lista arquivos de um pen drive ou de uma unidade de rede**
Desconectar a unidade não tira os arquivos dela da lista; esses itens passam a ser mostrados com o caminho completo. Quando chega a vez de um deles, um aviso rápido "Arquivo não encontrado" aparece na tela e o KPlayer passa para o próximo arquivo. Reconecte a unidade e os itens voltam ao normal sozinhos. Para retirar os arquivos que realmente não existem mais, use **− → Arquivos ausentes** na janela da lista de reprodução.

**Manter a lista para a próxima vez**
Com Configurações → **Geral → Salvar lista de reprodução** em **Lista + último arquivo** (padrão), a lista que você tinha ao fechar o KPlayer volta na próxima vez, com o arquivo que você estava vendo selecionado. Mesmo que você inicie o KPlayer com um clique duplo em um arquivo no Explorador de Arquivos, é esse arquivo que toca, e não a primeira faixa da lista antiga. Para manter só a lista, escolha **Somente lista**; para começar sempre com a lista vazia, defina como **Desativado**.

**Continuar um vídeo de onde parou**
Basta abrir o arquivo de novo. O KPlayer lembra a posição de cada arquivo, reproduz a partir dali e mostra um aviso rápido como "Retomando em 12:34". Você pode alternar entre vários vídeos e cada um continua de onde parou. Um arquivo visto até o fim começa do início, e arquivos com menos de 3 minutos não são lembrados. Para começar sempre do início, defina Configurações → **Geral → Continuar de onde parou** como **Desativado**.

**Ligar e desligar as legendas**
Quando um arquivo tem legendas, elas aparecem desde o início. Clique no **botão de legendas** na parte de baixo ou pressione `V` para desligá-las e ligá-las. Arquivos de legenda na mesma pasta cujo nome contém o nome do vídeo (`filme.srt`, `filme.pt.srt` e assim por diante) são carregados automaticamente.
- Para começar com as legendas desligadas, defina Configurações → **Legendas → Mostrar legendas por padrão** como **Desativado**.
- Escolha quais legendas são carregadas automaticamente em **Carregar legendas externas automaticamente** — **Somente o mesmo nome** · **Nomes que contêm o nome do vídeo** (padrão) · **Todas as legendas da pasta** · **Desativado**.
- Para usar um arquivo de legenda com outro nome, solte-o na janela do player ou na janela da lista e ele é adicionado ao vídeo atual na hora.
- Se houver várias faixas de legenda, troque com `J` / `Shift+J`.
- Em arquivos MKV com várias faixas, o KPlayer escolhe primeiro as legendas no idioma da interface e, se não houver, em inglês. Para preferir outros idiomas, liste-os em ordem em **Idiomas de legenda preferidos**, por exemplo `ja,jpn,en,eng`.

**Criar legendas para um vídeo sem legendas (legendas automáticas)**
Ao reproduzir um arquivo sem legendas, o botão de legendas embaixo fica esmaecido. Clique nele e escolha **Sim**: o KPlayer transcreve a fala e cria as legendas. Elas aparecem na tela à medida que são geradas, então não é preciso esperar o fim, e são salvas ao lado do vídeo como `nome-do-vídeo.srt`, prontas para a próxima vez.
- Na primeira vez, arquivos de dados (2,4 GB) são baixados. Para baixá-los antes, defina Configurações → **Legendas → Legendas automáticas** como **Ativado**.
- Para traduzir para outro idioma, defina **Legendas automáticas** como **Ativado**, clique na engrenagem ao lado para abrir **Configurações de legendas**, escolha um idioma em **Traduzir para** e clique em **Entrar** com sua conta do ChatGPT. Sem tradução, não é preciso entrar.
- Também funciona com arquivos de áudio, como músicas e gravações de aulas.
- Clique no aviso de progresso para cancelar no meio.

**Deixar as legendas mais legíveis ou mudar o tamanho e a posição**
Em Configurações → **Legendas**, altere o tamanho, a fonte, o negrito, a cor do texto, a espessura e a cor do contorno, a sombra, a posição e o alinhamento. Digite parte de um nome na caixa de fonte para ver só as fontes instaladas que correspondem. As mudanças aparecem na hora no player, então você pode ajustar enquanto assiste. Para descer as legendas para a faixa preta abaixo do vídeo, ajuste **Posição**.
Para legendas com efeitos e estilos (ASS), como as de karaokê, defina **Preferir o estilo do arquivo de legenda** como **Ativado** para que apareçam do jeito definido no arquivo de legenda.

**Assistir a aulas e reuniões mais rápido**
`C` acelera, `X` desacelera e `Z` volta para 1,0×. O intervalo vai de 0,25× a 4×, e a velocidade atual aparece por um instante no centro da tela a cada mudança.
- Escolha quanto cada toque muda a velocidade em Configurações → **Geral → Passo de velocidade**: 0.1x (padrão), 0.25x ou 0.5x.
- Para assistir a várias aulas seguidas, defina **Manter a velocidade de reprodução** como **Ativado** e o próximo arquivo é reproduzido na mesma velocidade.

**Encontrar a cena exata que você quer**
`←` / `→` movem 5 segundos, e `,` / `.` avançam ou recuam um quadro. Em vídeos com capítulos, `Ctrl+←` / `Ctrl+→` pulam entre capítulos, e os capítulos também aparecem marcados na barra de progresso. Se precisar de outros intervalos, como 1 ou 30 segundos, adicione seu próprio atalho (veja "Criar atalhos que avançam a quantidade que você quiser" abaixo).

**Rever uma cena ou um trecho várias vezes (repetição A-B)**
Pressione `[` onde o trecho começa e `]` onde ele termina, e só esse trecho se repete. O trecho aparece em cor na barra de progresso, e `\` desfaz a repetição. Se você marcar só o fim, a repetição vai do início até esse ponto. O menu do botão direito → **Repetição A-B** faz o mesmo, e a repetição se desfaz sozinha quando você passa para outro arquivo.
Para posicionar os pontos com mais precisão, `Ctrl+[` / `Ctrl+]` adiantam o início ou o fim em um quadro, e `Alt+[` / `Alt+]` atrasam em um quadro. Com o vídeo pausado, o quadro do ponto movido aparece na tela, então dá para ajustar olhando.
Útil para ouvir uma frase várias vezes ao estudar um idioma ou repetir um trecho ao praticar um instrumento.

**Assistir a um vídeo de trás para frente**
Botão direito → **Reproduzir de trás para frente (experimental)** e o vídeo corre ao contrário a partir da posição atual. Escolha de novo para voltar ao sentido normal; o próximo arquivo sempre começa no sentido normal.

**Salvar uma cena como imagem**
Pressione `S` e o quadro atual é salvo na sua **Área de Trabalho** com um número adicionado ao nome do arquivo, como `filme.mp4-0001.jpg`. Mude a pasta e o formato (JPG/PNG) em Configurações → **Geral → Captura de tela**. O botão à direita alterna entre JPG e PNG a cada clique. Escolha PNG para imagens sem perda de qualidade.

**Assistir em uma janela pequena enquanto trabalha**
Clique no botão **alfinete** da barra superior e a janela fica sempre por cima das outras (a janela da lista de reprodução também). Reduza a janela e deixe-a em um canto da tela. O botão direito → **Tamanho da tela → 50%** reduz de uma vez para a metade do tamanho do vídeo.

Pressione `1` · `2` · `3` · `4` para mudar a janela de uma vez para 50% · 100% · 150% · 200% do tamanho do vídeo. Em vídeos gravados na vertical, cada toque em `R` gira a imagem 90 graus no sentido horário, e o formato da janela acompanha. Você também pode girar com o botão direito → **Girar vídeo**.

**Escolher o tamanho da janela ao abrir um vídeo**
Escolha em Configurações → **Geral → Tamanho da janela ao reproduzir**.
- **Manter o último tamanho** (padrão) — o tamanho que você sempre usa.
- **Ajustar ao tamanho do vídeo** — ajusta a janela ao tamanho original de cada vídeo. Se for maior que a tela, ela é reduzida para caber, mantendo a proporção.
- **Tela cheia** — começa em tela cheia assim que um vídeo é aberto.

A posição e o tamanho da janela são lembrados depois que você fecha o KPlayer e, se aquele monitor tiver sido desconectado, a janela abre em uma tela visível.

**Preencher a tela com um vídeo de outra proporção**
O botão direito → **Tamanho da tela → Tela cheia (esticada)** estica o vídeo por todo o monitor, sem faixas pretas. Ao sair da tela cheia, a proporção original volta. Se você usa muito, defina o clique duplo como **Tela cheia esticada / restaurar** em Configurações → **Mouse**.

**Deixar a barra superior e a barra de controle sempre à vista, ou escondê-las de vez**
Em Configurações → **Geral**, defina **Barra de título** (a barra superior) e **Barra de controle** cada uma como **Ocultar automaticamente** (2, 1, 0,5 ou 0,3 segundo; padrão 2), **Nunca mostrar** ou **Sempre mostrar**. As barras não somem enquanto o mouse está sobre elas. Escolha **Sempre mostrar** para manter à vista o nome da pasta e o tempo de reprodução, ou **Nunca mostrar** para ver só o vídeo mesmo ao mover o mouse. Avisos como volume e velocidade continuam aparecendo com Nunca mostrar.
Com Ocultar automaticamente, ao avançar ou voltar com teclas como `←` `→`, as duas barras aparecem por um instante com a posição atual, sem precisar mover o mouse.

**Controlar a reprodução com as teclas de mídia do teclado**
As teclas reproduzir/pausar, parar, próxima faixa e faixa anterior do seu teclado funcionam direto, mesmo enquanto você olha a janela de outro programa. Parar interrompe a reprodução e volta ao início. O aviso de volume mostra o nome do arquivo em reprodução.

**Igualar o volume que varia de um vídeo para outro**
A **normalização de volume** vem ligada por padrão: ela aumenta os diálogos baixos e reduz os efeitos altos. Para diminuir ainda mais a diferença, defina Configurações → **Áudio → Intensidade da normalização** como **Forte**; para ouvir o som original, defina **Usar normalização de volume** como **Desativado**. O volume inicial é definido em **Volume padrão**.
Aumentar o volume enquanto está silenciado tira o silêncio automaticamente.

**Mandar o som para outras caixas de som ou fones de ouvido**
Escolha um dispositivo em Configurações → **Áudio → Dispositivo de saída** e o som muda na hora. O padrão é **Automático**, que segue o dispositivo padrão do Windows.

**Avançar e voltar com a roda em vez de mudar o volume (mudar as ações do mouse)**
Em Configurações → **Mouse**, escolha uma função para Clique simples do botão esquerdo, Clique duplo do botão esquerdo, Clique do botão do meio, Roda para cima, Roda para baixo, Botão Voltar e Botão Avançar. Por exemplo, defina a roda como **Avançar / Retroceder**, o clique simples como **Reproduzir/Pausar** e o botão do meio como **Reproduzir próximo arquivo**.

**Usar as teclas com que você está acostumado**
Em Configurações → **Atalhos**, clique na caixa de tecla ao lado da ação que quer mudar e pressione a tecla (ou combinação de teclas). `Esc` cancela, e `Backspace` restaura a tecla padrão daquela ação. Se outra ação já usa a tecla, o KPlayer avisa e não muda nada. Você também pode definir teclas para **Lista de reprodução**, **Configurações** e **Sempre visível**, que não têm tecla por padrão. A tecla que você segura para redimensionar a janela mantendo a proporção (`Shift` · `Ctrl` · `Alt`) também é escolhida neste cartão, em **Redimensionar mantendo a proporção**. Os atalhos padrão são:

| Tecla | Ação |
|---|---|
| `Space` | Reproduzir/pausar |
| `Enter` | Tela cheia (`ESC` para sair) |
| `←` / `→` | Voltar / avançar 5 s |
| `Ctrl+←` / `Ctrl+→` | Capítulo anterior / próximo |
| `,` / `.` | Quadro anterior / próximo |
| `↑` / `↓` | Volume +5 / −5 |
| `M` | Silenciar |
| `Page Up` / `Page Down` | Arquivo anterior / próximo |
| `V` | Mostrar/ocultar legendas |
| `J` / `Shift+J` | Faixa de legenda seguinte / anterior |
| `S` | Captura de tela |
| `X` / `C` | Diminuir / Aumentar a velocidade (pelo passo de velocidade) |
| `Z` | Velocidade 1.0x |
| `[` / `]` / `\` | Definir início / fim A-B / Remover repetição A-B |
| `Ctrl+[` / `Ctrl+]` | Início / Fim A-B −1 quadro |
| `Alt+[` / `Alt+]` | Início / Fim A-B +1 quadro |
| `1` / `2` / `3` / `4` | Tamanho da tela 50% / 100% / 150% / 200% |
| `R` | Girar vídeo |
| `Ctrl+O` | Abrir arquivo |
| `Delete` | Mandar para a Lixeira o arquivo em reprodução (fixo) |
| `TAB` | Painel de informações (fixo) |
| Teclas de mídia | Reproduzir/pausar · parar · próxima · anterior (fixas) |

**Criar atalhos que avançam a quantidade que você quiser**
Em Configurações → **Atalhos**, passe o mouse pelas linhas **Voltar 5 s** · **Avançar 5 s** · **Volume -5** · **Volume +5** · **Diminuir a velocidade** · **Aumentar a velocidade** e aparece **+**. Clique para adicionar uma linha e defina a quantidade e a tecla. Por exemplo, você pode atribuir avançar 30 segundos a `Shift+→` e volume +2 a `0`. As linhas adicionadas são removidas com **×**.

**Ver os detalhes do arquivo (codec, resolução, taxa de bits)**
Pressione `TAB` durante a reprodução para ver em uma só tela o nome, o formato e o tamanho do arquivo, o codec, a resolução e a taxa de quadros do vídeo, se a decodificação por hardware está em uso, o codec, os canais e a taxa de amostragem do áudio, a faixa de legenda e o volume. As informações são atualizadas a cada segundo; pressione `TAB` de novo para fechar.

**Abrir arquivos de vídeo no KPlayer com um clique duplo**
Em Configurações → **Tipos de arquivo**, marque as extensões que quiser. **Tipos comuns** marca os formatos mais usados e **Selecionar tudo** marca todos os 38; cada um é registrado no momento em que você o marca. Os arquivos registrados pelo KPlayer ganham um ícone por extensão.
No Windows 10 e 11, você precisa escolher o aplicativo padrão por conta própria, então as extensões cujo aplicativo padrão é outro programa mostram a marca **[Não aplicado]**. Clique na marca para abrir direto o seletor de aplicativos padrão do Windows e escolha o KPlayer. **Abrir configurações de aplicativos padrão do Windows** abre as Configurações do Windows para você mudar tudo de uma vez.
- Se você mover a pasta portátil para outro lugar, as associações passam a apontar para o novo local na próxima vez que você executar o KPlayer.
- Desinstalar a versão instalada devolve ao estado anterior todas as associações registradas pelo KPlayer.

**Restaurar as configurações**
Clique em **Redefinir** no canto inferior esquerdo da janela de configurações para voltar todas as configurações, atalhos e ações do mouse aos valores padrão. O idioma da interface e as associações de arquivo não mudam.

**Ajustar a saída de vídeo à sua placa de vídeo**
Em Configurações → **Vídeo**, escolha **Decodificação por hardware** (Automático (seguro) / Automático / Não usar), **Driver de saída**, **API gráfica** (Automático / Direct3D 11 / OpenGL / Vulkan), **Sincronização de exibição**, **Ampliador de imagem** e **Desentrelaçamento**. Na maioria dos casos, os valores padrão são os melhores. As configurações deste cartão passam a valer na próxima vez que você iniciar o KPlayer (a super-resolução vale na hora).

**Ver vídeos pequenos com nitidez em uma janela grande (super-resolução)**
Se você tem placa de vídeo NVIDIA RTX ou Intel, escolha-a em Configurações → **Vídeo → Super-resolução (VSR)**. Quando o vídeo é menor que a janela, ele é ampliado com nitidez até o tamanho da janela, em até 4×. O recurso correspondente também precisa estar ativado nas configurações do driver de vídeo (na NVIDIA, "RTX Video Enhancement" no painel de controle). O painel de informações do `TAB` mostra se ele está ativo.

## Configuração

As configurações são alteradas nos cartões da janela de configurações e salvas imediatamente (o cartão **Vídeo**, exceto a super-resolução, passa a valer depois de reiniciar).

| Cartão | Item | Padrão |
|---|---|---|
| Geral | Modo de repetição · Reprodução aleatória | Sem repetição · Desativado |
| | Salvar lista de reprodução · Continuar de onde parou | Lista + último arquivo · Ativado |
| | Manter a velocidade de reprodução · Passo de velocidade | Desativado · 0.1x |
| | Adicionar automaticamente arquivos da pasta | Somente arquivos relacionados |
| | Se já estiver em execução | Reproduzir na janela aberta |
| | Captura de tela (pasta · formato) | Área de Trabalho · JPG |
| | Tamanho da janela ao reproduzir · Sempre visível | Manter o último tamanho · Desativado |
| | Visualização na barra de busca | Ativado |
| | Barra de título · Barra de controle | Ocultar automaticamente 2 s · Ocultar automaticamente 2 s |
| | Idioma | Sistema (formato regional do Windows) |
| Vídeo | Decodificação por hardware · Driver de saída · API gráfica · Sincronização de exibição · Ampliador de imagem · Desentrelaçamento | Automático (seguro) · Alta qualidade · Automático · Reamostragem de exibição · Lanczos · Automático |
| | Super-resolução (VSR) | Não usar |
| Áudio | Dispositivo de saída · Volume padrão | Automático · 100 |
| | Usar normalização de volume · Intensidade da normalização | Ativado · Média |
| Legendas | Mostrar legendas por padrão · Carregar legendas externas automaticamente | Ativado · Nomes que contêm o nome do vídeo |
| | Idiomas de legenda preferidos | Idioma da interface + inglês |
| | Fonte · Negrito | (Padrão) · Desativado |
| | Legendas (tamanho · cor do texto) | 55 · Branco |
| | Contorno (espessura · cor) · Sombra | 3 · Preto · 0 |
| | Posição (posição vertical · alinhamento) | 100 · Centro |
| | Preferir o estilo do arquivo de legenda | Desativado |
| | Legendas automáticas · Traduzir para | Desativado · Não traduzir |
| Tipos de arquivo | Registro por extensão · Seletor de aplicativo padrão | O instalador registra os tipos comuns |
| Atalhos | Teclas para 36 ações · suas próprias teclas de avanço, volume e velocidade · Redimensionar mantendo a proporção | Tabela acima · Shift + arrastar |
| Mouse | Clique simples · Clique duplo · Botão do meio · Roda para cima/para baixo · Botão Voltar/Avançar | Não fazer nada · Tela cheia / restaurar · Não fazer nada · Aumentar volume / Diminuir volume · Não fazer nada |

As configurações e a lista de reprodução ficam na mesma pasta do programa, então mover a pasta portátil leva tudo junto. A janela de configurações é sempre escura, como o player.

O idioma da interface segue de início o formato regional do Windows; mude em Configurações → **Geral → Idioma** e a mudança vale na hora. Os idiomas disponíveis são coreano, inglês, alemão, japonês, francês, chinês (simplificado e tradicional), holandês, sueco, dinamarquês, norueguês, espanhol, italiano, português (Brasil e Portugal), árabe, polonês, turco, indonésio, vietnamita, híndi, russo e tailandês; os demais idiomas aparecem em inglês.

## Requisitos

- Windows 10 ou Windows 11, **64 bits**
- macOS 11 ou posterior (Apple silicon · Intel)
- Nenhum codec ou componente adicional precisa ser instalado.
- As legendas automáticas precisam de conexão com a internet para baixar uma vez os arquivos de dados (2,4 GB) e, no Windows, de uma CPU compatível com AVX2. A tradução precisa de conexão com a internet e de uma conta do ChatGPT.

## Atualizações

O KPlayer **não** se atualiza sozinho. Ao iniciar, ele verifica se há uma nova versão e mostra um aviso; se você optar por obtê-la, a página de download é aberta e o programa é fechado. Novas versões são publicadas manualmente após verificação interna e anunciadas na [página do KPlayer](https://kilho.net/kplayer). Veja o [aviso sobre a política de atualizações](https://en.kilho.net/archives/notice/2940).

## Licença

O programa KPlayer é **Freeware**. Use-o gratuitamente em qualquer lugar — no trabalho, em casa, em órgãos públicos e em escolas — e redistribua-o livremente em qualquer lugar.

Os componentes de código aberto usados, incluindo o mecanismo de reprodução libmpv (LGPL), e suas licenças podem ser vistos em Configurações → **Sobre**.

## Links

- Site: <https://kilho.net/kplayer>
- Fórum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
