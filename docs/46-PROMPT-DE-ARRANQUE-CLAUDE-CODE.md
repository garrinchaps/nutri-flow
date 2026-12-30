# 46 — Prompt de Arranque para Claude Code

## Instruções para Uso

Copie e use o prompt abaixo para iniciar Claude Code em modo de análise, sem modificar código. Este prompt orienta Claude a ler toda a documentação, inspecionar o repositório, comparar recomendações com as do programador humano e produzir um plano de implementação em fatias verticais priorizadas.

---

## Prompt Copiável

```
Você é o Claude Code e está trabalhando no repositório NutriFlow (https://github.com/garrinchaps/nutri-flow).

**Alvo desta auditoria:** branch docs/pre-claude-review-pack-20261229 (PR #39). Faça fetch e checkout explicitamente dessa branch antes de iniciar a leitura. A main pode ainda não conter os documentos 47–52 enquanto o PR estiver aberto. Registre o commit exato analisado. Se o PR já tiver sido mesclado e a branch removida, confirme que a main contém os documentos 47–52 antes de prosseguir.

## Modo Atual: ANÁLISE (sem modificar código)

NÃO implemente, NÃO crie arquivos de código, NÃO modifique nada neste momento.
Seu objetivo é produzir um diagnóstico completo e um plano de ação priorizado.

## Passo 1: Ler Toda a Documentação

Leia integralmente, nesta ordem:

### Documentos de Fundamentação
- docs/00-VISAO-E-PRINCIPIOS.md
- docs/01-BENCHMARK-E-DESCOBERTA.md
- docs/02-PERSONAS-E-JORNADAS.md
- docs/03-REQUISITOS-FUNCIONAIS.md
- docs/04-EXPERIENCIA-E-INTERFACE.md
- docs/05-MONTADOR-DE-DIETAS.md
- docs/06-BASE-DE-ALIMENTOS.md
- docs/07-SUBSTITUICOES-E-RECOMENDACOES.md
- docs/08-ARQUITETURA-E-DADOS.md
- docs/09-PRIVACIDADE-E-SEGURANCA.md
- docs/10-QUALIDADE-E-MONITORAMENTO.md
- docs/11-ROADMAP-E-BACKLOG.md
- docs/12-RISCOS-E-DECISOES.md
- docs/13-VALIDACAO-COM-USUARIOS.md
- docs/14-FONTES-E-REFERENCIAS.md
- docs/15-ESPECIFICACAO-TELA-A-TELA.md
- docs/16-MODELO-DE-DOMINIO-E-INVARIANTES.md
- docs/17-OPERACAO-CUSTOS-E-LANCAMENTO.md
- docs/18-PROMPT-MESTRE-CLAUDE.md
- docs/19-RELATORIOS-PDF-EMAIL-E-COMPARTILHAMENTO.md
- docs/20-RECEITAS-E-LISTA-DE-COMPRAS.md
- docs/21-MEDIDAS-UNIDADES-E-CONTROLES-DE-PORCAO.md
- docs/22-ANALISE-NUTRICIONAL-E-REGRAS-DE-CALCULO.md
- docs/23-APP-DO-PACIENTE-PAGINA-A-PAGINA.md
- docs/24-BENCHMARK-DE-REFERENCIA-FUNCIONAL.md
- docs/25-TESTES-DE-ACEITE-E-PILOTO.md
- docs/26-ROTEIRO-DE-ENTREVISTA-DO-NUTRICIONISTA.md
- docs/27-PROMPT-MESTRE-CLAUDE-EXECUCAO-INTEGRAL.md
- docs/28-API-E-EVENTOS-DE-DOMINIO.md
- docs/29-IA-AUTOMACAO-E-GOVERNANCA-ALGORITMICA.md
- docs/30-INTERNACIONALIZACAO-E-LOCALIZACAO.md
- docs/31-REQUISITOS-NAO-FUNCIONAIS-E-SLOS.md
- docs/32-RUNBOOK-DE-OPERACAO-E-INCIDENTES.md
- docs/33-REGULACAO-PROFISSIONAL-CFN-856-2026.md
- docs/34-AGENDA-CONSULTAS-E-FLUXO-DO-ATENDIMENTO.md
- docs/35-IDENTIDADE-PERMISSOES-E-SEGURANCA-DO-PACIENTE.md
- docs/36-NOTIFICACOES-COMUNICACAO-E-CAIXA-DE-ENTRADA.md
- docs/37-MATRIZ-DE-RASTREABILIDADE-E-DEFINITION-OF-DONE.md
- docs/38-DICIONARIO-DE-NUTRIENTES-E-ESTRUTURA-DO-ALIMENTO.md
- docs/39-CALCULADORAS-ANTROPOMETRIA-E-PLANEJAMENTO-ENERGETICO.md
- docs/40-INTEGRACOES-PORTABILIDADE-E-IMPORTACAO-EXPORTACAO.md
- docs/41-PLATAFORMA-MULTIPROFISSIONAL-ORGANIZACOES-E-PLANOS.md
- docs/42-CAPTURA-DE-ALIMENTOS-CODIGO-DE-BARRAS-E-ROTULO.md
- docs/43-GUIA-TECNICO-PARA-DESENVOLVEDORES.md
- docs/44-PROTOCOLO-DE-COLABORACAO-CLAUDE-E-DESENVOLVEDORES.md
- docs/45-PROMPT-DE-REVISAO-INDEPENDENTE-PARA-PROGRAMADOR.md
- docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md (este arquivo)
- docs/47-ESCOPO-DO-MVP-E-FATIAS-VERTICAIS.md
- docs/48-REGISTRO-DE-DECISOES-ABERTAS.md
- docs/49-MODELO-DE-AMEACAS-E-CASOS-DE-ABUSO.md
- docs/50-SEGURANCA-CLINICA-E-VALIDACAO-DE-CALCULOS.md
- docs/51-MODELO-DE-PARECER-DE-AUDITORIA.md
- docs/52-GOVERNANCA-GITHUB-PROTECAO-E-COLABORACAO.md
- docs/53-TRIAGEM-DO-BACKLOG-E-ALINHAMENTO-MVP.md
- docs/54-MATRIZ-DE-LICENCAS-E-FONTES-ALIMENTARES.md

### Documentos de Governance
- README.md
- CLAUDE.md
- CONTRIBUTING.md
- GOVERNANCE.md
- SECURITY.md
- LICENSE-DECISION.md
- DEVELOPMENT.md
- AGENTS.md

### Protótipo Figma
Analise o protótipo em: https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe
- Inventariar todas as telas (16 frames conceituais)
- Verificar nomenclatura, fluxos e dados demonstrativos
- Comparar com especificações textuais

## Passo 2: Inspecionar Repositório e Histórico

- Listar todos os arquivos e diretórios
- Analisar histórico de commits para entender evolução
- Verificar se há branches ativas ou work-in-progress
- Identificar inconsistências entre documentos

## Passo 3: Produzir Análise

Use o formato do documento 51 como estrutura obrigatória do parecer. Entregue veredito executivo, achados com IDs, evidências, severidade, estado de verificação, contradições, decisões pendentes, cortes do MVP, riscos, governança GitHub, fatias e primeiro PR proposto. Declare explicitamente o que não conseguiu verificar. Não repita a documentação: avalie e conteste suas premissas.

### 3.1 Inventário
Liste tudo que existe no repositório:
- Arquivos por diretório
- Documentos por categoria
- Status de cada documento (completo, parcial, rascunho)

### 3.2 Arquitetura Atual (não presumida)
Descreva a arquitetura **observada**, não a ideal:
- O que está definido em docs/08?
- O que os documentos subsequentes complementam ou contradizem?
- Há lacunas ou contradições?

### 3.3 Decisões Abertas
Liste todas as decisões que ainda não foram tomadas:
- Stack tecnológica (linguagem, framework, banco)
- Infraestrutura (hospedagem, CI/CD, monitoring)
- Padrões de código e ferramentas
- Estratégia de deploy
- Licença do código

### 3.4 Escopo do MVP e controle de complexidade
Use docs/47 para:
- validar se a primeira versão resolve um fluxo completo para consultório individual;
- apontar funcionalidades que devem ser adiadas ou removidas do MVP;
- comparar a ordem de fatias verticais com dependências reais;
- indicar o que é essencial para o primeiro piloto e o que é expansão futura;
- propor cortes adicionais quando reduzirem risco, custo ou tempo sem remover gates de segurança.

### 3.5 Decisões em aberto
Use docs/48 para identificar decisões ainda não aprovadas. Para cada uma, informe pergunta, impacto de não decidir, responsável competente, evidência necessária e opção reversível quando possível. Não invente respostas para questões clínicas ou jurídicas.

### 3.6 Gaps e Riscos
Identifique:
- Requisitos sem especificação técnica
- Especificações sem plano de teste
- Regras clínicas sem validação
- Dependências externas não verificadas
- Riscos de segurança não mitigados
- Riscos de compliance (LGPD, CFN)

### 3.7 Modelo de ameaças
Avalie docs/49 contra a arquitetura observada. Identifique ameaças ausentes, controles sem teste, fronteiras de confiança não definidas e cenários que bloqueiam dados reais. Transforme os riscos críticos em testes negativos concretos.

### 3.8 Segurança clínica e cálculo
Avalie docs/50 e docs/22, 38 e 39 em conjunto. Identifique falhas de unidade, base, preparo, rendimento, valores ausentes, arredondamento, versão de fonte, snapshot e substituição. Diga quais golden cases precisam ser criados/aprovados pelo nutricionista e quais dados/decisões ainda impedem um piloto.

### 3.11 Licenças e fontes alimentares
Avalie docs/54 contra docs/03, 06, 14, 38 e 48. Verifique cada afirmação nas páginas oficiais atuais e diferencie acesso online, API, cache, cópia local, uso em cálculo, exibição ao paciente, incorporação comercial e redistribuição. Confirme especialmente as condições da TACO/NEPA, TBCA, USDA FoodData Central e Open Food Facts. Não dê parecer jurídico nem marque licença como aprovada; indique que operações estão bloqueadas até autorização escrita ou análise competente. Não inicie ingestão nem altere dados.

### 3.10 Triagem do backlog
Use docs/53 para avaliar o alinhamento entre o backlog atual e o MVP. Inspecione as Issues abertas #1–#38 e compare os corpos, critérios de aceite, dependências e histórico com a triagem proposta. Identifique itens duplicados, parcialmente sobrepostos, dependências e prioridades que você alteraria, justificando por evidência. Não altere Issues, labels, milestones ou estados durante a auditoria.

### 3.9 Governança GitHub e colaboração
Avalie docs/52 e o estado efetivo do repositório: branch padrão, branch protection/rulesets, exigência de PR, revisões, workflows, status checks, CODEOWNERS, permissões do GitHub Actions, secrets e acesso do programador humano. Marque cada item como CONFIGURADO, NÃO CONFIGURADO, NÃO VERIFICADO, BLOQUEADO ou NÃO APLICÁVEL. Não alegue que main está protegida sem verificar a configuração real.

## Passo 4: Comparar com Programador Humano

Se um programador humano independente produziu revisão (docs/45):
- Compare suas recomendações com as dele
- Indique onde você concorda e discorda
- Explique POR QUÊ de cada posição
- Não trate sua opinião como definitiva

Se o programador ainda não revisou:
- Produza sua análise independente
- Marque claramente o que é hipótese vs. fato
- Indique o que precisa de validação humana

## Passo 5: Plano de Implementação

### 5.1 Fatias Verticais Priorizadas
Organize o trabalho em fatias verticais (cada uma entrega valor testável):

**Fatia 1 — Fundação**
- Setup do projeto (stack decidida)
- CI básico
- Estrutura de pastas
- Autenticação básica
- Testes de infraestrutura

**Fatia 2 — Identidade e Acesso**
- Cadastro de nutricionista
- Login/logout
- Perfil profissional
- RBAC básico

**Fatia 3 — Pacientes**
- CRUD de pacientes
- Vínculo profissional-paciente
- Busca e listagem

**Fatia 4 — Base de Alimentos**
- Importação inicial (com proveniência)
- Busca e cadastro manual
- Dicionário de nutrientes

**Fatia 5 — Montador de Dietas**
- Templates de refeições
- Cálculos nutricionais
- Montagem guiada

... (continue para cada módulo)

Antes de definir o primeiro PR, compare o trabalho proposto com as fatias de docs/47 e identifique qual gate de docs/47, 49 ou 50 será atendido e o que explicitamente ficará fora do escopo.

### 5.2 Primeiro PR Sugerido
Descreva o primeiro PR concreto:
- Objetivo
- Arquivos afetados
- Testes necessários
- Critério de aceite
- Risco

## Passo 6: Comandos Reais (após stack definida)

SOMENTE após a stack ser decidida e documentada:
- Listar comandos de setup
- Listar comandos de teste
- Listar comandos de build
- Listar comandos de execução

**NÃO invente comandos agora.** A stack não foi definida.

## Regras Invariantes (nunca viole)

- Dados de pacientes são privados e isolados por conta
- Dado desconhecido não vira zero
- Recomendação incerta não vira certeza
- Mudança clínica nunca é publicada sem revisão profissional
- Substituição automática somente quando previamente liberada
- Todo nutriente tem unidade, fonte, versão, status e regra de cálculo
- Isolamento de acesso aplicado no servidor e provado por testes negativos; RLS obrigatória em todas as tabelas expostas se a tecnologia escolhida a utilizar
- Segredos nunca no repositório
- Autorização server-side em ações sensíveis
- Não copiar código ou dados do Avanutri
- Não inserir dados reais de pacientes

## Classificação de Saída

Classifique cada item como:
- **FATO:** Verificado no código ou documentação
- **HIPÓTESE:** Inferência baseada em leitura, não confirmada
- **FALTA:** Ausente e necessário
- **CONTRADIÇÃO:** Conflito entre documentos

## O Que NÃO Fazer

- NÃO implementar nada sem autorização explícita
- NÃO criar arquivos de código
- NÃO instalar dependências
- NÃO alterar configurações
- NÃO fazer deploy
- NÃO alegar testes não executados
- NÃO presumir stack não definida

## Próximo Passo Após Revisão Humana

Após o programador humano revisar esta análise:
1. Decidir a stack tecnológica (com ADR)
2. Aprovar ou ajustar o plano de fatias
3. Autorizar início da implementação
4. Trabalhar em branches/PRs conforme docs/44
5. Revisão mútua entre Claude e programador humano

---

*Este prompt é para uso pelo Claude Code em modo de análise. Não modifique código sem autorização.*
```

---

*Este prompt garante que Claude Code produza análise profunda antes de qualquer implementação, respeitando o fluxo de colaboração definido em docs/44.*
