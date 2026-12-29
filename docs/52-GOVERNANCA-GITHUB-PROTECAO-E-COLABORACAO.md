# 52 — Governança GitHub, proteção da main e fluxo de colaboração

**Status:** política recomendada e checklist de configuração; não significa que as definições já estejam ativas.
**Objetivo:** evitar alterações diretas e não revisadas na branch principal, permitir colaboração segura e definir o que precisa estar pronto antes de aceitar código de aplicação.

## 1. Estado observado do repositório

Na preparação deste documento, o estado conhecido é:

- Repositório público: garrinchaps/nutri-flow.
- Branch padrão: main.
- O repositório possui template de Pull Request e templates de Issue para bugs e funcionalidades; nesta branch, eles foram reforçados com estados de teste, escopo do MVP, segurança, privacidade e revisão clínica.
- O diretório .github não apresentou workflows de CI na listagem verificada; confirmar novamente antes de exigir status checks.
- O programador amigo ainda não foi confirmado como colaborador com permissão de escrita.
- O acesso público permite leitura e fork; não significa permissão para enviar branches diretamente ao repositório original.
- A proteção efetiva da branch main **não foi verificada**. A consulta automatizada da configuração de proteção não foi autorizada pela integração disponível; portanto, não declarar a branch protegida nem desprotegida.
- A existência e o estado de workflows de CI devem ser rechecados no momento da configuração. Não selecionar status checks obrigatórios que ainda não existam ou não tenham executado.
- A licença do projeto continua pendente conforme LICENSE-DECISION.md.

Revalidar todos esses itens antes de mudar configurações. Este documento é uma recomendação de governança, não um relatório de auditoria permanente.

## 2. Regras básicas

1. main é a linha de integração estável.
2. Nenhum agente ou programador trabalha diretamente em main.
3. Toda alteração entra por branch e Pull Request.
4. Cada PR tem escopo pequeno, objetivo, Issue relacionada e critérios de aceite.
5. Nenhum autor aprova o próprio trabalho.
6. Mudanças clínicas exigem revisão do nutricionista responsável.
7. Mudanças de autenticação, autorização, dados sensíveis, storage e segurança exigem revisão técnica qualificada.
8. Alterações em cálculo, unidade, catálogo e equivalência exigem testes e revisão clínica aplicável.
9. Nenhum merge deve ser confundido com autorização para carregar dados reais ou iniciar piloto.
10. Não usar force push em branches compartilhadas ou protegidas.
11. Não inserir dados reais, segredos ou screenshots identificáveis em commits, Issues, PRs ou Actions artifacts.
12. Nunca habilitar bypass amplo para agentes automatizados apenas para facilitar o fluxo.

## 3. Política proposta para proteger main

Quando a equipe e os workflows estiverem prontos, configurar uma regra de proteção ou ruleset aplicável à branch main.

### Requisitos recomendados

A documentação oficial do GitHub consultada em 29/12/2026 indica que regras de proteção de branch estão disponíveis para repositórios públicos no GitHub Free. A disponibilidade de opções específicas pode variar; conferir a documentação atual antes de configurar.

- Exigir Pull Request para integrar mudanças.
- Exigir ao menos uma aprovação de uma pessoa diferente do autor para mudanças comuns.
- Descartar aprovações antigas quando novos commits mudarem materialmente o PR, ou exigir nova aprovação para o diff atualizado.
- Exigir resolução das conversas de revisão antes do merge.
- Impedir force pushes.
- Impedir exclusão da branch.
- Restringir bypass às pessoas estritamente necessárias; preferir não permitir bypass rotineiro.
- Exigir checks de CI somente depois de existirem, serem estáveis e terem nomes únicos.
- Exigir status checks provenientes das Actions/integrações esperadas, quando esse controle estiver disponível.
- Considerar exigir revisão de CODEOWNERS quando responsáveis forem definidos e o arquivo estiver correto.
- Restringir quem pode alterar regras e permissões do repositório a administradores confiáveis.

### Revisão por tipo de mudança

| Tipo de PR | Revisão mínima proposta |
|---|---|
| Documentação sem alteração clínica | Uma pessoa independente |
| UX, fluxo e conteúdo do paciente | Nutricionista/representante de produto + revisão de acessibilidade quando aplicável |
| Cálculos, unidades, alimentos, substituições | Nutricionista responsável + programador |
| Login, RLS, autorização, storage, exportação | Programador qualificado com revisão de segurança |
| Infraestrutura, migrações e backups | Responsável técnico + teste de restauração/rollback |
| Mudança regulatória ou interpretação de norma | Responsável do produto e profissional/assessoria competente |

