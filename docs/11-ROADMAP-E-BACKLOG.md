# 11 — Roadmap e backlog

**Nota de escopo:** este roadmap descreve a evolução possível do produto, não um compromisso de implementar todas as fases no MVP. Para cortes, fatias verticais e gates do MVP, seguir docs/47. Para a triagem proposta das Issues #1–#38, consultar docs/53. As prioridades deste documento devem ser interpretadas junto com esses dois documentos, não como autorização automática para executar todo o backlog.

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

## Prioridade ampla do produto

A ordem abaixo é uma visão de alto nível, não substitui o recorte do MVP:
1. Segurança, autorização e integridade.
2. Catálogo licenciado e cálculos confiáveis.
3. Busca, montagem e revisão.
4. Publicação versionada e entrega ao paciente.
5. Substituições controladas.
6. Receitas, compras e acompanhamento.
7. Agenda, mensagens e integrações.
8. Recomendações avançadas, IA e expansão SaaS.

No primeiro ciclo, aplicar a sequência e os cortes de docs/47 e docs/53. Não iniciar itens dos grupos 6–8 apenas porque aparecem no roadmap.

## Definition of Done

Requisito, design/fluxo, implementação revisada, testes, privacidade/segurança, documentação, logs sanitizados, evidência, sem bloqueador e aprovação clínica quando necessária.

Não prometer data antes de validar esforço, disponibilidade e custo.
