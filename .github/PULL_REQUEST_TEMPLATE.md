## Descrição

[O que este PR muda e qual problema resolve?]

## Issue relacionada

Closes #[número] / Relates to #[número]

## Estado do PR

- [ ] Draft — proposta ainda em revisão
- [ ] Ready for review — critérios e evidências prontos

## Tipo de mudança

- [ ] Correção
- [ ] Nova funcionalidade
- [ ] Mudança clínica ou de cálculo
- [ ] Dados/fontes/licenças
- [ ] Segurança/privacidade
- [ ] Infraestrutura/CI
- [ ] Documentação
- [ ] Refatoração
- [ ] Migração de banco

## Prioridade e escopo

- **Fase:** [P0 / P1 / P2 / fora do MVP / documentação]
- **Usuário afetado:** [nutricionista / paciente / administrador / equipe]
- **Resultado observável:** [o que a pessoa consegue fazer melhor após o PR]

### Incluído

[Lista objetiva]

### Fora do escopo

[O que não será feito neste PR]

## Arquivos e decisões

- **Arquivos principais:** [liste]
- **ADR:** [número/link ou "não se aplica"]
- **Decisões abertas:** [IDs de docs/48 ou "nenhuma"]
- **Documentos atualizados:** [liste]

## UX / Interface

- [ ] Sem mudança de interface
- [ ] Fluxo revisado no Figma
- [ ] Estados vazio, carregando, erro e sucesso considerados
- [ ] Teclado, foco, contraste, leitores de tela e responsividade considerados
- [ ] Screenshots apenas com dados sintéticos

## Dados, catálogo e cálculos

- [ ] Não se aplica
- [ ] Fonte/licença/versão revisadas
- [ ] Unidades e base conferidas
- [ ] Null/ausência preservados como desconhecidos
- [ ] Conversões/rendimento/preparo justificados
- [ ] Golden cases atualizados e aprovados quando aplicável
- [ ] Snapshots/versionamento preservados

## Segurança

- [ ] Não há impacto identificado
- [ ] Autorização server-side revisada
- [ ] Isolamento horizontal/vertical testado
- [ ] RLS ou controle equivalente validado quando aplicável
- [ ] Arquivos, links, exportações e sessões verificados quando aplicável
- [ ] Sem secrets ou credenciais no diff
- [ ] Logs e telemetria sem dados pessoais/sensíveis
- [ ] Dependências/Actions revisadas quando aplicável

Descrever impacto, evidência e risco residual: [preencher]

## Privacidade e LGPD

- [ ] Não há impacto identificado
- [ ] Finalidade e minimização avaliadas
- [ ] Retenção, exclusão e direitos considerados
- [ ] Suboperadores/integrações avaliados
- [ ] Nenhum dado real de paciente em código, fixture, Issue, PR, log ou screenshot

## Risco clínico e revisão

- [ ] Não há impacto clínico identificado
- [ ] Mudança revisada pelo nutricionista responsável
- [ ] Cálculos e equivalências validados
- [ ] Regras profissionais/regulatórias aplicáveis revisadas
- [ ] Publicação continua exigindo aprovação humana

**Revisor clínico / evidência:** [nome, decisão, data ou "não se aplica"]

## Testes executados

Para cada tipo, informar resultado e comando/ambiente quando aplicável:

- Unitários: [PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO]
- Integração: [PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO]
- E2E: [PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO]
- Segurança/autorização: [PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO]
- Migração/restore: [PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO / NÃO SE APLICA]
- Acessibilidade/regressão visual: [PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO / NÃO SE APLICA]

### Testes não executados ou bloqueados

[O que faltou, por quê, risco resultante e como será resolvido.]

## Evidências

[Logs sanitizados, resultados, screenshots sintéticos, métricas, arquivos ou links.]

## Rollback e recuperação

[Como reverter, riscos de migração e como recuperar dados.]

- [ ] Rollback descrito
- [ ] Rollback testado quando aplicável
- [ ] Backup/restore avaliado quando aplicável

## Revisores necessários

- [ ] Produto
- [ ] Nutricionista
- [ ] Programador responsável
- [ ] Segurança/privacidade
- [ ] Dados/licenciamento
- [ ] Acessibilidade
- [ ] Não se aplica (justificar)

## Checklist final

- [ ] Escopo pequeno e vinculado a uma Issue
- [ ] Critérios de aceite demonstrados
- [ ] Resultado dos testes declarado honestamente
- [ ] Sem dados reais ou secrets
- [ ] Documentação/Issue atualizadas
- [ ] ADR criado quando necessário
- [ ] Aprovações adequadas solicitadas
- [ ] Branch main não foi alterada diretamente

Consulte docs/37, docs/43, docs/49, docs/50, docs/51 e docs/52.