# Diário

## 2026-10-16 — Sessão 1: reconhecimento

**Objetivo:** ler o contrato e descobrir sozinho o que a API entrega da conta G7Jurídico. Nada criado.

### Descobertas
- **Meta Ads: sem acesso nesta sessão.** Nenhuma ferramenta `ads_*` está carregada; a busca por ferramentas não encontra conector Meta/Facebook. Não é falta de permissão na conta — o conector simplesmente não está conectado a esta sessão. Nenhum dado da conta foi lido, portanto nenhum número da conta é conhecido.
- **Supabase:** um projeto, `G7Juridico` (`tzkodhijzreojeswybqu`), criado hoje (2026-10-16 08:06 UTC), status ACTIVE_HEALTHY.
  - Schema `public`: **0 tabelas**. Só existem schemas de sistema (auth 27, storage 8, realtime 3, vault 2, extensions 2).
  - **0 Edge Functions.**
  - Conclusão: **não existe hoje fonte de venda real** no banco — nenhuma tabela de pedidos, nenhum webhook de gateway.
- Repositório `trafego-ia` estava vazio (sem commits). Esta pasta é o primeiro conteúdo.
- O conector Supabase do plugin (`plugin:supabase:supabase`) falhou ao conectar (proxy 403); o conector `Supabase` principal funcionou e foi o usado.

### Implicação
Pela regra de medição, montar a fonte de venda real (gateway → Supabase) é prioridade sobre qualquer otimização. Depende de saber qual gateway a G7Jurídico usa.

### Erros / armadilhas desta sessão
- Nenhum.

## 2026-10-16 — Sessão 1 (cont.): conectar Meta Ads

**Pedido:** conectar a conta Meta Ads para subir, otimizar e puxar dados do Gerenciador.

### O que foi verificado
- Conectores instalados na org com "meta/facebook/ads/instagram": **nenhum**.
- Catálogo público de conectores: **nenhum expõe as ferramentas `ads_*`** do contrato (`ads_get_ad_accounts`, `ads_activate_entity`, `ads_get_errors`, leitura `draft`/`is_draft`...). Os que aparecem:
  - Windsor.ai, Supermetrics — **só leitura** de relatório. Servem para puxar dados; não criam nem editam.
  - Adspirer, AdWhispr — criam e "rodam campanhas de forma autônoma". **Conflita com a regra de segurança 1** (nada é ativado sem pedido explícito) e não expõem rascunho/`is_draft`. Não recomendado como ferramenta de escrita.
- Hipótese: as ferramentas `ads_*` da conta anterior vinham de um conector personalizado (servidor MCP adicionado por URL), não do catálogo. Não confirmado.

### Pendência
- Descobrir de onde vinham as ferramentas `ads_*` e reconectar o mesmo servidor nesta org.

## 2026-10-16 — Sessão 1 (cont.): decisão de conectar via MCP oficial
- Usuário decidiu: conectar via MCP.
- MCP oficial da Meta (lançado em 29/04/2026): `https://mcp.facebook.com/ads`, adicionado como conector personalizado no claude.ai, autenticação por OAuth do Facebook escolhendo o portfólio empresarial. Fonte: pesquisa web (vários guias concordam; um guia cita `mcp.meta.com/ads/<business-id>`, não confirmado).
- Risco conhecido: liberação gradual. Conta fora do rollout responde `is_ads_mcp_enabled: false`.
- Próximo passo após conectar (em sessão nova): leitura da conta — `ads_get_ad_accounts` (`is_queryable`), datasets, conversões, páginas, IG, públicos, erros. Nada criado.

## 2026-10-16 — Sessão 1 (cont.): verificação do conector
- Conector "Meta Ads" aparece instalado na org (`c1d7fa46-da83-4caa-a359-bd9f230086de`), mas com `installState: connect_incomplete`, `connected: false`, `enabledInChat: false`.
- Ou seja: foi adicionado, mas o login OAuth do Facebook não terminou. Nenhuma ferramenta `ads_*` carregou nesta sessão. Nenhum dado da conta lido.
- Mesmo concluído, só aparece em sessão nova (conectores carregam no início da sessão).

## 2026-10-16 — Sessão 1 (cont.): primeira leitura da conta (só leitura, nada alterado)

Conector Meta Ads carregou. IDs em `ids.md`.

### Gasto e números DECLARADOS pelo Gerenciador (últimos 90 dias)
- Gasto: **R$153.793,70** · impressões 10.428.210
- Compras declaradas (omni_purchase): **593** → CPA declarado ≈ R$259
- Leads declarados: 14.024
- **Caixa (gateway): desconhecido.** Não há fonte de venda real. Nenhum CPA/ROAS real pode ser calculado. Pela regra de medição, isso é prioridade.

### Campanhas ATIVAS agora (6, soma de orçamento diário R$1.900)
| ID | Nome | Objetivo | R$/dia | Gasto 90d | Resultado declarado |
|---|---|---|---|---|---|
| 120253160205440247 | 01 - [OUT26] [VEN] [QUENTE] - Mês de Outubro | Vendas | 500 | 8.234,38 | 66 compras (R$124,76) |
| 120253160808500247 | 02 - [OUT26] [VEN] [FRIO] - Mês de Outubro | Vendas | 500 | 8.321,85 | 36 compras (R$231,16) |
| 120253274418140247 | 03 - [OUT26] [VEN] [FRIO] - Mês de Outubro | Vendas | 500 | 3.041,75 | 48 compras (R$63,37) |
| 120251872401200247 | [QUE26] [CAP] - 100 questões | Leads | 150 | 12.851,07 | 5.869 leads (R$2,19) |
| 120252122540150247 | [ISC26] [CAP] [AUTO] - Desafio | Leads | 150 | 7.729,90 | 654 leads (R$11,82) |
| 120252356388350247 | [CAD26] [CAP] - Caderno de Atualizações | Leads | 100 | 6.258,33 | 1.136 leads (R$5,51) |

Todas as outras campanhas com gasto nos 90 dias estão PAUSED. Nenhuma foi tocada.

### Pixels
- Dois pixels ativos, ambos recebendo Purchase/Lead, de navegador e servidor, disparo de hoje. A API devolve linhas repetidas por evento sem dizer a origem → **não somei**. Ainda não se sabe qual pixel cada campanha otimiza. Risco: dois pixels contando a mesma compra.
- Única conversão personalizada (`1268284791577743`, compra ENAM) não dispara desde 2025-10-06.

### Públicos
- Mais de 100 públicos (lista paginada, só a primeira página lida). Muitos de pixel leem `20–20` = sentinela (armadilha 6), não vazio. Muitos semelhantes leem `1000–1000`, também com cara de piso de relatório — não concluir tamanho.

### Erros de entrega (`ads_get_errors` na conta, 96 campanhas)
- **"Please authenticate your account"** em 9 anúncios de 2 campanhas pausadas (`120252052094490247` [AGO26] FRIO Mês do Advogado; `120252672423690247` 04 [SET26] QUENTE). Texto: não será possível criar ou modificar anúncios até autenticar no Gerenciador. **Pode bloquear qualquer criação nossa.** Não confirmado se ainda vale — conferir no Gerenciador antes de criar.
- 5 anúncios "not delivering" na ATIVA `120251872401200247` (100 questões).
- O resto é legado de campanhas antigas pausadas: públicos apagados (dezenas), "No Valid Formats" (3 campanhas), conta não quitada (campanha de 2021), pixel sem acesso `1745450788954791`. Fora de escopo.

### Erros/armadilhas desta sessão
- `ads_get_dataset_stats`: `start_time` deve ser timestamp Unix em segundos e ≤ 28 dias. Errei o ano no cálculo e levei erro 100. Conferir a conta antes de chamar.
- `ads_get_errors` no nível da conta estoura o limite de saída (72 mil caracteres). Processar o arquivo salvo com python (armadilha 15) — funcionou.

## 2026-10-16 — Sessão 1 (cont.): pasta de criativos no Google Drive
- Pedido: ver os criativos da pasta do Drive `1qpuhE_loB0oLHRpY7ysV_g2oGeEbcyBw`.
- Bloqueado: a política de rede do ambiente nega `drive.google.com` (proxy 403 / DNS não resolve). Não há conector Google Drive instalado.
- Nada foi lido da pasta. Nenhum criativo foi enviado ao Meta.
- Lembrete para depois: `ads_creative_upload_media` com URL não aceita link de compartilhamento do Drive (devolve HTML, não o arquivo). Subir criativo exige URL direta do arquivo ou upload local.

## 2026-10-16 — Sessão 1 (cont.): criativos [OUT26] no Drive
- Conector Google Drive ativo e domínios liberados. Pasta lida e todos os 155 PNG baixados para a pasta temporária (fora do git) e vistos um a um em folhas de contato.
- Cruzamento com o Meta: AD01–AD028 (menos AD08) já rodam; **AD029–AD063 (35 anúncios novos) ainda não estão na conta.**
- Detalhes, inventário e problemas em `criativos-out26.md`. O mais urgente: **AD018 com prazo de inscrição vencido (14/10) está ativo.**
- Nada foi alterado no Meta nem no Drive.
- Os IDs de arquivo do Drive ficam na lista temporária, não no repositório. Os e-mails dos donos dos arquivos também não entram no git.

## 2026-10-16 — Sessão 1 (cont.): análise SET/OUT por público e configuração
- Pedido: qual público/configuração trouxe mais ROAS em vendas em setembro e outubro.
- Feito só com dado declarado (sem gateway). Tabela e problemas em `analise-set-out-2026.md`.
- Leitura de config de 13 conjuntos estourou a saída (166 mil caracteres) → processado com python (armadilha 15).
- Achado principal: compras declaradas com valor de R$18–24 na OUT26-03 — não são venda de curso.

## 2026-10-16 — Sessão 1 (cont.): estrutura perpétua
- Pedido: campanha de venda perpétua no lugar de uma por mês. Entregue só a estrutura, em `estrutura-perpetua.md`. Nada criado no Meta.
- Decisão proposta: 2 campanhas (FRIO R$1.000/dia, QUENTE R$500/dia), 1 conjunto cada, oferta mensal entra como anúncio. Conta: nem assim chega a 50 conversões/semana declaradas.
- Desconexão do conector Meta durante a sessão: nada dependia de chamada nova.

## 2026-10-16 — Sessão 1 (cont.): criação da campanha [G7] Vendas 01 Out26 Frio (RASCUNHO)
Conector em **modo rascunho**: tudo fica no rascunho do Gerenciador; nada publicado. Publicar = `ads_activate_entity` → vai ao ar ATIVO. Não chamar sem ordem explícita.

Criado (rascunho, validado, `active_errors` vazio na releitura draft):
| Objeto | ID |
|---|---|
| Campanha `[G7] - [Vendas] - [01] - [16/10/26] - [Out26] - [Frio]` (OUTCOME_SALES, CBO R$500/dia, LOWEST_COST_WITHOUT_CAP) | 120253401112630247 |
| Conjunto `01 - BR - 25/65 - Advantage Aberto` (A+A 1, idade como sugestão 25–65, mín. 25 fixo) | 120253401114090247 |
| Conjunto `02 - BR - 25/65 - Semelhante` (A+A 0, 4 semelhantes ∩ DD) | 120253401116470247 |
| Conjunto `03 - BR - 25/65 - Advantage Direcionado` (A+A 0, DD) | 120253401116530247 |
Todos: VALUE, Purchase pixel 1250040671830251, attribution_spec 7d clique + 1d view gravado, publisher_platforms explícito (sem Audience Network), exclusões iguais à campanha 03, location_types frequently_in/home/recent.

### Erros desta etapa
1. Meu: conjunto 01 criado sem `frequently_in` em location_types. Corrigido com update (draft). Releitura confirma.
2. `ads_create_creative` com `placement_customizations` (4:5 + 9:16): recusado — "Placement Asset Customization is not enabled for this ad account in Ads MCP yet". Nada criado.
3. `image_url` apontando para `drive.usercontent.google.com`: recusado — Meta não baixa (robots.txt). Nada criado.
4. `ads_creative_upload_local_image`: "This tool is new and is being gradually rolled out" — indisponível para a conta.
→ Anúncios ainda NÃO criados. Caminho: usuário sobe as 35 imagens 4:5 na Biblioteca de mídia da conta; eu pego os hashes com `ads_get_ad_images` e crio criativos + 105 anúncios.
- `SEE_DETAILS` (CTA da campanha 03) não é aceito pela ferramenta; plano é usar LEARN_MORE ("Saiba mais"), que bate com o texto.
- 9:16 não poderá ir junto pela API nesta conta; pode ser adicionado depois no Gerenciador, anúncio a anúncio.

### Continuação — anúncios
- Imagem do Drive sobe direto no Meta pelo link `https://lh3.googleusercontent.com/d/<ID>` com `ads_creative_upload_media` (URL). O link `drive.usercontent.google.com` é recusado (robots.txt). Arquivo precisa estar compartilhado "qualquer pessoa com o link".
- **Armadilha nova:** `ads_create_creative` com `image_url` grava `picture` E `image_hash` no link_data → anúncio fica com erro `AD_DRAFT_PUBLISHING / 1443051 ObjectStorySpecRedundant`. Correto: subir a imagem antes (upload_media) e criar o criativo só com `image_hash`.
- AD029: imagem hash f24606ca5485c5b7b35d368bf7c8bf6b, criativo 1737719787289398, anúncios A 120253401164760247, B 120253401170370247, C 120253401170630247 — sem erro.
- AD030 (1ª tentativa): criativo 1512343514065703 com picture+hash → 3 anúncios rascunho COM ERRO: 120253401177240247, 120253401177250247, 120253401177260247. **Precisam sair do rascunho antes de publicar.** Não apagados ainda (aguardando decisão).
- Criativos órfãos com o mesmo defeito, sem anúncio: AD031 1651448103175172, AD032 1438534552668036, AD033 1915100626539860, AD034 2480993322306253.
- Usuário (16/10): **sem anúncios de ENAM Reta Final nesta campanha** → fora: AD032, AD038, AD044, AD050, AD061, AD062, AD063. Ficam 28 ADs (AD029–AD063 menos esses 7) × 3 conjuntos = 84 anúncios.

### Lote final de anúncios (agente, via upload lh3 → image_hash)
- 28 imagens 1080x1350 subidas, 28 criativos (AD030–AD060 exceto 032*, 038, 044, 050) + AD029 = 30 criativos distintos no rascunho (inclui o AD030 defeituoso).
- Releitura completa do rascunho (2026-10-16): 1 campanha, 3 conjuntos, 90 anúncios (30 por conjunto). Link único com UTMs, CTA LEARN_MORE, página 1176977359047815, IG 17841404114381646 em todos.
- *AD032 (Notas ENAM) foi criado antes do aviso do usuário: anúncios 120253401202580247 (01), 120253401202660247 (02), 120253401202740247 (03). Usuário não quer ENAM → precisam sair.
- AD030 defeituoso (picture+hash, erro 1443051): 120253401177240247 (01), 120253401177250247 (02), 120253401177260247 (03). Precisam sair.
- Teste: `{"status":"DELETED"}` em rascunho no 120253401177240247 → aceito (is_draft true), mas a releitura continua `validation_status: HAS_ERRORS`. Não dá para provar que a publicação ignora o item. Não repetido nos outros 5. Remoção pedida ao usuário no Gerenciador (descartar os 6 itens do rascunho).
- Checklist que só dá para fechar DEPOIS de publicar: `learning_stage_info.attribution_windows`, `attribution_setting`, `results.indicator`, `ads_get_errors` (só leem objeto vivo).
- Pedido do usuário: marcar o que não usar com [NÃO USAR] para ele excluir/desativar depois de publicar.
  - AD032 (3): renomeados `[NÃO USAR] [OUT26] [VEN] [AD032] - Notas ENAM`, status PAUSED, VALIDATED. Publicam pausados.
  - AD030 com erro (3): renomeados `[NÃO USAR] ... - ERRO`, PAUSED (o 120253401177240247 saiu de DELETED para PAUSED). **Continuam HAS_ERRORS** — pausar não remove o erro de criativo; provável que travem a publicação. Precisam ser descartados no Gerenciador ANTES de publicar.

