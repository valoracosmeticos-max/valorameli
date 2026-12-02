# Guia Completo: Conexão de Novas Lojas (Mercado Livre)

Documentação técnica e operacional de tudo que é necessário — no código, no banco de dados e na conta do vendedor — para conectar uma nova loja do Mercado Livre ao ERP.

---

## 1. Por que cada loja precisa do seu próprio aplicativo?

No Mercado Livre, um **aplicativo privado** (não homologado comercialmente na App Store do ML) só pode ser autorizado pela **mesma conta que o criou**.

Se o ERP tentar autorizar a **Loja B** usando o `client_id` criado dentro da conta da **Loja A**, o Mercado Livre bloqueia o fluxo com:
> *"Desculpe, não foi possível conectar o aplicativo à sua conta"*

Além disso, todo `refresh_token` do Mercado Livre é estritamente vinculado ao `client_id` que o emitiu. Por isso o ERP suporta **credenciais multi-app por loja**:
- Se a loja tiver `ml_client_id` e `ml_client_secret` próprios salvos na tabela `stores`, todas as funções usam o app dela.
- Se esses campos estiverem vazios, o sistema usa o aplicativo padrão definido nos secrets globais (`ML_CLIENT_ID` / `ML_CLIENT_SECRET`).

---

## 2. O que é necessário no código e no banco de dados

### 2.1. Banco de dados (`stores`)
Colunas envolvidas na conexão e renovação:
- `user_id`, `name`, `ml_seller_id`, `ml_nickname`
- `access_token`, `refresh_token`, `token_expires_at`
- `ml_client_id`, `ml_client_secret`

**Segurança de colunas:** o papel `authenticated` (navegador) **não tem permissão `SELECT`** em `access_token`, `refresh_token` nem `ml_client_secret`. Apenas as Edge Functions (com credencial de serviço) leem e atualizam esses campos.

### 2.2. Frontend (`src/pages/SetupLojas.tsx` e `src/pages/MLCallback.tsx`)
1. **Redirect URI fixa:** `ML_REDIRECT_URI` usa `import.meta.env.VITE_ML_REDIRECT_URI` com fallback para `${window.location.origin}/auth/ml-callback`. Em produção deve corresponder exatamente a:
   ```text
   https://valorameli.lovable.app/auth/ml-callback
   ```
2. **PKCE (`S256`):** `startOAuth()` gera `code_verifier` (96 chars aleatórios) e `code_challenge` (`SHA-256` em Base64URL).
3. **Estado no `localStorage`:** como o redirecionamento do ML pode abrir/voltar perdendo `sessionStorage`, o contexto (`verifier`, `name`, `redirectUri`, `returnTo`, `clientId`, `clientSecret`, `ts`) é salvo em `localStorage` sob a chave `ml_oauth_<state>` com TTL de 30 minutos.
4. **Seleção do aplicativo:** ao clicar em **Conectar Loja**, o sistema busca o `client_id` padrão via `ml-public-config` e pergunta o `Client ID` da loja. Se preenchido (e diferente do padrão), solicita o `Client Secret` correspondente.
5. **Retorno (`/auth/ml-callback`):** rota protegida por login no ERP (`ProtectedRoute`). Lê `code`, `state` e `error` da URL, recupera o contexto do `localStorage` (removendo-o logo em seguida) e chama `ml-oauth-callback`.

### 2.3. Backend (Edge Functions)
Todas as funções que chamam `/oauth/token` seguem a mesma resolução de credenciais:
```ts
client_id: store.ml_client_id || Deno.env.get("ML_CLIENT_ID")!,
client_secret: store.ml_client_secret || Deno.env.get("ML_CLIENT_SECRET")!,
```

- **`ml-oauth-callback`:**
  - Troca `code` + `code_verifier` por tokens em `POST https://api.mercadolibre.com/oauth/token`.
  - Rejeita se não vier `refresh_token` ou se `scope` não incluir `offline_access`.
  - Valida formato do `access_token` (`APP_USR-...`, >= 50 chars) e do `seller_id` (6–12 dígitos).
  - Chama `GET https://api.mercadolibre.com/users/me` e confirma `me.id === seller_id`.
  - Bloqueia sobrescrita se o `ml_seller_id` já existir sob outro nome (proteção contra esquecer de trocar a conta do ML no navegador).
  - Faz upsert em `stores` gravando tokens + `ml_client_id`/`ml_client_secret` quando informados.
- **`ml-manual-connect`:**
  - Alternativa para inserção manual (exige `store_name`, `seller_id` e `refresh_token`; `access_token`, `client_id` e `client_secret` são opcionais).
  - Se `access_token` for informado, checa o prefixo `APP_USR-<app_id>-` para barrar tokens de outro aplicativo.
  - Executa um `grant_type=refresh_token` real **antes de salvar**, confirmando `offline_access` e `/users/me`, e salva o novo par rotacionado.
  - Retorna erros de validação com HTTP `200` e `{ error }` para exibição direta no formulário.
- **Renovação automática (`refreshIfNeeded` em `ml-sync-orders`, `mp-sync-payments`, `ml-sync-billing` e `ml-refresh-token`):**
  - Renova automaticamente quando faltarem menos de 5 minutos para `token_expires_at` (ou se já expirou).
  - **Proteção contra corrida:** como o `refresh_token` é de uso único, se duas sincronizações rodarem ao mesmo tempo e uma perder a corrida (`invalid_grant`), a função relê `stores` antes de falhar — se outro processo já rotacionou e gravou um token válido, reutiliza esse token sem erro.

