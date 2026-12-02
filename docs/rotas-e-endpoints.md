# Rotas, Endpoints e Integrações do ERP

Mapa completo das rotas do frontend, Edge Functions, APIs externas consumidas (Mercado Livre e Mercado Pago), servidor MCP e tabelas do banco de dados.

Para o passo a passo operacional e requisitos técnicos de vínculo de contas, veja [Guia de Conexão de Novas Lojas](./conexao-novas-lojas.md).

---

## 1. Rotas do Frontend (`src/App.tsx`)

| Rota | Acesso | Função | Principais dados consumidos |
| :--- | :--- | :--- | :--- |
| `/auth` | Pública | Login e cadastro no ERP | Autenticação de sessão |
| `/.lovable/oauth/consent` | Requer login (redireciona para `/auth?next=...`) | Tela de aprovação OAuth 2.1 para agentes MCP | Fluxo de consentimento OAuth |
| `/auth/ml-callback` | Protegida (`ProtectedRoute`) | Retorno OAuth do Mercado Livre (`MLCallback.tsx`) | Invoca `ml-oauth-callback` |
| `/` | Protegida | **Dashboard** (`Index.tsx`) — DRE por competência (períodos fixos e personalizado, filtro por loja) | `stores`, `orders`, `order_items`, `additional_costs`, `ad_spend` |
| `/pedidos` | Protegida | **Pedidos** (`Pedidos.tsx`) — lista de vendas, tarifas, frete, custo e lucro | `orders`, `order_items`, `stores` |
| `/produtos` | Protegida | **Produtos** (`Produtos.tsx`) — catálogo e edição inline de `cost_price` (propaga para `order_items`) | `products`, `order_items` |
| `/fluxo-caixa` | Protegida | **Fluxo de Caixa** (`FluxoCaixa.tsx`) — abas *Lucro em Caixa do Mês* e *Indicadores & Recebimentos* (suporta "Todas as lojas") | `stores`, `orders`, `order_items`, `payments_releases`, `ad_spend`, `additional_costs`, `purchases` + invoca `mp-sync-payments` |
| `/despacho` | Protegida | **Despacho** (`Despacho.tsx`) — conferência de expedição com destinatário, pedido e itens | `orders`, `order_items`, `stores` |
| `/custos-adicionais` | Protegida | **Custos Adicionais** (`CustosAdicionais.tsx`) — custos fixos mensais (rateados) e esporádicos | `additional_costs` |
| `/compras` | Protegida | **Compras** (`Compras.tsx`) — compras de estoque e fornecedores | `purchases`, `purchase_items`, `products` |
| `/configuracoes` | Protegida | **Configurações** (`Configuracoes.tsx`) — status de token e disparo manual de sincronizações | `stores` + invoca `ml-sync-orders`, `mp-sync-payments`, `ml-sync-billing`, `ml-refresh-token` |
| `/setup-lojas` | Protegida | **Setup de Lojas** (`SetupLojas.tsx`) — OAuth por app próprio, logout do ML e conexão manual | `stores` + invoca `ml-public-config`, `ml-manual-connect` |

---

## 2. Edge Functions (`supabase/functions/`)

Todas as chamadas às APIs do Mercado Livre e Mercado Pago rodam exclusivamente no backend. Exceto `ml-public-config` e `mcp` (autenticação própria), todas exigem header `Authorization: Bearer <token do usuário logado>`.