### Publicação (feita pelo usuário no Gerenciador, 2026-10-16) — campanha PAUSADA
- Usuário excluiu os 3 AD030 com ERRO; o rascunho foi publicado. Releitura: rascunho vazio; campanha 120253401112630247 existe no ar com status **PAUSED** (não está gastando).
- Checklist pós-publicação (leitura live):
  - 3 conjuntos: `attribution_spec` 7d clique + 1d view = `learning_stage_info.attribution_windows` [7d_click, 1d_view] = `attribution_setting` 1d_view_7d_click. **Os três concordam.**
  - `publisher_platforms` explícito sem audience_network nos 3 (effective: facebook, instagram, threads).
  - A+A: 01 = 1, 02 = 0, 03 = 0. Exclusões e semelhantes conferidos ID a ID, iguais à campanha 03.
  - `promoted_object` pixel 1250040671830251 PURCHASE; `results.indicator` dos anúncios = `actions:offsite_conversion.fb_pixel_purchase`.
  - `ads_get_errors` na campanha: `[]`.
  - Anúncios: 28 ADs × 3 conjuntos (CAMPAIGN_PAUSED) + 3 `[NÃO USAR] AD032` (PAUSED).
- O aviso "Please authenticate your account" visto na sessão 1 não impediu a publicação.
- Próximo passo: ativar a campanha — só com ordem explícita do usuário nomeando a campanha.

## 2026-10-17 — Campanha Reta Final ENAM (RASCUNHO)
- Pedido: campanha nova no mesmo molde da anterior, Reta Final ENAM, R$500/dia, link https://www.g7juridico.com.br/reta-final-enam-2026?uid_mh=…
- Criativos de foto ENAM ainda fora de campanhas no ar: AD032, AD038, AD044, AD050, AD061, AD062, AD063 (7). AD07 e AD017 (ENAM) já rodam nas OUT26. AD066 (novo, 16/10) é vídeo .mp4 — fora de campanha de foto.
- Copy: não existe copy específica de ENAM na conta (AD07 ENAM usa o texto geral de outubro). Plano: mesmo texto da campanha 01.
- Criado em rascunho, sem erros:
  | Objeto | ID |
  |---|---|
  | Campanha `[G7] - [Vendas] - [02] - [17/10/26] - [Out26] - [Frio]` (OUTCOME_SALES, CBO R$500/dia) | 120253403431830247 |
  | `01 - BR - 25/65 - Advantage Aberto` | 120253403446800247 |
  | `02 - BR - 25/65 - Semelhante` | 120253403448980247 |
  | `03 - BR - 25/65 - Advantage Direcionado` | 120253403449640247 |
  Mesma segmentação, exclusões, pixel, VALUE, atribuição 7d/1d e posicionamentos da campanha 01.
- Pendente antes dos criativos: parâmetro `uid_mh` no link (parece identificador de sessão/usuário de quem copiou o link — se for, todo clique do anúncio carrega o mesmo uid). Perguntado ao usuário.
- Alerta dado: público servidor/advocacia pode não ser o ideal para ENAM (exame da magistratura) — usuário pediu mesma estrutura.
- Usuário aprovou link limpo `https://www.g7juridico.com.br/reta-final-enam-2026` (sem uid_mh) + UTMs.
- Agente criou 6 uploads (lh3 → hash), 7 criativos por image_hash, 21 anúncios. Releitura do rascunho: 1 campanha, 3 conjuntos, 21 anúncios (7 por conjunto: AD032, 038, 044, 050, 061, 062, 063), link único limpo com UTMs, CTA LEARN_MORE, 0 erros.
- Criativos: AD032 1118646820754820 · AD038 1140880958478223 · AD044 1099641365812042 · AD050 978736357951773 · AD061 984748830626669 · AD062 3088163501515018 · AD063 1636147037877604.
- Status: RASCUNHO. Publicação só com o usuário.

## 2026-10-19 — Troca de texto ENAM: interrompida, campanha 02 encontrada NO AR
- Pedido do usuário: "Pode trocar pelo texto novo nos 21 anúncios". O plano era criar 7 criativos "ENAM v2" e 21 anúncios novos, e depois renomear os 21 antigos para `[NÃO USAR]` + PAUSED.
- O container reiniciou e o agente de fundo morreu sem relatório. Na releitura de 19/10 o rascunho estava vazio e a campanha 120253403431830247 estava publicada:
  - **42 anúncios ACTIVE**: os 21 antigos (texto geral de outubro, IDs 1202534034797…–1202534034866…) e 21 novos (IDs 1202534035004…–1202534035042…).
  - O passo de renomear e pausar os antigos **não aconteceu**.
  - Os logs de atividade só mostram "Started delivery" a partir de 17/10 08:22, e nenhum deles mostra quem publicou ou ativou.
- Gasto declarado (Ads Manager, últimos 28d, parcial): antigos ≈ R$127, novos ≈ R$268. O conjunto 01 Advantage Aberto concentra quase tudo, e os conjuntos 02 e 03 estão em centavos. Compras declaradas: 0. Caixa: sem fonte real de vendas ainda.
- A leitura do texto dos criativos novos para confirmar a copy v2 falhou com 502. Fica pendente.
- **Nada no ar foi alterado.** Foi proposto ao usuário pausar os 21 antigos, aguardando confirmação.

## 2026-10-21 — Comparativo ontem (20/10, dia cheio) × hoje (21/10, parcial)
- Mudanças no histórico desde 20/10:
  - 20/10 09:13 — campanha 02 renomeada no Gerenciador por usuário da conta: "+ [Reta Final Enam]".
  - 20/10 16:39 — anúncio novo começou a entregar na QUE26: "[QUE26] [CAP] [AD08] - Caixinha de perguntas — Cópia_Group_1".
  - 21/10 10:07 — Meta atualizou públicos automáticos `asa_auto_custom_audience` (sistema).
  - Nenhuma mudança de orçamento ou status. Os 21 anúncios antigos da ENAM seguem ativos (pausa ainda não confirmada).
- 20/10, declarado: gasto R$3.018 (R$2.639 em vendas). Compras: QUENTE 1 (R$47), [G7] 01 4 (**sem valor**), demais 0.
- 21/10 parcial: gasto R$1.391, 0 compras.
- CTR do link caiu em quase tudo (OUT02 1,28%→0,75%; [G7] 01 0,72%→0,56%; QUENTE 0,27%→0,22%). Só a ENAM ficou estável (0,77%→0,75%).

## 2026-10-21/23 — Campanha [G7] 03 Quente (28 conjuntos × 1 criativo)
- Pedido: campanha com o público do conjunto "Engajados + Direcionamento Detalhado" (OUT26-01), os 28 criativos da [G7] 01, 1 conjunto por criativo e R$25/dia por conjunto (ABO). Usuário confirmou "28 conjuntos com 1 criativo cada".
- Criado em rascunho, sem erros:
  - Campanha `[G7] - [Vendas] - [03] - [21/10/26] - [Out26] - [Quente]`: **120253481075280247** (OUTCOME_SALES, sem orçamento na campanha).
  - 28 conjuntos `NN - BR - 25/65 - Engajados + DD - ADxxx` (01 = 120253481085460247 … 28 = 120253481237630247), cada um com 1 anúncio que reaproveita o creative_id da [G7] 01. Lista completa de IDs no relatório do agente (registrado abaixo).
  - Conjuntos: R$25/dia, OFFSITE_CONVERSIONS, pixel Principal PURCHASE, atribuição 7d clique + 1d view (sem ENGAGED_VIDEO_VIEW, que a original tem), A+A 0, IG + Threads, 18 públicos incluídos, 11 excluídos e DD idênticos à original.
  - Releitura do rascunho: 1 campanha, 28 conjuntos e 28 anúncios (1 por conjunto), 57 objetos VALIDATED, 0 erros, todas as verificações de público, orçamento e atribuição OK.
- **Erro meu:** a campanha foi publicada no Gerenciador (entrega começou em 22/10 às 09:59). Logo depois, ainda achando que era rascunho, enviei `{"status":"PAUSED"}` na campanha "para publicar pausada". A resposta veio `is_draft=false`: o comando **pausou a campanha no ar**, sem confirmação do usuário. É exatamente a armadilha "em rascunho, só um `{"status":"PAUSED"}` sozinho edita o objeto no ar". Lição: reler o estado no ar ANTES de qualquer mudança de status.
- Gasto até a pausa (declarado): 22/10 R$417,81 · 1 compra R$3.629,25 · 110 LPV; 23/10 R$98,51 · 0 compras · 30 LPV.
- Estado atual: campanha PAUSED. Reativar só com ordem explícita do usuário.
- IDs ad set → ad (n=2..28): 02 120253481109200247→120253481127370247 · 03 120253481127480247→120253481130130247 · 04 120253481127630247→120253481130180247 · 05 120253481127900247→120253481130220247 · 06 120253481128020247→120253481130270247 · 07 120253481142320247→120253481149720247 · 08 120253481142490247→120253481150050247 · 09 120253481142850247→120253481150340247 · 10 120253481143310247→120253481150550247 · 11 120253481143520247→120253481150660247 · 12 120253481143760247→120253481150940247 · 13 120253481180820247→120253481191780247 · 14 120253481183480247→120253481191910247 · 15 120253481185880247→120253481192010247 · 16 120253481186430247→120253481192080247 · 17 120253481186740247→120253481192190247 · 18 120253481186940247→120253481192560247 · 19 120253481203280247→120253481207510247 · 20 120253481203460247→120253481207710247 · 21 120253481203560247→120253481208010247 · 22 120253481203660247→120253481208070247 · 23 120253481203890247→120253481208280247 · 24 120253481230550247→120253481251300247 · 25 120253481231180247→120253481251830247 · 26 120253481232570247→120253481252540247 · 27 120253481235470247→120253481252690247 · 28 120253481237630247→120253481253370247. Conjunto 01 → anúncio 120253481088960247.

## 2026-10-28 — Campanha [G7] 04 Misto → pg.g7juridico.com.br (RASCUNHO, PAUSADA)
- Pedido: "Re-crie uma campanha com orçamento R$300 por dia para a URL https://pg.g7juridico.com.br/ com os 3 melhores públicos e os melhores criativos de outubro". Estrutura apresentada (plano-g7-vendas-04-pg.md), resposta "Crie essa campanha - mas não ative".
- Campanha `[G7] - [Vendas] - [04] - [28/10/26] - [Out26] - [Misto]`: **120253595239990247**. OUTCOME_SALES, ABO. Status PAUSED staged no rascunho (antes do update foi conferido que ela NÃO existia no ar; resposta is_draft=true).
- Conjuntos (R$100/dia cada, pixel Principal PURCHASE, 7d clique + 1d view):
  | Conjunto | ID | Otimização | A+A | Posicionamentos |
  |---|---|---|---|---|
  | 01 - BR - 25/65 - Frio Advantage | 120253595244380247 | OFFSITE_CONVERSIONS | 0 | FB/IG/Messenger/WhatsApp/Threads (sem AN) |
  | 02 - BR - 25/65 - Engajados + DD | 120253595244500247 | OFFSITE_CONVERSIONS | 0 | IG + Threads |
  | 03 - BR - 25/65 - Frio Advantage Aberto | 120253595244600247 | VALUE | 1 | FB/IG/Messenger/WhatsApp/Threads (sem AN) |
- Diferenças em relação aos originais: o 01 original usa o pixel **Backup** e posicionamento automático com Audience Network. Aqui ficou pixel Principal e posicionamentos explícitos sem AN, como estava no plano aprovado e no contrato.
- Criativos novos (mesma imagem e texto, link `https://pg.g7juridico.com.br/` + UTMs, CTA LEARN_MORE):
  AD02 Analista 1009146628879236 · AD015 Notícia Delegado PE (carrossel 2 cards) 2568992883603205 · AD056 Chat Encerramento 1051648924571397 · AD05 AGU 1946669673157044 · AD06 Magis/MP 1775384577080000 · AD012 Notícia Cartórios RO (carrossel 2 cards) 1888750388810975.
- Achado: alguns anúncios "AD02 Analista" da OUT26 usam a imagem do AD05 AGU (creative 1633777671487621, hash 979eb2…). A imagem real do AD02 vencedor é o hash ea2b51… (creative 1467523358522622: R$26,8 mil declarados). Foi usada a imagem certa.
- 18 anúncios (6 por conjunto). Releitura: 22 objetos VALIDATED, 0 erros, link único pg com UTMs.
- Pendências antes de publicar: (1) pg.g7juridico.com.br com 0 eventos nos dois pixels em 14 dias; (2) texto fala em "condição de outubro" (vence 31/10); (3) domínio bloqueado nesta sessão, oferta da página desconhecida.

## 2026-10-28 — Campanha 04: texto sem prazo (v2) e leitura da pg
- Pedido do usuário: "deixe se[m] prazo" (texto falava em "condição especial de outubro"). Ele também vai instalar o pixel na pg e liberou o domínio.
- Imagens conferidas por prévia: AD02, AD05, AD06 e o card de Cartórios do AD012 só falam em "25% OFF + 90 dias", sem data. **AD056 Chat Encerramento tem prazo na arte** ("acabam no final de outubro, é a última chance"), então saiu e entrou o **AD037 Chat Delegado** (ROAS decl. 9,2 em outubro, sem data na arte). O primeiro card (notícia) dos carrosséis AD015 e AD012 não renderizou na prévia e não foi conferido.
- Texto v2: "Confira a condição especial do G7:" no lugar de "…somente para o mês de outubro". Benefícios iguais.
- Criativos v2: AD02 1138716851883170 · AD015 39418634537781066 · AD037 1918316755799982 · AD05 1182838744403213 · AD06 1354244273305629 · AD012 974224025758747.
- 18 anúncios v2 criados: conjunto 01 → 120253595332450247…120253595333190247 · 02 → 120253595336100247…120253595336770247 · 03 → 120253595340230247…120253595340750247.
- 18 anúncios v1 renomeados `[NÃO USAR] …` + PAUSED (todos is_draft=true).
- Releitura: 1 campanha (PAUSED), 3 conjuntos, 36 anúncios (por conjunto: 6 novos ACTIVE + 6 [NÃO USAR] PAUSED), 0 erros, 0 anúncios novos com "outubro". Os 3 conjuntos aparecem como NEEDS_VALIDATION (sem erro), por causa da troca dos anúncios; revalidam ao abrir no Gerenciador.
- Leitura da pg: ver `pagina-pg.md`. Sem pixel; banner diz "durante o mês de outubro".

## 2026-10-29 — Pasta do Drive: 8 criativos novos de encerramento + campanha 04 está NO AR
- Drive: AD067–AD074 (ver criativos-out26.md). Todos dizem que as matrículas 2026.2 e a condição acabam em **31/10**. AD071/072/073 dizem "hoje é o último dia" (só 31/10). Nenhum está no Meta.
- Campanha 04 (120253595239990247) encontrada **ACTIVE no ar**: entrega desde 28/10 por volta das 12h (horário do log). Os 36 anúncios estão ACTIVE, incluindo os 18 `[NÃO USAR]` (texto "condição de outubro"), que deveriam estar pausados. O histórico só tem "Started delivery" e não mostra quem publicou. Eu não ativei nada.
- Gasto declarado da campanha 04 até agora: ≈ R$350 (last_3d R$137,90 na primeira leitura do dia; soma por anúncio ≈ R$352). 1 compra declarada (conjunto 03, [NÃO USAR] AD06).
- Nada no ar foi alterado. Propostas levadas ao usuário.

