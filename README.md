# ERP Valora Meli — Gestão de Vendas Mercado Livre

ERP interno de gestão de vendas para duas lojas do Mercado Livre (Valora Cosméticos e EDUA).
Stack: React + Vite + Tailwind + shadcn/ui, Lovable Cloud (banco, auth e functions) e Recharts.

---

## REGRA DE LEITURA OBRIGATÓRIA (para IAs e agentes)

**Depois de ler este README, leia os dois documentos abaixo antes de qualquer outra ação no projeto.**
Eles são a fonte de verdade do sistema; nenhuma alteração deve ser feita sem antes consultá-los.

1. [`docs/rotas-e-endpoints.md`](docs/rotas-e-endpoints.md) — mapa completo de rotas do frontend, Edge Functions (payloads, tabelas afetadas), endpoints externos do Mercado Livre e Mercado Pago, servidor MCP e secrets.
2. [`docs/conexao-novas-lojas.md`](docs/conexao-novas-lojas.md) — guia técnico e operacional de conexão de lojas: aplicativo próprio por loja, requisitos de código/banco, passo a passo no Mercado Livre Developers, fluxo OAuth e manual, ciclo de vida dos tokens e tabela de erros.

### Quando cada um é obrigatório

| Situação | Leia |
| :--- | :--- |
| Mexer em rotas, páginas, hooks ou componentes | `docs/rotas-e-endpoints.md` |
| Mexer em Edge Functions, queries, tabelas ou colunas | `docs/rotas-e-endpoints.md` |
| Mexer no servidor MCP, ferramentas ou chave estática | `docs/rotas-e-endpoints.md` |
| Conectar, reconectar ou depurar uma loja | `docs/conexao-novas-lojas.md` |
| Mexer em tokens, `stores`, OAuth ou `ml_client_id`/`ml_client_secret` | `docs/conexao-novas-lojas.md` |
| Diagnóstico de erro do Mercado Livre (`invalid_grant`, `wrong_app`, `reconnect_required`, tela amarela) | `docs/conexao-novas-lojas.md` |

### Regras que não podem ser violadas

- **Uma loja = um aplicativo.** Cada loja precisa do próprio `client_id`/`client_secret` no Mercado Livre Developers; o `refresh_token` só renova pelo app que o emitiu.
- **`offline_access` é obrigatório** na autorização, sem ele a loja desconecta em ~6 horas.
- **Redirect URI exata:** `https://valorameli.lovable.app/auth/ml-callback`.
- **Tokens nunca saem do backend:** `access_token`, `refresh_token` e `ml_client_secret` não têm `SELECT` para o navegador; só as Edge Functions leem e gravam.
- **Não alterar variáveis de ambiente nem `.env`** sem pedido explícito.
- **Ao mudar rotas, functions, endpoints, tabelas ou o fluxo de conexão, atualize os dois documentos** — eles precisam continuar sendo a fonte de verdade.

---

## Fluxo principal

Login → Dashboard → Configurações → Conectar loja → Sincronização → Cadastro de custos → Dashboard.

Rotas: `/` (Dashboard), `/pedidos`, `/produtos`, `/fluxo-caixa`, `/despacho`, `/custos-adicionais`, `/compras`, `/configuracoes`, `/setup-lojas`, `/auth`, `/auth/ml-callback`.

## Como começar

```bash
npm install
npm run dev
```

Para conectar uma loja, siga o passo a passo em [`docs/conexao-novas-lojas.md`](docs/conexao-novas-lojas.md).
