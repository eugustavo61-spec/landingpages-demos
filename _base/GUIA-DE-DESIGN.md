# Guia de design dos sites demo

Este guia é a referência visual de todo site demo criado neste repositório.
Ele resume o que funciona nas referências escolhidas pelo Gustavo. **Não copie** código,
textos, logos ou imagens desses sites: use só os princípios.

Referências: motionsites.ai · bdsn.club · brand.dropbox.com/color · eszterbial.com ·
apple.com · unseen.co · rive.app · uncommondesign.group · dois Reels enviados pelo Gustavo
(hero cinematográfico com foto em tela cheia e nome gigante por cima; produto que cresce
conforme a rolagem; rolagem suave).

---

## 1. Regras que valem para todo demo

1. **Mobile primeiro.** O dono da loja abre o link pelo Instagram, no celular. Teste em 375 px antes de tudo.
2. **Fotos grandes e chamativas + tipografia enorme.** O site tem que impressionar nos primeiros
   2 segundos: foto do segmento em tela cheia no hero, com o nome da loja gigante por cima.
   Mínimo de 6 fotos por demo, todas do banco em `_base/IMAGENS.md` (Pexels).
3. **Uma ideia por tela.** Seções altas e respiradas (padding vertical de 96 a 160 px no desktop,
   64 a 96 px no celular), cada uma com um título curto e uma ação.
4. **Movimento cinematográfico, mas leve:** zoom lento na foto do hero, rolagem suave (Lenis),
   fotos que aparecem com efeito cortina, parallax, vitrine que cresce com a rolagem e marquee.
   Nada que trave o celular. Sempre respeite `prefers-reduced-motion`.
5. **CTA sempre à mão:** botão de WhatsApp fixo no canto no celular, e "Falar no WhatsApp" no hero.
6. **Cor com intenção (princípio Dropbox):** 1 cor principal da loja + neutros + no máximo 1 acento.
   A cor sai da identidade da loja (cor do logo/Instagram) ou do segmento. Contraste mínimo WCAG AA.
7. **Sem libs pesadas.** Um único `index.html` com CSS e JS internos. Pode usar Google Fonts e o
   Lenis pelo jsDelivr (já está no modelo).
8. **Honestidade:** faixa "Proposta de site criada por Gustavo Rubens — demonstração" no topo,
   `<meta name="robots" content="noindex">`, nada de depoimentos, notas, preços ou prêmios inventados.
   Rodapé com "Fotos ilustrativas: Pexels". Nunca use fotos do Instagram/Google da loja.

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

## 3. Estrutura de seções (é a ordem do `_base/index.html`)

1. Faixa de demonstração (fina, fixa no topo)
2. Header transparente sobre o hero, que fica sólido ao rolar: nome da loja em texto, links e botão WhatsApp
3. **Hero cinematográfico:** foto horizontal do segmento em tela cheia, com zoom lento e degradê escuro.
   Nome da loja gigante embaixo à esquerda, frase curta + botões à direita (empilha no celular)
4. Marquee de serviços/produtos
5. Sobre: texto + foto vertical com parallax e efeito cortina
6. **Vitrine:** foto que começa pequena com cantos arredondados e cresce até ocupar a tela conforme
   a rolagem; uma frase de impacto aparece por cima no final
7. Serviços/produtos em cards com foto (zoom no hover)
8. Galeria horizontal de fotos (arrasta no celular)
9. "Como funciona" em 3 passos numerados
10. Horário, endereço e mapa (só dados públicos)
11. CTA final sobre foto escurecida: "Vamos conversar?" + WhatsApp + Instagram
12. Rodapé + botão WhatsApp flutuante

Pode remover ou reordenar uma seção quando não fizer sentido para a loja, mas mantenha hero,
vitrine, cards com foto e CTA final.

---

## 4. Imagens

Veja `_base/IMAGENS.md`: banco de fotos testadas por segmento, como montar as URLs e como buscar
fotos novas. Escolha fotos que conversem entre si (mesma luz e paleta) e com a cor da loja.

---

## 5. Checklist antes do push

- [ ] Abre bem em 375 px e em 1440 px, sem rolagem horizontal
- [ ] Faixa de demonstração e `noindex` presentes
- [ ] Pelo menos 6 fotos do Pexels, todas abrindo (status 200), nenhuma do Instagram/Google
- [ ] Nenhum logo ou texto copiado; nenhum dado inventado
- [ ] Hero, vitrine e CTA final legíveis (texto branco sobre foto com degradê)
- [ ] Links de WhatsApp (`https://wa.me/55DDDNUMERO`) e Instagram corretos
- [ ] Direção (A/B/C) e fontes diferentes dos outros demos do mesmo dia

