# Banco de imagens dos sites demo

Fotos do **Pexels** (licença gratuita, uso comercial permitido, sem atribuição obrigatória). Todos os IDs abaixo foram testados e abrem.

## Como montar a URL

```
https://images.pexels.com/photos/ID/pexels-photo-ID.jpeg?auto=compress&cs=tinysrgb&w=LARGURA
```

- Hero: `w=1600` no `src` + `srcset` com 800, 1600 e 2400.
- Vitrine e CTA final: `w=1800` a `2000`. Cards e galeria: `w=700` a `800`.
- Sempre `loading="lazy"`, menos no hero (`fetchpriority="high"`).

## Regras

1. **Cada demo precisa de no mínimo 6 fotos** do segmento: hero, sobre, vitrine, 3 cards (ou galeria) e CTA final. Repetir a mesma foto no máximo 2 vezes por página.
2. Escolha fotos com cara de Brasil/varejo de bairro quando possível, e que combinem com a direção visual (fotos escuras/dramáticas na direção B, claras e limpas na C).
3. **Segmento fora desta lista:** pesquise com WebSearch `site:pexels.com/photo <termo em inglês>`, pegue o número do fim da URL da página (`.../nome-da-foto-1234567/` → ID 1234567) e **teste cada URL com `curl -s -o /dev/null -w "%{http_code}"`** antes de usar (tem que dar 200). Depois acrescente o segmento a este arquivo no mesmo commit.
4. **Nunca** use fotos do Instagram, do Google Maps ou do site de outra empresa, nem fotos com marcas/logos visíveis em destaque.
5. Rodapé sempre com "Fotos ilustrativas: Pexels", para o dono da loja saber que são fotos de exemplo e que dá para trocar pelas dele.

## Fotos testadas por segmento

**Academia / crossfit / musculação:** 19722863, 40371848, 9545914, 40371838, 40371847, 3757370 (horizontais) · 39259261, 30284373, 31849596, 6389856, 29526371, 29526372, 4162485, 3757943, 35649992, 2475875 (verticais)

Mais fotos de academia sem marca visível (testadas em 14/12/2026): 1229356 (rosca com halter, P&B escuro), 1552252 (barra no chão, escuro), 2294361 (funcional no tapete), 4162451 (prateleira de halteres) (horizontais). **Evite** 19722863 (boné com logo de marca esportiva), 30284373 (marca na anilha), 31849596 (logo de marca no short), 39259261 (texto de marca no short), 703012 (marca na anilha), 1552242 (letreiro de outra academia ao fundo) e 9545914 (marca no aparelho).

**Açaí / sorveteria / lanches saudáveis:** 6637835, 8230020, 8230032, 12273052, 37789425, 29173451, 2173772

**Papelaria / material escolar:** 998591, 236111, 998587, 998592, 53874, 5088017, 1925536, 3059747 (horizontais) · 5088188 (vertical, crianças com livros). Em 53874 aparece uma marca pequena e discreta num estojo, no canto inferior. Evite 28503362 e 28503352 (adesivo de marca no caderno).

**Ótica:** 5766609, 5201993, 5201936, 5202049, 5201931, 5621834

**Barbearia:** 3998395, 1813272, 9992820, 19028071, 7697319, 4351726, 9690289, 1805600, 1319460, 1453005, 897262, 7518734, 7518738 (horizontais) · 2076930, 2040189, 3998429, 3998419 (verticais). Evite 9992820 (avental com nome de outra barbearia), 1570806 (máquinas com marca), 7697388 (cartaz de preços de outra barbearia) e 1813272 em tela cheia (placas de marcas na parede).

**Salão de beleza / cabelo:** 20224385, 20894394, 7750115, 7755663