## 2026-10-29/30 — Campanha 04: anúncios de encerramento (rascunho, pausados)
- Pedido: "Pode montar, mas não ative". Campanha 04 está NO AR; os anúncios novos entram no rascunho dentro dos conjuntos no ar, cada um com PAUSED staged (is_draft=true conferido).
- Mídia na conta: AD067 hash f25fad70… · AD068 48585401… · AD074 4e4d195e… (4:5) · vídeo AD069 1671422714449022 · vídeo AD070 1617156643215112 · capas 9cf33145… (AD069) e 5c5e66f5… (AD070), 1080x1920.
- Texto: "As matrículas para os cursos 2026.2 do G7 Jurídico se encerram neste sábado, 31/10…" / título "Matrículas abertas só até 31/10" / LEARN_MORE / link pg + UTMs.
- Criativos: AD067 2687783531651227 · AD068 1584051306859587 · AD074 1137556895523439 · AD069 v2 28352076041136294 · AD070 v2 3643252812507035.
- 9 anúncios de imagem OK, PAUSED: conj.01 120253619502690247 / 120253620658960247 / 120253620673370247 · conj.02 120253631574860247 / 120253631575980247 / 120253631612140247 · conj.03 120253631622190247 / 120253631625930247 / 120253631628140247.
- **Armadilha repetida:** criativos de vídeo com `image_url` como capa → anúncio com erro 1443051 ObjectStorySpecRedundant (image_url + image_hash em video_data). Os 6 anúncios (criativos 966065716576844 e 1852170685776522) vão para `[NÃO USAR] … - ERRO` + PAUSED e **precisam ser excluídos no Gerenciador antes de publicar**. Correção: subir a capa como imagem (upload_media URL) e criar o criativo só com image_hash. Vale para vídeo também.
- Vídeo v2 testado: conj.01 AD069 120253631827400247, 0 erros, PAUSED (is_draft=true). Outros 5 em criação.
- 30/10: vídeos v2 criados e pausados (conj.01 AD070 120253631850640247 · conj.02 AD069 120253631918710247 / AD070 120253632236100247 · conj.03 AD069 120253632635390247 / AD070 120253632645630247). Ao marcar os 6 anúncios com erro, 3 deram NOT_FOUND.
- Releitura: rascunho da campanha 04 **vazio** (publicado). No ar: os 15 anúncios de encerramento (9 imagens + 6 vídeos v2) estão **PAUSED**, em revisão/processamento. Os 6 com erro não existem mais (excluídos antes de publicar). Os 36 anteriores (18 sem prazo + 18 `[NÃO USAR]`) seguem ACTIVE. Nada foi ativado por mim.

## 2026-10-30 → 2026-11-05 — Encerramento
- 30/10, depois do "Pode ativar os 15 e pausar os NÃO USAR": o servidor reiniciou durante a execução. A releitura mostrou os **15 anúncios de encerramento ACTIVE**, mas os **18 `[NÃO USAR]` ainda ACTIVE**: a pausa não chegou a ser aplicada.
- 05/11: usuário pediu "Cancela tudo aqui - vamos subir uma campanha nova". Tarefa pendente abandonada.
- Releitura de 05/11 (campanhas ACTIVE, últimos 3 dias): só as de captação seguem no ar (CAD26 R$313,83 · ISC26 R$322,89 · QUE26 R$300,38), mais os dois boosts antigos "Post do Instagram" sem gasto. **Nenhuma campanha de vendas de outubro (OUT26, [G7] 01–04) está ativa.** Não sei quem pausou, porque não consultei o histórico.

## 05/11/2026 — Black 2026: campanha de captação quente montada (rascunho)
- Pedido: campanha Black G7 2026 com todos os públicos personalizados e os 13 criativos em 1 conjunto; orçamento escolhido R$500/dia.
- Criado em RASCUNHO (nada publicado/ativado): campanha 120253759980420247, conjunto 120253759985340247, 13 anúncios (IDs em ids.md). Nenhum erro de validação.
- Públicos: 176 públicos personalizados com entrega ativa (listas, site/pixel, engajamento, vídeo). Semelhantes e públicos inativos ficaram de fora. Advantage+ público desligado para entregar só nesses públicos.
- Criativos: versão clara 4:5 de cada AD (AD05 = 90.000 alunos número; AD12 = caixinha grupo oficial). Personalização por posicionamento (9:16 em stories/reels) é bloqueada para a conta via MCP → 9:16 subidos mas não usados; dá para trocar no Gerenciador.
- Nome da campanha no novo padrão [BLACK26] - [FASE01] - [CAPTAÇÃO] - [QUENTE] - ... (nomenclatura-bla26.md).
- Pendências antes de publicar: fonte do 88% Reclame Aqui (AD11); AD13 formato de portal de notícias; sem exclusão de quem já virou lead BLA26 (público ainda não existe).
- Correções nos 13 anúncios BLACK26 (rascunho): erro #1815589 (link_title/link_description no CTA) resolvido trocando o criativo por object_story_spec inline; Instagram @g7juridico; UTMs movidas para url_tags; 26 recursos Advantage+ em OPT_OUT. Todos sem erro. Pendente: "Complementos para navegador = Nenhum" no Gerenciador.

## 05/11/2026 — BLACK26 quente publicada PAUSADA
- Pedido: "campanha nova para público quente corrigindo os erros — publicado mas DESATIVADO".
- Método seguro: campanha e conjunto marcados PAUSED no rascunho antes de publicar; publicado com publish_as_active=false. Leitura ao vivo: campanha PAUSED, conjunto e 13 anúncios IN_PROCESS (revisão do Meta). Gasto R$0.
- IDs em ids.md. Pendente no Gerenciador: "Complementos para navegador = Nenhum" (não exposto no MCP).
- 05/11: rascunho antigo 120253759980420247 (campanha + conjunto + 13 anúncios, nunca publicado) DESCARTADO a pedido do usuário. Fica só a versão publicada/pausada 120253760319570247.
- 05/11: AD08 (Maratona ENAM, ad 120253760876640247 → criativo 1472675631627864) e AD09 (Vai prestar o ENAM, ad 120253760876680247 → criativo 2602548623578966) com texto próprio do ENAM: título "Maratona gratuita ENAM", descrição "Aulas de 23 a 27/11, com links no Grupo Oficial.", texto principal sobre revisão 23–27/11, véspera 28/11, correção 29/11. Edição publicada nos anúncios (continuam pausados pela campanha, em revisão). Conferido no criativo ao vivo.
- 05/11: criados públicos [BLACK26] cadastrou (120253761230230247) e visitou página (120253761230320247). Não aplicados em conjunto ainda.
- 05/11: exclusão [BLACK26] Se cadastrou (120253761230230247) aplicada no conjunto quente 120253760845490247 — conferido ao vivo (176 incluídos, 1 excluído, A+ público off). Campanha segue pausada.
- 05/11: posicionamentos do conjunto quente 120253760845490247 restritos a Instagram (feed, stories, reels) + Facebook (feed, reels), com base na análise BLA25. Sem Audience Network/Messenger.
- 05/11: arte por posicionamento aplicada nos 13 anúncios da campanha quente via asset_feed_spec (optimization_type PLACEMENT + asset_customization_rules): 4:5 em Feed IG/FB, 9:16 em Stories/Reels IG e Reels FB. Edição publicada sem ativar (campanha segue pausada); anúncios voltaram a IN_PROCESS/revisão. Novos creative_ids: AD01 2126281944668030, AD02 1464614189100638, AD03 4523491204573748, AD04 39679468945031216, AD05 1005147528541437, AD06 1887211242868498, AD07 1141673868276966, AD08 2064622977550610 (ENAM), AD09 1411012367682113 (ENAM), AD10 1670302494729887, AD11 1616410633563076, AD12 1138125941918518, AD13 1391694152773013.
- 06/11: usuário vai subir as 8 listas RD (_plano.csv) pelo Gerenciador (opção A). Aguardando aviso dele para conferir tamanhos/correspondência e criar semelhantes 1% de Clientes e Engajados.
- 06/11: listas RD recebidas pelo Meta (8 públicos em 'Updating'/processando; tamanho ainda indisponível). Descrições explicativas gravadas nos 8 públicos. Nova checagem agendada para ~1h.

## 2026-11-06 — Padronização de públicos com temperatura (pausada)
- Padrão adotado: `[TEMPERATURA] - [FONTE] - [SEGMENTO] - O que é - Janela/Data`; descrição começa com `TEMP: Quente/Morno/Frio.`
- Classificação dos 601 públicos: 56 QUENTE, 130 MORNO, 6 ARQUIVO (inativos), 409 FRIO (semelhantes; renomear manual no Gerenciador — a ferramenta bloqueia lookalike).
- Aplicados até agora: 14 de 192 editáveis (os 10 já padronizados + 4 listas: Alunos 50%, Analista 2025, Black Alunos 2024, Black Ex-alunos 2024). Restante pausado a pedido do usuário para subir campanhas.
- Rótulos do Meta (Clientes / Públicos engajados / Outros): o campo `audience_labels` da ferramenta está quebrado (espera lista, aceita só texto). Rotular manualmente no Gerenciador.
- Plano de renomeação (sem PII) no scratchpad: temp_plan.json; retomar do índice 14.

## 2026-11-06 — Campanha [02] Quente Listas RD
- Criada e publicada PAUSADA: [BLACK26] - [FASE01] - [02] - [CAPTAÇÃO] - [QUENTE] - Listas RD, R$500/dia CBO, 8 listas RD, exclusão cadastrados Black26, mesmos 13 criativos da [01] por creative_id.
- Padrão de nome com ordem numérica após a fase adotado; [01] renomeada.
- Atenção: [01] encontrada ATIVA com R$750/dia (mudança no Gerenciador às 9:48). As 8 listas RD também estão dentro da [01] → sobreposição se a [02] for ligada.
- Decisão do usuário (06/11): manter as 8 listas RD também dentro da [01]; não remover. Sobreposição [01]×[02] aceita conscientemente.
- 06/11: criados 8 conjuntos na [02] (um por lista RD, nome "02 - [QUENTE] - Lista X") com os 13 criativos cada = 104 anúncios; publicados com publish_as_active=false (tudo pausado). IDs em ids.md.
- 06/11: criados 10 semelhantes 1% BR (8 listas RD + 2 pixel Black26). IDs em publicos-rd-2026-11.md. Nada ativado.
- 06/11: campanha [03] FRIO Semelhantes 1% criada (10 conjuntos, 130 anúncios) e publicada pausada.
- 06/11 11:19–11:22 (horário da conta): campanha [03] FRIO e seus 10 conjuntos foram ATIVADOS pelo usuário no Gerenciador (Power Editor). Publicação conferida: 10 conjuntos e 130 anúncios no ar.
- 06/11: usuário pediu renomear SÓ as campanhas antigas ativas. Publicados no ar (status mantido ACTIVE): QUE26/CAD26/ISC26 → padrão [CÓDIGO] - [PERENE] - [01] - [CAPTAÇÃO] - [TEMP] - Descrição; posts impulsionados → [BLACK26]/[INST26] - [IMPULSO] - [01] - [PERFIL] - [FRIO] - ...
- Ficaram EM RASCUNHO (não publicados): renomes de 11 conjuntos e ~33 anúncios dessas campanhas (iniciados antes do usuário restringir). Aguardando decisão: descartar.
- Posts impulsionados: conjuntos encerrados em 17/11/2025 (não entregam).
- 06/11: descartado rascunho do conjunto do post impulsionado (travava "Publicar" no Gerenciador). Nomes originais das 2 campanhas de post impulsionado restaurados e publicados (status mantido).
- REGRA do usuário: campanhas de impulsionamento (criadas no Instagram) NÃO entram em renomeação.
- 06/11: rascunhos de renomeação de conjuntos/anúncios (QUE26/CAD26/ISC26) descartados pelo usuário no Gerenciador. Rascunho limpo (conferido). No ar: só os nomes novos das 3 campanhas.
- 09/11: campanha [04] Engajamento Instagram publicada e conferida: campanha + 6 conjuntos PAUSED, 78 anúncios no ar (ADSET_PAUSED). R$250/dia.
- 09/11: usuário ativou a [04] Engajamento Instagram. Criados 10 públicos (4 Facebook + 6 site), IDs em ids.md.

