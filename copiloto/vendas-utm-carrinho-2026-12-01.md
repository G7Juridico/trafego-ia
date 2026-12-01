# Vendas com UTM — carrinho Black 26 (30/11 21h → 01/12 ~07h BRT)

Fonte: Supabase `pedidos` (recebido_em ≥ 30/11 21:00 BRT) × Meta (campanhas carrinho 00–06, 30/11–01/12).

## Supabase (467 pedidos: 323 aprovados R$862k, 113 pendentes, 31 cancelados)
| utm_source | pedidos |
|---|---|
| busca-organica (sem medium/campaign) | 218 |
| google (cpc) | 133 |
| whatsapp (grupos) | 44 |
| vazio | 39 |
| RD Station (email) | 14 |
| youtube / search_ads / insta_organico / outros | 19 |
| **MetaAds** | **0** |

## Meta (pixel, atribuição da plataforma)
Gasto R$2.288; compras 124; valor R$188k (01: 42 · 02: 13 · 03: 8 · 05: 53 · 06: 8; alcance 00/04 sem compra).

## Diagnóstico
- Criativos conferidos: link https://www.g7juridico.com.br/ com url_tags MetaAds corretos.
- O pedido chega da plataforma com utm_source "busca-organica" e medium/campaign vazios = valor padrão quando o checkout não recebe UTM.
- UTMs de Google, WhatsApp e RD chegam; as do Meta (home → produto → checkout) se perdem no caminho.
- Tabela `visitas` não rastreia a home (só 12 visitas em "/"), então não dá para reconstruir pela sessão.
- Teste automático no site bloqueado (403).

## Recomendação
1. Site: guardar UTMs da primeira página (cookie/localStorage) e repassar ao link do checkout.
2. Ou apontar os anúncios direto para página de produto/checkout que já aceita UTM.
3. Até lá, medir Meta pelo pixel ou por diferença (aumento de "busca-organica" após 21h).
