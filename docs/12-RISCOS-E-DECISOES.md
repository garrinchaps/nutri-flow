# 12 — Riscos, hipóteses e decisões

## Matriz de riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Cálculo incorreto | Alto | Fórmula documentada, caso auditado, teste e revisão profissional |
| Fonte sem licença | Alto | Licença por fonte/registro e aprovação |
| Base desatualizada | Alto | Versão, monitoramento e revisão |
| Acesso cruzado | Crítico | RLS, autorização server-side, testes e pentest |
| Vazamento por analytics/log | Alto | Minimização, sanitização e auditoria de SDK |
| Substituição inadequada | Alto | Lista e regras do nutricionista |
| Recomendação excessiva | Alto | Filtros rígidos, explicação e aprovação |
| Interface complexa | Médio/alto | Pesquisa, protótipo e remoção de função inútil |
| Dependência de fornecedor | Médio | Exportação, backup e plano de saída |
| Custo crescente | Médio | Limites, alertas e custo por paciente |
| Notificação falha | Médio | Estado de entrega e caixa de entrada como fonte oficial |
| Perda de rascunho | Alto | Autosave, idempotência e teste de interrupção |
| Escopo amplo | Alto | MVP centrado na montagem |
| Norma muda | Alto | Revisão regulatória antes de releases |

## Hipóteses para validar

Nutricionista prefere desktop; paciente prefere PWA; templates reduzem tempo; caixa de entrada reduz contato fragmentado; base brasileira é prioritária; diário ajuda sem gerar carga; custo cabe no orçamento.

## Decisões abertas

Nome/domínio; licença; MVP; PWA ou nativo futuro; backend; região/contrato; fonte alimentar; retenção; exportação/descarte; canal de mensagens; regra de substituição; edição pelo paciente; agenda/pagamento; multi-profissional; analytics permitido.

## Arquitetura inicial recomendada

Monólito modular, Next.js/TypeScript e PostgreSQL. Supabase é candidato, condicionado a região, contrato, RLS, backups, telemetria e custo. Não iniciar com microserviços, IA clínica, app nativo ou blockchain.

## PageRank

Não aprovado para decisão clínica. Apenas possível sinal de ordenação após elegibilidade. Baseline determinístico primeiro. Adoção depende de benchmark e validação profissional.

## Regulação

LGPD trata dados de saúde como sensíveis. Hipótese legal, papéis, direitos e retenção dependem do contexto e contratos. Regras CFN/CRN precisam ser confirmadas em fonte oficial. Documento não é parecer jurídico.

## Registro de decisão

ID, data, contexto, opções, decisão, justificativa, consequências e responsável. Decisões irreversíveis terão ADR próprio.
