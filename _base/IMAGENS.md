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

**Academia / crossfit / musculação:** 39259261, 19722863, 30284373, 31849596, 6389856

**Açaí / sorveteria / lanches saudáveis:** 6637835, 8230020, 8230032, 12273052, 37789425, 29173451, 2173772

**Papelaria / material escolar:** 998591, 28503362, 28503352, 236111, 998587, 998592

**Ótica:** 5766609, 5201993, 5201936, 5202049, 5201931, 5621834

**Barbearia:** 3998395, 1813272, 9992820, 19028071, 7697319, 4351726, 9690289

**Salão de beleza / cabelo:** 20224385, 20894394, 7750115, 7755663

**Padaria / confeitaria:** 3341067, 27165968, 33574700, 30826792, 37421221, 20140442

**Oficina mecânica / autopeças:** 15489247, 8985517, 3807799, 39062395, 37809582, 30587049

**Moda / boutique / roupas:** 5490970, 3965545, 8306375, 1884583, 5418897, 5531541

**Hamburgueria / lanchonete:** 12034622, 17933016, 14516856, 17518459, 21820165, 18713429, 1199960

**Manicure / esmalteria / estética:** 19239100, 14267564, 14267567, 29877720