A política técnica do GitHub não substitui a competência do revisor. Uma aprovação automática de CI não substitui a revisão clínica ou humana.

## 4. Não exigir checks que ainda não existem

No início, a equipe deve criar e executar workflows básicos, antes de tornar seus nomes obrigatórios na proteção da branch.

Ordem sugerida:
1. lint/format;
2. checagem de tipos e build;
3. testes unitários;
4. testes de integração;
5. testes de autorização e isolamento;
6. testes de migrations;
7. E2E dos fluxos críticos;
8. verificações de dependências e segredos;
9. acessibilidade e regressão visual, quando houver interface estável.

Critérios:
- cada job tem nome único e semântico;
- falha de teste bloqueia o job;
- nenhum job imprime segredo ou dado pessoal;
- fixtures são sintéticas;
- a versão de runtime e dependências é fixada;
- workflows usam permissões mínimas;
- actions de terceiros são revisadas e preferencialmente fixadas em SHA quando apropriado;
- artifacts têm retenção e conteúdo limitados;
- CI não acessa produção nem dados reais;
- testes que não executaram aparecem como NÃO EXECUTADOS, não como aprovados.

Não criar um conjunto enorme de workflows antes de existir código. Começar com o menor pipeline que ofereça feedback real e ampliar conforme os domínios forem implementados.

## 5. CODEOWNERS e responsabilidades

Quando os responsáveis forem confirmados, criar CODEOWNERS para solicitar revisão de áreas de risco.

Sugestão de divisão futura (nomes de usuário ainda não definidos):

| Área | Responsável a designar |
|---|---|
| Documentação e produto | Responsável do produto |
| UX e conteúdo clínico | Nutricionista responsável |
| Cálculos e catálogo alimentar | Nutricionista + responsável técnico |
| Autenticação, autorização e dados | Responsável técnico/segurança |
| Infraestrutura, Actions e secrets | Administrador técnico |
| Privacidade e regulação | Controlador/encarregado/assessoria competente |

Não preencher CODEOWNERS com nomes presumidos. Não adicionar pessoa como responsável técnico só porque revisou uma tela.

## 6. Acesso do programador amigo

Há duas formas de colaboração:

### Opção A — Colaborador com acesso Write
Adequada quando o amigo participará continuamente e precisa criar branches no repositório original.

- Pedir o username exato do GitHub.
- O titular do repositório envia o convite em Settings → Collaborators/Access → Add people (a nomenclatura pode variar na interface).
- Conceder somente a permissão necessária; para criar branches e PRs no repositório original, normalmente é necessária permissão de escrita.
- A pessoa aceita o convite.
- Mesmo com Write, continua proibido trabalhar diretamente em main.
- Rever permissões periodicamente e revogar quando a colaboração terminar.

Não convidar por nome parecido ou e-mail presumido.

### Opção B — Fork e Pull Request
Adequada para colaboração independente, pontual ou quando não se deseja conceder acesso de escrita ao repositório original.

- O amigo cria um fork do repositório público.
- Trabalha em branch própria no fork.
- Abre Pull Request apontando para garrinchaps/nutri-flow:main.
- O titular revisa e decide se integra.
- Não copiar dados privados, secrets ou arquivos locais não publicados para o fork.

Um fork tem configurações e permissões próprias. Um PR de fork não deve ser tratado como acesso à infraestrutura ou aos secrets do repositório original.

## 7. Fluxo normal de Pull Request

1. Abrir Issue ou vincular a uma existente.
2. Confirmar Definition of Ready e escopo.
3. Criar branch identificável a partir de main atualizada.
4. Fazer commits pequenos e com mensagens claras.
5. Atualizar testes e documentação.
6. Abrir PR como draft quando a proposta ainda estiver incompleta.
7. Declarar arquivos alterados, decisões, riscos, migrações, testes e limitações.
8. Executar CI e registrar resultados reais.
9. Solicitar revisores adequados ao risco.
10. Resolver comentários e atualizar aprovações quando necessário.
11. Confirmar critérios de aceite, rollback e segurança.
12. Fazer merge somente após revisão e checks aplicáveis.
13. Excluir branch temporária após integração, se não precisar mais dela.
14. Atualizar Issue, roadmap e ADR, quando aplicável.

