# Fechamento do Recontrate — 25/12/2026

Rodada da triagem de repositórios: Anderson pediu para fechar o projeto inacabado.
Este documento registra o estado conferido no código e o que depende de decisão dele.
**Nenhum deploy foi feito nesta rodada.**

## O que é

Marketplace de serviços locais (nome interno histórico: Confiare): cliente encontra
profissional autônomo, conversa direto e recontrata quem já atendeu bem. O prestador
paga assinatura fixa (planos em `docs/COMMERCIAL_PLANS.md`), sem comissão sobre o
serviço e sem leilão de leads. Stack: React 19 + TypeScript + Vite + Express
(serverless na Vercel via `api/index.ts`) + Neon Postgres/Auth/Storage + Asaas.

## Estado conferido

- Fases 1–3 e prontidão comercial mergeadas (PR #2, 22/11/2026): área pública,
  painéis de cliente/prestador/padrinho/admin, RLS nas tabelas sensíveis, webhook
  Asaas com token e idempotência, modo demo bloqueado em produção.
- Bloqueios da auditoria de 17/11 (`auditoria-prontidao.md`) conferidos no código
  atual: `SESSION_SECRET` sem fallback em runtime compartilhado (mín. 32 chars),
  cadastro/recuperação não devolvem token na resposta, rotas autenticadas exigem
  e-mail verificado e ownership, cobrança exige CPF/CNPJ real (sem fallback sintético).
- Sem deploy público: `confiare.vercel.app` responde 404 (conferido em 25/12/2026).
- `.env.example` só com placeholders; nenhum segredo commitado nos arquivos lidos.

## Fechado nesta rodada

- `package.json`: nome `recontrate` (era `react-example`), versão 1.0.0 e `npm test`
  rodando os 21 arquivos de teste (antes rodava 11).
- `index.html`: `og:image`, `twitter:image` e `og:locale` que faltavam.
- `public/ads.txt`: removida a linha com `pub-0000000000000000` fictício.
- README: links `file:///e:/Anderson/Confiare/...` (quebrados fora do PC) viraram
  caminhos relativos; estado sem deploy declarado no topo.

## Depende de decisão/configuração do Anderson (não inventado aqui)

1. **Deploy**: criar/ligar projeto na Vercel e domínio. Sem isso, nada vai ao ar.
2. **Variáveis de produção**: `DATABASE_URL`, Neon Auth/JWKS, `SESSION_SECRET`,
   Asaas (chave + token de webhook), Resend, WhatsApp Business, Maps — só no
   ambiente do provedor, nunca no repo.
3. **Identidade jurídica**: `VITE_COMPANY_NAME/CNPJ/ADDRESS`, DPO e e-mail de
   suporte; sem isso os termos exibem "[Pendente de configuração...]".
4. **Admin real e limpeza de produção**: itens abertos do `security-checklist.md`
   (criar admin real; `scripts/cleanup-production.ts` só com backup conferido).
5. **Preços dos planos**: conferir se a tabela de `docs/COMMERCIAL_PLANS.md`
   (R$ 0 / 29,90 / 59,90 / 99,90) segue sendo a oferta que ele quer vender.
6. **AdSense**: conta e IDs reais antes de qualquer anúncio; `ads.txt` fica vazio
   de vendedor até lá.
7. **Testes integrados**: a suíte roda com `npm test`, mas Auth/RLS/Asaas de verdade
   só se provam em staging com banco e sandbox próprios (plano em `plano-piloto.md`).