Mais fotos de salão sem marca visível (testadas em 16/12/2026): 3065209 (babyliss em cabelo ruivo, claro), 3065171 (cachos sendo modelados), 3993320 (cabeleireira em salão escuro), 7750114 (salão claro vazio), 973402 (secador, escova e pente, flat-lay), 7755218 (manicure), 3992874 (tesouras na bancada de madeira) (horizontais) · 7755508 (salão rosa claro), 3993133 (salão escuro com espelhos iluminados), 3993449 e 3993444 (lavagem com espuma), 3992870 (tesouras na bancada, vertical) (verticais). Evite 3993310 e 3993463 (texto de marca na capa) e 3993398 (produtos com marca).

**Padaria / confeitaria:** 3341067, 27165968, 33574700, 30826792, 37421221, 20140442

**Bolos / confeitaria (bolos e tortas, sem pão):** 291528, 132694, 140831, 2144112, 3026804, 806363, 433527 (horizontais) · 1854652, 1721932, 4110003, 3992133, 6133309, 2067396 (verticais). Na lista de padaria acima, evite 3341067 (letreiro de outra loja na vitrine).

**Oficina mecânica / autopeças:** 15489247, 8985517, 3807799, 39062395, 37809582, 30587049, 4489702, 4116193, 3806249, 5835359, 2244746, 7568433, 6870332 (horizontais). Evite 15489247 em destaque (marca da ferramenta aparece grande), 3642618 (marca na pinça de freio), 13065690 (frasco de óleo com marca) e 4480505 (placas de marcas na parede).

**Moda / boutique / roupas:** 5490970, 3965545, 8306375, 1884583, 5418897, 5531541

**Hamburgueria / lanchonete:** 12034622, 17933016, 14516856, 17518459, 21820165, 18713429, 1199960

**Manicure / esmalteria / estética:** 19239100, 14267564, 14267567, 29877720, 3997379, 3997385, 3997386, 3997388, 3997391 (verticais, mãos e esmaltação), 704815 (vertical, unhas verdes)

**Clínica de estética / cuidados faciais:** 3985338, 3985329, 3985360, 3985327, 3738349, 3757952, 3764568, 5240677 (horizontais) · 4586713, 5128233, 6663571, 5069432, 3865676, 7582563, 3762879 (verticais)

**Pet shop / banho e tosa:** 6131163, 6222967, 485294 (horizontais) · 6131155, 6131156, 6131157, 6131158, 6131159, 6131161, 6131162 (verticais)

**Pet shop sem banho e tosa (cães e gatos, rações, acessórios) — testadas em 15/12/2026:** 1108099 (dois filhotes na grama), 1254140 (cão na trilha, mata escura), 2253275 (golden sorrindo), 333083 (pastor-alemão na grama), 58997 (corgi andando), 7210754 (passeador com vários cães), 7788657 (pata na mão), 2607544 (cão branco de óculos rosa), 1404819 (gatinho em fundo amarelo), 617278 (gato de olhos verdes, escuro), 127028 (gatinho cinza), 774731 (gato cinza em pé), 2061057 (gatinho na cama), 1661179 (periquito verde) (horizontais) · 1170986 (gato laranja na janela), 2071882 (gato malhado, fundo escuro), 320014 (gato espiando), 1458916 (filhote preto e branco), 3687770 (lulu), 1741205 (gato de lenço), 3361739 (cão branco), 1390361 (cavalier), 825947 (cão P&B) (verticais). As fotos 6131155 a 6131163 da lista acima mostram banho e tosa: use só se a loja oferece esse serviço. Evite 1350593 (cirurgia), 6568501 (placa com texto) e 5731866 (fantasia de enfermeira, sugere veterinário).

**Pilates / fisioterapia / estúdio:** 36833354, 11036670, 18136885, 25596671 (horizontais) · 25599821, 33360086 (verticais). Não use 31509827 e 31509828: aparece o logo de outro estúdio.

**Lutas / muay thai / boxe:** 5750838, 2628210, 5750947, 40362308 (horizontais) · 8612586 (vertical)

**Dança / zumba:** 4090009

## Fotos para o hero

O hero, a vitrine e o CTA final pedem foto **horizontal**. Fotos verticais funcionam melhor no "Sobre", nos cards e na galeria.
Antes de usar, olhe a foto: nada de logo, nome de outra empresa ou texto grande aparecendo.
