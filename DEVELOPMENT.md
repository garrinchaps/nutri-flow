# DEVELOPMENT.md — Onboarding para Novo Programador

Bem-vindo ao NutriFlow! Este documento orienta o fluxo de trabalho para qualquer programador que queira contribuir com o projeto, em colaboração com Claude Code (assistente de IA).

## Estado Atual do Projeto

O projeto NutriFlow está em **fase de descoberta e especificação**. Nenhum código de aplicação foi implementado até o momento. O repositório contém documentação de requisitos, arquitetura pretendida, critérios de qualidade e plano de construção.

## Stack Tecnológica

**A stack ainda não foi definida.** Não invente nem assuma comandos de execução, frameworks, linguagens ou ferramentas. Quando a stack for decidida, este documento será atualizado com:
- Linguagem e versão
- Framework e versão
- Banco de dados
- Infraestrutura
- Comandos de build, teste e execução

## Pré-requisitos (antes de contribuir)

- Conta no GitHub com acesso ao repositório
- Ambiente com editor de texto ou IDE configurado
- Git instalado
- Acesso ao Figma de referência: https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe
- Conhecimento básico de acessibilidade e boas práticas web

## Fluxo de Trabalho

### 1. Clone do Repositório

```bash
# Aguardando definição da stack - comandos serão adicionados
git clone https://github.com/garrinchaps/nutri-flow.git
cd nutri-flow
```

### 2. Criação de Branch

- Crie uma branch a partir de `main` com nome descritivo: `feat/minha-feature`, `fix/meu-bug`, `docs/minha-doc`
- Nunca trabalhe diretamente na `main`
- Uma branch por tarefa ou feature

### 3. Análise Inicial

Antes de escrever qualquer código:
- Leia toda a documentação em `docs/` (00-54), priorizando 47–54 para escopo, decisões, ameaças, segurança clínica, parecer, governança GitHub, triagem do backlog e licenças alimentares
- Leia `CLAUDE.md`, `AGENTS.md` e `DEVELOPMENT.md`
- Leia `SECURITY.md`, `CONTRIBUTING.md` e `GOVERNANCE.md`
- Analise o protótipo Figma
- Identifique dependências e impactos da mudança proposta

### 4. ADR (Architecture Decision Record)

- Decisões arquiteturais devem ser registradas em `docs/adr/`
- Use o template em `docs/adr/0000-template.md`
- ADR deve incluir: contexto, decisão, alternativas consideradas, consequências, segurança e rollback

### 5. Implementação

- Implemente em fatias verticais pequenas e testáveis
- Cada mudança deve resolver um problema claro e ter critério de aceite
- Documente limitações conhecidas

### 6. Testes

- Escreva testes que falhem antes da correção (quando aplicável)
- Execute testes pertinentes à mudança
- Não alegue testes não executados
- Classifique resultados como: PASSOU, FALHOU, NÃO EXECUTADO ou BLOQUEADO

### 7. Pull Request e Revisão

- PR pequeno e revisável (idealmente menos de 400 linhas alteradas)
- Descrição completa: issue relacionada, tipo, escopo, arquivos, design, migrações, segurança, testes
- Solicite revisão independente para cálculo, segurança, RLS, migração e publicação
- Não faça merge sem aprovação

### 8. Revisão

- Revisão humana é obrigatória antes de merge
- Claude Code não é autoridade final
- Distinga falha confirmada de hipótese

## Como Claude e o Programador Colaboram em Paralelo

- Claude Code opera em modo de análise por padrão (ver `docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md`)
- Claude não implementa sem autorização explícita
- Claude e o programador podem discordar e propor refatorações (ver `docs/44-PROTOCOLO-DE-COLABORACAO-CLAUDE-E-DESENVOLVEDORES.md`)
- Divisão de tarefas por módulo, com branches independentes
- Nunca trabalhar simultaneamente no mesmo arquivo sem coordenação prévia
- Comunicação de conflitos é obrigatória

## Proteção de Segredos e Dados

