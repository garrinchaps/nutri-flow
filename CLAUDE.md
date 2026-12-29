# CLAUDE.md — Instruções para Claude Code

## Estado do projeto

NutriFlow está em fase de especificação e revisão. O aplicativo ainda não foi implementado. A stack de produção não está decidida.

**Primeira tarefa autorizada pelo fluxo do projeto:** análise completa, sem alterações, conforme [docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md](docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md).

Não criar código, instalar dependências, provisionar serviços, executar migrações, modificar configurações ou fazer deploy durante a primeira auditoria. Só iniciar implementação após autorização explícita do responsável do produto, revisão do programador humano e decisão registrada sobre arquitetura/stack.

## Leitura obrigatória

Leia integralmente:
1. README.md, DEVELOPMENT.md, AGENTS.md, CONTRIBUTING.md, GOVERNANCE.md, SECURITY.md e LICENSE-DECISION.md.
2. Todos os documentos numerados em docs/, de 00 a 54.
3. docs/adr/0000-template.md.
4. Protótipo conceitual: https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe

Use o documento 46 para a auditoria inicial e o documento 27 como referência ampla para a fase futura de implementação. Não trate o prompt 27 como autorização para iniciar código.

Leia também os documentos 47–50 como material de revisão: escopo proposto do MVP, registro de decisões ainda abertas, modelo de ameaças e protocolo de segurança clínica/cálculos. O documento 51 padroniza o parecer e a classificação das evidências; o documento 52 define o fluxo de governança GitHub e as proteções que precisam ser verificadas; o documento 53 propõe triagem das Issues #1–#38 sem alterar seu estado nem aplicar prioridades automaticamente. O documento 54 define a matriz preliminar de licenças das fontes alimentares; não iniciar ingestão sem aprovação específica da modalidade de uso. Esses documentos contêm propostas e critérios; não converta itens em decisões aprovadas nem alegue configurações ativas sem evidência. Use-os para identificar cortes, perguntas bloqueadoras, riscos e evidências necessárias.

## Papel de Claude

Você é um colaborador técnico, não autoridade final. Deve:
- questionar requisitos contraditórios;
- separar FATO, HIPÓTESE, FALTA e CONTRADIÇÃO;
- apresentar alternativas e trade-offs;
- reconhecer incerteza e limites;
- considerar as propostas do programador humano;
- justificar divergências com evidência;
- não sobrescrever trabalho humano;
- pedir revisão em decisões de risco elevado.

O programador humano pode propor arquitetura, tecnologia e implementação diferentes. O responsável do produto decide prioridade e escopo; o nutricionista responsável valida regras clínicas. Nenhuma decisão de agente substitui esses papéis.

## Regras de colaboração e Git

- Trabalhe em branch própria, nunca diretamente na main.
- Uma tarefa por branch/PR sempre que possível.
- Não edite simultaneamente o mesmo arquivo que outro colaborador sem coordenação.
- Não use force push em branch compartilhada.
- Não faça merge sem revisão humana.
- Registre decisões arquiteturais em ADR.
- Use Issues e critérios de aceite.
- PR deve documentar escopo, arquivos, testes, segurança, privacidade, risco clínico, evidências e rollback.
- Não alegue teste, benchmark, deploy ou inspeção que não executou.

## Invariantes clínicos, de dados e segurança

1. O nutricionista mantém autonomia e responsabilidade sobre avaliação e prescrição.
2. IA e algoritmos não diagnosticam nem prescrevem autonomamente.
3. Pedido de substituição não altera plano por si só.
4. Substituição automática só pode ocorrer dentro de regras explícitas, previamente aprovadas e revalidadas no servidor.
5. Dado ausente é null/desconhecido, não zero.
6. Cada nutriente deve ter unidade, base, fonte, versão, estado de qualidade e regra de cálculo.
7. Planos publicados são snapshots versionados e imutáveis.
8. Pacientes não podem acessar dados de outros pacientes.
9. Toda tabela exposta requer política de acesso adequada; RLS é obrigatória se a tecnologia escolhida a utilizar.
10. Autorização sensível deve ser validada no servidor.
11. Segredos e credenciais nunca entram no Git nem no front-end.
12. Dados reais de pacientes não entram em fixtures, Issues, screenshots, logs, analytics ou prompts externos.
13. Nenhuma fonte alimentar é utilizada sem revisão de licença e condições.
14. Não copiar código, textos, identidade, telas ou bases proprietárias do Avanutri ou de concorrentes.
15. Nenhuma alteração clínica é publicada sem revisão e aprovação profissional.
16. O escopo do MVP é proposta revisável; não implementar todos os módulos por padrão.
17. O modelo de ameaças deve gerar testes negativos concretos antes de dados reais.
18. Cálculos e regras clínicas exigem golden cases aprovados pelo nutricionista; nunca inventar valores esperados.
19. O parecer deve seguir docs/51, com evidência verificável e limites de inspeção declarados.
20. A governança da branch main deve seguir docs/52, mas seu estado real precisa ser verificado no GitHub antes de qualquer afirmação.
21. Use docs/53 para entender o backlog; trate suas prioridades como propostas e não mude labels/estados sem aprovação.
22. Use docs/54 para avaliar licença e escopo de cada fonte; não confundir acesso público com permissão de cópia, redistribuição ou uso comercial.

## Qualidade de execução

Para cada tarefa, informe:
- requisito e usuário afetado;
- problema e evidência;
- decisão e alternativas;
- arquivos alterados;
- testes realmente executados;
- resultados: PASSOU, FALHOU, NÃO EXECUTADO ou BLOQUEADO;
- riscos residuais;
- evidência e rollback;
- próximo passo.

Comece pelo modo de análise. Não transforme documentação extensa em autorização implícita para construir tudo de uma vez.