---

## 3. O que o usuário/lojista precisa fazer no Mercado Livre Developers

> **Requisito obrigatório:** usar a **conta administradora principal (titular)** da nova loja. Contas de **colaborador/operador** não podem criar nem autorizar aplicativos (o ML retorna `invalid_operator_user_id` ou bloqueia a tela).

1. **Login na conta titular da loja** em `https://developers.mercadolivre.com.br/devcenter`.
2. **Criar uma nova aplicação:**
   - **Nome:** ex. `ERP Gestao - <Nome da Loja>`
   - **URI de redirect (exata):**
     ```text
     https://valorameli.lovable.app/auth/ml-callback
     ```
   - **PKCE:** habilitado (o ERP envia `code_challenge` com método `S256`).
   - **Escopos / Permissões obrigatórias:**
     - `read` (leitura de pedidos, envios, pagamentos, itens e faturamento/Ads)
     - `write` (se requerido pela tela do Dev Center)
     - `offline_access` (**obrigatório** — sem ele o ML não emite `refresh_token` e a loja desconecta em 6 horas)
3. **Anotar as credenciais geradas:**
   - **App ID / Client ID** (número de ~16 dígitos)
   - **Client Secret** (chave secreta — nunca compartilhar em chats ou código-fonte)

---

## 4. Passo a passo para conectar no ERP (`/setup-lojas`)

### Fluxo recomendado: OAuth
1. Garanta que você está **logado no ERP** (`https://valorameli.lovable.app`).
2. Acesse **Configurações → Setup de Lojas** (`/setup-lojas`).
3. Se outra conta do Mercado Livre estiver logada no navegador, clique em **"Sair da conta do Mercado Livre"** e depois faça login com a **conta titular** da nova loja.
4. Clique em **"Adicionar outra loja"** (se precisar de um novo slot) e digite o **nome da loja** (único).
5. Clique em **"Conectar Loja"**:
   - No 1º aviso, informe o **Client ID** criado na conta da nova loja (deixe vazio apenas para a loja do app padrão).
   - No 2º aviso, informe o **Client Secret** desse aplicativo.
6. Na tela oficial do Mercado Livre, clique em **Permitir / Autorizar**.
7. Você voltará para `/auth/ml-callback` e, em seguida, para `/setup-lojas` com o selo **Conectada**.
8. Vá em **Configurações** (`/configuracoes`) e execute:
   - **Sincronizar** (pedidos dos últimos 90 dias)
   - **Pagamentos MP** (datas de liberação do Mercado Pago)
   - **Publicidade** (gastos com Product Ads dos últimos 3 meses)

### Fluxo alternativo: Inserir tokens manualmente
Disponível no botão **"Inserir tokens manualmente"** dentro do slot da loja em `/setup-lojas`:
- Preencha **Nome da loja**, **Seller ID** (User ID numérico), **Client ID**, **Client Secret** e **Refresh Token** (`TG-...` válido e ainda não usado). O **Access Token** é opcional.
- Ao clicar em **"Salvar e validar"**, o servidor troca o `refresh_token` imediatamente no ML; se o token já tiver sido usado ou pertencer a outro app, a conexão é recusada antes de salvar.

---

## 5. Ciclo de vida dos tokens e diagnóstico de erros

- **Access Token:** dura ~**6 horas** (`expires_in: 21600`).
- **Refresh Token:** **uso único e rotativo** — cada renovação invalida o anterior e devolve um novo, salvo imediatamente em `stores`.
- **Badge "Token expirado" em Configurações:** indica apenas que `token_expires_at` passou das 6h; clicar em **Sincronizar**, **Pagamentos MP**, **Publicidade** ou no botão de **Renovar** (`RefreshCw`) rotaciona o token automaticamente se o `refresh_token` estiver saudável.

### Erros comuns e como resolver

| Sintoma / Erro | Causa provável | Solução |
| :--- | :--- | :--- |
| *"Não foi possível conectar o aplicativo à sua conta"* (tela amarela do ML) | Tentou autorizar usando o Client ID de outra conta, ou conta com pendência de validação no ML. | Crie o app no Dev Center da própria conta da loja e informe o Client ID/Secret dela no fluxo OAuth. |
| `invalid_operator_user_id` | Conta logada no ML é colaborador/operador. | Saia da conta do ML e entre com a conta administradora titular da loja. |
| *"Esta conta do Mercado Livre já está conectada como..."* | Navegador continuou logado na conta ML da loja anterior. | Clique em **"Sair da conta do Mercado Livre"** em `/setup-lojas` e faça login na conta correta. |
| *"sem o escopo offline_access"* | App criado/autorizado sem permissão `offline_access`. | Ative `offline_access` nas configurações do app no Dev Center e reconecte via OAuth. |
| `wrong_app` ao renovar | Tokens foram emitidos por um `client_id` diferente do salvo para a loja. | Reconecte a loja informando o Client ID e Client Secret corretos do app que emitiu os tokens. |
| `reconnect_required` (`invalid_grant`) | `refresh_token` expirado, revogado ou já consumido fora do ERP. | Reconecte a loja via OAuth em `/setup-lojas` usando o mesmo nome da loja. |
| *"Não foi possível recuperar os dados desta autorização"* no callback | Aba fechada/trocada de navegador ou passaram mais de 30 min desde o clique em Conectar. | Volte em `/setup-lojas` e inicie o clique em **Conectar Loja** novamente. |