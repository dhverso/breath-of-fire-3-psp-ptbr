![Breath of Fire III — Tradução PT-BR](imagens/banner.png)

# 🐉 Breath of Fire III (PSP) — Tradução PT-BR

![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009c3b)
![Plataforma](https://img.shields.io/badge/plataforma-PSP-ce181e)
![Versão do jogo](https://img.shields.io/badge/vers%C3%A3o%20do%20jogo-Europa-555)
![Release](https://img.shields.io/github/v/release/dhverso/breath-of-fire-3-psp-ptbr?include_prereleases&label=patch)
![Uso](https://img.shields.io/badge/uso-n%C3%A3o--comercial-c0392b)

Tradução de fã do **Breath of Fire III** (PSP, versão europeia).
**Tradução completa para o português do Brasil**, com história, diálogos, menus, magias, itens, equipamentos,
monstros, lugares e imagens com texto em português.

*Feita por fãs, para fãs. Gratuita, sem fins lucrativos e sem nenhuma ligação com a Capcom (veja o aviso legal no
fim desta página).*

> ✅ O jogo inteiro está traduzido. Se achar algum problema, abra uma [issue](../../issues).

## 🖼️ Imagens

| | |
|---|---|
| ![Tela inicial](imagens/fotos/06.jpg) | ![Conversa](imagens/fotos/07.jpg) |
| Tela inicial | Conversa |
| ![Menu do jogo](imagens/fotos/08.jpg) | ![Luta](imagens/fotos/09.jpg) |
| Menu do jogo | Luta |
| ![O golpe Soprinho](imagens/fotos/11.jpg) | ![Opções](imagens/fotos/12.jpg) |
| O golpe Soprinho | Opções |

## 📥 Download

**[⬇️ Baixar a tradução](../../releases/latest)** (página da versão mais recente). Dentro do zip vem o patch (`.xdelta`)
e um guia `LEIA-ME.txt`. Como aplicar: veja **💾 Instalação** abaixo.

## 🎮 O que foi traduzido

- **História, conversas e placas**, inclusive os nomes de quem fala.
- **Menus, luta, lojas, descrições e avisos.**
- **Itens, equipamentos, magias, habilidades, genes, monstros, mestres e lugares.**
- **Imagens com texto:** tela de título, quadros dos menus e da luta, placas e balões do mapa, telas e avisos da pesca.
- **Acentos:** as fontes do jogo ganharam as letras acentuadas do português.

### Alguns exemplos

- **Magias:** *Heal → Alívio · Rejuvenate → Cura · Burn → Queimadura · Thunder Clap → Trovejar*
- **Lugares:** *Cedar Woods → Floresta dos Cedros · Junk Town → Vila Sucata · Ogre Road → Estrada do Ogro*
- **Os nomes próprios seguem a versão em inglês**, e o japonês serviu de apoio para o sentido das falas.

## 🚫 O que não foi traduzido (de propósito)

| O quê | Por quê |
|---|---|
| Nomes próprios (Ryu, Nina, Rei…) | São nomes. |
| Logotipos (inclusive "FISHING ver."), direitos autorais e "Fin" | Arte e marcas registradas. |
| Botões START e SELECT | É o nome dos botões do aparelho. |
| Letras dos créditos | Ficam como no original. |
| Letreiros desenhados no cenário | Fazem parte da arte do jogo. |
| Teclado de nome sem acentos | O teclado do jogo original não tem essas letras. |

**Pode aparecer em inglês:** o "NEW TITLE" no título dos poemas da vila das fadas (é assim no jogo original em
inglês) e o conteúdo enviado a outro PSP pela opção de compartilhar (não testado).

## 💿 O que você precisa

- A sua **própria cópia** do jogo, versão **europeia** de PSP, em formato `.iso`. **Este projeto não distribui o jogo.**
- O emulador **[PPSSPP](https://www.ppsspp.org)**. A tradução foi feita e testada nele e **não foi testada num PSP de
  verdade**: no console, os nomes e menus em português podem não funcionar ou o jogo pode travar.

> **Nota:** a versão europeia foi escolhida porque é a única de PSP em inglês. A outra versão de PSP é a japonesa, que não
> serve.

Confira se a sua ISO é a certa (sem modificação):

| | |
|---|---|
| CRC32 | `63A2B884` |
| MD5 | `56036ebdbdb5bae40cde681baa1b9c9c` |
| SHA-1 | `67bc068408616a5aca49649329e784e32d4afdbe` |
| Tamanho | 403.374.080 bytes |

## 💾 Instalação

Aplique o `.xdelta` na sua ISO europeia. O resultado é uma ISO nova, um pouco maior; guarde a original.

- **🖥️ No PC:** use o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher): em *Original file* escolha a sua
  ISO, em *XDelta patch* escolha o `.xdelta` e clique em *Apply patch*. Ele grava por cima do arquivo escolhido, então
  **trabalhe numa cópia** da ISO.
- **⌨️ Pela linha de comando:** `xdelta3 -d -s "original.iso" ARQUIVO.xdelta "Breath of Fire III PT-BR.iso"` (troque `ARQUIVO.xdelta` pelo nome do
  arquivo que veio no zip)
- **🎮 Onde jogar:** abra a ISO nova no PPSSPP. No PPSSPP do celular, aplique o patch no computador e copie a ISO nova para o
  celular (a tradução não foi testada no celular).
- **Para atualizar** a partir de uma versão anterior, aplique o patch novo na **ISO europeia original**, não na já
  traduzida.

## 🔒 Segurança

- Baixe a tradução **só pela página de [Releases](../../releases) deste repositório**.
- Faça backup do seu save antes de jogar.
- Os arquivos do programa do jogo (`EBOOT.BIN` e `BOOT.BIN`) ficam iguais no disco. Os nomes, os menus e algumas
  instruções que moram neles são trocados na memória, por arquivos de dados da tradução, enquanto o jogo roda.

## ❓ Não funcionou?

| Sintoma | Causa provável |
|---|---|
| O programa diz que o arquivo não confere | A ISO não é a europeia sem modificação, ou já está traduzida. Confira o CRC32 ou o MD5 acima. |
| Textos em inglês ou letras trocadas | Você carregou um *save state* do emulador. Feche o jogo, abra de novo e continue pelo save feito no próprio jogo. |
| Travamento ou tela preta | Abra uma issue dizendo onde aconteceu e em qual aparelho ou emulador. |

## 🐞 Achou um erro?

Abra uma [issue](../../issues/new/choose) usando o formulário "Erro na tradução". Informe a versão do patch, o lugar do
jogo e, se puder, mande um print. Toda correção de português também é bem-vinda.

## 🙏 Créditos

- **Tradução, revisão e ferramentas:** [DHverso](https://github.com/dhverso).
- **Acompanhe o DHverso:** [site](https://dhverso.com.br), [YouTube](https://www.youtube.com/@dhversobr) e [X](https://x.com/dhverso).
- **Fonte livre** usada no banner: Cinzel (licença OFL).

**Como foi feita:** a tradução usou ferramentas de IA, com revisão, seguindo o texto em inglês com o japonês de apoio,
com o contexto da história e o jeito de falar de cada personagem. Se achar uma frase estranha, abra uma
[issue](../../issues), porque toda sugestão ajuda.

## ⚖️ Aviso legal e uso

- Esta é uma **tradução feita por fãs, para fãs**, **gratuita** e **sem fins lucrativos**.
- **Não temos nenhuma ligação** com a Capcom, a Sony ou qualquer outra empresa envolvida no jogo. O projeto não é
  oficial, nem aprovado ou apoiado por elas.
- *Breath of Fire III* e todos os nomes, marcas e personagens pertencem aos seus donos (© CAPCOM).
- O pacote contém **só o patch (`.xdelta`)** com as diferenças da tradução e **não funciona sem uma cópia do jogo
  original**. O jogo não é distribuído aqui: não peça nem compartilhe ISOs neste repositório.
- Pode usar e compartilhar o patch à vontade, **de graça**. Ele **não pode ser vendido** nem monetizado. Se alguém cobrou
  por ele, você foi enganado. Veja [LICENSE.txt](LICENSE.txt).
- Se você é detentor de algum direito e quer que algo seja retirado, abra uma issue ou entre em contato pelo GitHub.

Apoie a franquia comprando os jogos oficiais.
