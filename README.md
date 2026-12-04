# Aesyl Pack

Repositório de distribuição do modpack do **Aesyl**, um servidor modded de Minecraft Java Edition 1.20.1 (Forge 47.4.10).

Este repositório distribui o pack pelas Releases: os mods, as configurações, os resource packs e os shaders do servidor, junto com um `manifest.json` que lista cada arquivo com o seu SHA-256. O **Aesyl Launcher** e o atualizador de pack leem esse manifesto para manter a instância do jogador na mesma versão do servidor.

> ## ATENÇÃO: o launcher apaga os seus arquivos extras
>
> Desde o **Aesyl Launcher 0.9.3**, tudo o que não faz parte do pack nas pastas `mods`, `resourcepacks` e `shaderpacks` é **apagado de vez, sem recuperação**. Isso inclui **mods, resource packs e shaders que você mesmo colocou**, além de arquivos de ajuste de shader guardados nessas pastas.
>
> **Antes de atualizar, jogar ou reparar, copie para fora da pasta do jogo o que quiser manter.**
>
> - O launcher mostra a lista e pede confirmação antes de apagar. Se você marcar para não perguntar de novo, as próximas remoções são feitas sem aviso.
> - A antiga pasta `_removidos`, de versões anteriores, também é apagada na primeira atualização ou partida bem-sucedida com internet.
> - Sem internet nada é apagado na hora: o que precisa sair vai para `_removidos` e é apagado na próxima sincronização com conexão.
> - Se a atualização falhar ou for cancelada, ou se o jogo estiver aberto, nada é apagado.
> - Shaders opcionais desmarcados e o Modo Desempenho também apagam os arquivos correspondentes; marcar de novo (ou desligar o modo) baixa outra vez.

## Versão atual

**Pack 0.1.100** (04/12/2026): Minecraft 1.20.1, Forge 47.4.10, Java 17. O manifesto lista 325 arquivos (cerca de 1 GB): mods, configurações, resource packs e 2 shaders opcionais.

## Como jogar

Use o **Aesyl Launcher** para Windows, versão 0.9.3. O instalador está na Release [`launcher`](https://github.com/kyazib33-maker/aesyl-pack/releases/tag/launcher) deste repositório:

- Arquivo: `Aesyl-Launcher_0.9.3_x64-setup.exe`
- SHA-256: `eab0ed61a2fe2e7fa4ec4997cd667a978b09d9ce21e1e44c5bcd780b4f0b919a`

Quem já tem o launcher instalado recebe o aviso de atualização ao abri-lo.

## Como funciona

- Cada Release `pack-vX.Y.Z` contém o `manifest.json` completo e os arquivos novos ou alterados; o manifesto aponta para Releases anteriores no que não mudou.
- A Release mais recente (`latest`) é a versão atual. O manifesto dela fica em:
  `https://github.com/kyazib33-maker/aesyl-pack/releases/latest/download/manifest.json`
- O cliente só baixa o que mudou, confere o SHA-256 de cada arquivo e apaga das pastas gerenciadas o que não faz parte do pack (veja o aviso acima).
- Mundos, capturas de tela, opções, lista de servidores e configs não são apagados. As configs distribuídas pelo pack podem ser sobrescritas pela versão do servidor.
- A Release `launcher` é separada: guarda o instalador e o arquivo de atualização automática do launcher.

## Requisitos

- Uma cópia legítima do Minecraft Java Edition.
- Java 17.
- Forge 47.4.10 para Minecraft 1.20.1.
- Pelo menos 12 GB de RAM no computador (o pack é pesado). O manifesto recomenda 8 GB reservados para o jogo, com mínimo de 6 GB.

## O que este repositório não contém

- Nenhum arquivo do jogo da Mojang (cliente, assets ou bibliotecas).
- Nenhum segredo, senha, token ou dado de jogadores.

## Aviso

Este é um projeto de comunidade. **Não é um produto oficial do Minecraft e não é afiliado nem endossado pela Mojang Studios ou pela Microsoft.** Minecraft é uma marca registrada da Mojang Studios.

Cada mod do pack pertence aos seus respectivos autores e segue a licença original deles.
