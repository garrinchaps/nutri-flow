# 44 — Protocolo de Colaboração: Claude Code e Desenvolvedores

## Princípio Fundamental

Dois ou mais programadores podem discordar e propor refatorações. Claude Code **não é autoridade final**. Toda decisão técnica passa por revisão humana.

## Discordância e Proposta de Refatoração

- Qualquer programador (humano ou IA) pode discordar de uma decisão existente
- Discordância deve ser registrada em issue ou ADR com justificativa técnica
- Refatoração proposta deve incluir: problema atual, solução proposta, riscos, plano de migração
- Discordância não bloqueia progresso — cria-se ADR com ambas as propostas e decide-se por consenso técnico

## Claude Não é Autoridade Final

- Claude Code é um assistente de programação, não um arquiteto ou gerente de produto
- Claude pode errar, especialmente em regras clínicas, legislação e nuances de UX
- Claude deve distinguir claramente entre fato verificado e inferência
- Claude nunca deve apresentar opinião como decisão tomada
- Claude não deve prosseguir com implementação quando um programador humano discorda sem consenso

## Revisão Humana Obrigatória

Toda alteração passa por revisão humana antes de merge:
- Programador humano revisa PR de Claude
- Claude revisa PR de programador humano (como segunda opinião)
- Regras clínicas exigem revisão do nutricionista
- Segurança exige revisão de programador sênior ou especialista

## Governança do repositório

Aplicar o fluxo de branches, PRs, revisões e permissões documentado em docs/52. A existência de uma política escrita não prova que branch protection, status checks ou CODEOWNERS estejam configurados no GitHub; verificar a configuração antes de depender dela.

## Divisão de Tarefas por Módulo

- Cada programador (humano ou Claude) foca em um domínio específico
- Domínios são definidos em docs/43 (separação de domínios)
- Um programador não modifica código fora do seu módulo sem coordenação
- Claude pode trabalhar em múltiplos domínios simultaneamente, mas não no mesmo módulo que um humano

## Branches Independentes

- Cada programador trabalha em sua própria branch
- Nomes de branch identificam o autor: `claude/modulo`, `devnome/modulo`
- Branches não compartilham commits entre autores sem coordenação
- Rebase ou merge regular com main para evitar conflitos

## PR Pequeno

- Pull Request ideal: menos de 400 linhas alteradas
- PR grande é dividido em PRs menores encadeados
- Cada PR tem um objetivo claro e testável
- PR não mistura refatoração com feature nova

## Nunca Trabalhar Simultaneamente no Mesmo Arquivo

**Regra inegociável:** Dois programadores nunca editam o mesmo arquivo ao mesmo tempo sem coordenação prévia.

- Se Claude está trabalhando no arquivo X, o programador humano não deve editar X
- Se o programador precisa editar X que Claude está mexendo, comunicam-se antes
- Conflitos de merge não são inconveniência — são risco de perder trabalho ou introduzir bugs

## Comunicação de Conflitos

- Ao detectar conflito (arquivo modificado por ambos), parar imediatamente
- Comunicar no canal de coordenação (issue ou discussão)
- Resolver conflito antes de prosseguir
- Nunca forçar merge com conflito não resolvido
- Conflitos recorrentes indicam necessidade de reorganização de módulos

## Evitar Force Push e Sobrescrita

- **Force push é proibido** em branches compartilhadas
- Force push só é permitido em branch pessoal, e apenas com comunicação prévia
- Nunca sobrescrever trabalho de outro programador
- Se algo deu errado, usar `git revert` em vez de `git reset --hard`
- Histórico de commits é patrimônio do projeto — preservar

## Branch Main Protegida

**Recomendação:** Proteger a branch `main` com as seguintes regras (confirmar se configuradas):
- Exigir pull request antes de merge
- Exigir pelo menos uma aprovação de revisão
- Exigir que CI passe antes de merge
- Proibir force push
- Proibir commit direto sem exceção documentada

**Nota:** Esta é uma recomendação. Verificar se a proteção está de fato configurada nas configurações do repositório.

## Cada Alteração Tem Issue/ADR/Testes/Evidência

Toda alteração no repositório deve ter:
- **Issue** vinculada descrevendo o problema ou feature
- **ADR** se houver decisão arquitetural
- **Testes** cobrindo a mudança
- **Evidência** anexada ao PR (logs, screenshots, resultados de teste)

Exceções documentadas:
- Correções de documentação simples podem não exigir ADR
- Typos e correções ortográficas podem ter PR simplificado

## Protocolo de Merge

1. Autor completa a feature/correção
2. Testes passam localmente e no CI
3. PR é criado com template completo
4. Revisão humana é solicitada
5. Revisor Aprova ou solicita mudanças
6. Autor responde a mudanças solicitadas
7. Revisor aprova
8. Merge é executado (squash merge recomendado para histórico limpo)
9. Issue é fechada automaticamente

## Protocolo de Rollback

Se uma alteração em produção causa problema:
1. Identificar o commit problemático
2. Executar `git revert` do commit (não rebase/reset)
3. Testar que o rollback resolve o problema
4. Registrar incidente em issue
5. Analisar causa raiz antes de re-implementar
6. Re-implementar com correção e testes adicionais

## Preservar Autoria e Reconhecer Contribuições

- Cada commit mantém o autor original
- Claude é reconhecido como "Claude Code (co-authored)" quando relevante
- Contribuições humanas são sempre reconhecidas nominalmente
- ADRs e documentação creditam todos os participantes
- Ninguém "apaga" o trabalho de outro — conflitos se resolvem por diálogo

## Resumo Operacional

| Situação | Ação |
|----------|------|
| Discordar de decisão | Registrar em issue/ADR |
| Claude propõe mudança | Aguardar revisão humana |
| Conflito de arquivo | Parar e comunicar |
| Bug em produção | Revert + issue + análise |
| PR grande | Dividir em PRs menores |
| Force push | Proibido em branches compartilhadas |
| Merge sem revisão | Proibido (exceto doc simples) |
| Teste não executado | Declarar como NÃO EXECUTADO |

---

*Este protocolo é vivo. Pode ser atualizado por consenso entre os programadores do projeto.*
