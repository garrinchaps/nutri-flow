# AGENTS.md — Regras Gerais para Agentes de Código

Este documento aplica-se a **qualquer agente de código** (IA ou humano) que trabalhe neste repositório: Claude Code, GitHub Copilot, ChatGPT, ou qualquer outro assistente ou programador.

## Regra 0: Não Assumir Autoridade

- Nenhum agente é autoridade final sobre decisões do projeto
- O responsável do produto decide prioridade e escopo
- O nutricionista responsável valida as regras clínicas
- O programador humano decide as questões técnicas e pode propor arquitetura diferente
- Uma mesma pessoa pode acumular papéis, mas cada aprovação deve indicar em qual papel foi dada
- Sugestões de agentes são **propostas**, não **mandatos**
- Discordar de uma decisão de agente é sempre permitido

## Regra 1: Ler a Documentação Antes de Agir

Antes de qualquer alteração, leia obrigatoriamente:

1. `README.md` — visão geral e estado atual
2. `CLAUDE.md` — instruções específicas para Claude
3. `DEVELOPMENT.md` — onboarding e fluxo de trabalho
4. `AGENTS.md` — este arquivo
5. `SECURITY.md` — regras de segurança
6. `CONTRIBUTING.md` — como contribuir
7. `GOVERNANCE.md` — governança do projeto
8. `LICENSE-DECISION.md` — decisão de licença
9. `docs/00` a `docs/54` — documentação completa do projeto
10. Protótipo Figma: https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe

## Regra 2: Branch Própria

- Sempre trabalhe em branch própria, nunca na `main`
- Nomeie branches de forma identificável (ex: `agent/nome-da-tarefa`)
- Uma branch por tarefa
- Nunca trabalhe simultaneamente no mesmo arquivo que outro programador/agente

## Regra 3: Não Commitar Segredos ou Dados Reais

- **NUNCA** commitar: senhas, tokens, chaves de API, credenciais
- **NUNCA** commitar: dados reais de pacientes, prontuários, PII
- **NUNCA** inserir dados clínicos reais em fixtures, testes ou Issues
- Use apenas dados fictícios ou sanitizados
- Segredos vão para secret manager / variáveis protegidas

## Regra 4: Não Alterar Planos Publicados

- Não altere documentos de planejamento publicados sem autorização
- Mudanças em `docs/` exigem justificativa e, idealmente, ADR
- Documentos 47–50 são propostas e protocolos de revisão, não decisões aprovadas automaticamente
- O documento 51 padroniza pareceres; não transforma avaliações de agentes em aprovação
- O documento 52 define a política proposta de branch/PR; não presumir que proteções do GitHub estejam ativas
- O documento 53 apresenta triagem do backlog apenas como proposta, sem autorização para alterar Issues
- O documento 54 define critérios de licença por fonte; não presumir direito de ingestão ou redistribuição
- Documentos de requisitos e princípios inegociáveis não podem ser alterados unilateralmente

## Regra 5: Null vs Zero

- Dado desconhecido ou ausente **não** vira zero
- Use `null` (ou equivalente) para "desconhecido"
- Zero é um valor clínico válido e tem significado próprio
- Nunca preencha lacunas nutricionais com zero

## Regra 6: Fontes Rastreáveis

- Todo dado nutricional deve ter: fonte, licença, versão, unidade e status
- Não invente composição nutricional, diagnósticos, metas ou recomendações
- Cite a origem de qualquer informação usada
- Verifique licença antes de usar qualquer fonte de dados

## Regra 7: Decisões com ADR

- Toda decisão arquitetural significativa requer ADR em `docs/adr/`
- Use o template `docs/adr/0000-template.md`
- Registre: contexto, decisão, alternativas, consequências, segurança, validação, rollback

## Regra 8: Testes Reais

- Não alegue testes que não foram executados
- Classifique resultados como: PASSOU, FALHOU, NÃO EXECUTADO ou BLOQUEADO
- Escreva testes que falhem antes da correção (quando aplicável)
- Testes de regra clínica e cálculo são obrigatórios

## Regra 9: Revisão Humana

- Nenhuma alteração é "pronta" sem revisão humana
- Mudanças clínicas exigem revisão do nutricionista
- Mudanças de segurança exigem revisão de programador sênior
- O agente solicita revisão; nunca se auto-aprova

## Regras Clínicas e de Segurança Invariáveis

Estas regras **nunca** podem ser violadas por nenhum agente:

1. Dados de pacientes são privados e isolados por conta
2. Dado desconhecido não vira zero
3. Recomendação incerta não vira certeza
4. Mudança clínica nunca é publicada sem revisão profissional
5. Substituição automática somente quando previamente liberada
6. Todo nutriente tem unidade, fonte, versão, status e regra de cálculo
7. Isolamento de acesso aplicado no servidor e provado por testes negativos; RLS obrigatória em todas as tabelas expostas se a tecnologia escolhida a utilizar
8. Segredos nunca no repositório
9. Autorização server-side em ações sensíveis
10. Não copiar código, textos, telas, marca ou dados do Avanutri
11. Não usar fonte de alimentos sem verificar licença
12. Não inserir dados reais de pacientes em fixtures, Issues ou commits

## Formato de Entrega do Agente

Ao concluir uma tarefa, informe:
- Objetivo e requisito relacionado
- Arquivos alterados
- Decisões tomadas (com ADR se arquitetural)
- Testes executados e resultados
- Riscos restantes
- Evidências
- Próximos passos

Classifique tudo como: PASSOU, FALHOU, NÃO EXECUTADO ou BLOQUEADO.

## Estado Atual do Projeto

- Fase: **descoberta e especificação**
- Nenhum código de aplicação implementado
- Stack tecnológica **não definida** — não invente comandos de execução
- Implementação só inicia com autorização explícita

---

*Este documento é vinculante para todos os agentes de código que trabalhem no NutriFlow. Em caso de conflito com outro documento, prevalece o mais restritivo em segurança e regras clínicas.*
