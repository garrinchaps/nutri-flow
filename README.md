# NutriFlow

**Plataforma de excelência para gestão nutricional e acompanhamento de pacientes.**

> Fase atual: descoberta e especificação. Este repositório contém visão, requisitos, arquitetura pretendida, critérios de qualidade e plano de construção. O aplicativo ainda não foi implementado.

NutriFlow é nome de trabalho. Marca, domínio, identidade visual e licença do código ainda serão validados.

## Por que existe

O projeto nasce da experiência de um nutricionista que usa software profissional no consultório e identifica oportunidades de melhoria na atualização da base de alimentos, praticidade de montar dietas, comunicação com o paciente e utilidade real das funcionalidades.

A proposta não é copiar código, identidade ou recursos proprietários do Avanutri. Vamos estudar materiais públicos, ouvir o nutricionista e validar protótipos independentes.

## Visão

Uma plataforma integrada com duas experiências:

- **Nutricionista:** painel rápido para organizar pacientes, avaliar, planejar, montar dietas, aprovar substituições e acompanhar.
- **Paciente:** aplicativo web instalável no celular, claro e acessível, para consultar o plano, entender porções, registrar refeições, pedir ajustes e conversar com o profissional.

## Princípios inegociáveis

1. Montar dieta com poucos cliques, modelos flexíveis, busca rápida, copiar/refazer e cálculos auditáveis.
2. Linguagem cotidiana para o paciente e fluxo intuitivo para o nutricionista.
3. Recomendações apoiam; nunca substituem julgamento e aprovação profissional.
4. Dados nutricionais têm origem, licença, versão, unidade e qualidade rastreáveis.
5. Dados do paciente são privados e isolados por conta.
6. Nada é considerado pronto sem evidência, testes e revisão.
7. Menos telas, menos cliques e menos retrabalho.
8. Dado desconhecido não vira zero; recomendação incerta não vira certeza.

## Módulos

- Cadastro, autenticação e perfis.
- Gestão de pacientes.
- Anamnese e histórico.
- Avaliação antropométrica e exames.
- Base de alimentos com proveniência.
- Planejamento e prescrição alimentar.
- Templates e modelos de refeições.
- Substituições e pedidos de revisão.
- Receitas e lista de compras.
- Diário e acompanhamento de adesão.
- Comunicação e notificações.
- Relatórios e exportação.
- Recomendador explicável.
- Auditoria, privacidade e monitoramento.

## Documentos

