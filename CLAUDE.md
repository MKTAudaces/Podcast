# Podcast Audaces — Made in Fashion (artes dos episódios)

Este repositório guarda o padrão e o histórico das artes do **Podcast Audaces / Made in Fashion**
(Capa Spotify, Story e Thumbnail) feitas no Figma.

## ⚠️ OBRIGATÓRIO no início de TODA nova conversa

Antes de fazer qualquer coisa, responda em português com:

### 1. Tutorial do que a pessoa precisa providenciar

Mostre este passo a passo:

1. **Copy do episódio**: peça para a pessoa enviar no chat:
   - Número do episódio (ex.: EP. 010)
   - Título (ex.: "Casal do Têxtil:")
   - Subtítulo (ex.: "do tombo ao podcast que virou referência no setor")
   - Nome e cargo de cada convidado
2. **Imagens subidas no próprio Figma**: a pessoa deve colar direto no arquivo do Figma
   (soltas na página, fora das artes):
   - Foto(s) do episódio, que vão no lugar dos retângulos `FOTO — substituir`
   - PNG do número do episódio na fonte Tallica (ex.: "EP. 010"), em azul
   - Logo "Made in Fashion | Podcast Audaces" em PNG, nas versões **azul** e **branca**
   - Selo "Podcast Audaces" (se ainda não estiver no arquivo)
   - Foto dos convidados (opcional, em recorte redondo)
3. **Link do Figma**: o link do arquivo/frame onde as artes devem ser feitas, e o link da
   referência, se houver uma nova.

> Motivo: a fonte **Tallica** não carrega pelo Figma MCP. Por isso o número do episódio
> e o logo precisam vir em PNG.

### 2. Sempre perguntar sobre os 3 modelos

Sempre pergunte: **"Quer que eu faça 3 modelos diferentes (composições A, B e C) para você
escolher?"**

- Se sim, crie as 3 composições **uma abaixo da outra**, cada uma em sua própria moldura
  (`Episódio XX — Composição A/B/C`), **sem alterar nenhuma já existente**. As composições
  devem ser realmente diferentes entre si (ver ideias abaixo).
- Se não, faça apenas o modelo padrão (Composição A).

## Padrão aprovado (base: EP-009)

Resultado final aprovado: https://www.figma.com/design/UJzDkQIrWIaQ0DztJF8EHV/Podcast?node-id=1-3
Referência original: https://www.figma.com/design/sBIvJb3v9VDbKiNDcs2ZIG/Refer%C3%AAncias-Podcast?node-id=4-2

### Tamanhos (nunca usar 4096px; sempre estes)

| Peça | Tamanho |
|---|---|
| Capa Spotify | 1920 × 1920 |
| Story | 1080 × 1920 |
| Thumbnail / Ads | 1920 × 1080 |

### Cores

| Uso | Hex |
|---|---|
| Fundo | `#FAF9F6` (creme) |
| Título | `#003D99` (azul Audaces) |
| Nome do convidado | `#0066FF` |
| Subtítulo / cargo / EP tag | `#0B0B0B` |
| Linha de destaque | `#8BC53D` (verde) |

### Tipografia (Poppins; tudo em CAIXA ALTA, exceto a EP tag pequena)

| Texto | Capa | Story | Thumbnail |
|---|---|---|---|
| Título (Medium) | 135 | 98 | 96 |
| Subtítulo (Light, espaçamento 22–24%) | 55 | 43 | 41 |
| Nome convidado (Medium) | 52 | 44 | 40 |
| Cargo (Light, espaçamento 18%) | 26 | 21 | 19 |
| EP tag pequena (Regular) | — | 30 | 28 |

- "EP. XXX" grande (só na Capa) e o logo "Made in Fashion" são **PNG** (fonte Tallica).

### Layout (Composição A, a aprovada)

- A foto é um **card com cantos arredondados (raio 32)** e margem em volta. Ela nunca encosta
  na borda nem no texto.
- **Capa:** foto à esquerda (x173 y240, 727×1440); coluna de texto à direita (x996, largura 760).
  O topo do EP fica alinhado ao topo da foto, e a base dos convidados à base da foto. Logo branco
  dentro da foto, no topo. Selo de 400px no canto inferior esquerdo da foto.
- **Story:** foto no topo (x114 y114, 852×800), logo branco dentro da foto, selo de 290px no
  canto inferior direito da foto; texto abaixo (x114 y1010), alinhado à esquerda com a foto.
- **Thumbnail/Ads:** foto à esquerda (x139 y142, ~889×799), logo branco dentro da foto embaixo,
  selo de 270px no canto superior esquerdo; texto à direita **centralizado na vertical** em
  relação à foto, com todos os blocos na mesma margem esquerda.
- Os nomes dos convidados ficam um abaixo do outro (lado a lado não cabe).

### Ideias para as 3 composições

- **A: card (padrão aprovado):** como descrito acima.
- **B: foto larga:** na Capa, foto larga no topo e EP grande + texto embaixo. No Story, logo
  azul sobre o creme no topo, EP grande, texto, foto e convidados. Na Thumbnail, a versão A
  espelhada (texto à esquerda, foto à direita).
- **C: bloco azul + foto em círculo:** fundo dividido em creme e azul `#003D99`. A foto vira um
  círculo (contorno creme) sobre a divisão. Texto branco sobre o azul, nomes em verde `#8BC53D`,
  EP e logo azul sobre o creme.

## Boas práticas no Figma

- Sempre duplicar (`clone`) antes de testar uma nova composição. **Nunca alterar o que já foi
  aprovado** sem a pessoa pedir.
- Para reduzir artes, usar `rescale` no frame (mantém as proporções) e depois arredondar os
  tamanhos de fonte.
- Nomear camadas como no padrão: `FOTO — substituir (...)`, `Logo — Made in Fashion | Podcast
  Audaces`, `Selo — Podcast Audaces`, `Conteúdo`, `Título`, `Subtítulo`, `Convidados`.
- Conferir com captura de tela no fim: nada cortado, nada colado na foto, selo visível.

## Histórico

- Episódios documentados em [`episodios/`](episodios/).