| Função | Método | Payload esperado | O que faz | Tabelas afetadas |
| :--- | :--- | :--- | :--- | :--- |
| `ml-public-config` | `GET` / `POST` | Nenhum | Retorna `{ client_id }` do aplicativo padrão configurado no servidor (`ML_CLIENT_ID`), sem expor segredos. | — |
| `ml-oauth-callback` | `POST` | `{ code, redirect_uri, store_name, code_verifier?, client_id?, client_secret? }` | Troca o `code` via PKCE em `/oauth/token`, exige `offline_access`, valida `/users/me`, impede sobrescrever loja já conectada sob outro nome e salva tokens + credenciais próprias da loja. | `stores` |
| `ml-manual-connect` | `POST` | `{ store_name, seller_id, refresh_token, access_token?, app_id?, client_id?, client_secret? }` | Testa a renovação real do `refresh_token` antes de salvar, valida `offline_access` e `/users/me` (batendo `seller_id`), e grava o par renovado + credenciais da loja. | `stores` |
| `ml-refresh-token` | `POST` | `{ store_id }` | Renova o token usando `ml_client_id`/`ml_client_secret` da loja (ou fallback global). Tolera corrida de refresh simultâneo e retorna `409` (`reconnect_required` ou `wrong_app`) se falhar. | `stores` |
| `ml-sync-orders` | `POST` | `{ store_id?, days? }` (`days`: 1–365, padrão `90`) | Renova token se faltar < 5 min, pagina `/orders/search` (lotes paralelos de 6, orçamento de 110 s), consulta pagamento, envio/destinatário, frete líquido e catálogo de itens. | `stores`, `orders`, `order_items`, `products` |
| `mp-sync-payments` | `POST` | `{ store_id?, days? }` (`days`: 1–365, padrão `90`) | Renova token, pagina pagamentos recebidos pelo seller no Mercado Pago (até 2.000 por execução), vincula com `orders` via `external_reference` e grava datas/status de liberação. | `stores`, `payments_releases` |
| `ml-sync-billing` | `POST` | `{ store_id?, months? }` (`months`: 1–12, padrão `3`) | Renova token, consulta faturamento mensal de Product Ads (`PADS`) com retry em HTTP 429 (4 tentativas, backoff linear de 1,5 s) e verifica divergência (`mismatch`) com o resumo. | `stores`, `ad_spend` |
| `mcp` | `POST` | JSON-RPC MCP | Expõe ferramentas de leitura para assistentes externos (ver Seção 4). | Leitura de `stores`, `orders`, `order_items`, `payments_releases`, `ad_spend`, `additional_costs` |

---

## 3. Endpoints Externos Consumidos

### 3.1. Autenticação e Sessão — Mercado Livre

- `GET https://auth.mercadolivre.com.br/authorization`
  - **Query params:** `response_type=code`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method=S256`
  - **Observação:** Não enviar `prompt` (parâmetro não suportado pelo ML; retorna `invalid_request`).
- `GET https://www.mercadolivre.com.br/jms/mlb/lgz/logout?go=<url_retorno>`
  - Usado pelo botão **"Sair da conta do Mercado Livre"** em `/setup-lojas` para trocar de conta antes de autorizar outra loja.
- `POST https://api.mercadolibre.com/oauth/token` (`application/x-www-form-urlencoded`)
  - **Troca de código:** `grant_type=authorization_code`, `client_id`, `client_secret`, `code`, `redirect_uri`, `code_verifier`
  - **Renovação:** `grant_type=refresh_token`, `client_id`, `client_secret`, `refresh_token`
- `GET https://api.mercadolibre.com/users/me`
  - **Header:** `Authorization: Bearer <access_token>`
  - Valida escopos/vigência do token e retorna `id` (`seller_id`) e `nickname`.

### 3.2. Pedidos, Envios, Pagamentos e Itens — Mercado Livre (`ml-sync-orders`)

- `GET https://api.mercadolibre.com/orders/search`
  - **Query params:** `seller={seller_id}&order.date_created.from={isoDate}&sort=date_desc&limit=50&offset={offset}` (máx. offset 5.000)
  - Retorna `total_amount`, `status`, `date_created`, `order_items`, `payments`, `shipping`.
- `GET https://api.mercadolibre.com/v1/payments/{payment_id}`
  - Extrai `fee_details` (`type === "meli_fee"`) para tarifas ML e `transaction_details.net_received_amount` como líquido recebido.
  - Fallback se falhar: `payments[0].transaction_details.net_received_amount`, soma de `sale_fee * quantity`, ou `total_amount - ml_fees`.
- `GET https://api.mercadolibre.com/shipments/{shipping_id}`
  - Extrai `receiver_address.receiver_name` (ou `address_line - city.name`) para preencher `orders.buyer_name`, contornando a anonimização do comprador no `/orders/search`.
- `GET https://api.mercadolibre.com/shipments/{shipping_id}/costs`
  - Ignorado quando `shipping.mode === "custom"` ou `logistic_type === "custom"`.
  - Extrai o custo de frete do vendedor em `senders[0].cost` (ou `senders.cost`).
- `GET https://api.mercadolibre.com/items/{ml_item_id}?attributes=thumbnail,seller_custom_field,attributes`
  - Chamado apenas na primeira vez que um produto novo aparece; extrai `thumbnail` e `sku` (`seller_custom_field` ou atributo `SELLER_SKU`).

### 3.3. Liberação de Dinheiro — Mercado Pago (`mp-sync-payments`)