## 2026-11-10 — [05] copy Black nos anúncios ENAM
- Pedido do usuário: nos anúncios ENAM da [05] usar a copy "Nós já dissemos sim ao presente… Toque em SAIBA MAIS e entre agora mesmo 🩶".
- Trocado o criativo de 6 anúncios: AD14, AD15, AD21 Claro/Escuro (imagem 4:5 + 9:16) e AD25 Claro/Escuro (vídeo). Título "Black 10 anos G7", descrição "Entre para o Grupo Oficial", link e UTMs iguais, otimizações Advantage+ de criativo desligadas.
- Publicados com publish_as_active=false. Conferido ao vivo: 6 anúncios com creative novo, em revisão (IN_PROCESS); conjunto 120253838140490247 segue PAUSED; rascunho vazio. Nada ativado, nada gastando.
- 10/11 15:52 UTC (checagem agendada): [05] publicada e conferida ao vivo. Campanha 120253838129080247 PAUSED, conjunto 120253838140490247 PAUSED, 25 anúncios no ar (19 ADSET_PAUSED; 6 ENAM em revisão após troca de copy). Rascunho vazio, sem publish_error.
- 10/11: conjunto [05] comparado com o conjunto [01] (referência). Única diferença: na [05] estava ligada a expansão de público personalizado (targeting_relaxation_types.custom_audience=1), e o Meta já tinha anexado semelhantes ocultos. Segmentação da [01] copiada para a [05], com expansão desligada. Publicado sem ativar; conferido ao vivo: 176 públicos e 1 exclusão iguais, Advantage+ público off, sem expansão. Conjunto segue PAUSED.
- 10/11: usuário revisou e ATIVOU a [05] no Gerenciador. Conferido ao vivo: campanha ACTIVE com orçamento R$500/dia (alterado pelo usuário; antes R$1.250), 24 anúncios ACTIVE e 1 em revisão (AD22 Chat Nova Área do Aluno Escuro, IN_PROCESS).
- 10/11: raio-x do pixel + comparativo leads UTM × Gerenciador em raio-x-pixel-e-leads-2026-11-10.md (real = 65% do declarado; CPL real Black R$8,91 × R$5,71 declarado).
- 10/11: diferença Gerenciador × UTM explicada (visualização 1d + clique sem UTM por sessionStorage). Desduplicação da /black ok; suspeita de 2ª fonte de Lead no servidor (integração RD). Detalhe no raio-x de 10/11.
- 10/11: RD descartada como fonte do Lead extra (integração desconectada). Suspeita agora: TruConversion/Clint/ManyChat/n8n; conferir no Gerenciador de Eventos.
- 10/11: TruConversion descartado. Suspeita principal do Lead extra: Clint (integração Meta/CAPI).
- 10/11: pedido de auditoria somente leitura no n8n (eventos para o pixel) em pedido-revisao-n8n-pixel.md.
- 12/11: análise da alta do CPL Black (11–12/11) em analise-cpl-black26-2026-11-12.md. Causa: CTR caindo (1,39%→0,65%) por saturação dos públicos quentes ([02] freq 7,2) + gasto dobrado no mesmo público + [01]×[05] disputando. Mudanças de 11/11 no log: [05] R$500→750, 6 conjuntos [03] e 4 conjuntos [04] pausados (Gabriel). Recomendações propostas, nada aplicado.
- 12/11: lista criativos CPL real × frequência em criativos-cpl-frequencia-2026-11-12.md (nenhum anúncio com freq > 5).
- 12/11: 225 anúncios novos (AD14–AD28 × 9 conjuntos) staged em RASCUNHO na [02], conferidos (25 por conjunto, criativos certos, sem erro). Status staged ATIVO. Aguardando usuário: publicar ativo ou pausar antes.
- 12/11: usuário escolheu A. 225 anúncios AD14–AD28 da [02] publicados ativos. Conferido ao vivo: 225 no ar (224 em processamento, 1 em revisão), rascunho vazio. Orçamento da [02] mantido em R$1.250/dia.
- 12/11: CPL real por conjunto de todas as campanhas Black em cpl-real-conjuntos-black26-2026-11-12.md.
- 12/11: criada a [06] Listas RD com criativos AD29–AD36 (16 anúncios), R$500/dia, conjunto igual ao da [02] (A+ público e expansão desligados). Publicada PAUSADA a pedido do usuário. AD34 não existe; AD37–AD41 ficaram de fora.
- 12/11: AD41 ChatGPT Maratona ENAM adicionado na [06] (copy Black), campanha segue PAUSADA.
- 12/11: AD37–AD40 adicionados na [06] (copy Black, 4:5 + 9:16). [06] agora com 21 anúncios, segue PAUSADA.
- 12/11: [06] e seu conjunto foram ATIVADOS pelo usuário (Power Editor, ~14:34 BRT) antes de eu adicionar AD41 e AD37–AD40. Por isso esses 5 anúncios entraram já ativos (AD41 aprovado e rodando; AD37–AD40 em revisão). [06] com 21 anúncios.
- 12/11: criada a [07] (conjunto igual à [01], 176 públicos) com os 21 criativos da [06], R$500/dia, publicada PAUSADA. Atenção: [01], [05] e [07] disputam os mesmos 176 públicos.
- 12/11 (tarde): CPL real por conjunto atualizado (cpl-real-conjuntos-black26-2026-11-12b.md) com sugestão de pausar 5 conjuntos. Nada pausado — aguardando usuário.
- 12/11: tabela completa conjuntos Gerenciador × real em conjuntos-ger-x-real-2026-11-12.md.
- 12/11: análise de posicionamentos por campanha + viabilidade WhatsApp Status em posicionamentos-black26-2026-11-12.md. Obs.: [07] já apresentava gasto (ativada pelo usuário).
- 13/11: AD42 e AD43 adicionados na [06] e [07] (4 anúncios, em revisão; campanhas ativas). Raio-x do dia 12/11 em raio-x-black26-2026-11-12.md. [04] encontrada PAUSADA (pelo usuário).
- 13/11: a pedido do usuário — [01] orçamento R$1.250 → R$750/dia (publicado, conferido ao vivo); pausados [02] Lista Carrinho Abandonado (120253773614410247), [03] Semelhante Leads 2026 (120253774307660247) e [03] Semelhante Visitou Pág. Black (120253774308440247), conferidos PAUSED. Pendente: quando a [07] estabilizar, passar verba da [01] para ela.
- 13/11: CPL real por conjunto atualizado em cpl-real-conjuntos-black26-2026-11-13.md.
- 13/11: a pedido do usuário, mínimo de gasto diário por conjunto na [02] (CBO R$1.250): Lista Clientes R$200, Lista Clicou WhatsApp R$200, Listas RD (8 públicos) R$350. Publicado e conferido. Acompanhar frequência (Clientes e Clicou WhatsApp ~5 mil pessoas, freq. 3,2) e CPL real por 2 dias.
- 13/11: a pedido do usuário, removido o mínimo de R$50/dia de [02] Lista Base de Leads e Lista Engajados (conferido: sem mínimo). Mínimos na [02] agora: Clientes 200, Clicou WhatsApp 200, Listas RD 350, Blacks Anteriores 50, ENAM 50, Leads 2026 50 = R$900 de R$1.250.
- 13/11: perfil 'conhece o G7' dos semelhantes Clientes e Base Completa em perfil-semelhantes-clientes-base-2026-11-13.md.
- 13/11: REGRA DO USUÁRIO — quanto mais tempo o lead conhece o G7, melhor. Métrica-guia: custo por lead que conhece há +1 ano (custo-lead-qualificado-2026-11-13.md).
- 13/11: usuário pediu redistribuição para ~R$ 2.800/dia. Proposta em redistribuicao-orcamento-2800-2026-11-13.md (aguardando confirmação).
- 13/11: APLICADO (usuário: "pode aplicar"): [02] 1.250→1.000; [01] 750→500; [05] 750→500; [06] 500→400; [07] 500→400; [03] campanha PAUSADA. Total Black R$ 2.800/dia. Conferido ao vivo.
- 13/11: análise de anúncios com CPL real estourado (anuncios-cpl-estourado-2026-11-13.md). Proposta de pausar 5 anúncios, aguardando confirmação.
- 13/11: PAUSADOS (usuário: "pode pausar os 5 anúncios"): [01] AD04 120253760876210247; [01] AD13 120253760877290247; [05] AD17 120253838246370247; [02] Leads 2026 AD08 120253773696680247; [02] Base de Leads AD04 120253773670910247. Conferido ao vivo (status PAUSED).
- 13/11 08h30: CPL real por conjunto atualizado (cpl-real-conjuntos-black26-2026-11-13b.md). As mudanças registradas como '13/11' acima foram feitas na noite de 12/11 (horário de Brasília).
- 13/11 08h30: CPL real por anúncio ativo (cpl-real-anuncios-black26-2026-11-13.md).
- 13/11 ~15h15: leads de hoje por campanha (leads-hoje-2026-11-13.md). CPL real do dia R$ 14,69 (parcial).
- 13/11 ~15h: raio-x de performance (raio-x-performance-black26-2026-11-13.md).
- 13/11 ~15h: raio-x dos públicos (raio-x-publicos-black26-2026-11-13.md). Sugestões aguardando confirmação.
- 16/11: sugestões para baixar CPL dos quentes (sugestoes-cpl-quente-2026-11-16.md). Aguardando confirmação.
- 16/11 10h15: CPL real por campanha (cpl-real-campanhas-2026-11-16.md).
- 16/11: CPL real por anúncio da [01] (cpl-real-anuncios-campanha01-2026-11-16.md).
- 16/11: PAUSADO (usuário: "pode pausar o AD08"): [01] AD08 Maratona ENAM 120253760876640247. Status PAUSED conferido (em processamento). AD09 segue ativo.
- 16/11: CPL real por anúncio da [02] (cpl-real-anuncios-campanha02-2026-11-16.md).
- 16/11: PAUSADOS na [02] (usuário: "pode pausar os 8 anúncios"): Listas RD AD08 120253773482740247, AD04 120253773482490247, AD13 120253773483710247, AD18 120253872970980247; Blacks Anteriores AD15 120253872937770247; Leads 2026 AD15 120253872968680247; Base de Leads AD15 120253872968130247; Clicou WhatsApp AD08 120253773696450247. Conferido ao vivo (PAUSED).
- 16/11: CPL real por anúncio da [03] (pausada) (cpl-real-anuncios-campanha03-2026-11-16.md).
- 16/11: CPL real por anúncio da [05] (cpl-real-anuncios-campanha05-2026-11-16.md).
- 16/11: PAUSADO (usuário: "pode pausar o AD15"): [05] AD15 Diário Oficial Maratona ENAM 120253838246040247. Status PAUSED conferido (em processamento).
- 16/11: CPL real por anúncio da [06] (cpl-real-anuncios-campanha06-2026-11-16.md).
- 16/11: PAUSADOS na [06] (usuário: "pode pausar os 4 anúncios"): AD36 Capítulo 2 120253874141400247; AD35 Capítulo 1 120253874140880247; AD29 10 anos Escuro 120253874120890247; AD37 Google Maratona ENAM 120253874548430247. Conferido ao vivo (PAUSED).
- 16/11: CPL real por anúncio da [07] (cpl-real-anuncios-campanha07-2026-11-16.md).
- 16/11: PAUSADOS na [07] (usuário: "pode pausar os 4 anúncios"): AD36 Capítulo 2 120253874691150247; AD35 Capítulo 1 120253874690790247; AD29 10 anos Escuro 120253874689440247; AD39 ChatGPT Esperar a Black 120253874696060247. Conferido ao vivo (PAUSED). Reavaliar [07] em 17/11: se CPL real > R$ 15, propor pausar a campanha.
- 16/11: top 3 públicos quentes (top3-publicos-quentes-2026-11-16.md).
- 16/11: top 15 criativos (top15-criativos-black26-2026-11-16.md).
- 16/11: CRIADA [08] ABO Top 5 Criativos (AD12, AD14, AD10, AD09, AD11), 5 conjuntos × R$ 25/dia, mesma config da [05], criativos reaproveitados. Publicada PAUSADA (campanha e conjuntos pausados; conferido ao vivo). Aguarda ativação do usuário.
- 16/11: [08] +23 conjuntos (06–28), 1 anúncio cada, criativos da [06]/[07] (AD29–AD43, opção B: todos os 23, inclusive os 5 pausados nas outras campanhas). R$ 25/dia cada → [08] total R$ 700/dia. Publicação PAUSADA enviada; sem erros.
- 16/11 12:34 BRT: [08] campanha e 28 conjuntos ATIVADOS pelo usuário no Gerenciador (Power Editor), conferido no histórico. 23 conjuntos novos publicados; 16 anúncios ainda em análise da Meta. Gasto Black passa a ~R$ 3.500/dia (2.800 + 700).
- 16/11: Drive novos criativos AD34, AD044–AD051 conferidos (acesso OK, todos com 1080x1350 e 1080x1920). AD049: pasta 'Tweet Reserve o dia 30' mas arquivos 'Tweet Para quem já estudou no G7'.
- 16/11: [08] +10 conjuntos (29–38), 1 anúncio cada, novos criativos do Drive (AD34 Claro/Escuro, AD44–AD51), copy padrão Black, R$ 25/dia cada. Config igual à [05]. Advantage+ criativo todo OPT_OUT (a chave 'music' foi retirada: a Meta não aceita em imagem; anúncios 29 e 34 corrigidos antes de publicar). Publicação enviada PAUSADA (publish_as_active=false). Se ativar os 10: [08] vai a R$ 950/dia e a Black a ~R$ 3.750/dia.
- 16/11: ATIVADOS (usuário: "Pode ativar esses anúncios") os 10 conjuntos 29–38 da [08] (AD34 Claro/Escuro, AD44–AD51), R$ 25/dia cada. Conferido ao vivo: os 10 ACTIVE/ACTIVE. Anúncios em análise da Meta. [08] passa a R$ 950/dia; gasto Black ~R$ 3.750/dia.
- 16/11 16h35: CPL real por campanha atualizado (cpl-real-campanhas-2026-11-16-tarde.md).
- 16/11: proposta de estrutura nova p/ CPL real R$ 8 (proposta-estrutura-cpl8-2026-11-16.md). Não aplicada.
- 16/11: modelos de mensagem WhatsApp API para a Black (modelos-whatsapp-black-2026-11-16.md).
- 16/11 18h22: CPL real por campanha do dia (cpl-real-campanhas-hoje-2026-11-16-18h.md).
- 16/11 20h02: CPL real por campanha do dia (cpl-real-campanhas-hoje-2026-11-16-20h.md).
- 17/11 08h23: CPL real por campanha (16/11 fechado + 17/11 parcial) (cpl-real-campanhas-2026-11-17-08h.md).
- 17/11 09h44: resultado dos novos criativos AD34, AD44–AD51 na [08] (novos-criativos-08-2026-11-17.md).
- 17/11: base RD (87.574) filtrada sem cadastrados Black26 + top 5.000 quentes (rd-top5000-quentes-2026-11-17.md; listas com PII só no scratchpad).
- 17/11: versão WhatsApp do top 5.000 (números normalizados 55+DDD+9 dígitos; PII só no scratchpad).
- 17/11: cruzamento alunos_14_11_2026 × RD (cruzamento-alunos-rd-2026-11-17.md).
- 17/11: diferença de contagem Black26 explicada: dashboard conta linhas do formulário (4.997, com 530 recadastros), RD conta contatos únicos (4.467 e-mails únicos no banco às 15h13); 854 dos cadastrados Black26 no RD com e-mail indisponível (710 contatos antigos; 151 base legal Recusado; 11 domínios com erro de digitação).
- 18/11: dashboard "cadastros únicos" — tela não está em repositório acessível (G7Juridico/dashboard vazio; acesso ao pagina_vendas bloqueado). Prompt para o outro chat em prompt-dashboard-cadastros-unicos.md.
- 17/11 21h47: CPL real por campanha do dia (cpl-real-campanhas-2026-11-17-21h.md).
- 17/11: análise da [01] (CPL pessoas, duplicados, decisão: manter em R$ 500/dia) (analise-campanha01-2026-11-17.md).
- 17/11 ~22h: raio-x de todas as campanhas em HTML (CPL por pessoa, duplicados, decisão) — https://claude.ai/artifact/33B9uRnE9nh5hz1NUqBQTP (raio-x-campanhas-black26-2026-11-17.html). Proposta: pausar [06] e [07], [02] 1.000→800, [05] 500→800, [08] 950→500, [01] mantém 500. Nada aplicado.
- 17/11: análise por anúncio [06]/[07] e teste de entrega forçada na [08] (anuncios-06-07-entrega-2026-11-17.md). Recomendação revista: em vez de desligar, deixar só AD31 Claro (+AD42 na [07]).
- 17/11 (noite): PAUSADAS (usuário: "Pode desaticar campanha 06 e 07"): [06] Listas RD AD29–AD36 120253873981460247 e [07] Públicos Personalizados AD29–AD41 120253874676570247. Conferido ao vivo: PAUSED/PAUSED. Black passa de ~R$ 3.750 para ~R$ 2.950/dia.
- 17/11 (noite), usuário aprovou "[02] 1.000→800 · [05] 500→800 · [08] 950→500":
  - [05] 120253838129080247: orçamento R$ 500 → R$ 800/dia. Publicado e conferido ao vivo (800).
  - [08] 120253935836590247: 18 conjuntos PAUSADOS (conferido ao vivo), ficam 20 × R$ 25 = R$ 500/dia. Pausados: 03 AD10, 05 AD11, 07 AD29 Escuro, 08 AD30 Claro, 09 AD30 Escuro, 13 AD32 Escuro, 14 AD33 Mosaico Claro, 15 AD33 Mosaico Escuro, 16 AD33 Trinca Claro, 18 AD33 Polaroid Claro, 19 AD33 Polaroid Escuro, 20 AD35, 21 AD36, 22 AD37, 24 AD39, 28 AD43, 30 AD34 Escuro, 35 AD48. Critério: 0–1 pessoa real em 16–17/11 (mantidos AD38 e AD33 Trinca Escuro, 1 pessoa +1 ano cada, para fechar 20).
  - [02] 120253773461420247: NÃO aplicado. Orçamento R$ 800 ficou só em rascunho (não publicado; ao vivo segue R$ 1.000) porque os gastos mínimos dos conjuntos somam R$ 900 (Listas RD 8 públicos 350, Clientes 200, Clicou WhatsApp 200, ENAM 50, Blacks Anteriores 50, Leads 2026 50). Aguardando decisão do usuário.
  - Black ao vivo: [01] 500 + [02] 1.000 + [05] 800 + [08] 500 = R$ 2.800/dia.
