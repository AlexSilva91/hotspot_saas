# Planejamento — Hotspot Pago com Autenticação RADIUS Centralizada

## 1. Objetivo e Modelo de Negócio

Implantar pontos de Wi-Fi público pago em locais estratégicos de alto fluxo e rotatividade (hospitais, rodoviárias, praças, centros comerciais, feiras, etc.), cobrando **R$ 5,00 por acesso** (**4 horas** ou **1 dia / 24 horas** em tempo corrido via `Expiration`).

### Arquitetura Adotada
* **Na ponta (cada ponto):**
  * **1x MikroTik RB750Gr3 (hEX):** Responsável apenas pela rede local (DHCP, NAT, Captive Portal, Walled Garden, controle de banda dinâmico e comunicação RADIUS).
  * **1x ou mais APs (UniFi Mesh/Outdoor ou Omni):** Responsável pela cobertura Wi-Fi (~40 a 80 dispositivos simultâneos por AP; caso o ponto lote, basta adicionar mais APs na mesma RB750Gr3).
* **No núcleo (NOC / Nuvem do Provedor):**
  * **Aplicação `hotspot_saas` (Flask + PostgreSQL):** Painel multi-tenant, catálogo de pacotes, portal cativo público de pagamento Pix, webhook e relatórios financeiros.
  * **Servidor FreeRADIUS próprio:** Autenticação (`Access-Request`), autorização (`radcheck`/`radreply`) e contabilização (`radacct`) centralizadas, permitindo **roaming entre todos os pontos da cidade** com o mesmo login.

---

## 2. Viabilidade Técnica e Projeção Financeira

* **Capacidade da RB750Gr3:** Por não armazenar usuários localmente, suporta com folga **200 a 300+ sessões simultâneas**. Com limite de **15 a 20 Mbps** por usuário, 1 link de 1 Gbps atende o ponto sem gargalo.
* **Investimento inicial (CAPEX) estimado por ponto:** R$ 1.400 a R$ 1.900 (RB750Gr3 + AP UniFi/Omni + caixa hermética/PoE/cabos, sem contar lançamento de fibra).

### Cenários por Ponto (Ticket R$ 5,00 / 30 dias)

| Cenário | Vendas/dia | Faturamento Bruto/mês | Impostos + Taxa Pix (~12%) | Custos do Ponto* | Lucro Líquido Estimado/mês |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Conservador** | 15 acessos | R$ 2.250 | - R$ 270 | - R$ 200 | **~ R$ 1.780 / mês** |
| **Moderado** | 35 acessos | R$ 5.250 | - R$ 630 | - R$ 200 | **~ R$ 4.420 / mês** |
| **Otimista (Prime)** | 70 acessos | R$ 10.500 | - R$ 1.260 | - R$ 200 | **~ R$ 9.040 / mês** |

*\*Considerando energia elétrica + custo marginal/oportunidade do link. Caso haja comissão ao dono do imóvel (ex.: 15% a 20%), descontar do líquido.*

### Comparação com Plano Convencional (1 Gbps a R$ 150,00/mês)
* **Ponto de equilíbrio:** **1 venda por dia** (R$ 150/mês) já iguala a receita do maior plano residencial.
* **Escala (10 pontos com média de 25 a 35 vendas/dia):** Faturamento bruto entre **R$ 37.500 e R$ 52.500/mês** (**~R$ 30.000 a R$ 44.000/mês líquidos**), usando o mesmo servidor RADIUS central.

---

## 3. Requisitos de Infraestrutura para Colocar Online

1. **Servidor Web e HTTPS:**
   * Adicionar `Flask-Login` e `gunicorn` ao `requirements.txt`.
   * Subir a aplicação com **Gunicorn** atrás de **Nginx** ou **Caddy** com certificado **SSL/HTTPS** (obrigatório em `ProductionConfig` devido a `SESSION_COOKIE_SECURE = True`).
2. **Banco de Dados e Migrações:**
   * PostgreSQL em produção com variáveis configuradas no `.env` (`FLASK_ENV=production`, `DATABASE_URL`, `SECRET_KEY`, `JWT_SECRET_KEY`, `USE_RADIUS=True`, `RADIUS_DB_URI`).
   * Executar `flask db upgrade`.
