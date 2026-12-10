# Guia de design dos sites demo

Este guia é a referência visual de todo site demo criado neste repositório.
Ele resume o que funciona nas referências escolhidas pelo Gustavo. **Não copie** código,
textos, logos ou imagens desses sites: use só os princípios.

Referências: motionsites.ai · bdsn.club · brand.dropbox.com/color · eszterbial.com ·
apple.com · unseen.co · rive.app · uncommondesign.group

---

## 1. Regras que valem para todo demo

1. **Mobile primeiro.** O dono da loja abre o link pelo Instagram, no celular. Teste em 375 px antes de tudo.
2. **Tipografia é o visual principal.** Títulos enormes, tracking negativo, poucas palavras. O site
   precisa impressionar mesmo sem fotos (não usamos fotos da loja).
3. **Uma ideia por tela.** Seções altas e respiradas (padding vertical de 96 a 160 px no desktop,
   64 a 96 px no celular), cada uma com um título curto e uma ação.
4. **Movimento discreto e rápido:** revelar elementos ao rolar, faixa de texto correndo (marquee)
   e hover nos cards. Nada que trave o celular. Sempre respeite `prefers-reduced-motion`.
5. **CTA sempre à mão:** botão de WhatsApp fixo no canto no celular, e "Falar no WhatsApp" no hero.
6. **Cor com intenção (princípio Dropbox):** 1 cor principal da loja + neutros + no máximo 1 acento.
   A cor sai da identidade da loja (cor do logo/Instagram) ou do segmento. Contraste mínimo WCAG AA.
7. **Sem libs pesadas.** Um único `index.html` com CSS e JS internos. Pode usar Google Fonts.
8. **Honestidade:** faixa "Proposta de site criada por Gustavo Rubens — demonstração" no topo,
   `<meta name="robots" content="noindex">`, nada de depoimentos, notas, preços ou prêmios inventados.

---

## 2. Três direções visuais (escolha uma por loja)

Varie entre as direções e as fontes de um dia para o outro. Dois demos do mesmo dia não devem parecer iguais.

### A) Editorial claro (inspirado em bdsn.club e eszterbial.com)
**Para:** moda, óticas, salões, estética, estúdios, floriculturas, presentes.
- Fundo off-white ou bege (`#F4F1EC`, `#E6E1DD`), texto quase preto (`#1A1A1A`).
- Título gigante em caixa alta, fonte condensada ou grotesca pesada
  (Anton, Bebas Neue, Instrument Sans 700), `letter-spacing` de -2 a -4 px, 64 a 160 px no desktop.
- Contraste de estilos: uma palavra do título em **serifada itálica** minúscula
  (Playfair Display, Instrument Serif, Fraunces). Ex.: "ÓTICA *do* BAIRRO".
- Linhas verticais finas de grid no fundo (1 px, 8% de opacidade).
- Microtextos em caixa alta, 11 a 13 px, nos cantos (bairro, horário, "desde 2015" só se for real).
- Marquee com os serviços separados por "•".
- Botões retangulares com borda de 1 px e seta "→".

### B) Escuro premium (inspirado em motionsites.ai, rive.app e uncommondesign.group)
**Para:** academias, barbearias, oficinas, assistência técnica, eletrônicos, games, tatuagem, hamburguerias.
- Fundo `#0E0E0E` a `#121212`, texto `#F5F5F5`, secundário `#ABABAB`.
- Título 900 em caixa alta, tracking -2 px, 48 a 96 px. Uma palavra destacada em
  gradiente com brilho (`background-clip:text` + `text-shadow` suave) ou em itálico.
- Eyebrow: pequena pílula acima do título (borda colorida, 11 px, caixa alta).
- Botão principal em pílula branca com texto escuro; secundário em pílula escura com borda sutil.
- Cards com borda `rgba(255,255,255,.08)`, cantos 16 a 20 px, leve gradiente radial da cor da loja.
- Chips/filtros arredondados para categorias de produtos ou serviços.
- Fontes: Geist, Inter, Space Grotesk; para nichos tech/games, um display como Orbitron só nos títulos.

### C) Produto limpo (inspirado em apple.com)
**Para:** padarias, açaí, confeitarias, pet shops, papelarias, materiais de construção, farmácias de bairro, mercadinhos.
- Fundo branco e cinza bem claro (`#F5F5F7`) alternados por seção.
- Cada bloco: título curto (40 a 80 px, peso 600), uma frase de apoio, dois links ("Ver no WhatsApp ›" e "Como chegar ›").
- Blocos grandes empilhados e um grid de "tiles" coloridos (2 colunas no desktop, 1 no celular)
  com ilustrações em CSS/SVG simples no lugar de fotos.
- Cor vem das tiles: cada tile em um tom da paleta da loja.
- Fontes: Inter ou Plus Jakarta Sans, títulos 600 a 700, tracking -1 px.

---

## 3. Estrutura de seções

1. Faixa de demonstração (fina, fixa no topo)
2. Header: nome da loja (em texto estilizado, não um logo copiado), 3 ou 4 links e botão WhatsApp
3. Hero: eyebrow, título grande, 1 frase, 2 botões, e um detalhe visual (forma SVG, gradiente, marquee)
4. Marquee de serviços/produtos
5. Sobre: 2 ou 3 frases com informações públicas; se não houver, texto genérico do segmento sem inventar fatos
6. Serviços/produtos em cards (genéricos do segmento quando não houver dados, sem preços)
7. "Como funciona" ou diferenciais, em 3 passos numerados (01, 02, 03), estilo unseen/rive
8. Horário e endereço (só se forem públicos), com mapa do Google incorporado pelo endereço
9. CTA final grande: "Vamos conversar?" + WhatsApp + Instagram
10. Rodapé simples + botão WhatsApp flutuante

---

## 4. Movimento (copie o padrão do `_base/index.html`)

- Revelar ao rolar: `IntersectionObserver` adiciona `.in`; elementos sobem 24 px e aparecem em 600 ms.
- Título do hero entra palavra por palavra (atraso de 60 ms entre palavras).
- Marquee em CSS puro (`@keyframes` com `translateX(-50%)` e o conteúdo duplicado).
- Hover em cards: subir 4 px e realçar a borda; em botões, a seta anda 4 px.
- Loader com contador de porcentagem (estilo eszterbial) é opcional e deve durar no máximo 0,8 s.
- `@media (prefers-reduced-motion: reduce)` desliga tudo isso.

---

## 5. Checklist antes do push

- [ ] Abre bem em 375 px e em 1440 px, sem rolagem horizontal
- [ ] Faixa de demonstração e `noindex` presentes
- [ ] Nenhuma foto, logo ou texto copiado; nenhum dado inventado
- [ ] Links de WhatsApp (`https://wa.me/55DDDNUMERO`) e Instagram corretos
- [ ] Direção (A/B/C) e fontes diferentes dos outros demos do mesmo dia