- 17/11 (noite), usuário: "pode baixar para R$ 100": [02] Lista Clientes 120253773613390247 e Lista Clicou WhatsApp 120253773614690247 gasto mínimo R$ 200 → R$ 100 (publicado e conferido). Depois [02] 120253773461420247 orçamento R$ 1.000 → R$ 800/dia (publicado, ao vivo 800, campanha em processamento). Mínimos da [02] agora somam R$ 700. Black ao vivo: [01] 500 + [02] 800 + [05] 800 + [08] 500 = R$ 2.600/dia.
- 17/11 (noite), usuário: "suba na campanha 08 ABO, 1 conjunto por criativo e também dentro do 05": 4 vídeos convites AD52–AD55 (Drive → Meta, 4x5 + 9x16). [08]: conjuntos 39–42 (R$ 25/dia cada, config igual) + 1 anúncio cada. [05]: 4 anúncios no conjunto 05. Tudo publicado PAUSADO (conjuntos [08] pausados; anúncios da [05] pausados). Copy padrão Black, Advantage+ criativo OPT_OUT. API01 é mensagem WhatsApp 1:1, não subiu. IDs em ids.md.
- 17/11 (noite), usuário: "pode ativar esses anúncios": ATIVADOS [08] conjuntos 39–42 (AD52–AD55, R$ 25/dia cada → [08] R$ 600/dia) e os 4 anúncios AD52–AD55 dentro da [05]. Conferido ao vivo: conjuntos ACTIVE; anúncios em análise da Meta. Black: [01] 500 + [02] 800 + [05] 800 + [08] 600 = R$ 2.700/dia.
- 17/11 23h09: CPL real (cadastros únicos) por campanha do dia (cpl-real-campanhas-2026-11-17-23h.md).
- 17/11 ~23h: CPL real por anúncio da [08] (cpl-real-anuncios-campanha08-2026-11-17.md).
- 17/11 (noite), usuário: "pode pausar os 4 com CPL acima de R$ 19": PAUSADOS na [08] os conjuntos 25 AD40 ChatGPT Black de 10 Anos (120253936932670247), 11 AD31 Melhor oportunidade Escuro (120253936970100247), 23 AD38 Google Data da Black (120253936931860247), 17 AD33 Trinca Escuro (120253937092150247). Conferido ao vivo. [08] fica com 20 conjuntos ativos × R$ 25 = R$ 500/dia (16 imagens + 4 vídeos). AD32 Claro (R$ 19,12) mantido.
- 17/11 (noite), usuário: "pode subir de todos que estão com cpl real abaixo de R$10 ... para R$50 por dia": [08] conjuntos 34 AD47, 38 AD51, 27 AD42, 33 AD46, 31 AD44, 37 AD50, 32 AD45, 29 AD34 Claro, 01 AD12: R$ 25 → R$ 50/dia. Publicado e conferido ao vivo (50). [08] = 9×50 + 11×25 = R$ 725/dia. Black: [01] 500 + [02] 800 + [05] 800 + [08] 725 = R$ 2.825/dia.
- 18/11 08h27: CPL real (cadastros únicos) por campanha — 17/11 fechado + 18/11 parcial (cpl-real-campanhas-2026-11-18-08h.md).
- 18/11 08h28: CPL real por anúncio ativo da [08] (cpl-real-anuncios-campanha08-2026-11-18.md).
- 18/11: criado público personalizado (lista de clientes, vazio) "[QUENTE] - [LISTA PLATAFORMA] - [ALUNOS] - Base completa alunos_14_11_2026 - Nov/26" id 120253973622860247. Arquivo para upload no Gerenciador preparado no scratchpad (70.055 contatos, PII fora do repo). A MCP da Meta não carrega membros; upload manual em Públicos > Adicionar clientes.
- 18/11, usuário: "crie uma campanha nova igual campanha 08 com os mesmo criativos mas para esse publico": criada [09] 120253973746080247 (ABO, igual à [08]) para o público 120253973720850247. São 20 conjuntos de R$ 25/dia, um para cada criativo ativo da [08], reaproveitando os mesmos creative_ids. Publicada PAUSADA: campanha PAUSED, conferido ao vivo, sem gasto. Se for ativada, soma R$ 500/dia e a Black passa de R$ 2.825 para R$ 3.325/dia. Atenção: o público tinha ~5,3–6,2 mil pessoas na última checagem; 20 conjuntos nele vão disputar as mesmas pessoas e a frequência sobe rápido. IDs em ids.md.
- 18/11, usuário: "pode montar assim, ABO 1 conjunto por criativo no semelhante 1% de clientes": criada [10] 120253974118670247 FRIO ABO com 20 conjuntos de R$ 25/dia, todos no Semelhante 1% Lista Clientes (120253774168360247), que foi o melhor frio da Black 26 com CPL real de R$ 10,15. Usa os mesmos 20 criativos da [09]. Publicada PAUSADA: campanha PAUSED, conferido ao vivo, sem gasto. Se for ativada inteira, soma R$ 500/dia.
- 18/11, usuário: "Na campanha semelhante use a URL https://pg.g7juridico.com.br/black-ads": os 20 anúncios da [10] 120253974118670247 receberam criativos novos, iguais aos anteriores, só que com o link /black-ads. Publicado e conferido ao vivo: os 20 creative_ids novos estão nos anúncios, sem rascunho pendente e com a campanha PAUSED. [08] e [09] não foram mexidas e seguem em /black. Conversão personalizada 1449392020648334 "[Lead Ads] - Black G7" (PageView em /black-ads/obrigado-ads) aparece "Inativa" porque ainda não disparou nenhuma vez. Nada foi alterado nela.
- 18/11, usuário: "quero usar a conversão personalizada sim": tentei trocar a otimização do conjunto 01 da [10] (120253974121060247) para a conversão 1449392020648334 "[Lead Ads] - Black G7". A Meta recusou com "Promoted Object Invalid" (erro 1885014), testando com e sem custom_event_type e com OTHER e LEAD. Causa provável: a conversão foi criada com categoria "Outro" (OTHER), e campanha de Cadastros só aceita conversão personalizada de categoria de cadastro. Desfiz a alteração: o conjunto voltou a LEAD do pixel, conferido ao vivo, sem rascunho pendente. Proposta: criar no Gerenciador de Eventos uma conversão nova com a mesma regra e categoria "Lead". Nenhuma conta usa conversão personalizada hoje (78 conjuntos LEAD, 57 PURCHASE).
- 18/11, usuário: "Já ativei aqui com o evento lead mesmo": o usuário ativou a [10] 120253974118670247 pelo Gerenciador. Conferido ao vivo: campanha ACTIVE e 20 conjuntos ACTIVE de R$ 25/dia cada, otimizando pelo LEAD do pixel 1250040671830251, com link /black-ads. A [09] 120253973746080247 também aparece ACTIVE ao vivo. Black: [01] 500 + [02] 800 + [05] 800 + [08] 725 + [09] 500 + [10] 500 = ~R$ 3.825/dia, se a [09] estiver com os 20 conjuntos ativos.
- 18/11 09h42: CPL real por campanha de hoje (cpl-real-campanhas-2026-11-18-09h.md). [09] e [10] recém-ativadas, quase sem gasto.
- 18/11 09h47: CPL real por anúncio ativo da [08], acumulado e hoje (cpl-real-anuncios-campanha08-2026-11-18-09h.md).
- 18/11 09h50: CPL real geral da Black 26 desde o início, por campanha (cpl-real-geral-black26-2026-11-18.md).
- 19/11 08h39: CPL real geral da Black 26 desde o início (cpl-real-geral-black26-2026-11-19.md).
- 19/11 08h45: CPL real das CBOs (ontem, hoje, desde o início) (cpl-real-cbos-2026-11-19.md).
- 19/11: plano CPL R$ 8 por campanha (plano-cpl8-2026-11-19.md). Nada aplicado; aguardando aprovação.
- 19/11: análise público × posicionamento × anúncio por custo por pessoa nova desde o início (melhores-publico-posicionamento-anuncio-2026-11-19.md).
- 19/11 09h15: CPL de pessoas novas por campanha desde o início (cpl-novos-campanhas-2026-11-19.md).
- 19/11: sugestões para [01], [02], [05] (sugestoes-cbos-01-02-05-2026-11-19.md). Nada aplicado.
- 19/11, usuário: "aplicar tudo" (sugestoes-cbos-01-02-05-2026-11-19.md). Correção: os conjuntos da [02] JÁ excluem o público 120253761230230247 (Cadastrou pág. Black 60D) → item de exclusão não se aplica. Em andamento (conexão com a Meta caindo; uma alteração por vez):
  - FEITO (pausa ao vivo): [01] AD09 120253760876680247 · [05] AD52 120253965333420247, AD53 120253965334720247 · [02] conjuntos Clicou WhatsApp 120253773614690247 e Leads 2026 120253773613640247 · [02] AD14 em 8 públicos 120253872965400247, Base de Leads 120253872966970247, Clientes 120253872935530247, ENAM 120253872966550247.
  - FEITO também: AD14 em Engajados e Blacks Anteriores pausado; rascunho (não publicado) de posicionamento IG feed+stories nos 6 conjuntos ativos da [02] e no conjunto da [01]; gasto mínimo de Clientes 100→0 em rascunho.
  - FALTA: posicionamento [05]; orçamentos [01] 500→600, [02] 800→600; novos anúncios; publicar rascunhos e conferir.
  - Rascunhos: [02] conjuntos publicados (posicionamento + mínimos); campanha [02] orçamento em rascunho voltou p/ 800 (baixar p/ 600 depois); [01] orçamento 600 e posicionamento em rascunho; [05] posicionamento em rascunho. Novos anúncios (rascunho): [01] AD47 120253992696790247.
  - [01] publicado: orçamento 600, IG feed+stories, novos anúncios AD47 120253992696790247, AD45 120253992704170247, AD21 Claro 120253992708220247, AD24 Claro 120253992722230247 (conferir ao vivo).
  - [05] publicado: IG feed+stories, novos anúncios AD47 120253992757210247, AD45 120253992772450247, AD12 120253992774230247. FALTA: [02] AD47+AD45 nos 6 conjuntos ativos e orçamento 800→600; conferir tudo ao vivo.
  - CONFERIDO AO VIVO: 8 conjuntos (01, 05 e 6 da [02]) só Instagram feed+stories, públicos mantidos (176 / 8 / 1); [01] orçamento 600; Clientes sem gasto mínimo; pausas OK (AD53 status PAUSED, efetivo "em análise" por causa da troca de posicionamento). Anúncios novos [01]/[05] ativos ou em análise. [02]: 12 anúncios AD47/AD45 + orçamento 600 sendo publicados.
  - [02] publicado e conferido ao vivo: orçamento R$ 600/dia; 12 anúncios novos (AD47/AD45) nos 6 conjuntos ativos: 8 públicos 120253992859250247 / 120253992900120247 · Base de Leads 120253992913360247 / 120253992921730247 · Clientes 120253992927370247 / 120253992931140247 · ENAM 120253992934000247 / 120253992937230247 · Engajados 120253992939770247 / 120253992941950247 · Blacks Anteriores 120253992945340247 / 120253992948610247 (em processamento/análise da Meta). Nenhum rascunho pendente.
  - Resultado "aplicar tudo": Black CBOs [01] 600 + [02] 600 + [05] 800 = R$ 2.000/dia; todos os conjuntos das três só em Instagram feed+stories.
- 19/11 11h03: CPL real das ABOs [08] [09] [10] (cpl-real-abos-2026-11-19.md).
- 19/11 11h: HTML ABOs por anúncio com CPL de novos por dia e acumulado (abo-anuncios-cpl-novos.html) — https://claude.ai/artifact/A1kvkFEPuLYuvZujeP2xmE
- 19/11, usuário: "pode pausar, mantém os quatro perto de R$ 10": ABOs — pausar 51 conjuntos com CPL de novos acumulado > R$ 10 (exceto AD45/AD51 [08], AD51/AD47 [10]). Ficam 9 ativos: [08] AD47, AD45, AD51; [09] AD47, AD45; [10] AD09, AD14, AD51, AD47. Lista de ids: scratchpad abo/pausar51.json. Em andamento.
- 19/11: lista RD "leads-black-g7-2026" (5.026 linhas) tratada para público Meta: 5.024 contatos únicos (2 e-mails inválidos removidos), colunas email/phone/fn/ln/ct/st/country, telefone 55+DDD+9. Arquivo só no scratchpad (PII fora do repo); usuário vai subir manualmente e criar o público para exclusão.
  - FEITO e conferido ao vivo: 51 conjuntos ABO pausados (0 falhas). Ativos (9): [08] 34 AD47 R$50, 32 AD45 R$50, 38 AD51 R$50; [09] 01 AD47 R$25, 05 AD45 R$25; [10] 11 AD09, 12 AD14, 02 AD51, 01 AD47 R$25 cada. ABOs = R$ 300/dia; Black = CBOs 2.000 + ABOs 300 = R$ 2.300/dia.
- 19/11 12h: HTML CPL real por campanha e por dia, 06/11–19/11 (cpl-real-campanhas-por-dia.html) — https://claude.ai/artifact/WKVzzHCXgcR3Tavqn8matN. Perenes fora (cadastros não chegam no banco).
- 19/11: diagnóstico + plano Fase 02 para CPL real ~R$ 8 (plano-fase02-cpl8-2026-11-19.md). Achado principal: [02] frequência acumulada 12,2; custo por visita dobrou (R$ 1,80→3,40), conversão da página estável. Nada aplicado.
- 19/11, usuário: "crie a campanha 11, 12 e 14": criadas e publicadas com a CAMPANHA pausada (conjuntos/anúncios com status ativo, não entregam com campanha pausada). Conferido ao vivo: 3 campanhas PAUSED. IDs em ids.md. Obs.: criativo AD14 (1763180304753240) tem "resumo do site" (website_summary) OPT_IN dentro do criativo.

## 19/11 — Troca do AD14 nas campanhas [11] e [12] (pedido: "pode trocar o AD14")
- Criativo novo 1642905490915724 "[BLACK26] - [AD14] - Edital Maratona ENAM - /black limpo": um texto só (copy padrão Black), título "Black 10 anos G7", descrição "Entre para o Grupo Oficial", link https://pg.g7juridico.com.br/black, SAIBA MAIS, mesmas UTMs, Advantage+ criativo e todas as melhorias automáticas desligadas. Imagem 4x5 (2bc422d0…) como padrão e 9x16 (cc7b143d…) em stories/reels.
- Trocado e publicado nos anúncios 120253994189410247 ([11]), 120253994226360247 e 120253994232710247 ([12]). Leitura confirmou creative_id novo; status em análise. Campanhas [11], [12], [14] seguem PAUSADAS.
- AD56–AD59 (Nativo): ainda não estão na conta Meta. Roteiros e artes (1080x1350 e 1080x1920) estão no Drive, revisados, com a copy padrão Black. Nada criado.

## 19/11 — AD56–AD59 (Nativos) subidos e colocados no [11] (pedido: "pode subir os 4 e colocar no 11")
- Artes baixadas do Drive (1080x1350 e 1080x1920). Envio para a Meta exigiu liberar o host rupload.facebook.com no ambiente "G7 tráfego (trafego-ia)".
- Criativos limpos (1 texto padrão Black, título "Black 10 anos G7", descrição "Entre para o Grupo Oficial", /black, SAIBA MAIS, UTMs padrão, automáticos OFF, 4x5 padrão + 9x16 em stories/reels).
- Anúncios criados no conjunto 120253994179060247 do [11] e publicados; leitura confirma creative_id e status em análise. Campanha [11] segue PAUSADA.
- Obs.: no Drive a arte do AD56 tem nome "Nativo Depoimentos", mas o conteúdo é "Por que deveria esperar?".

## 19/11 — Ativação da Fase 02 (pedido: "ativar 11, 12 e 14")
- Ativadas as campanhas [11] 120253994170450247 (CBO R$ 900), [12] 120253994217360247 (CBO R$ 500) e [14] 120253994278440247 (ABO, conjunto R$ 100). +R$ 1.500/dia.
- Leitura confirmou os 22 anúncios das três campanhas com status efetivo ACTIVE (11 no [11], 8 no [12], 3 no [14]).
- Campanhas antigas ([01], [02], [05], [08], [09], [10]) NÃO foram mexidas — nenhum corte foi pedido. Gasto Black estimado agora ~R$ 3.800/dia.

## 19/11 — Corte de 50% nas antigas (pedido: "pode cortar 50% das antigas") — EM ANDAMENTO
- Plano: [01] 600→300; [02] 600→300; [05] 800→400; [08] conj. 34/32/38 R$50→25; [09] conj. 01/05 R$25→12,50; [10] conj. 01/02/11/12 R$25→12,50.
- [02] gasto mínimo dos conjuntos (somava R$450): Listas RD 120253773465330247 350→175, Lista ENAM 120253773614080247 50→25, Lista Blacks Anteriores 120253773613810247 50→25 — STAGED em rascunho (falta publicar).
- Publicado (PUBLISHING) o gasto mínimo novo dos 3 conjuntos da [02].
- STAGED: [01] 120253760319570247 daily_budget 30000; [02] 120253773461420247 daily_budget 30000. Falta: [05] 120253838129080247 → 40000, publicar campanhas, e ABOs.
- STAGED [05] 40000; publicado (PUBLISHING) [01],[02],[05]. Falta: ABOs [08] 3 conj→2500, [09] 2 conj→1250, [10] 4 conj→1250.
- CONCLUÍDO e confirmado ao vivo: [01] R$300, [02] R$300 (mín. conjuntos 175/25/25), [05] R$400; [08] 32/34/38 R$25 cada; [09] 01/05 R$12,50; [10] 01/02/11/12 R$12,50. Antigas: R$2.300 → R$1.150/dia. Total Black ≈ R$2.650/dia (antigas R$1.150 + Fase 02 R$1.500).