| Documento | Conteúdo |
|---|---|
| docs/00-VISAO-E-PRINCIPIOS.md | Visão e proposta de valor |
| docs/01-BENCHMARK-E-DESCOBERTA.md | Benchmark público e pesquisa |
| docs/02-PERSONAS-E-JORNADAS.md | Jornadas do profissional e paciente |
| docs/03-REQUISITOS-FUNCIONAIS.md | Catálogo funcional |
| docs/04-EXPERIENCIA-E-INTERFACE.md | UX, navegação e linguagem |
| docs/05-MONTADOR-DE-DIETAS.md | Montagem, cálculos e publicação |
| docs/06-BASE-DE-ALIMENTOS.md | Fonte, licença, qualidade e atualização |
| docs/07-SUBSTITUICOES-E-RECOMENDACOES.md | Equivalências e ranking |
| docs/08-ARQUITETURA-E-DADOS.md | Arquitetura e entidades |
| docs/09-PRIVACIDADE-E-SEGURANCA.md | LGPD, acesso e auditoria |
| docs/10-QUALIDADE-E-MONITORAMENTO.md | Testes, bots e observabilidade |
| docs/11-ROADMAP-E-BACKLOG.md | Fases e critérios de conclusão |
| docs/12-RISCOS-E-DECISOES.md | Riscos e decisões pendentes |
| docs/13-VALIDACAO-COM-USUARIOS.md | Testes com usuários |
| docs/14-FONTES-E-REFERENCIAS.md | Referências públicas |
| docs/15-ESPECIFICACAO-TELA-A-TELA.md | Especificação tela a tela |
| docs/16-MODELO-DE-DOMINIO-E-INVARIANTES.md | Entidades e invariantes |
| docs/17-OPERACAO-CUSTOS-E-LANCAMENTO.md | Operação, custos e lançamento |
| docs/18-PROMPT-MESTRE-CLAUDE.md | Prompt mestre para Claude Code |
| docs/19-RELATORIOS-PDF-EMAIL-E-COMPARTILHAMENTO.md | App, e-mail, PDF e relatórios |
| docs/20-RECEITAS-E-LISTA-DE-COMPRAS.md | Receitas e compras |
| docs/21-MEDIDAS-UNIDADES-E-CONTROLES-DE-PORCAO.md | Medidas, porções e conversões |
| docs/22-ANALISE-NUTRICIONAL-E-REGRAS-DE-CALCULO.md | Cálculos e análise |
| docs/23-APP-DO-PACIENTE-PAGINA-A-PAGINA.md | Portal do paciente |
| docs/24-BENCHMARK-DE-REFERENCIA-FUNCIONAL.md | Benchmark internacional e brasileiro |
| docs/25-TESTES-DE-ACEITE-E-PILOTO.md | Gates de qualidade e piloto |
| docs/26-ROTEIRO-DE-ENTREVISTA-DO-NUTRICIONISTA.md | Entrevista com o nutricionista |
| docs/27-PROMPT-MESTRE-CLAUDE-EXECUCAO-INTEGRAL.md | Prompt integral de execução |
| docs/28-API-E-EVENTOS-DE-DOMINIO.md | Contratos e eventos |
| docs/29-IA-AUTOMACAO-E-GOVERNANCA-ALGORITMICA.md | IA responsável |
| docs/30-INTERNACIONALIZACAO-E-LOCALIZACAO.md | Preparação para outros países |
| docs/31-REQUISITOS-NAO-FUNCIONAIS-E-SLOS.md | Desempenho e confiabilidade |
| docs/32-RUNBOOK-DE-OPERACAO-E-INCIDENTES.md | Operação e incidentes |
| docs/33-REGULACAO-PROFISSIONAL-CFN-856-2026.md | Ética, IA, privacidade e CFN 856/2026 |
| docs/34-AGENDA-CONSULTAS-E-FLUXO-DO-ATENDIMENTO.md | Agenda e jornada de consulta |
| docs/35-IDENTIDADE-PERMISSOES-E-SEGURANCA-DO-PACIENTE.md | Papéis e acessos |
| docs/36-NOTIFICACOES-COMUNICACAO-E-CAIXA-DE-ENTRADA.md | Comunicação e notificações |
| docs/37-MATRIZ-DE-RASTREABILIDADE-E-DEFINITION-OF-DONE.md | Rastreabilidade e qualidade |
| docs/38-DICIONARIO-DE-NUTRIENTES-E-ESTRUTURA-DO-ALIMENTO.md | Dicionário nutricional completo |
| docs/39-CALCULADORAS-ANTROPOMETRIA-E-PLANEJAMENTO-ENERGETICO.md | Calculadoras e antropometria |
| docs/40-INTEGRACOES-PORTABILIDADE-E-IMPORTACAO-EXPORTACAO.md | Integrações e portabilidade |
| docs/41-PLATAFORMA-MULTIPROFISSIONAL-ORGANIZACOES-E-PLANOS.md | Evolução SaaS multi-profissional |
| docs/42-CAPTURA-DE-ALIMENTOS-CODIGO-DE-BARRAS-E-ROTULO.md | Leitura assistida de rótulos e códigos |

## Protótipo visual

Arquivo Figma de referência com dezesseis telas conceituais editáveis: [NutriFlow — Produto, UX e Telas](https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe). Os dados visíveis são fictícios e não representam cálculos clínicos reais.

## Estado atual

- Repositório público criado.
- Documentação inicial em construção.
- Nenhum prontuário, dado de paciente, senha, token ou credencial deve entrar neste repositório.
- Nenhum código do aplicativo está autorizado nesta fase.
- Próxima etapa: validar os documentos com o nutricionista, priorizar o MVP e aprovar arquitetura e segurança.

## Aviso

O software ainda não está pronto para uso clínico. Implementação, bases, cálculos, textos legais e fluxos profissionais deverão passar por validação técnica, nutricional e jurídica antes do uso com pacientes.