---

## 6. Texturas e cor (post "Creative websites for designers": Tooooools, Pryzm, Khroma, Uncut)

- **Grão lo-fi (`.grao`):** ruído sutil animado por cima de fotos e degradês. Já vem no hero, no
  "Como funciona" e no CTA final. Dá o acabamento "filme" dos sites de designer.
- **Aurora (`.aurora`):** fundo de degradê de malha desfocado com --marca e --acento, mexendo devagar.
  Use em 1 seção por página (no modelo, "Como funciona"). Na direção B fica mais forte.
- **Paleta:** escolha --marca e --acento como par que conversa (a ideia do Khroma): um tom forte da
  loja e um acento quente ou complementar. Teste o contraste do texto sobre os dois.
- **Fontes com personalidade (espírito do Uncut, mas pelo Google Fonts):** Bricolage Grotesque,
  Unbounded, Syne, Familjen Grotesk, Big Shoulders Display, Anton, Bebas Neue, Archivo, Sora,
  Space Grotesk, Outfit, Fraunces e Instrument Serif (itálicos). Varie entre os demos do dia.

---

## 7. Regras novas (11/12/2026, skill design-sites): fugir da "cara de site de IA"

1. **Cards em bento, não 3 iguais.** O `_base` já traz a seção de serviços com 1 card grande em destaque
   (o carro-chefe da loja) e 2 menores ao lado, com foto à esquerda. Coloque o serviço principal como 1º card.
   No celular os cards continuam empilhados.
2. **Ritmo variado entre seções.** Não repita o mesmo padrão de layout (título + 3 colunas iguais) em seções
   seguidas. Alterne: foto grande, lista, colunas assimétricas, faixa de texto.
3. **Evite os sinais de IA:** emojis como ícones no site, gradiente roxo/azul genérico, tudo centralizado,
   textos vagos ("soluções inovadoras", "qualidade e excelência"). Escreva frases concretas do segmento
   e do bairro (o que a loja faz, para quem, onde).
4. **1 CTA principal por tela** (WhatsApp). O secundário ("Como chegar", Instagram) sempre com menos peso visual.
5. **Código mínimo:** antes de acrescentar algo, pergunte se precisa existir, se o `_base` já resolve ou se
   HTML/CSS nativo resolve. Nada de biblioteca nova além das que o `_base` já usa.

---

## 8. Elemento assinatura (obrigatório em todo demo, desde 11/12/2026)

Todo demo precisa de **uma seção que só aquela loja teria**: um elemento visual (e, se der, interativo)
feito em CSS/SVG puro, ligado ao segmento. É o que faz o dono pensar "isso foi feito pra mim".
Insira logo depois do marquee (antes de `#sobre`), usando as variáveis da página (--marca, --acento,
fontes) e terminando com o botão de WhatsApp. Se for interativo, o link do WhatsApp leva a escolha do
cliente no texto (`?text=`). Nunca repita a mesma assinatura em dois demos do mesmo dia.

Exemplos já feitos (veja o código nas pastas de 11/12):
- **Ótica:** tabela de exame de vista (letras diminuindo, última linha com o nome da loja).
- **Manicure/esmalteria:** cartela de esmaltes; tocar na cor pinta as unhas desenhadas em CSS.
- **Açaí/sorveteria:** "monte seu copo": cada acompanhamento escolhido vira uma camada no copo.
- **Pet shop:** ficha do pet; o visitante digita o nome do bichinho e a ficha se preenche.
- **Oficina:** ficha de serviço com faixa zebrada; botão "avançar etapa" mostra o caminho do carro.

Ideias para outros segmentos: barbearia (tabela de preços pontilhada estilo antigo ou poste de barbeiro
girando), hamburgueria (hambúrguer em camadas de CSS), confeitaria (fatia de bolo em SVG + carimbo
"feito hoje"), mercadinho (ofertas em grade bento com etiqueta de preço), academia (cronômetro de treino
ou barra de carga), papelaria (lista de material que se marca), moda (provador com troca de cor da peça),
pilates (contador de respiração), materiais de construção (calculadora simples de quantidade).
Referência visual de identidade forte por segmento: https://eugustavo61-spec.github.io/portfolio-gustavo/modelos/index.html

Regras: nada inventado (sem preços, prazos ou serviços que a loja não divulga; quando ilustrativo,
diga "opções ilustrativas"), acessível (botões reais, `aria-pressed`, contraste AA) e sem rolagem
horizontal em 375 px.
