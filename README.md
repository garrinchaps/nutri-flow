# NutriFlow

**Plataforma de gestão nutricional e acompanhamento de pacientes.**

O NutriFlow é um projeto em fase de descoberta, especificação e revisão técnica. A proposta é criar duas experiências conectadas: um ambiente de trabalho rápido e confiável para nutricionistas e um aplicativo simples e claro para pacientes.

> **Estado atual:** repositório público e documentação publicados; protótipo conceitual no Figma; aplicativo ainda não implementado. Nenhum dado real de paciente deve ser usado.

## Objetivo do produto

Construir um produto de referência em praticidade para:
- cadastrar e acompanhar pacientes;
- organizar anamnese, avaliações e consultas;
- pesquisar alimentos com proveniência, preparo, porções e dados nutricionais rastreáveis;
- montar, revisar, versionar e publicar planos alimentares;
- gerenciar substituições e solicitações dos pacientes;
- organizar receitas, medidas e listas de compras;
- acompanhar a evolução e comunicar-se com pacientes;
- entregar cada plano pelo aplicativo, por link privado de e-mail ou PDF;
- monitorar segurança, qualidade, desempenho, disponibilidade e integridade dos dados.

O objetivo não é copiar o Avanutri nem qualquer concorrente. O benchmark é funcional e baseado em materiais públicos; código, marca, textos, telas e bases proprietárias não serão copiados.

## Princípios inegociáveis

1. O nutricionista mantém autonomia e responsabilidade sobre a prescrição.
2. Dados de pacientes são privados e isolados por conta.
3. Dado nutricional ausente não é zero.
4. Todo valor tem unidade, base, fonte, versão e estado de qualidade.
5. Plano publicado é versionado e não muda retroativamente.
6. Pedido de substituição não altera dieta sem regra autorizada ou aprovação profissional.
7. IA e algoritmos apoiam o trabalho; não diagnosticam nem prescrevem autonomamente.
8. Nenhuma alteração clínica, de segurança ou de dados é considerada pronta sem testes e revisão adequada.

## Acesso rápido

