# 53 — Triagem proposta do backlog e alinhamento com o MVP

**Status:** proposta de triagem; não altera labels, estados, responsáveis nem prioridades no GitHub.
**Base:** Issues abertas #1–#38, consultadas em 29/12/2026, e escopo proposto em docs/47.
**Objetivo:** separar descoberta e gates obrigatórios do núcleo do MVP, das melhorias pós-MVP e das ideias futuras, evitando que a quantidade de Issues seja confundida com o escopo da primeira entrega.

## 1. Como interpretar esta triagem

As prioridades abaixo são **recomendações para discussão**, não labels já aplicadas:

- **P0 — Gate/bloqueador:** precisa ser resolvido ou ter decisão explícita antes da etapa indicada. P0 não significa implementar tudo imediatamente.
- **P1 — Núcleo do MVP:** necessário para entregar o fluxo mínimo completo, seguro e testável.
- **P2 — Pós-MVP:** só entra depois de validar o núcleo e demonstrar necessidade.
- **FUTURO/FORA DO MVP:** não implementar no primeiro ciclo; manter apenas a decisão de arquitetura mínima quando ela reduzir risco futuro.

Cada Issue pode conter uma parte obrigatória e outra adiável. Dividir o trabalho em sub-Issues quando isso tornar os critérios de aceite mais claros. Não transformar uma Issue grande em um PR gigante.

## 2. Triagem proposta das Issues existentes

| Issue | Tema | Triagem proposta | Encaminhamento |
|---|---|---|---|
| #1 | Discovery com nutricionista | P0 | Executar observação do fluxo real e validar frequência, exceções e tarefas essenciais antes de fechar o escopo. |
| #2 | Protótipo do montador | P0 | Priorizar a jornada de busca, porção, refeição, resumo, rascunho, revisão e publicação. |
| #3 | Fontes, licenças e qualidade | P0 | Bloqueia uso de cada fonte e ingestão correspondente. Aplicar docs/54: TACO com atribuição; TBCA bloqueada para replicação/comercial até esclarecimento escrito; FDC sob CC0 com controles de API; OFF sujeita a ODbL/DBCL e revisão de imagens. |
| #4 | Pipeline alimentar auditável | P1 | Implementar somente após #3 e #34; staging, proveniência, validação, revisão e rollback. |
| #5 | Cálculos do montador | P0 | Bloqueia cálculo e publicação nutricional. Exigir golden cases, unidade, null e revisão clínica. |
| #6 | Threat model, isolamento e LGPD | P0 | Gate obrigatório antes de dados reais; alinhar com docs/49 e docs/48. |
| #7 | Protótipo do paciente e pedido de substituição | P1 parcial | Validar leitura do plano e diferença entre alternativa liberada e pedido. Automação de substituição fica limitada. |
| #8 | CI, bots e observabilidade | P0 parcial / P2 expansão | P0: pipeline mínimo e checks confiáveis antes de integrar código. P2: bots especializados e monitoramento ampliado. |
| #9 | Entrega por app, e-mail e PDF | P1 parcial | MVP: portal autenticado e PDF do mesmo snapshot; e-mail por link privado se necessário. Relatórios avançados ficam depois. |
| #10 | Completar protótipo Figma | P1 | Priorizar somente telas necessárias ao fluxo MVP e seus estados de erro, vazio, carregando e sucesso. |
| #11 | Biblioteca de receitas | P2 | Adiar biblioteca completa e lista de compras até validar montador e cálculos básicos. |
| #12 | Unidades, medidas e conversões | P0 | Gate do cálculo: bloqueio de conversão sem fator/fonte válido e validação de medidas por alimento/preparo. |
| #13 | Aplicativo do paciente página a página | P1 parcial / P2 expansão | P1: ativação, início, plano, refeição, alternativa autorizada, pedido e perfil essencial. Diário, evolução e funções extras ficam depois. |
| #14 | Benchmark competitivo | P2 contínuo | Manter como pesquisa de apoio; não bloquear o MVP nem copiar funcionalidades sem evidência de necessidade. |
| #15 | Gates de piloto | P0 de definição / P1 antes do piloto | Definir agora os critérios; executar todas as verificações imediatamente antes do piloto e poder interromper. |
| #16 | API e eventos de domínio | P1 | Fechar contratos do fluxo prioritário após decisões de domínio e stack; não especificar todos os módulos futuros. |
| #17 | Governança de IA e ranking | FUTURO para implementação | IA permanece desligada no MVP. Manter proibições e governança documental; não construir recomendador autônomo. |
| #18 | Runbook e incidentes | P1 antes do piloto | Preparar responsáveis, resposta, restauração e interrupção; simular antes de dados reais/piloto. |
| #19 | NFR, desempenho e confiabilidade | P1 | Definir medições e orçamento de operações críticas; evitar SLOs numéricos sem baseline. |
| #20 | Regulamentação CFN/LGPD | P0 | Revisar requisitos aplicáveis com nutricionista e assessoria competente; documento não substitui parecer jurídico. |
| #21 | Agenda e jornada de consulta | P2 | Adiar agenda completa; preservar no futuro a separação entre consulta e publicação de plano. |
| #22 | RBAC e permissões | P0 | Autenticação, autorização server-side, vínculo profissional-paciente e testes negativos antes de dados reais. |
| #23 | Mensagens e notificações | P2 parcial | No MVP, manter mensagens transacionais estritamente necessárias e neutras. Inbox completa e preferências avançadas depois. |
| #24 | Rastreabilidade e DoD | P0 | Aplicar Definition of Ready/Done e evidência em todo PR desde o primeiro código. |
| #25 | Protótipo de agenda | P2 | Depende da decisão de incluir agenda; não bloquear o fluxo de plano alimentar. |
| #26 | Anamnese e avaliação | P1 mínimo / P2 completo | P1: dados mínimos necessários, origem, data e estado de confirmação. Formulários extensos e automações ficam depois. |
| #27 | UX de receitas | P2 | Depende de #11; não incluir no primeiro ciclo além do que for indispensável para testar cálculo. |
| #28 | Preferências de comunicação | P2 | Adiar controles avançados; qualquer mensagem do MVP continua neutra e sem dado sensível. |
| #29 | Implementar dicionário canônico | P1 | Implementação segue modelo aprovado em #34, licença #3 e regras de cálculo #5/#12. |
| #30 | Calculadoras e planejamento energético | P2 parcial | Fórmulas usadas no fluxo central são P0; conjunto amplo de antropometria/calculadoras fica pós-MVP. |
| #31 | Contratos de integração e portabilidade | P2 parcial | Desenhar desde cedo saída/exportação e limites de integração; implementar conectores externos só com demanda e contrato. |
| #32 | Expansão SaaS | FUTURO | Não construir billing, organizações ou hierarquias complexas no MVP. Evitar decisões que impeçam isolamento futuro. |
| #33 | Especificação de barcode/OCR | FUTURO | Registrar requisitos e riscos; captura automatizada não entra no MVP. |
| #34 | Aprovar modelo de dados alimentar | P0 | Aprovar domínio, nutrientes, unidades, fonte e qualidade antes da implementação do dicionário #29/#4, observando direitos/limites de docs/54. |
| #35 | Governança de fórmulas e equações | P0 para fórmulas usadas | Fonte, população, unidade, versão, precisão, tolerância, golden case e aprovação antes de liberar cada fórmula. |
| #36 | Interoperabilidade e exportação | P2 parcial | Portabilidade e exportação do próprio dado precisam ser planejadas; integrações amplas ficam depois. |
| #37 | Multi-tenant futuro | FUTURO | Não implementar tenant/billing; definir isolamento e não confiar em tenant_id fornecido pelo cliente. |
| #38 | Revisão de OCR e barcode | FUTURO | Manter OCR em rascunho e revisão humana se for retomado; fora do MVP. |

