# 11 — Roadmap e backlog

## Fase 0 — Descoberta e especificação (atual)

Entregas: visão, benchmark, entrevista/observação, jornadas, requisitos, protótipos, modelo de dados, riscos, arquitetura, custo e aceite.

Gate: nutricionista valida fluxo, pacientes revisam linguagem e responsável técnico confirma segurança/viabilidade.

## Fase 1 — Protótipo UX

Painel navegável, paciente, montador, substituição e testes moderados.

Gate: tarefas críticas compreendidas sem treinamento longo.

## Fase 2 — Fundação segura

CI, autenticação, perfis, vínculo, RLS, auditoria, storage privado, backup e monitoramento.

Gate: isolamento e restauração aprovados antes de dados reais.

## Fase 3 — Operação do consultório

Cadastro, lista, resumo, anamnese, avaliação, histórico, arquivos.

Gate: consulta sintética ponta a ponta.

## Fase 4 — Catálogo alimentar

Fontes autorizadas, modelo, importação, qualidade, duplicatas, busca, medidas e revisão.

Gate: amostra validada, licenças aprovadas e ausência corretamente tratada.

## Fase 5 — Montador

Plano/dia/refeição, busca, quantidades, conversões, somas, templates, autosave, revisão, publicação versionada e exportação.

Gate: casos aprovados e plano reproduzível.

## Fase 6 — Paciente e substituições

Convite/login, plano atual, refeições, quantidades, opções liberadas, pedidos, fila, aprovação, notificação e histórico.

Gate: pedido não aprovado não altera plano; acesso cruzado bloqueado.

## Fase 7 — Receitas e acompanhamento

Receitas, lista de compras, diário opcional, lembretes, relatórios e evolução.

Gate: valor comprovado em testes sem aumentar carga indevida.

## Fase 8 — Recomendações assistidas

Templates, baseline determinístico, explicações, comparação offline, possível PageRank como sinal e revisão profissional.

Gate: superar baseline sem violar restrições; nunca prescrever sozinho.

## Fase 9 — Piloto controlado

Voluntários, base legal, suporte, monitoramento, incidente, coleta mínima e revisão semanal.

Gate: sem falha crítica, tarefas concluídas e operação sustentável.

## Fase 10 — Lançamento e evolução

Melhoria por evidência, custo, capacidade, segurança, suporte, atualização e possível multi-profissional/app nativo.

## Prioridade

1. Segurança/integridade.
2. Busca e montagem.
3. Publicação versionada.
4. Paciente e clareza.
5. Substituição e pedidos.
6. Base e governança.
7. Receitas/compras/acompanhamento.
8. Recomendação avançada.

## Definition of Done

Requisito, design/fluxo, implementação revisada, testes, privacidade/segurança, documentação, logs sanitizados, evidência, sem bloqueador e aprovação clínica quando necessária.

Não prometer data antes de validar esforço, disponibilidade e custo.