- `GET https://api.mercadopago.com/v1/payments/search`
  - **Query params:** `sort=date_created&criteria=desc&range=date_created&begin_date={from}&end_date={to}&collector.id={seller_id}&offset={offset}&limit=50`
  - Usa o mesmo `access_token` da loja. Filtra por `collector.id` (apenas recebimentos como vendedor).
  - Extrai `money_release_date`, `money_release_status`, `transaction_amount`, `net_received_amount`, taxas (`fee_details`), método de pagamento e `external_reference` (= `ml_order_id`).

### 3.4. Publicidade / Product Ads — Mercado Livre Billing (`ml-sync-billing`)

- `GET https://api.mercadolibre.com/billing/integration/periods/key/{periodKey}/summary/details?group=ML`
  - `periodKey` no formato `YYYY-MM-01` (primeiro dia do mês em UTC). Usado para conciliação do total de `PADS` da fatura.
- `GET https://api.mercadolibre.com/billing/integration/periods/key/{periodKey}/group/ML/details`
  - **Query params:** `document_type=BILL&detail_sub_types=PADS&limit=1000&from_id={fromId}&sort_by=ID&order_by=ASC`
  - Paginação por `from_id` (`last_id`, até 50 páginas). Extrai `detail_id`, `detail_amount`, `creation_date_time` (`charge_date`) e `transaction_detail`.

---

## 4. Servidor MCP (`src/lib/mcp/`)

- **Endpoint publicado:** `https://valorameli.lovable.app/.lovable/mcp`
- **Identificação:** `erp-valora-meli` (`v0.1.0`)
- **Modos de autenticação:**
  1. **OAuth 2.1:** fluxo padrão com tela de aprovação em `/.lovable/oauth/consent` (respeita RLS do usuário logado).
  2. **Chave estática (`MCP_API_KEY`):** header `Authorization: Bearer <MCP_API_KEY>`, comparada em tempo constante (SHA-256). Libera **somente ferramentas marcadas com `readOnlyHint: true`**, executadas com client interno de leitura sem decodificar JWT. Bearer inválido sem formato JWT retorna `401 invalid_token`.

### Ferramentas registradas

| Ferramenta | Parâmetros | Descrição |
| :--- | :--- | :--- |
| `list_stores` | — | Lista lojas conectadas (`id`, `name`, `seller_id`, `nickname`, `last_sync_at`). |
| `list_orders` | `from`, `to` (`yyyy-MM-dd`), `store_id?`, `limit?` (1–500, padrão 100) | Lista pedidos do período (fuso BRT `-03:00`) com valores, comprador e itens. |
| `sales_summary` | `from`, `to` (`yyyy-MM-dd`), `store_id?` | DRE do período (exclui `cancelled`/`refunded`): faturamento, recebido, tarifas, frete, custo de produtos, publicidade, lucro e margem. Não inclui `additional_costs`. |
| `cash_profit_summary` | `from`, `to` (`yyyy-MM-dd`), `store_id?`, `include_orders?` | Fluxo de caixa por `money_release_date`: lucro total no período, já liberado, a liberar, retido para depois do período, publicidade, custos adicionais (fixos proporcionais a `dias / 30`) e `net_cash_left`. |

---

## 5. Tabelas do Banco e Variáveis de Ambiente

### Tabelas principais
- `stores`: lojas conectadas, tokens e credenciais próprias (`ml_client_id`, `ml_client_secret`).
- `orders` e `order_items`: pedidos sincronizados (upsert por `ml_order_id`) e seus itens com `cost_price`.
- `products`: catálogo por `ml_item_id` com `cost_price`, `sku` e `thumbnail`.
- `payments_releases`: liberações do Mercado Pago (upsert por `store_id, mp_payment_id`), ligadas via `order_db_id`.
- `ad_spend`: lançamentos diários de Product Ads (upsert por `store_id, detail_id`).
- `additional_costs`: despesas `fixed` (mensais) e esporádicas por `cost_date`.
- `purchases` e `purchase_items`: registro de compras de estoque.
- `profiles`: dados de perfil do usuário autenticado.

### Variáveis e Secrets
- **Frontend (`.env`):** `VITE_ML_REDIRECT_URI` (opcional; fallback para `${window.location.origin}/auth/ml-callback`), além das variáveis públicas do projeto.
- **Backend (Secrets do projeto):**
  - `ML_CLIENT_ID` e `ML_CLIENT_SECRET` — credenciais do aplicativo padrão (fallback quando a loja não tem app próprio).
  - `MCP_API_KEY` — chave estática opcional para acesso de leitura ao servidor MCP.