## 3. Dependências e sequências importantes

### Catálogo alimentar
1. #3 — aprovar fontes e direitos de uso.
2. #34 — aprovar modelo canônico e invariantes.
3. #12 e #35 — validar unidades, conversões e fórmulas usadas.
4. #29 — implementar dicionário mínimo.
5. #4 — construir pipeline auditável e publicar somente dados aprovados.

Não inverter a ordem importando dados antes de resolver licença e modelo de qualidade.

### Montador e publicação
1. #1 — observar nutricionista e confirmar tarefa real.
2. #2 e #10 — validar protótipo do fluxo de montagem.
3. #5 e #12 — aprovar cálculos, medidas e golden cases.
4. #16 — fechar contratos essenciais e transições.
5. #22 e #6 — garantir autorização, isolamento e segurança.
6. #9 e #13 — entregar snapshot idêntico no portal/PDF e testar compreensão do paciente.
7. #15 e #18 — validar gates, suporte, rollback e interrupção antes do piloto.

### Segurança e operação
- #6, #20, #22 e #24 são transversais, não podem ser tratados como features opcionais.
- #8 deve começar com CI mínimo e só crescer conforme o produto tenha módulos.
- #18 e #19 devem estar prontos antes de operar piloto com pessoas reais.
- #15 é um gate de entrada e de saída: define o que permite iniciar e o que exige pausar.

## 4. Sobreposição e divisão recomendada

Os pares abaixo parecem relacionados, mas não devem ser fundidos sem olhar escopo e critérios:

