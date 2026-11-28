![Azure Dreams — Tradução PT-BR · Setor 16](docs/img/banner.jpg)

# Azure Dreams — Tradução PT-BR

Tradução completa de **Azure Dreams** (PlayStation, Konami, 1998) para o
português do Brasil, feita pelo **Setor 16**.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

O pacote traz o patch em dois formatos (xdelta e PPF 3.0), o `LEIAME.txt`
com todas as instruções e alguns prints. Nenhum arquivo do jogo é
distribuído: você aplica o patch na sua própria imagem do disco.

## O que foi traduzido

- Todo o texto: diálogos da cidade e da Torre, eventos, menus, itens,
  magias, monstros, mensagens de batalha e o Livro dos Monstros.
- Tela de nome (com acentos no teclado), cartão de memória, menu de opções,
  tela de carregamento e minijogos.
- Gráficos com texto: menu da Torre, título, HUD da Torre, ícones de loja e
  de Sim/Não.
- A abertura narrada, legendada em português dentro do próprio vídeo.
- A fonte ganhou á à â ã é ê í ó ô õ ú ç.

As decisões de tradução e as poucas adaptações estão listadas, com o
original ao lado, na seção 5 do [LEIAME.txt](LEIAME.txt).

## Como aplicar

Você precisa da imagem americana **Azure Dreams (USA) [SLUS-00614]**, em
.bin/.cue com uma faixa:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.bin`, 298.576.992 bytes) | `7B0C5F60` | `fab68454be5e4e48f7a43ac797cc8c47325c6a20` |
| Traduzida v1.1 | `38D488E3` | `579227e4bc5646632ace31a7d9cb93df51050238` |

Aplique o `.xdelta` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador), o Delta Patcher ou o `xdelta3`. Também há um `.ppf` para
quem prefere o PPF-O-Matic. O passo a passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude Opus (Anthropic):** primeira versão do texto, em lotes, com o
  inglês e o japonês do disco lado a lado; propostas de adaptação; engenharia
  reversa e as ferramentas deste repositório.
- **Gemini (Google):** segunda opinião sobre parte dos lotes.
- **Revisão humana (Epion):** todas as decisões de adaptação, o glossário,
  a revisão do texto e os testes no emulador.

A revisão **não é total**: o jogo ainda não foi zerado com a tradução.
Achou um erro? [Abra uma issue](../../issues) dizendo onde foi e, se puder,
com um print.

## Este repositório

Aqui ficam as ferramentas e a documentação técnica, para consulta e para
quem quiser estudar ou traduzir o jogo para outra língua:

- `tools/`: extração e reinserção do texto, reempacotamento de ponteiros,
  fonte com acentos, gráficos, legendas do vídeo, montagem da ISO e geração
  dos patches (Python 3, Pillow, numpy).
- `docs/`: formato do texto e dos opcodes, fonte, espaço livre no
  executável e o levantamento dos gráficos.

O roteiro, os gráficos e qualquer outro material do jogo **não** estão
aqui. As ferramentas esperam a imagem extraída com `dumpsxiso` e os
arquivos de trabalho locais.

## Créditos

- **Epion** (Setor 16): direção do projeto, revisão, adaptação e testes.
- Agradecimentos: forestbelton e colaboradores (descompilação *azure*), m35
  (jPSXdec), Lameguy64 (mkpsxiso), Stenzek e colaboradores (DuckStation).

O código deste repositório está sob a [licença MIT](LICENSE). Azure Dreams
e todo o seu conteúdo pertencem à Konami. Esta é uma tradução de fã, sem
fins lucrativos e sem relação com a Konami.

---

### English

Complete Brazilian Portuguese translation of *Azure Dreams* (PS1, USA
SLUS-00614) by Setor 16. Download the patch (xdelta / PPF) from
[Releases](../../releases/latest); apply it to the USA .bin (CRC32
`7B0C5F60`). Made with AI assistance (Claude Opus for the draft, tools and
reverse engineering; Gemini for a second-opinion review) under human
direction and review; the review is not complete yet, as the game has not
been beaten with the patch. Tools are MIT-licensed; no game data is
included.