## 8. Estratégia de merge

Escolher uma estratégia única e documentá-la. Para equipe pequena:
- squash merge pode manter main legível quando cada PR representa uma unidade de trabalho;
- merge commit pode ser preferível quando preservar a sequência de commits do PR for importante;
- rebase merge só deve ser adotado se a equipe compreender seus efeitos no histórico.

Não misturar estratégias sem motivo. Nunca reescrever histórico compartilhado após outros colaboradores basearem trabalho nele.

## 9. Secrets, permissões e Actions

- Aplicar princípio do menor privilégio a GITHUB_TOKEN e workflows.
- Usar permissões explícitas por workflow/job.
- Evitar pull_request_target para executar código não confiável de forks com secrets.
- Não disponibilizar secrets para builds de PR vindos de forks.
- Separar environments de staging e produção.
- Exigir aprovação humana para deploy de produção.
- Rotacionar imediatamente segredo exposto; apagar o segredo do arquivo não invalida uma credencial que já vazou.
- Nunca armazenar credenciais em arquivos .env versionados.
- Rever dependências e Actions de terceiros.
- Evitar bots com permissão de escrita ampla.
- Bots podem sinalizar falhas, abrir issues e propor PRs, mas não publicar mudança clínica nem aprovar o próprio PR.

## 10. Releases e produção

Antes de uma release:
- versão e changelog identificados;
- PRs e Issues incluídos listados;
- CI aplicável aprovado;
- migrações testadas em staging;
- backup e restauração verificados;
- plano de rollback disponível;
- secrets e permissões revistos;
- observabilidade e alertas ativos;
- riscos conhecidos e limitações comunicados;
- validação clínica e de privacidade quando houver impacto;
- processo de suporte e resposta a incidentes conhecido.

Para piloto com pacientes, consultar também os gates dos docs/25, 47, 49 e 50. Nenhuma release de software autoriza automaticamente uso de dados reais.

## 11. Checklist de configuração manual

- [ ] Confirmar branch padrão main.
- [ ] Verificar estado atual de branch protection/rulesets.
- [ ] Criar proteção para main.
- [ ] Exigir PR para merge.
- [ ] Definir política de aprovação independente.
- [ ] Bloquear force push e exclusão.
- [ ] Definir política de bypass restrita.
- [ ] Verificar workflows existentes.
- [ ] Criar e executar CI mínimo.
- [ ] Selecionar status checks somente depois da primeira execução válida.
- [ ] Definir CODEOWNERS quando os usuários responsáveis forem conhecidos.
- [ ] Revisar permissões de Actions e secrets.
- [ ] Decidir se o amigo será convidado como Write collaborator ou usará fork.
- [ ] Revisar a licença antes de aceitar contribuições externas com expectativa de reutilização.
- [ ] Registrar evidência das configurações e data da verificação.

Cada item deve ter estado: CONFIGURADO, NÃO CONFIGURADO, NÃO VERIFICADO, BLOQUEADO ou NÃO APLICÁVEL. Não marcar CONFIGURADO com base em intenção.

## 12. Responsabilidades e autoridade

- O titular do repositório controla permissões e merge.
- O nutricionista responsável aprova conteúdo e mudanças clínicas.
- O responsável técnico avalia qualidade de implementação, arquitetura e segurança.
- Revisores independentes podem recomendar e contestar, mas não substituem os aprovadores.
- Claude e outros agentes não recebem bypass nem autoridade automática.

Quando uma pessoa acumular mais de um papel, registrar o conflito de funções e obter revisão independente nos casos de maior risco.

## 13. Referências oficiais do GitHub

Consultar as páginas atuais antes de mudar configurações, pois a interface e os recursos podem variar:

- Proteção de branches: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- Gerenciar regra de proteção: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
- Regras disponíveis em rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- Convidar colaboradores em repositório pessoal: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository
- Criar PR a partir de fork: https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork

## 14. Relação com outros documentos

Complementa README.md, GOVERNANCE.md, SECURITY.md, CONTRIBUTING.md, DEVELOPMENT.md, AGENTS.md, docs/25, docs/32, docs/37, docs/44, docs/53 e docs/54.

**Regra final:** branch protection, CI e revisão devem reduzir o risco de erro humano, não criar uma falsa impressão de segurança. Configuração não verificada é configuração desconhecida.
