# Ecossistema de agentes — a empresa do Diego

O Mestre (assistente pessoal do Diego) orquestra. Cada departamento abaixo é
um agente com a sua pasta de instruções (`AGENTS.md`). Nenhum agente decide
sozinho sobre dinheiro, publicação ou ação legal — tudo isso passa pelo Diego.

## Departamentos

| Departamento | Pasta | O que faz | O que NUNCA faz |
| --- | --- | --- | --- |
| Advogado | `agentes/advogado/` | Valida teses de precatório a partir dos holerites, revisa petições antes do protocolo | Assinar, protocolar ou afirmar tese sem prova no holerite |
| Financeiro | `agentes/financeiro/` | Fluxo de caixa, Asaas, comissões de afiliados, relatórios | Mover dinheiro, prometer valores, pagar nada sem aprovação |
| Contador | `agentes/contador/` | Prepara obrigações, prazos e documentos fiscais | Enviar, declarar ou assinar nada — contador de verdade valida e assina |
| Marketing e vendas | `agentes/marketing-vendas/` | Conteúdo, redes sociais, links de afiliado verificados | Publicar ou agendar sem o Diego aprovar o texto exato |
| Dev | `agentes/dev/` | Código, deploys, testes, automações | Alterar `main`, publicar sem backup, tocar Worker ao vivo sem aprovação |
| Suporte | `agentes/suporte/` | Atendimento, WhatsApp, dúvidas de clientes | Prometer reembolso ou acesso sem conferir o sistema |

## Como funciona hoje (sem custo)

Os agentes ainda não são robôs rodando sozinhos: o Mestre executa seguindo as
instruções de cada pasta. Cada tarefa vira uma issue no GitHub do projeto
correspondente, com a descrição do trabalho e o critério de pronto.

## Como liga o modo automático (quando tiver receita)

GitHub Copilot (plano Pro, US$ 10/mês, com US$ 15 de créditos de IA): o
Copilot cloud agent pega uma issue, trabalha numa branch e abre um pull
request para revisão. O arquivo `.github/copilot-instructions.md` deste repo
diz a ele as regras da casa. **Ativação adiada até haver receita** — regra do
Diego: nada pago agora.

## Regras da casa (valem para todos os agentes)

- Backup datado antes de qualquer alteração; trabalho em branch/cópia separada.
- Nada vai para a `main` sem aprovação do Diego; nada é publicado sem ele
  aprovar a versão exata.
- Nada pago: nenhum serviço pago é criado por aqui.
- Nunca colocar senhas, chaves, tokens ou a chave de API do Asaas em arquivo,
  commit ou mensagem.
- Revisar mais de uma vez antes de dizer que algo está pronto: página viva,
  bytes servidos e uma segunda superfície.
- O agente apoia o profissional, nunca o substitui: advogado e contador de
  verdade continuam sendo pessoas.