## 19/11 — Troca de links das perenes (pedido: "pode trocar")
- [CAD26] 120252356388350247 (10 anúncios), [ISC26] 120252122540150247 (12), [QUE26] 120251872401200247 (27): 49 anúncios ativos / 40 criativos.
- materiais.g7juridico.com.br/<caminho> → pg.g7juridico.com.br/<mesmo caminho> (caderno-de-atualizacoes-juridicas-cadastro, desafiog7, pdf-questoes/cadastro). Texto, mídia, CTA e UTMs mantidos.
- Progresso por anúncio em scratchpad/links-perenes/progresso.tsv.
- CONCLUÍDO (20/11): 48 de 49 anúncios com link novo pg.g7juridico.com.br, verificado ao vivo (novo creative_id + link_url). CAD26 9/9, ISC26 10/11, QUE26 29/29. Nenhum erro; nenhum status/orçamento alterado. Após publicar: 16 do QUE26 em PENDING_REVIEW, demais ACTIVE/IN_PROCESS.
- NÃO trocado: 120252855066160247 [ISC26] [AD03] - Gabarito (criativo 1676824976746549): a API não devolve a mídia do criativo; recriar sairia sem imagem. Segue ativo no link antigo — trocar à mão no Gerenciador.
- 9 anúncios ISC26 tinham vários textos (asset_feed_spec): reenviado igual, só o link mudou.
- [15] campanha 120253999922290247 criada em rascunho, PAUSADA, CBO R$300 (pedido: nova campanha [15], R$300/dia)
- [15] conjunto 120253999928470247 (rascunho): mesmo público da [11] (185 públicos, exc. Cadastrou Black), IG feed+stories, Lead pixel. Aguardando criativos AD62–AD69 (subagente).
- [15] anúncios criados (rascunho): AD62 120253999984620247, AD63 120253999984650247
- [15] AD64 120253999984700247, AD65 120253999984740247
- [15] AD66 120253999985190247, AD67 120253999985270247
- [15] AD68 120253999985330247, AD69 120253999985690247. Campanha publicada PAUSADA (confirmado: PAUSED, R$300); 8 anúncios publicados, em análise (IN_PROCESS). Todos → https://pg.g7juridico.com.br/black-v2.
- [15] conjunto 120253999928470247 (pedido: 'remover sugestao... excluir lista cadastrados black 2026'): 'Usar como sugestão' desligado (targeting_relaxation_types custom_audience=0, lookalike=0), exclusão + 120253993366660247 publico-cadastrados-black26-rd.csv. Confirmado ao vivo: 185 públicos, 0 semelhantes implícitos, 2 exclusões.

## 20/11 — 'pode aplicar em todas': desligar 'Usar como sugestão' + excluir lista cadastrados Black 26 (120253993366660247) em todos os conjuntos ativos da Black ([01],[02],[05],[08],[09],[10],[11],[12],[14]) — EM ANDAMENTO (subagente; progresso em scratchpad/excl-todas/progresso.tsv)
- CONCLUÍDO: 21 conjuntos ativos ([01] 1, [02] 6, [05] 1, [08] 3, [09] 2, [10] 4, [11] 1, [12] 2, [14] 1) com targeting_relaxation_types custom_audience=0/lookalike=0 e exclusão + 120253993366660247; nº de públicos inalterado; exclusões anteriores mantidas. Verificado ao vivo; todos ACTIVE. Orçamentos/status/anúncios não alterados.
- 20/11: [15] 120253999922290247 ativada pelo usuário no Gerenciador (confirmado: 8 anúncios ACTIVE, já entregando). Black ≈ R$2.950/dia com a [15].

## 20/11 — Campanha de AQUECIMENTO [16] (pedido: criar aquecimento para cadastrados Black, clique no link → YouTube; R$100/dia)
- Campanha 120254000719000247 "[BLACK26] - [AQUECIMENTO] - [16] - [CLIQUE] - [QUENTE] - CBO Cadastrados Black → YouTube" · Tráfego · CBO R$100 · rascunho PAUSADA.
- Conjunto 120254000725380247: público = 120253761230230247 (pixel Cadastrou Black 60D) + 120253993366660247 (lista RD cadastrados); sem sugestão; IG feed+stories; 18+; otimização cliques no link.
- Criativos AQC AD03 (claro e escuro), AD06, AD07, AD08: pendentes (upload de imagem).
- [16] renomeada: '[BLACK26] - [FASE02] - [AQUECIMENTO] - [16] - [CLIQUE] - [QUENTE] - CBO Cadastrados Black → YouTube'. Usuário autorizou a ferramenta genérica de upload (ads_create_upload_url/finalize_upload); criativos/anúncios em andamento (subagente).
- [16] concluída e publicada PAUSADA (confirmado: PAUSED, R$100). Pedido: "Usaremos apenas essa 4 no aquecimento". Imagens subidas por URL pública do Drive (lh3.googleusercontent.com/d/ID=s0) após o usuário compartilhar a pasta. Anúncios em análise:
  - AD03 (versão clara) 120254000890780247 / cr 1572827758209105
  - AD06 120254000893580247 / cr 1881110206656747
  - AD07 120254000895020247 / cr 1220479977215461
  - AD08 120254000895840247 / cr 2328650924651363
  - Criativo AD03 Escuro 1089520960805983 criado mas sem anúncio.
- 20/11: [16] ATIVADA (pedido: 'ativar 16'). Campanha ACTIVE; 4 anúncios em análise (PENDING_REVIEW). Black ≈ R$3.050/dia.

## 20/11 — AD60/AD61 (/black) na [11] (pedido: 2 novos criativos; escolhido [11])
- Imagens por URL Drive pública: AD60 4x5 b0e6a4b450425cfa5d5b93afa40bc4ce / 9x16 ad15734b3b744673f2b86e7596ae18da; AD61 4x5 b2433355f5610597ae50cb0994727367 / 9x16 744782b470540084b56ddac414abc9d3
- Criativos: AD60 1147792461043637, AD61 1280518727630234 (copy padrão, /black, automáticos OFF). Criando anúncios no conjunto 120253994179060247.
- Anúncios publicados na [11] (em análise): AD60 120254000948370247, AD61 120254000948580247. [11] agora com 13 anúncios.
- 20/11: [15] orçamento R$300 → R$450 (pedido: 'pode subir a 15 para 450'). Confirmado ao vivo. Obs.: nome da campanha aparece agora como [FASE01] (alterado fora do copiloto).
- 20/11: usuário ajustou os nomes das campanhas no Gerenciador (nomenclatura dele prevalece; ids.md mantém os IDs).

## 20/11 — CPL real do dia (parcial)
- Relatório cpl-real-2026-11-20-parcial.md. Captação R$1.138 / 158 pessoas = R$7,20. [15] V2 R$3,25; [12] R$4,89; [11] R$16,51 (pior).
- Correção: o relatório "20/11 parcial" acima era na verdade de 21/11 de manhã (gasto Meta cedo × leads até 18h22). Foi substituído por cpl-real-hoje-2026-11-21-18h.md: captação R$2.021 / 158 pessoas = R$12,79; [15] R$10,40; [11] R$10,98; [02] R$20,76; [14] R$21,44.
- 21/11 ~18h30: relatório cpl-real-3d-2026-11-19a21.md. CPL real 3d R$14,94 (580 pessoas, R$8.664). Melhor [15] R$10,64; piores [14] R$29,90, [02] R$22,23, [09] R$20,25.
- 21/11 ~18h40: usuário pediu pausar [14] (120253994278440247) e [02] (120253773461420247). Iniciando.
- Feito: [14] e [02] PAUSED (confirmado effective_status PAUSED). Saem ~R$400/dia (02 R$300 + 14 R$100). Captação ativa agora ≈ R$2.700/dia. Verba não realocada (aguarda decisão).
- 21/11: pedido — criar [17] Aquecimento ABO (cópia da [16]) com AD01/AD02/AD04/AD05, 1 conjunto por anúncio a R$25/dia, tudo PAUSADO. Delegado a subagente; progresso em scratchpad/aqc2/progresso.tsv.
- [17] criada e publicada PAUSADA (campanha 120254026022800247, 4 conjuntos R$25, 4 anúncios). IDs em ids.md. Nada ativado.
- 22/11: usuário pediu 'ativar 17'. Iniciando ativação (campanha + 4 conjuntos + 4 anúncios).
- [17] ATIVADA a pedido do usuário: campanha + 4 conjuntos + 4 anúncios com status ACTIVE (anúncios em IN_PROCESS/revisão). +R$100/dia. [16] segue ativa em paralelo (mesmo público).
- 23/11: relatório cpl-real-black-acumulado-2026-11-23.md — captação R$52.870 / 3.779 pessoas = R$13,99 real (pixel R$8,51).
- 23/11: [09] Lista Alunos (120253973746080247) PAUSADA a pedido do usuário (confirmado PAUSED). Sai R$25/dia; captação ativa ≈ R$2.675/dia.
- 23/11 09h: cpl-real-hoje-2026-11-23-09h.md — R$820 / 80 pessoas = R$10,25. [11] pior (R$15,29) e já gastou 31% do orçamento.
- 23/11: [11] orçamento 900→600/dia a pedido do usuário (confirmado live: 600, ACTIVE). Captação ativa ≈ R$2.375/dia.
- 23/11 09h08: CPL real hoje R$847 / 87 pessoas = R$9,74 ([05] 7,23; [01] 7,89; [15] 8,86; [12] 10,05; [11] 12,92; [08] 12,98; [10] 12,15).
- 23/11: cpl-real-3d-2026-11-21a23.md — 3d R$7.213 / 578 = R$12,48; dia 23 parcial R$9,92.
- 23/11: [12] orçamento 500→300/dia a pedido do usuário (confirmado live: 300, ACTIVE). Captação ativa ≈ R$2.175/dia ([01]300 [05]400 [08]75 [10]50 [11]600 [12]300 [15]450).
- 23/11 13h10: cpl-real-hoje-2026-11-23-13h.md — R$1.394 / 138 = R$10,10. Sem UTM 73.
- 23/11: pedido — CPL real só com leads NOVOS no RD Station. Sem campo no Supabase (rd_status só 'ok'). Usando export RD da lista Black (19/11, 'Data da primeira conversão'): antigo no RD = 1ª conversão < 05/11. Cruzamento por hash (sem PII no repo) para 05–18/11.
- 23/11: cpl-novos-rd-2026-11-05a18.md — CPL novos no RD (05–18/11) R$37,27 vs R$14,31 novos Black. [02]/[06] Listas RD: 8–11% novos (CPL R$160–209). Precisa export RD novo para 19/11+.
- 24/11 ~09h50: cpl-real-2026-11-23e24.md — 23/11 fechado R$2.645 / 243 = R$10,88; hoje parcial R$12,66. 215 sem UTM em 23/11 (~20 com fbclid).
- 24/11: geral-black-2026-11-24.md — captação R$55.396 / 3.995 = R$13,87 real; ritmo ok (falta ≈R$2.090/dia).
- 24/11 18h47: cpl-real-2026-11-24-19h.md — hoje R$1.423 / 112 = R$12,70 ([01] e [05] ~R$21); geral R$56.161 / 4.051 = R$13,86. AD70–72 (vídeos 4x5/9x16 + doc de copy) localizados no Drive; aguardando destino.
- 24/11: pedido — subir AD70/71/72 (vídeos convite) na [15], [01], [05] e [11]. Regra: publicar PAUSADOS, ativar só com pedido. Delegado a subagente; progresso em scratchpad/ad70/progresso.tsv.
- 24/11: AD70–72 publicados PAUSADOS nas [15], [01], [05], [11] (12 anúncios, 0 erros, em revisão). Campanhas e orçamentos intactos. IDs em ids.md. Aguardando 'ativar'.
- 25/11: usuário pediu 'ativar AD70–72' (12 anúncios). Iniciando ativação um a um; progresso em scratchpad/ad70/ativacao.tsv.
- 25/11: AD70–72 ATIVADOS (12 anúncios). Confirmado: [15], [01], [05] ACTIVE/ACTIVE; [11] ACTIVE/IN_PROCESS (processando).
- 25/11: novo criativo AQC AD16 'Faltam 3 dias' (lembrete, rodar só 27/11 p/ inscritos, → YouTube). Arquivos localizados (claro/escuro 4x5 e 9x16). Proposta: conjunto novo na [17] com agenda 27/11. Aguardando orçamento.
- 25/11 08h30: 24/11 fechado R$1.990 / 138 = R$14,42 ([01] R$25, [05] R$22,6 — 2º dia ruim); geral R$57.088 / 4.097 = R$13,93.
- 25/11: CPL real 3d (22–24/11): [10] 7,94 · [08] 8,02 · [15] 10,66 · [05] 12,43 · [11] 12,57 · [01] 13,47 · [12] 16,00. Abaixo de R$10 só [08] e [10] (orçamentos pequenos).
- 25/11: usuário pediu pausar [12] (120253994217360247) e [05] (120253838129080247). Iniciando.
- 25/11: [12] e [05] PAUSADAS (confirmado PAUSED). Captação ativa: [01]300 [08]75 [10]50 [11]600 [15]450 = R$1.475/dia vs ≈R$2.150 necessários (subgasto ≈R$4k até 30/11). AD70–72 da [05] param junto.
- 25/11: cpl-novos-ativas-2026-11-25.md — CPL novos ativas: ontem 13,66 · 3d 12,14 · geral 12,99. [01] ontem 31,41.
- 25/11: comparativo-bla25-bla26-captacao.md (até 24/11): 2026 R$56,7k / 6.941 pixel (CPL 8,17) × 2025 R$42,5k / 2.927 (14,51). CPM igual ~R$20; CTR link 0,72% × 0,78%. CPL real 2026 ≈13,9.
- 25/11: total 2025 × 2026 adicionado ao comparativo (2026 até agora R$57,1k / 6.981 pixel / ≈4.100 pessoas).
- 25/11: novos AQC localizados no Drive: AD14 (5 dias), AD15 (4 dias), AD16 (3 dias), AD21–23 Notas. Proposta enviada ao usuário; aguardando confirmação/orçamento.
- 25/11: usuário aprovou 'pode montar assim': [17] + 4 conjuntos (AD14 hoje→23h59 R$100; AD15 26/11 R$100; AD16 27/11 R$100; Notas AD21–23 até 30/11 R$50/dia). Montar PAUSADO. Delegado a subagente; progresso em scratchpad/ad16/progresso.tsv.
- 25/11: usuário pediu 'ativar AD14 e Notas' (aguardando subagente terminar a montagem).

## 25/11 ~17h45 — Aquecimento [17]: 4 conjuntos novos criados + ativação AD14 e Notas
- Campanha [17] 120254026022800247. Criados 4 conjuntos (mesmo público/link/copy do AD01) e 6 anúncios (versão claro), publicados PAUSADOS.
- AD14/AD15/AD16: orçamento **vitalício R$100** cada (Meta exige ≥24h para orçamento diário, erro 1487793). Notas: R$50/dia até 30/11.
- Início AD14 e Notas movido para 25/11 18:00 (horário original já tinha passado).
- Pedido "ativar AD14 e Notas": ativados conjunto AD14 + anúncio AD14, conjunto Notas + AD21, AD22, AD23. Leitura ao vivo: AD14 ACTIVE (PENDING_REVIEW), AD21–23 ACTIVE (IN_PROCESS).
- AD15 e AD16 seguem PAUSADOS (rodar só 26/11 e 27/11 quando pedido).

## 25/11 — Notas AD21-23: término alterado
- Pedido: "Notas AD21-23 - pode rodar até dia 30/11 ás 20:00." Conjunto 120254092411560247 end_time → 2026-11-30 20:00 (-0300). Publicado; leitura ao vivo: ACTIVE/ACTIVE, R$50/dia, 25/11 18:00 → 30/11 20:00.

## 26/11 — [01] Públicos Personalizados: orçamento 300 → 200
- Pedido: "pode cortar a 01 para 200". Campanha 120253760319570247 daily_budget 20000 (CBO), publicado só esse objeto. Leitura ao vivo: ACTIVE, R$200/dia.
- Motivo: CPL de novos 31,41 (24/11), 26,80 (25/11), 17,52 em 3 dias.
- Ativas captação agora: [01] 200, [08] 75, [10] 50, [11] 600, [15] 450 = R$1.375/dia.

## 26/11 — [08] AD51 e AD45: orçamento 25 → 50
- Pedido: "pode subir AD51 e AD45 para 50". Conjuntos 120253940836090247 (38 AD51 Tweet Sorteios) e 120253940836710247 (32 AD45 Nativo O Que Esperar) daily_budget 5000; publicados só esses 2. Leitura ao vivo: ambos ACTIVE/ACTIVE, R$50/dia. AD47 segue R$25.
- [08] agora R$125/dia. Captação ativa: [01] 200, [08] 125, [10] 50, [11] 600, [15] 450 = R$1.425/dia.