| Issues | Diferença provável | Tratamento sugerido |
|---|---|---|
| #4 e #29 | pipeline de ingestão versus dicionário canônico implementado | #29 entrega estrutura mínima; #4 integra fontes e pipeline após licenças |
| #29 e #34 | implementação versus aprovação do modelo | #34 aprova; #29 implementa |
| #5, #12, #30 e #35 | cálculo do montador, unidades, calculadoras e governança de fórmulas | #5/#12/#35 formam o núcleo validado; #30 amplia calculadoras depois |
| #7 e #13 | protótipo de fluxo do paciente versus especificação completa das páginas | delimitar o subconjunto P1 no protótipo |
| #9 e #13 | canal de entrega versus telas do paciente | compartilhar o mesmo snapshot, mas manter critérios separados |
| #10 e #2 | completar telas Figma versus protótipo do montador | #2 é o fluxo crítico; #10 cobre somente telas faltantes do MVP |
| #11 e #27 | motor/biblioteca de receitas versus protótipo UX | validar UX mais tarde, antes de implementar biblioteca completa |
| #21 e #25 | agenda funcional versus protótipo da agenda | manter ambos em P2 até confirmação de demanda |
| #23 e #28 | comunicação/inbox versus preferências do paciente | manter mensagens transacionais mínimas; expandir preferências depois |
| #31 e #36 | integrações técnicas versus portabilidade de dados | separar exportação essencial de integrações externas |
| #32 e #37 | visão SaaS e plano comercial versus desenho multi-tenant | um ADR futuro pode consolidar após MVP, sem implementar agora |
| #33 e #38 | especificar capture versus revisar solução OCR/barcode | manter apenas um item futuro consolidado quando retomado |

A palavra “provável” é intencional: a equipe deve confirmar se critérios, entregáveis e histórico são duplicados antes de fechar uma Issue.

## 5. Recomendações para organização no GitHub

Não alterar automaticamente labels, milestones ou estado das Issues a partir deste documento.

Depois que o responsável aprovar a triagem:
- criar labels P0, P1, P2 e FUTURO;
- adicionar links para docs/47–53 nas Issues correspondentes;
- dividir Issues que misturam decisão, protótipo e implementação;
- manter Issues de decisão separadas de PRs que executam implementação;
- vincular cada PR a uma Issue e a critérios de aceite;
- manter as Issues futuras abertas, mas fora do milestone do MVP;
- fechar duplicatas somente após confirmar conteúdo e preservar links/histórico.

## 6. Milestones sugeridos

| Milestone | Conteúdo indicativo | Não incluir |
|---|---|---|
| M0 — Discovery & Gates | #1, #2, #3, #5, #6, #12, #20, #22, #24, #34, #35 | implementação de módulos futuros |
| M1 — Fundação e Catálogo | base mínima de #4, #8, #16, #29; segurança/testes de #6/#22 | OCR, billing, IA clínica |
| M2 — Montador e entrega | #9, #10, #13, parte de #2/#5/#12, #26 mínimo | agenda completa, receitas avançadas |
| M3 — Preparação de piloto | #15, #18, #19, regressão de #8 | lançamento aberto sem gates |
| Later — Pós-MVP | #11, #14, #17, #21, #23, #25, #27, #28, #30, #31, #36 | expansão automática sem evidência |
| Future SaaS | #32, #37 | construção prematura no MVP |
| Future Food Capture | #33, #38 | publicação automática de OCR |

Os milestones são uma proposta de organização. O esforço, a disponibilidade da equipe e a validação do nutricionista ainda precisam ser confirmados.

## 7. Decisões que a triagem não resolve

- O que o nutricionista considera indispensável no fluxo diário.
- Qual é a fonte alimentar legalmente utilizável em cada contexto.
- Quais fórmulas e tolerâncias clínicas serão aprovadas.
- Qual hipótese legal se aplica a cada finalidade de tratamento.
- Qual stack e fornecedor atendem o orçamento e os requisitos.
- Quais serviços externos serão contratados.
- Quando o piloto será autorizado.

Essas questões permanecem no registro docs/48.

## 8. Regra contra implementação prematura

Nenhuma Issue P1 autoriza implementação automaticamente. Antes de entrar em código, ela precisa atender à Definition of Ready de docs/37, ter responsável, dependências, critérios, teste e revisões necessárias. P0 precisa ser resolvido no gate indicado; P2/FUTURO não entra no MVP apenas porque já existe uma Issue aberta.

**Referência complementar:** os critérios preliminares de licença para as fontes alimentares estão em docs/54; a equipe deve confirmar a permissão concreta antes de qualquer ingestão.

**Regra final:** o backlog é um inventário de possibilidades e obrigações. O MVP é o conjunto menor de trabalho comprovadamente necessário para entregar o fluxo seguro do consultório.
