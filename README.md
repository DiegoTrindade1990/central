# Central — painel de projetos do Diego Trindade

Este repositório é o mapa de todos os projetos: onde cada coisa vive, o link ao
vivo e o status atual. Atualizado em 2026-12-10.

## Projetos

| Projeto | Repositório | Ao vivo | Status | Onde vive |
| --- | --- | --- | --- | --- |
| **Precatório Factory** (V10) | [PRECATORIO-FACTORY](https://github.com/DiegoTrindade1990/PRECATORIO-FACTORY) | [V10](https://precatorio-factory.diegoferreiratrindade.workers.dev/) · [demo](https://precatorio-factory-demo.diegoferreiratrindade.workers.dev/) | V10 v2.5 no ar (login, 7 dias grátis, R$ 97/mês). **Lançamento: 14/12/2026** | Código no GitHub; execução na Cloudflare (Workers + KV); pagamento no Asaas |
| **Rifa Paulo Santos Ferreira** | [RIFAPAULOSANTOSFERREIRA](https://github.com/DiegoTrindade1990/RIFAPAULOSANTOSFERREIRA) | [rifa](https://rifa-paulo-santos.diegoferreiratrindade.workers.dev/) · [homolog](https://rifa-paulo-santos-homolog.diegoferreiratrindade.workers.dev/) · [Pages](https://rifa-paulo-santos.pages.dev/) | No ar — R$ 10 por número | GitHub + Cloudflare (Workers + Pages) |
| **organizador-documentos** | [organizador-documentos](https://github.com/DiegoTrindade1990/organizador-documentos) | — | Parado desde 2025-09-23 (organizador de PDF, Python) | GitHub |
| **gdp-dashboard** | [gdp-dashboard](https://github.com/DiegoTrindade1990/gdp-dashboard) | — | Parado desde 2025-09-25. É o template oficial de PIB do Streamlit (dados do Banco Mundial 1960–2022). Melhoria adiada pelo Diego em 10/12/2026 ("deixa pra depois") | GitHub |
| **Conecta Tech** (loja de afiliados tech) | Pesquisa em `conecta-tech/` neste repo | Rascunho **não publicado** (artefato do Muse) | Aguardando o teste do hub de afiliados do Mercado Livre (10/12, 16h30). Nenhum link de afiliado verificado ainda | Pesquisa no GitHub; página no Muse |
| **Loja Casa e Organização** | — (sem repositório) | [loja](https://muse.ai/s/loja-casa-e-organizacao-uo6xlkxqxq0xrxry/P55T6fJPpyl7tcCTcVZFjbTOFE9VgkMShdroHE_dWqM) | Nicho encerrado em 10/12/2026. A página fica no ar mais alguns dias como está | Artefato do Muse |

## Workers da Cloudflare (conta diegoferreiratrindade)

| Worker | URL | Origem do código |
| --- | --- | --- |
| `precatorio-factory` (V10 oficial, v2.5) | https://precatorio-factory.diegoferreiratrindade.workers.dev/ | `PRECATORIO-FACTORY`, `demo/precatorio-factory-v10-auth-v2.js` |
| `precatorio-factory-demo` | https://precatorio-factory-demo.diegoferreiratrindade.workers.dev/ | `PRECATORIO-FACTORY`, `demo/precatorio-factory-demo-assinar.js` |
| `precatorio-factory-v10-novo` (teste) | https://precatorio-factory-v10-novo.diegoferreiratrindade.workers.dev/ | `PRECATORIO-FACTORY`, `demo/precatorio-factory-v10-auth-v2.js` |
| `precatorio-factory-demo-rapido` | https://precatorio-factory-demo-rapido.diegoferreiratrindade.workers.dev/ | `PRECATORIO-FACTORY`, `demo/precatorio-factory-demo-rapido.js` |
| `precatorio-factory-webhook` | https://precatorio-factory-webhook.diegoferreiratrindade.workers.dev/ | `PRECATORIO-FACTORY`, `webhook/precatorio-factory-webhook.js` |
| `rifa-paulo-santos` / `rifa-paulo-santos-homolog` | https://rifa-paulo-santos.diegoferreiratrindade.workers.dev/ | `RIFAPAULOSANTOSFERREIRA` |

Dados vivos (usuários, sessões, acessos, contadores) ficam no KV
`PRECATORIO_ACCESS` da Cloudflare — não vão para o GitHub. Segredos
(`ASAAS_API_KEY`, `WEBHOOK_TOKEN`) são Cloudflare secrets — nunca entram em
arquivo, commit ou mensagem.

## Branches do Precatório Factory

- `main` — intacta desde outubro/2026. **Nunca alterar sem aprovação do Diego.**
- `muse/precatorio-landing-bot-2026-12-09` — branch de trabalho atual (landing,
  fluxo do bot de WhatsApp, plano de 7 dias, demo, V10 v2–v2.5, webhook, login).
  Último commit: `5f84c7fc` (V10 v2.5, 10/12/2026).
- `backup/2026-12-09-main` — backup da `main` feito antes de qualquer alteração.
- `muse/deploy-automatico-2026-12-10` — workflow de deploy (manual) + configs
  do wrangler. Não faz merge sozinha.

## Lojas — onde fica o código das páginas

As páginas das lojas (Casa e Organização e Conecta Tech) são artefatos web do
Muse e **não vivem em repositório**: o código delas não está aqui e não foi
inventado. Neste repo fica só a pesquisa da Conecta Tech (`conecta-tech/`):
produtos, preços observados e status de verificação dos links de afiliado.
Quando a loja for publicada, o link público continua sendo o do artefato.

## Deploy automático GitHub → Cloudflare — PREPARADO, NÃO ATIVADO

O workflow `.github/workflows/deploy-workers.yml` (branch
`muse/deploy-automatico-2026-12-10` do `PRECATORIO-FACTORY`) está pronto, com
configs do wrangler para os 5 Workers do Precatório Factory e o script
`scripts/monta-bundle-v10.js`, que monta o bundle da V10 (wrapper + worker
interno) byte a byte igual ao deploy manual atual — verificado em 10/12/2026.
**Falta só o arquivo do workflow no GitHub:** a integração do Muse não tem a
permissão `workflows` e o upload dele foi bloqueado (erro 403). O arquivo está
pronto em `~/workspace/precatorio-factory-work/.github/workflows/deploy-workers.yml`
e o Diego precisa criá-lo à mão no GitHub (abrir a branch
`muse/deploy-automatico-2026-12-10` → Add file → Create new file → colar o
conteúdo). As 5 configs do wrangler e o script já estão na branch.
O workflow **só dispara manualmente** (nunca em push) e **falha sem os
secrets**, então nada é publicado por acidente.

### Para ativar (só o Diego faz isso)

1. Na Cloudflare, criar um API token com permissão de editar Workers
   (Dashboard → My Profile → API Tokens → Create Token → Edit Cloudflare
   Workers). Anotar o token e o Account ID da conta.
2. No GitHub, abrir `PRECATORIO-FACTORY` → Settings → Secrets and variables →
   Actions → New repository secret, e criar:
   - `CLOUDFLARE_API_TOKEN` = o token do passo 1
   - `CLOUDFLARE_ACCOUNT_ID` = o Account ID da conta
3. No GitHub, abrir Actions → "Deploy Workers (manual)" → Run workflow,
   escolher o Worker (começar por `v10-test`) e acompanhar o teste de fumaça
   no final do job.

### Recomendação

**Esperar o lançamento de 14/12/2026 passar** antes de trocar o caminho de
deploy. Até lá, o deploy continua manual. Depois do lançamento, ativar com o
teste (`v10-test`) primeiro e só então usar para o oficial.

## Agentes — o ecossistema

A empresa do Diego em pastas: `agentes/` tem um agente por departamento
(advogado, financeiro, contador, marketing e vendas, dev, suporte), cada um
com o seu `AGENTS.md`, e o Mestre orquestra. O mapa completo está em
`agentes/README.md`. O modo automático (Copilot cloud agent) precisa do
plano Pro (US$ 10/mês) e está adiado até haver receita — nada pago agora.

## Regras da casa

- Backup datado antes de qualquer alteração; trabalho em branch/cópia separada.
- Nada vai para a `main` sem aprovação do Diego, e nada é publicado sem ele
  aprovar a versão exata.
- Nada pago: nenhum serviço pago é criado por aqui.
- Nunca colocar senhas, chaves, tokens ou a chave de API do Asaas em arquivo,
  commit ou mensagem.
