<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/imagens/banner-escuro.webp">
    <img src=".github/imagens/banner-claro.webp" alt="STR Core: otimizador de Windows 10 para Valorant" width="100%">
  </picture>
</p>

O **STR Core** deixa o Windows 10 pronto para jogar Valorant. Ele lê as peças do seu PC, mostra o que dá para melhorar e aplica só o que você ligar. O valor original de cada ajuste fica guardado, então dá para voltar atrás quando quiser.

> **Placas de vídeo:** até o momento, trabalhamos somente com placas **NVIDIA**. O suporte a placas **AMD** vai chegar em futuras atualizações.

## Baixar

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/imagens/baixar-completo-escuro.webp"><img src=".github/imagens/baixar-completo-claro.webp" alt="STR Core completo: o app inteiro, para quem vai instalar do zero. Em breve." width="400"></picture>
  <a href="https://github.com/vitecoseller/STR-APP/raw/main/baixar/STR-UPDATE.exe"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/imagens/baixar-update-escuro.webp"><img src=".github/imagens/baixar-update-claro.webp" alt="STR UPDATE: atualiza o app que você já tem, sem instalar de novo. Baixar." width="400"></picture></a>
</p>

### STR UPDATE

<!-- link -->
**[Baixar o STR UPDATE 2.3.0](https://github.com/vitecoseller/STR-APP/raw/main/baixar/STR-UPDATE.exe)** (11 MB)
<!-- /link -->

Atualiza a 1.4 e a 2.2.0 sem precisar instalar o app de novo.

1. Baixe no PC e abra o `STR-UPDATE.exe`.
2. Se o navegador ou o Windows avisar que não conhece o arquivo, escolha **Manter** ou **Mais informações** e **Executar assim mesmo**. O aviso aparece porque ele não tem assinatura paga.
3. Ele acha o STR Core sozinho. Clique no botão amarelo e espere terminar.

A senha, os ajustes aplicados, o Desfazer e as Ferramentas continuam como estão. Se algo falhar, a versão antiga volta sozinha. Depois dessa, as próximas versões chegam pelo botão **Atualizar**, dentro do app.

<details>
<summary>Conferir se o arquivo é o original</summary>

No PowerShell, na pasta do arquivo, rode `Get-FileHash STR-UPDATE.exe`. O SHA-256 tem que ser este:

<!-- sha -->
`bb1b0e157749bc3e3bc1d753f922cc9af5585bb1e789c5daf573bab2c5864cb6`
<!-- /sha -->

</details>

<!-- novidades -->
## Novidades da 2.3.0

- **FPS Boost.** Tela nova com 20 opções e dois modos de um toque. Cada pessoa liga o que quiser.
- **Só Valorant.** O PC reinicia só com o jogo, o Riot Client e o Discord. Reiniciou de novo, volta ao normal.
- **Turbo com o jogo aberto.** Fecha o que atrapalha quando o Valorant abre e devolve tudo quando ele fecha.
- **Cara nova.** Menu fixo, busca, gráficos lisos, abertura e papel de parede novos.
- **Medição ao vivo.** A linha do FPS anda durante a partida e marca cada travada.
- **Botão Atualizar.** As próximas versões chegam por aqui, sem baixar o app de novo.
- **Correções.** O STR Low Input não desliga mais o descanso do processador em PC com duas threads por núcleo.
<!-- /novidades -->

## Telas

<p align="center">
  <img src=".github/imagens/tela-fps-boost.webp" alt="FPS Boost: cada desenho é uma opção que você liga ou desliga" width="100%">
</p>
<p align="center">
  <img src=".github/imagens/tela-so-valorant.webp" alt="Modo Só Valorant: o que continua aberto e o que some até reiniciar" width="400">
  <img src=".github/imagens/tela-energia.webp" alt="Energia: os planos STR comparados com o plano comum do Windows" width="400">
  <img src=".github/imagens/tela-monitoramento.webp" alt="Monitoramento: o FPS de uma partida de exemplo, com as travadas marcadas" width="400">
  <img src=".github/imagens/tela-windows.webp" alt="Windows e Regedit: tema, papel de parede e ajustes do sistema" width="400">
  <img src=".github/imagens/tela-formatacao.webp" alt="Formatação em quatro etapas" width="400">
  <img src=".github/imagens/tela-hardware.webp" alt="Hardware: o que o app lê e ajusta em cada peça" width="400">
</p>

## O que ele faz

| Área | O que tem |
| :-- | :-- |
| **FPS Boost** | 20 opções com dois modos de um toque: FPS Boost e Capado no máximo |
| **Energia** | Planos próprios, com o indicado para o seu processador |
| **Só Valorant** | O PC reinicia só com o jogo, o Riot Client e o Discord. Também tem Modo Campeonato, configuração do jogo e dos pros |
| **Monitoramento** | FPS, quedas e travadas da partida, antes e depois |
| **Windows** | Ajustes do sistema, limpeza, privacidade e remoção dos apps que vêm com ele |
| **Hardware** | Placa de vídeo, processador, input lag, rede, periféricos, áudio, SSD, temperatura, memória, BIOS e drivers |
| **Proteção** | Ponto de restauração, desfazer item a item e ajustes salvos para reaplicar de uma vez |
| **Instalação** | Formatação guiada, pós-formatação e os programas essenciais |

## Como usar

1. Abra o STR Core e aceite o pedido de administrador do Windows.
2. Em **Proteção**, crie um ponto de restauração.
3. Em **Monitoramento**, meça uma partida antes de mudar qualquer coisa.
4. Em **FPS Boost**, escolha o modo e clique em **Aplicar**. Para ir por partes, use o **Passo a passo**, no Início.
5. Reinicie quando o app avisar e meça de novo no mesmo mapa. O Início mostra o antes e o agora.

## Antes de aplicar

- **Quase tudo tem desfazer.** Não têm volta a remoção de apps do Windows, a limpeza de arquivos e a formatação.
- **Vanguard intacto.** O STR Core não mexe no Vanguard, no TPM nem no Secure Boot.
- **O resultado muda de PC para PC.** Por isso o app tem como medir antes e depois.
- **O modo Só Valorant reinicia o PC.** Salve seus arquivos antes. Para sair dele, é só reiniciar de novo.
- **Overclock é por sua conta e risco.**

## Requisitos

- Windows 10 22H2, 64 bits
- Conta de administrador
- Placa de vídeo NVIDIA (AMD em futuras atualizações)
- Processador Intel ou AMD

<br>

<p align="center">
  <sub>© 2026 STR Core. Todos os direitos reservados.<br>
  Projeto independente, sem ligação com Riot Games, NVIDIA, AMD ou Microsoft.</sub>
</p>