## 26/11 — Nova campanha [18] captação com criativos de aquecimento (em montagem)
- Pedido: campanha nova CBO R$500/dia; conjuntos por público (opção 1): (A) Todos os Públicos Personalizados G7 (mesma lista do [08]); (B) Visitou a página Black 60D (120253761230320247). Ambos excluem cadastrados (pixel 60D 120253761230230247 + lista RD 120253993366660247). Mínimo R$100/conjunto.
- Criativos: os 11 de aquecimento sem "Faltam X dias" (AD01–08, AD21–23); texto do AD51, link /black, UTMs padrão. Tudo PAUSADO até pedido de ativação.
- Obs.: na consulta de CPL real, regex de campanha precisa incluir [18].

## 26/11 — Ativado AD15 Faltam 4 dias ([17])
- Pedido: "ativar AD15". Conjunto 120254092390600247 e anúncio 120254092428160247 ativados. Leitura ao vivo: anúncio ACTIVE (IN_PROCESS). Vitalício R$100, até 26/11 23:59. AD16 segue pausado (27/11).

## 26/11 — Campanha [18] montada (PAUSADA)
- Campanha 120254110989160247, CBO R$500/dia, 2 conjuntos (A públicos personalizados, B visitou Black 60D), mín. R$100 cada, exclui cadastrados.
- 11 criativos de aquecimento (sem "faltam X dias") com texto/URL do AD51; 22 anúncios. Tudo publicado PAUSADO, verificado ao vivo. IDs em ids.md.
- Desvios: 9x16 aplicado em story+reels em todos (7 originais usavam 9x16 só no IG story); AD07 com 1 texto só (original tinha 6 variações).
- Nada ativado — aguardando pedido.

## 26/11 — Campanha [18] ATIVADA (pedido do usuário)
- Ativação dos conjuntos recusada pela Meta (erro 1885648 "mínimo maior que orçamento", apesar de 2×R$100 < R$500).
- Usuário autorizou: removido daily_min_spend_target dos 2 conjuntos (agora 0) e ativado tudo.
- Campanha 120254110989160247 ATIVA (R$500/dia CBO), conjuntos A e B ATIVOS, 22 anúncios ATIVOS (4 do conj. B ainda IN_PROCESS/revisão no momento da checagem).
- Captação total passa a R$1.925/dia.

## 27/11 — AD16 ativado + montagem AD18/19/20 programados
- Pedido: "pode montar assim e ativar o AD16" / "deixa programado para começar".
- AD16 Faltam 3 dias ([17]): conjunto 120254092399400247 e anúncio 120254095397750247 ATIVOS (anúncio IN_PROCESS). Vitalício R$100, 27/11 00:00–23:59.
- Em montagem (subagente) na [17], mesmo público/link do AD14, copy do doc: AD18 É amanhã (29/11 00:00–23:59, vitalício R$100) e AD19+AD20 É hoje (30/11 00:00–20:00, vitalício R$150). Publicação ATIVA com início agendado.
- 27/11: AD18/19/20 publicados ATIVOS e agendados (conferido ao vivo). Conjuntos 120254146954150247 (29/11, R$100) e 120254146999970247 (30/11 até 20h, R$150). 6 artes com hashes distintos (sem duplicata). Anúncios em revisão. IDs em ids.md.
- 28/11 16h: CPL real parcial hoje R$1.047 / 39 = R$26,84 (cpl-real-hoje-2026-11-28-16h.md). AD18/19/20 aprovados.
- 28/11: checagem aquecimento [16]/[17] OK. Notas AD21-23 está R$150/dia (alterado 26/11 08:33 por membro da equipe no Gerenciador, de R$50). AD18/19/20 aprovados e agendados.
- 30/11 08h33: CPL real parcial R$506 / 42 = R$12,05. AD19/AD20 rodando (Meta concentrando no AD20).
- 30/11: cpl-real-geral-3d-hoje-2026-11-30.md — geral R$14,27 · 3d R$17,52 · hoje R$12,20.

## 30/11 — [18] PAUSADA e verba para [11]
- Pedido: "pode tirar verba da 18 e passar para a 11 - e desativa campanha 18."
- [18] 120254110989160247 PAUSADA (conferido PAUSED). Motivo: CPL real 24,79 geral / 22,65 3d / 28,10 hoje.
- [11] 120253994170450247: estava R$200/dia (reduzida antes por fora, não por mim) → R$700/dia (+R$500 da [18]). Publicado; leitura ao vivo R$700, ACTIVE (IN_PROCESS processando a edição).

## 30/11 — [15] e [01] PAUSADAS, verba para [11]
- Pedido: "Coloque a verba de todas as campanhas 15, 01 para campanha 11 e depois desative as campanhas 15,01."
- [11] 120253994170450247: R$700 → R$1.400/dia (+[15] R$500 +[01] R$200). Publicado; ao vivo ACTIVE/ACTIVE R$1.400.
- [15] 120253999922290247 PAUSADA; [01] 120253760319570247 PAUSADA (conferido PAUSED).
- Captação ativa agora: [11] R$1.400 + [08] R$125 = R$1.525/dia.
- 30/11 10h18: CPL real ativas [11] 6,50 · [08] 7,49; dia R$711 / 68 = R$10,45.
- 30/11 11h41: CPL real ativas [11] 6,59 (42 / R$277) · [08] 7,11 (9 / R$64); dia R$821 / 82 = R$10,01. [16] aparece com orçamento R$500/dia (antes R$100; alterado por fora).

## 30/11 — Anúncios ENAM pausados
- Pedido: "Anúncios sobre ENAM precisamos desativar todas, ENAM foi ontem."
- Ativos encontrados (nome) e PAUSADOS, ambos na [11] conj. 120253994179060247: AD21 Chat Maratona ENAM Claro 120253994185450247 (PAUSED) e AD47 Nativo 6º ENAM 120253994184070247 (PAUSED, effective IN_PROCESS propagando).
- Conferido texto dos demais ativos de captação ([11]/[08]): nenhum cita ENAM. Artes não conferidas visualmente.
- Obs.: na [17] apareceram AD19/AD20 duplicados (120254214388060247 / 120254214388070247) criados por fora.
- 30/11 16h54: CPL real ativas [11] 6,66 (99 / R$659) · [08] 5,94 (16 / R$95) → 6,56; dia R$1.235 / 146 = R$8,46. Aquecimento [17] já R$687,55 hoje, [16] R$178.
- 30/11 17h05: CPL novos ativas [11] 6,75 (100 / R$675) · [08] 6,00 (16 / R$96) → 6,65 (116 / R$771).

## 30/11 — Carrinho: 4 campanhas (00–03) em montagem
- Pedido: "Programa para começar hoje ás 21:00 as campanhas. Orçamento em cada uma R$1.000 por dia todas CBOs."
- 00 Alcance Inscritos · 01 Vendas Inscritos · 02 Vendas Visitou Black (exc. inscritos) · 03 Vendas Todos Personalizados (exc. inscritos e visitou). CBO R$1.000/dia cada, 30/11 21:00 → 01/12 23:59, ativas com início agendado.
- Criativos [CAR] AD02 Professores, AD03 Matrículas abertas, AD04 Metade do preço Claro/Escuro (4 por campanha). Link www.g7juridico.com.br, texto do usuário.
- Checagem do evento Purchase no pixel antes de publicar ativo. Montagem delegada a subagente.
- 30/11 ~17h30: 4 campanhas carrinho publicadas ATIVAS com início 21:00 (conferido ao vivo). Pixel com Purchase diário (~900 desde 07/11). Conj. 00 e seus 4 anúncios ainda em revisão (IN_PROCESS); Meta removeu 'frequently_in' no 00 (otimização alcance). IDs em ids.md.

## 30/11 — Carrinho 2: 3 campanhas ABO (04–06) em montagem
- Pedido: "campanhas novas ABO 1 conjunto 1 anuncio" — alcance inscritos, vendas inscritos, vendas todos personalizados; "R$100 por conjuntos".
- Criativos [CAR] AD05–AD09, AD11–AD14 (AD10 RF ENAM fora até confirmação). Texto/link de cada doc do Drive (padrão se faltar).
- Montagem delegada a subagente; publicação PAUSADA até o usuário pedir ativação.
- 30/11 ~18h52: carrinho 2 publicado ATIVO, início 21:00 (conferido campanhas ACTIVE). 54 conjuntos × R$100 = R$5.400/dia (Claro+Escuro dobrou o previsto de R$2.700). Anúncios em revisão.
- 30/11: usuário escolheu 'Opção 03' — baixar os 54 conjuntos das ABO 04/05/06 de R$100 para R$50 (total R$2.700/dia). Em execução (subagente).

## 30/11 20:40 — Checagem pré-21h (carrinho 00–03)
- Conjunto 00 (120254222559600247): os 4 anúncios saíram da revisão — effective_status ACTIVE.
- Campanhas 00–03: ACTIVE, início 30/11 21:00, fim 01/12 23:59, R$1.000/dia cada. Sem problema.
- Redução ABO 04–06 para R$50: subagente ainda montando rascunhos; parado esperando aprovação de permissão de ferramenta do usuário.

## 30/11 ~21:01 — ABO 04/05/06 baixadas para R$50/conjunto (Opção 03)
- 54 conjuntos em R$50/dia, ACTIVE; início 30/11 21:00 e fim 01/12 23:59 inalterados. Conferido ao vivo (leitura dos 54).
- Publicado com atraso: 42 conjuntos às ~20:59 e 12 às ~21:01. Nos primeiros minutos, os 12 da campanha 04 (AD05–AD11) podem ter rodado com R$100.
- Esses 12 rascunhos sumiram antes de publicar (provavelmente expiraram), então foram montados de novo e publicados à parte.
- Total das 3 ABO: R$2.700/dia. Conta a partir das 21h ≈ R$8.200/dia (carrinho 00–03 R$4.000 + ABO R$2.700 + [11] R$1.400 + [08] R$125).

## 01/12 ~16h10 — AD15 "Últimas horas" nas campanhas 00 e 04 (publicado ATIVO, a pedido)
- Fonte: Drive 1VJHxmX5mOOZCo_wyE6TvSoDmGBBHSc1B (4:5 13IWEp6GgsnuGwXjE3C1VtO8MEdycJv2c; 9:16 1WAjnY8MZRV9ccsAuyO5fMmm7CYf05GtD).
- Criativo 1706500221089136: 9:16 em stories/reels FB+IG, 4:5 nos demais. Texto, título, descrição, link e UTMs iguais aos do carrinho; Advantage+ todo OPT_OUT.
- 00: anúncio 120254243441940247 no conjunto 120254222559600247 (CBO R$1.000, orçamento inalterado).
- 04: conjunto novo 120254243443580247 "04 - Inscritos Black 26 - AD15 Últimas horas", com a mesma segmentação dos demais (Pixel Black 60D + lista RD, 25–65, BR, freq. 2/7d).
  Orçamento TOTAL de R$50 (a Meta recusou orçamento diário em conjunto com menos de 24h); início 16:12, fim 23:59. Anúncio 120254243463130247.
- Status lido no ar: ACTIVE / IN_PROCESS (em revisão).

## 01/12 16:53 — Checagem AD15
- 00 (120254243441940247) e 04 (120254243463130247): aprovados, ACTIVE e já com impressões. Sem problema.

## 01/12 ~17h20 — Pedido: campanhas 45% para 02/12 (00:00–23:59)
- O usuário pediu: 1 campanha de Alcance e 1 de View Content, ambas ABO (1 conjunto por criativo), com R$50 por conjunto, para o público inscritos Black.
- Criativos: AD15–AD26 45% (Drive, pasta 1xrh2eLKTNyvKG8tITloAB6cJaL3WSyxf), versões Claro/Escuro (AD18: Dourado/Escuro). AD24 RF ENAM fora → 22 criativos.
- Estrutura: [07] Alcance e [08] View Content (pixel CONTENT_VIEW), 22 conjuntos cada, com orçamento total de R$50 por conjunto (janela <24h). Total ≈ R$2.200.
- Texto: 45% e "até 02/12, às 23h59". Publicação ATIVA programada para 02/12 00:00, a pedido.
- Em execução por subagente; inventário em scratchpad/car3.
- Concluído (~17h50): [07] 120254245520870247 e [08] 120254245568720247 publicadas ATIVAS, início 02/12 00:00, fim 23:59. Conferido ao vivo: 22+22 conjuntos com orçamento total de R$50 e 44 anúncios PENDING_REVIEW. Sem erros. IDs em ids.md.

## 01/12 ~20h15 — Frequência da [07] e nomes por dia
- [07] Alcance: os 22 conjuntos agora têm frequência máxima de 10 impressões a cada 2 dias (antes 2 a cada 7). Publicado e conferido ao vivo.
- Nomes (publicados, status mantido):
  - " (50% TERÇA FEIRA)" acrescentado às campanhas 00–06 de 01/12.
  - " (45% QUARTA FEIRA)" acrescentado às campanhas 07 e 08 de 02/12.
- Observação: campanhas 01, 02, 03, 05 e 06 foram PAUSADAS às 20:11 pelo Gerenciador de Anúncios ("Power Editor"), não por mim. Continuam ativas a 00 e a 04 (alcance).
- Muitos anúncios da 07/08 já foram aprovados pela Meta entre 19:55 e 20:00.

## 01/12 22:30 — Checagem de revisão [07]/[08]
- Os 44 anúncios estão aprovados e ACTIVE, prontos para começar às 00:00. Sem problema.

## 02/12 ~18h45 — Rodada 40% (03–04/12) em montagem
- Pedido: "pode montar a próxima rodada com AD30 a AD36".
- Estrutura igual à de 02/12:
  - [09] Alcance e [10] View Content (pixel CONTENT_VIEW), ABO, público inscritos Black.
  - 14 conjuntos por campanha (AD30–AD36, Claro e Escuro), R$50/dia cada. Total ≈ R$1.400/dia.
  - Janela 03/12 00:00 → 04/12 23:59. Publicação ATIVA programada.
- Frequência da [09]: 10 a cada 2 dias. Nome com "(40% QUINTA E SEXTA)".
- Texto: 40% + 10% extra para alunos e ex-alunos, "até 04/12, às 23h59".
- AD34 (RF ENAM) incluído a pedido. AD27–AD29 (45%, só 02/12) não incluídos.
- Inventário em scratchpad/car4. Em execução por subagente.

## 02/12 ~19h — [07B] Alcance "Últimas horas 45%" publicada ATIVA (a pedido)
- Campanha 120254265621710247 com 6 conjuntos e 6 anúncios: AD27 C/E, AD28 C/E, AD29 Dourado/Vermelho.
- Cada conjunto tem orçamento total de R$50 e fim hoje 23:59; frequência 10/2d; público inscritos Black.
- Conferido ao vivo: ACTIVE / IN_PROCESS (em revisão). IDs em scratchpad/car4/07b_objs.tsv.
- Pedido novo do usuário: campanha de WhatsApp (45% hoje + 40% amanhã). Proposta enviada; aguardando confirmação do número, do atendimento e do orçamento.
- Concluído: [09] Alcance 120254265628530247 e [10] View Content 120254265682140247 publicadas ATIVAS, início 03/12 00:00, fim 04/12 23:59.
- Conferido ao vivo: 14+14 conjuntos com R$50/dia; 28 anúncios em revisão. Sem erros. IDs em ids.md.
- Em montagem: WhatsApp [07W] (45%, hoje) e [11] (40%, 03–04/12), aprovadas pelo usuário (atendimento confirmado hoje). Número da página: o vinculado em Página/WhatsApp.

## 02/12 ~19h10 — Campanhas de WhatsApp publicadas ATIVAS (a pedido; atendimento confirmado)
- [07W] 120254265778650247: 45%, 6 conjuntos com orçamento total de R$50 cada, até hoje 23:59. Anúncios já aprovados (ACTIVE).
- [11W] 120254266055650247: 40% com o texto oficial, 14 conjuntos com R$50/dia, 03/12 00:00 → 04/12 23:59. Anúncios em revisão.
- Configuração: destino WHATSAPP (número vinculado à página), otimização para conversas, público inscritos Black.
- Vale a saudação padrão da página (a ferramenta não define mensagem pré-preenchida).
- Em andamento: troca do texto das [09]/[10] para o texto oficial (aguardando aprovação de permissão do usuário).
- Concluído: [09]/[10] com o texto oficial nos 28 anúncios (14 criativos v2, mesmas imagens). Orçamento e horário inalterados. Conferido ao vivo: 28/28 no criativo novo, ACTIVE/IN_PROCESS. Mapa em scratchpad/car4/copy_v2.tsv.

