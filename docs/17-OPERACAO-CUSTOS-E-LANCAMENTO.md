# 17 — Operação, custos e lançamento

## 1. Filosofia econômica

A primeira versão deve ser sustentável para um consultório, com custo previsível e sem infraestrutura sofisticada. O orçamento mensal precisa ser definido antes de escolher plano pago ou provedor. Meta inicial sugerida para análise: operação enxuta inferior a R$ 100/mês, mas não é garantia de que isso seja viável com dados clínicos, backups e volume reais.

## 2. Custos a mapear

- banco e storage;
- autenticação/e-mail transacional;
- hospedagem web;
- domínio;
- monitoramento de erros;
- observabilidade/analytics;
- backups;
- processamento de jobs;
- mensageria/notificações;
- suporte;
- revisão de segurança;
- eventuais licenças de dados.

Separar custo fixo, variável, por usuário e por volume de armazenamento. Prever crescimento e exportação para evitar lock-in.

## 3. Estratégia de planos

No piloto, não criar cobrança automática no app. Medir custos reais por paciente e tarefas. Futuro modelo pode ser mensalidade profissional com faixas de pacientes/armazenamento, mas somente após entender disposição a pagar e custos de suporte.

## 4. Operação diária

Rotina do nutricionista:
- consultar dashboard;
- revisar solicitações;
- concluir planos em rascunho;
- publicar versões;
- conferir alertas de sistema relevantes.

Rotina administrativa:
- revisar status de backups;
- olhar falhas de integração/importação;
- revisar alertas de segurança;
- atualizar base de dados em staging;
- conferir custos.

## 5. Suporte ao paciente

Definir canal, horário e expectativa de resposta. Não prometer atendimento clínico imediato por chat. Mensagem deve indicar urgência apropriada fora da plataforma quando necessário, conforme política do consultório aprovada.

## 6. Piloto

- grupo pequeno e voluntário;
- autorização e informação adequadas;
- dados reais apenas após gates de segurança/legal;
- suporte próximo;
- feedback curto;
- monitoramento;
- rollback;
- plano alternativo caso serviço fique fora.

## 7. Critérios para ampliar

- nenhum incidente crítico;
- sucesso das tarefas principais;
- custo por paciente conhecido;
- restauração testada;
- suporte operável;
- dados de alimentos com licença;
- aprovação clínica;
- experiência acessível;
- procedimento de saída/exportação testado.

## 8. Plano de descontinuação

Se produto deixar de operar:
- notificar pacientes e profissional;
- exportar dados em formato seguro;
- permitir transição a outro sistema;
- respeitar obrigações de retenção;
- revogar acessos;
- encerrar fornecedores;
- eliminar dados após prazo/hypótese aplicável e registrar evidência.

## 9. Dependências externas

Registrar SLA, contrato, região, suboperador, segurança, custo, limites, exportação e plano de contingência para cada fornecedor. Integração opcional não pode ser ponto único de falha para consultar plano publicado.