- **Guia geral:** [DEVELOPMENT.md](DEVELOPMENT.md)
- **Instruções para Claude:** [CLAUDE.md](CLAUDE.md)
- **Regras para agentes:** [AGENTS.md](AGENTS.md)
- **Contribuição:** [CONTRIBUTING.md](CONTRIBUTING.md)
- **Governança:** [GOVERNANCE.md](GOVERNANCE.md)
- **Segurança:** [SECURITY.md](SECURITY.md)
- **Decisão de licença:** [LICENSE-DECISION.md](LICENSE-DECISION.md)
- **Documentação numerada (00–54):** [docs/](docs/)
- **Template ADR:** [docs/adr/0000-template.md](docs/adr/0000-template.md)
- **Issues e backlog:** [GitHub Issues](https://github.com/garrinchaps/nutri-flow/issues)
- **Protótipo conceitual:** [Figma — NutriFlow](https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe)

## Documentos essenciais

| Documento | Finalidade |
|---|---|
| [00 — Visão e princípios](docs/00-VISAO-E-PRINCIPIOS.md) | Visão, valor e limites do produto |
| [03 — Requisitos funcionais](docs/03-REQUISITOS-FUNCIONAIS.md) | Catálogo de funcionalidades |
| [05 — Montador de dietas](docs/05-MONTADOR-DE-DIETAS.md) | Fluxo central do nutricionista |
| [06 — Base de alimentos](docs/06-BASE-DE-ALIMENTOS.md) | Fontes, proveniência e qualidade |
| [07 — Substituições](docs/07-SUBSTITUICOES-E-RECOMENDACOES.md) | Equivalências e pedidos de revisão |
| [09 — Privacidade e segurança](docs/09-PRIVACIDADE-E-SEGURANCA.md) | Proteção de dados e acessos |
| [19 — Entrega e PDF](docs/19-RELATORIOS-PDF-EMAIL-E-COMPARTILHAMENTO.md) | Aplicativo, e-mail e documentos |
| [24 — Benchmark](docs/24-BENCHMARK-DE-REFERENCIA-FUNCIONAL.md) | Referências públicas de mercado |
| [27 — Prompt mestre](docs/27-PROMPT-MESTRE-CLAUDE-EXECUCAO-INTEGRAL.md) | Especificação ampla de execução |
| [33 — Regras profissionais](docs/33-REGULACAO-PROFISSIONAL-CFN-856-2026.md) | Requisitos éticos e profissionais |
| [43 — Guia técnico](docs/43-GUIA-TECNICO-PARA-DESENVOLVEDORES.md) | Orientação arquitetural flexível |
| [44 — Colaboração](docs/44-PROTOCOLO-DE-COLABORACAO-CLAUDE-E-DESENVOLVEDORES.md) | Trabalho entre Claude e humanos |
| [45 — Revisão independente](docs/45-PROMPT-DE-REVISAO-INDEPENDENTE-PARA-PROGRAMADOR.md) | Auditoria do programador humano |
| [46 — Arranque do Claude](docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md) | Primeira análise sem alterar código |
| [47 — Escopo do MVP](docs/47-ESCOPO-DO-MVP-E-FATIAS-VERTICAIS.md) | Prioridades, cortes e fatias verticais |
| [48 — Decisões abertas](docs/48-REGISTRO-DE-DECISOES-ABERTAS.md) | Perguntas e evidências antes de decidir |
| [49 — Modelo de ameaças](docs/49-MODELO-DE-AMEACAS-E-CASOS-DE-ABUSO.md) | Cenários de ataque e testes negativos |
| [50 — Segurança clínica](docs/50-SEGURANCA-CLINICA-E-VALIDACAO-DE-CALCULOS.md) | Falhas de cálculo, golden cases e gates clínicos |
| [51 — Parecer de auditoria](docs/51-MODELO-DE-PARECER-DE-AUDITORIA.md) | Formato padronizado dos pareceres Claude/humano |
| [52 — Governança GitHub](docs/52-GOVERNANCA-GITHUB-PROTECAO-E-COLABORACAO.md) | Proteção da main, colaboração, CI e releases |
| [53 — Triagem do backlog](docs/53-TRIAGEM-DO-BACKLOG-E-ALINHAMENTO-MVP.md) | Mapeamento proposto das Issues para o MVP |
| [54 — Licenças e fontes alimentares](docs/54-MATRIZ-DE-LICENCAS-E-FONTES-ALIMENTARES.md) | Condições de uso das bases de composição alimentar |

## Colaboração

O projeto prevê revisão independente entre Claude Code e programadores humanos. Qualquer participante pode questionar requisitos, propor refatoração ou defender outra arquitetura. Decisões são justificadas, registradas e revisadas; nenhum agente é autoridade final.

- O programador humano pode trabalhar em fork ou branch própria e enviar Pull Request.
- Claude deve começar pelo modo de análise definido no documento 46.
- A branch `main` não deve ser usada para desenvolvimento cotidiano.
- Recomenda-se proteger `main` com Pull Requests e revisão; a configuração efetiva deve ser conferida em GitHub Settings.
- Mudanças arquiteturais relevantes devem ter ADR.

## Stack e licença

A stack de produção ainda não foi aprovada. Monólito modular, Next.js/TypeScript, PostgreSQL e Supabase são hipóteses para avaliação, não decisões obrigatórias.

O repositório está público, mas uma licença de código ainda não foi escolhida. Consulte [LICENSE-DECISION.md](LICENSE-DECISION.md). Visibilidade pública não equivale a concessão de licença de reutilização.

## Próxima etapa

1. Revisar o [PR #39](https://github.com/garrinchaps/nutri-flow/pull/39), que contém o pacote atualizado de documentos 47–52. Ele está em rascunho e ainda não foi mesclado.
2. Para a auditoria, usar a [branch de preparação](https://github.com/garrinchaps/nutri-flow/tree/docs/pre-claude-review-pack-20261229), não assumir que a main já contém os novos documentos.
3. Claude executa o [prompt 46 nesta branch](https://github.com/garrinchaps/nutri-flow/blob/docs/pre-claude-review-pack-20261229/docs/46-PROMPT-DE-ARRANQUE-CLAUDE-CODE.md), sem alterar arquivos.
4. O programador humano executa o [prompt 45 nesta branch](https://github.com/garrinchaps/nutri-flow/blob/docs/pre-claude-review-pack-20261229/docs/45-PROMPT-DE-REVISAO-INDEPENDENTE-PARA-PROGRAMADOR.md).
5. As análises são comparadas; o nutricionista valida os fluxos e as regras clínicas.
6. Só então a equipe decide stack, arquitetura, orçamento, primeiro PR e início da implementação.

## Aviso

O NutriFlow ainda não está pronto para uso clínico, não armazena prontuários reais e não substitui software profissional. Antes de qualquer piloto com pacientes, serão necessários implementação, testes, validação clínica, revisão jurídica/regulatória, controles de segurança, backup e procedimento de suporte.