3. **Servidor FreeRADIUS:**
   * Instalar e configurar o **FreeRADIUS** apontando para as tabelas `radcheck`, `radreply`, `radacct`, `radpostauth` no PostgreSQL.
4. **Conectividade RB750Gr3 ↔ Servidor:**
   * Rotear a comunicação pela rede interna/VLAN de gerência do provedor (ou VPN WireGuard/ZeroTier), liberando SSH (gerência) e RADIUS (UDP `1812`, `1813` e `3799` CoA).

---

## 4. Backlog de Funcionalidades na Aplicação (`hotspot_saas`)

### Fase 1 — Catálogo de Pacotes e Núcleo RADIUS
- [ ] **Cadastro de Pacotes de Acesso (para o usuário final):**
  - Separar do model `Plan` (que hoje controla limites do SaaS).
  - Campos sugeridos: `tenant_id`, `name` (ex.: "4 Horas", "1 Dia"), `price` (R$ 5,00), `duration_seconds` (14400 / 86400), `rate_limit` (ex.: `20M/20M`), `simultaneous_use` (padrão `1`), `active`.
- [ ] **Evolução do `RadiusUserService`:**
  - Suporte para gravar `Expiration` (tempo corrido no formato exigido pelo FreeRADIUS, ex.: `17 Dec 2026 14:40:00`) no `radcheck`.
  - Suporte para gravar `Simultaneous-Use := 1` no `radcheck` (evita compartilhamento de conta).
  - Sincronização automática ao criar/editar/remover usuários pelo painel (`HotspotUserService`), sem depender apenas do CLI.

### Fase 2 — Pagamento Pix Automático e Liberação Instantânea
- [ ] **Módulo de Pedidos e Pagamentos (`Order` / `Payment`):**
  - Model para registrar intenção de compra (pacote, valor, roteador/ponto de origem, MAC/IP do cliente, `txid`/ID do gateway, status `pending`/`paid`/`expired`).
  - Integração com gateway Pix (ex.: Mercado Pago ou InitPay, conforme referências em `doc/gateway pagamentos/`).
- [ ] **Webhook de Confirmação:**
  - Endpoint para receber notificação de pagamento aprovado, validar assinatura do gateway e criar automaticamente o usuário temporário no `radcheck`/`radreply` com `Expiration` e `Mikrotik-Rate-Limit`.

### Fase 3 — Portal Cativo Público e Provisionamento da RB750Gr3
- [ ] **Portal Cativo Público (Autoatendimento):**
  - Página leve e responsiva exibida ao conectar no Wi-Fi (recebendo parâmetros do MikroTik como `mac`, `ip`, `link-login-only`, `identity`).
  - Fluxo: escolher pacote (4h ou 24h) → gerar QR Code / Pix Copia e Cola → polling/WebSocket aguardando confirmação → POST automático no `link-login-only` da RB para liberar a navegação na hora.
- [ ] **Atualização do `MikroTikSSHService`:**
  - Incluir no `setup_hotspot` a configuração automática do cliente RADIUS (`/radius add` e `use-radius=yes` no hotspot profile).
  - Adicionar suporte a **Walled Garden por domínio** (`/ip hotspot walled-garden add dst-host=...`) para liberar o portal e os domínios do gateway Pix sem autenticação prévia.
  - Automatizar upload do `login.html` / template de redirecionamento para a RB.

### Fase 4 — Operação, Financeiro e Segurança
- [ ] **Monitoramento de Sessões Ativas Reais:**
  - Atualizar `ActiveSessionService` para consultar `radacct` (`acctstoptime IS NULL`) com filtro por ponto/roteador e opção de desconexão remota (CoA/Disconnect UDP `3799` ou SSH).
- [ ] **Dashboard Financeiro por Ponto:**
  - Faturamento diário/mensal por roteador, quantidade de acessos vendidos por pacote, ticket médio e cálculo opcional de repasse/comissão para parceiros dos pontos.
- [ ] **Endurecimento de Segurança:**
  - Criptografar em repouso a senha SSH dos roteadores na tabela `routers`.
  - Configurar `shared-users=1` no profile do Hotspot nas RBs.