- **NUNCA** commitar segredos, tokens, senhas ou credenciais no repositório
- **NUNCA** inserir dados reais de pacientes em fixtures, Issues ou commits
- Segredos somente em secret manager ou variáveis protegidas
- Evitar PII e dados de saúde em analytics, traces e logs
- Não enviar dados reais de pacientes a modelos externos

## Definition of Ready

Uma tarefa está pronta para desenvolvimento quando:
- [ ] Requisito documentado e claro
- [ ] Critérios de aceite definidos
- [ ] Riscos identificados
- [ ] Dependências mapeadas
- [ ] Sem ambiguidade de escopo

## Definition of Done

Uma tarefa está completa quando:
- [ ] Código implementado e revisado
- [ ] Testes executados e documentados
- [ ] Documentação atualizada
- [ ] Evidências anexadas (logs, screenshots, resultados)
- [ ] Issue atualizada
- [ ] ADR criado se houve decisão arquitetural
- [ ] Sem dados reais ou segredos no código
- [ ] Checklist de privacidade e segurança validado

## Lista de Documentação para Ler

Ordem recomendada de leitura:

1. `README.md` — Visão geral do projeto
2. `CONTRIBUTING.md` — Como contribuir
3. `GOVERNANCE.md` — Governança
4. `SECURITY.md` — Segurança
5. `LICENSE-DECISION.md` — Decisão de licença
6. `CLAUDE.md` — Instruções para Claude Code
7. `AGENTS.md` — Regras gerais para agentes de código
8. `docs/00-VISAO-E-PRINCIPIOS.md` — Visão e princípios
9. `docs/03-REQUISITOS-FUNCIONAIS.md` — Requisitos
10. `docs/08-ARQUITETURA-E-DADOS.md` — Arquitetura
11. `docs/09-PRIVACIDADE-E-SEGURANCA.md` — Privacidade
12. `docs/33-REGULACAO-PROFISSIONAL-CFN-856-2026.md` — Regulamentação CFN
13. `docs/43-GUIA-TECNICO-PARA-DESENVOLVEDORES.md` — Guia técnico
14. `docs/44-PROTOCOLO-DE-COLABORACAO-CLAUDE-E-DESENVOLVEDORES.md` — Protocolo de colaboração
15. `docs/45-PROMPT-DE-REVISAO-INDEPENDENTE-PARA-PROGRAMADOR.md` — Prompt de revisão
16. `docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md` — Prompt de arranque
17. `docs/47-ESCOPO-DO-MVP-E-FATIAS-VERTICAIS.md` — Escopo proposto do MVP
18. `docs/48-REGISTRO-DE-DECISOES-ABERTAS.md` — Registro de decisões abertas
19. `docs/49-MODELO-DE-AMEACAS-E-CASOS-DE-ABUSO.md` — Modelo de ameaças
20. `docs/50-SEGURANCA-CLINICA-E-VALIDACAO-DE-CALCULOS.md` — Segurança clínica e cálculos
21. `docs/51-MODELO-DE-PARECER-DE-AUDITORIA.md` — Modelo de parecer de auditoria
22. `docs/52-GOVERNANCA-GITHUB-PROTECAO-E-COLABORACAO.md` — Governança GitHub e proteção da main
23. `docs/53-TRIAGEM-DO-BACKLOG-E-ALINHAMENTO-MVP.md` — Triagem proposta das Issues
24. `docs/54-MATRIZ-DE-LICENCAS-E-FONTES-ALIMENTARES.md` — Matriz de licenças e fontes alimentares

## Checklist de Setup (preencher quando stack for decidida)

- [ ] Linguagem: _________ Versão: _________
- [ ] Framework: _________ Versão: _________
- [ ] Banco de dados: _________ Versão: _________
- [ ] Gerenciador de pacotes: _________
- [ ] Comando de build: _________
- [ ] Comando de testes: _________
- [ ] Comando de lint: _________
- [ ] Comando de execução local: _________
- [ ] Variáveis de ambiente necessárias: _________
- [ ] Docker/configuração de infraestrutura: _________
- [ ] CI/CD pipeline: _________

---

*Este documento será atualizado conforme o projeto evolui. Última atualização: fase de descoberta.*