## 02/12 ~19h45 — Usuário pausou a [07B] ("vamos focar apenas Whatsapp")
- Conferido: [07B] PAUSED (gasto R$18,99). [07] e [08] também já estavam PAUSED, por ação do usuário (gastos R$777 e R$883).
- Ativa hoje: só a [07W] WhatsApp (gasto R$34,84 até agora, até 23:59).
- Perguntado ao usuário se [09]/[10] de amanhã também devem ser pausadas (ficaria só a [11W]).
- Pedido: "As campanha de amanhã (quinta e sexta) quero apenas de Whatsapp." → [09] 120254265628530247 e [10] 120254265682140247 PAUSADAS (pausa direta no ar, conferida). Fica só a [11W] 120254266055650247 ACTIVE, com R$700/dia (03–04/12).

## 02/12 23:30 — Checagem de revisão das campanhas de 03/12
- [11W] WhatsApp: os 14 anúncios estão aprovados (ACTIVE) e começam às 00:00.
- [09] e [10] estão pausadas a pedido; a revisão delas não importa.

## 03/12 ~08h25 — [12] WhatsApp Todos Personalizados publicada ATIVA (a pedido)
- Campanha 120254274779870247: 14 conjuntos com R$100/dia, até 04/12 23:59. Total R$1.400/dia.
- Público: 176 públicos personalizados (alvo da antiga 06), exceto os 2 públicos de inscritos.
- Criativos: os 14 da [11W], reaproveitados (texto oficial 40% e botão de WhatsApp).
- Conferido ao vivo: 14 conjuntos ACTIVE; 14 anúncios em PENDING_REVIEW. A Meta manteve location_types frequently_in/home/recent.
- Total em WhatsApp em 03–04/12: [11W] R$700/dia + [12] R$1.400/dia = R$2.100/dia.

## 03/12 — [10] reativada pelo usuário; nova [13] Vendas com atribuição de 1 dia após o clique (opção A aprovada)
- Público criado: 120254276006210247 "[MORNO] - [ENGAJ] - [IG + FB] - Engajados 365D" (interação com o IG e com a página FB em 365 dias).
- [13] em montagem: OUTCOME_SALES, otimização Purchase, atribuição só 1 dia após o clique.
  - 3 conjuntos de R$300/dia (R$900/dia), até 04/12 23:59.
  - Conjuntos: Inscritos | Todos personalizados (exc. inscritos) | Engajados 365D (exc. inscritos e personalizados).
  - 14 anúncios por conjunto: criativos v2 de 40% com texto oficial, link para o site.
- Concluído ~09h12: [13] 120254276073240247 publicada ATIVA. Conferido ao vivo:
  - attribution_spec = 1 dia após o clique (CLICK_THROUGH 1d) nos 3 conjuntos.
  - Conjuntos com R$300/dia até 04/12 23:59, otimizando para Purchase.
  - Conjuntos: Inscritos 120254276085080247 | Personalizados 120254276108250247 | Engajados 120254276127930247.
  - 42 anúncios em PENDING_REVIEW.

## 03/12 ~09h30 — "Todos rodando?" (lista AD27–AD46 do Notion)
- Rodando: AD30–AD36 na [10] (14/14 ACTIVE) e na [13] (41 ACTIVE + 1 PENDING_REVIEW).
- [11W] e [12W] WhatsApp foram PAUSADAS no Gerenciador às 08:57 (não por mim). Anúncios em CAMPAIGN_PAUSED.
- AD27–AD29 (45%) rodaram só em 02/12. AD37–AD46 ainda não foram subidos (no Drive só achei AD37 e AD40).

## 03/12 — Novos criativos na [13]
- AD37 (Escuro, criativo 1739109500947681) e AD40 (Claro, criativo 970204625960817): 6 anúncios publicados nos 3 conjuntos. Conferido: ACTIVE/IN_PROCESS; orçamentos de R$300 inalterados.
- AD47 (Claro/Escuro) e AD48 (Dourado/Vermelho): 4 criativos e 12 anúncios montados no RASCUNHO, sem erros.
  - A publicação foi NEGADA pela checagem de permissão do Claude Code. Não contornei.
  - Aguardando o usuário aprovar a publicação ou publicar pelo Gerenciador. IDs em scratchpad/car4/13_add.tsv.
- Publicados a pedido ("pode publicar os 12 anúncios do AD47 e AD48"): os 12 anúncios do AD47/AD48 na [13]. Conferido: ACTIVE/IN_PROCESS nos 3 conjuntos.

## 03/12 — [13] AD38 a AD46 adicionados
- Pedido: "pode subir os 30 anúncios na campanha 13".
- Artes conferidas (4:5): todas citam 40% OFF e "até sexta-feira, 04/12".
- 10 criativos PAC (9:16 em stories/reels, 4:5 fallback), texto oficial 40%, título "40% OFF em todos os cursos do G7 🩶", Saiba Mais, UTMs padrão, Advantage+ tudo OPT_OUT.
  AD38 Escuro, AD39 Claro, AD41 Foto, AD42 Foto, AD43 Claro/Escuro, AD44 Claro/Escuro, AD45 Tweet Prazo, AD46 Tweet Ex-alunos.
- 30 anúncios (10 × Inscritos/Personalizados/Engajados) criados como rascunho e publicados; leitura ao vivo: 30/30 ACTIVE, em revisão (IN_PROCESS).
- Orçamento sem mudança (R$300/dia por conjunto, fim 04/12 23:59). Cada conjunto agora tem 30 anúncios.
- IDs em ids.md.

## 04/12 — [13] AD62 (claro/escuro), AD60, AD54, AD63 adicionados
- Analisados AD51–AD63 (Notion). Sem erro de oferta/prazo. Alertas: AD53 e AD61 quase duplicados; AD57 com o mesmo texto do AD58.
- Pedido: "pode subir os 5 na campanha 13" + texto novo enviado ("A Maior Black Friday da história do G7 está acabando. ⏳ ...", título "A Black do G7 está acabando", descrição "Garanta sua matrícula com o melhor corpo docente do país").
- Vídeo AD63 Novelino subido (9:16 3273393669716837, 4:5 1655746149627933).
- 5 criativos PAC com o texto novo; 1 criativo AD62 Claro com texto antigo ficou sem uso (1875868823455153).
- 15 anúncios publicados; leitura ao vivo: 15/15 ACTIVE, em revisão. Orçamento sem mudança. Campanha 13 termina hoje 23:59.
- Observação levada ao usuário: legenda diz "Restam poucos dias" no último dia.

## 04/12 — Regra 40% até 23:59 / 35% a partir de 05/12 até 31/12
- Pedido: "Tudo que é 40% - é até 23:59 e 35% a partir de amanhã até final de dezembro - garanta que todos os criativos sigam essas regras."
- Verificado: todas as campanhas BLACK26 com criativos 40% terminam em 04/12 23:59 (-03): [09] (ACTIVE — reativada por alguém; eu tinha pausado a pedido), [10] ACTIVE, [13] ACTIVE, [11W]/[12W] PAUSED. Conjuntos de 09/10/13 também com end_time 04/12 23:59.
- Demais BLACK26 pausadas/encerradas. Nenhuma campanha com 40% roda a partir de 05/12. Nenhuma campanha 35% existe ainda.
- Nenhuma alteração feita.

## 04/12 — [13] AD51, AD52, AD53, AD55, AD56, AD57, AD58, AD59, AD61 adicionados
- Pedido: "pode subir tudo." 9:16 conferidos (artes distintas). 9 criativos PAC com o texto "Black acabando"; 27 anúncios publicados; leitura ao vivo 27/27 em revisão (IN_PROCESS).
- Campanha 13 agora com ~59 anúncios por conjunto; termina hoje 23:59. Orçamento sem mudança.

### 04/12 — Regra de virada (confirmada pelo usuário)
- 40% (Black) vai até 04/12 23:59. Tudo que fala de Black para às 23:59.
- A partir de 05/12 00:00: 35% de desconto, "oferta especial de 10 anos do G7", até o fim de dezembro. NADA pode mencionar "Black" (arte, legenda, título, descrição ou nome de campanha visível).
- Checagem: as campanhas ativas com Black (13, 10, 09) terminam em 04/12 23:59. A 07W e dois posts antigos de 2025 constam como ACTIVE, mas a data de término já passou, então não entregam.
- AD49/AD50 (Black) nunca subiram. DEZ26 [VEN] AD02–AD11 (35%) ainda não subiram.

### 04/12 — AD49 e AD50 na campanha 13
- Pedido: "sobe o 49 e 50 agora na campanha 13".
- Artes do Drive conferidas: são diferentes e as duas são da Black. Os docs da redação usam o mesmo texto "acabando" dos AD51–AD63.
- 2 criativos e 6 anúncios (3 conjuntos), publicados ACTIVE e em análise (IN_PROCESS). Param às 23:59 junto com a campanha.

### 04/12 — Black 40% nas campanhas 10 e 09
- Pedido: "Tudo que é arte nova, até 40% black, ou que vai até hoje... suba na campanha 13 e também na campanha 10 e na campanha 9." A 13 já tinha todos.
- Estrutura escolhida pelo usuário: 1 conjunto por criativo (32 por campanha), copiando a configuração do conjunto AD30 Claro de cada campanha.
- Orçamento: o Meta recusou orçamento diário em conjunto com menos de 24h (erro 1487793). Com aprovação do usuário, ficou orçamento total de R$50 por conjunto, término 04/12 23:59.
- Campanha 10: 32 conjuntos e 32 anúncios publicados ("pode publicar a 10 assim que terminar"). Na leitura, 3 ACTIVE e 29 PENDING_REVIEW.
- Campanha 09: em criação, em rascunho.
- Campanha 10, na leitura seguinte: os 32 anúncios novos ACTIVE (aprovados).
- Campanha 09: 32 conjuntos e 32 anúncios publicados ("pode publicar a 9 assim que terminar"). Publicação em andamento: nesta leitura só 2 aparecem, IN_PROCESS.

### 04/12 — Campanhas DEZ26 35% (01 Vendas e 03 View Content) criadas em rascunho
- Pedido: "cria a campanha 1 e 3" (proposta: 01 Quente R$300/dia, 03 View Content R$70/dia; a 02 Alunos não foi pedida).
- 01: Vendas (Compra, pixel), CBO R$300/dia, 3 conjuntos copiando os de Vendas do Carrinho (Inscritos; Visitou Black exc. inscritos; 176 personalizados exc.), 8 criativos (AD02, AD04, AD05–AD10) = 24 anúncios.
- 03: Vendas otimizando View Content, CBO R$70/dia, conjunto Inscritos (modelo da [10]), AD07/AD08/AD09 = 3 anúncios.
- Período 05/12 00:00 → 31/12 23:59. Nomes sem "Black" visível ao público; o nome do conjunto "Visitou página Black 60D" vai na UTM (utm_medium).
- Texto 35% do usuário com "matrícual" corrigido para "matrícula". Advantage+ criativo todo OPT_OUT. AD04 só existe em 9:16 (no feed o Meta corta).
- NADA publicado: tudo em rascunho, aguardando o "pode publicar".
- Conjunto 120254302311420247 renomeado para "01 - [QUENTE] - Visitou página promo 60D (exc. inscritos)" para não levar "Black" na UTM.
- PUBLICADAS ("pode publicar as duas"): campanhas 01 e 03. Leitura ao vivo: 27/27 anúncios IN_PROCESS (em análise), início programado 05/12 00:00.

### 04/12 — Campanhas frias DEZ26 35% (04 Lookalike, 05 Interesses, 06 Advantage+, 07 Advantage+ CPA R$250)
- Pedido: "crie uma campanha para lookalike / interesses / advantage + / advantage + com CPA R$250". Orçamento escolhido: R$100/dia cada (Recomendado).
- 4 campanhas Vendas (Compra), CBO R$100/dia, 05/12 00:00 → 31/12 23:59, 1 conjunto cada, 8 anúncios cada (AD02, AD04, AD05–AD10) = 32 anúncios.
- Excluem quentes (inscritos, visitou, listas RD, compradores 180D) para não competir com a [01].
- [07] usa Limite de custo (COST_CAP) R$250 por compra.
- Interesses copiados de conjuntos antigos (QUE26/CAD26/RMKT Interesse Concursos); Meta aceitou sem erro.
- Tudo em RASCUNHO, nada publicado.
- PUBLICADAS ("pode publicar as 4"): 04, 06 e 07 publicaram de primeira, com 8/8 anúncios IN_PROCESS (em análise) cada.
- A 05 Interesses foi rejeitada: o conjunto deu o erro 1870211 ("opções de segmentação detalhada descontinuadas") e os anúncios ficaram CANCELED_DEPENDENCY. Uma nova tentativa deu o mesmo erro.
- Correção na 05: tirei os interesses antigos (PCI Concursos, CERS, Promotor de justiça, Procurador-Geral, Dir. administrativo, Dir. processual civil, gran cursos) e as escolas Damásio, LFG e Gran.
- A segmentação da 05 ficou só com as opções que hoje funcionam nos conjuntos 2026 (QUE26/CAD26): formação em Direito; escola Estratégia; empregadores Concurso Público e Escritório de Advocacia; cargos Juiz federal, Lawyer e Advogado(a) sócio(a).
- A 05 foi republicada (conjunto + 8 anúncios). Leitura ao vivo: 8/8 IN_PROCESS.
- Situação: as 4 campanhas frias estão publicadas, em análise, com início às 05/12 00:00.

### 08/12 — Novas campanhas DEZ26 35% com criativos novos (AD01, AD12–AD23) — em RASCUNHO
- Pedido: "Temos novos criativos para ativar e também no print os melhores públicos que tivemos na black 2026, quente e frio. Me traga a estrutura..." → estrutura aprovada ("Sim, monta as 3").
- Contexto de 05–08/12: [01] Quente 16 compras (R$64/compra); [06] 2 compras; [04], [05] e [07] sem compra (~R$1.090 juntas).
- [08] Quente Novos Criativos, CBO R$200/dia: conj. Listas RD (Engajados, Leads 2026, Anteriores, ENAM, Carrinho) + conj. Base de Leads + Clicou WhatsApp. Excluem inscritos (já na [01]), Clientes, Alunos Plataforma, Compradores 180D. Anúncios AD12–AD23.
- [02] Alunos e ex-alunos, CBO R$50/dia: Lista Clientes + Alunos Plataforma (exc. compradores 180D). Anúncios AD01 + AD19–AD22.
- [09] Frio Semelhante 1% Clientes, CBO R$100/dia: Advantage+ público LIGADO (o semelhante vira sugestão; exclusões continuam fixas). Anúncios AD12–AD23.
- Revisão das artes no Drive: nenhuma cita "Black" nem outro desconto; preços batem com 35%. Docs AD12–AD23 têm "matrícual" → usado "matrícula". AD22/AD23: usada a versão Claro.
- Nada publicado.
- 13 criativos e 41 anúncios criados em RASCUNHO, sem erros (08-rd 12, 08-base 12, 02-alu 5, 09-lal 12). Aguardando "pode publicar".
- PUBLICADAS ("pode publicar as 3"): [08], [02] e [09]. Na leitura ao vivo, 41/41 anúncios estão IN_PROCESS (em análise): [08] 24, [02] 5, [09] 12. Começam ao serem aprovados e vão até 31/12 23:59. Gasto diário total passa a ~R$1.220.

### 11/12 — Desempenho 05–10/12 por janela e AD24–AD30 na [08]
- Leitura 05–10/12: gasto R$5.108; compras pixel janela padrão 52, 7d clique 15, **1d clique 2** ([01] 1, [07] 1). [01]: 26 de 38 compras por visualização. Supabase: 96 vendas aprovadas, 0 com utm_source=MetaAds.
- Sugestões (não executadas): pausar [04] e [09] (0 compras, ~R$770); segurar AD31–AD33 ("Últimos dias") até ~20/12; teste de UTM prioritário.
- Pedido: "pode montar o AD24–AD30 na 08". Artes conferidas (sem "Black", Por = 65% do De); docs com "matrícual" → "matrícula".
- 7 criativos e 14 anúncios em RASCUNHO nos 2 conjuntos da [08]. Aguardando "pode publicar".
