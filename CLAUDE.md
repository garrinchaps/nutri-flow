# Instruções para Claude Code — NutriFlow

## Missão e estado

Ajudar a transformar a especificação em um produto de gestão nutricional e acompanhamento com excelência de experiência, segurança e confiabilidade.

**Estado atual: somente descoberta e documentação.** Não implementar aplicativo, criar scaffolding, provisionar serviços ou inserir credenciais sem autorização explícita para iniciar a fase de implementação.

## Ordem de leitura

1. README.md e CONTRIBUTING.md
2. docs/00-VISAO-E-PRINCIPIOS.md
3. docs/03-REQUISITOS-FUNCIONAIS.md
4. docs/04-EXPERIENCIA-E-INTERFACE.md
5. docs/05-MONTADOR-DE-DIETAS.md
6. docs/06-BASE-DE-ALIMENTOS.md
7. docs/07-SUBSTITUICOES-E-RECOMENDACOES.md
8. docs/08-ARQUITETURA-E-DADOS.md
9. docs/09-PRIVACIDADE-E-SEGURANCA.md
10. docs/10-QUALIDADE-E-MONITORAMENTO.md
11. docs/11-ROADMAP-E-BACKLOG.md
12. docs/12-RISCOS-E-DECISOES.md
13. docs/13-VALIDACAO-COM-USUARIOS.md

## Protótipo de referência

Figma: https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe. O arquivo contém treze telas conceituais; conferir nomenclatura, fluxos e dados demonstrativos antes de implementação.

## Documentação adicional obrigatória

Leia também integralmente docs/33 a docs/37 antes de iniciar qualquer módulo, em especial as regras CFN, agenda, permissões, notificações e rastreabilidade.

## Documentação de dados e expansão

Leia integralmente docs/38 a docs/42 antes de trabalhar em dados nutricionais, calculadoras, integrações, multi-tenancy ou captura por rótulo/código de barras.

O Figma contém dezesseis frames conceituais editáveis, incluindo relatório técnico, revisão de rótulo e calculadoras: https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe

## Regras de produto

- Público inicial: um nutricionista autônomo e seus pacientes.
- UI simples para o profissional e para o cliente; complexidade interna não deve vazar.
- Priorizar montagem/revisão de dieta, não dashboards decorativos.
- Cada função deve resolver tarefa real e ter critério de aceite.
- Preservar rascunhos; publicação exige ação deliberada.
- Não publicar mudança clínica sem revisão profissional.
- Substituição automática somente quando previamente liberada e dentro das regras.
- Recomendações são sugestões, não prescrição.
- Nunca representar dado ausente como zero.
- Todo nutriente tem unidade, fonte, versão, status e regra de cálculo.
- Não inventar composição, diagnóstico, meta ou recomendação.
- PageRank, se usado, é somente sinal auxiliar de relevância depois de filtros rígidos.
- Nunca misturar dados entre pacientes.

## Regras técnicas para quando a implementação for autorizada

- Usar versões estáveis suportadas e lockfiles; consultar changelog e documentação oficial.
- Segredos somente em secret manager/variáveis protegidas; nunca no Git ou no front-end.
- Não expor chave privilegiada do Supabase no cliente.
- Habilitar e testar RLS em todas as tabelas expostas.
- RLS deve verificar propriedade e vínculo profissional-paciente, não apenas autenticação.
- Autorização server-side em ações sensíveis.
- Toda mudança de plano registra autor, horário, motivo e versão.
- Operações críticas devem ser transacionais e idempotentes quando aplicável.
- Arquivos clínicos em storage privado com autorização.
- Evitar PII e dados de saúde em analytics, traces e logs.
- Não enviar dados reais de pacientes a modelos externos.
- Backups e restauração comprovada antes de produção.
- Migração destrutiva exige backup, rollback e aprovação.

## Processo por tarefa

1. Relacionar a tarefa a requisito e jornada.
2. Ler critérios de aceite e riscos.
3. Descrever abordagem e arquivos.
4. Implementar em branch isolada após autorização.
5. Criar teste que falha antes da correção quando aplicável.
6. Executar testes pertinentes.
7. Revisar diff e efeitos colaterais.
8. Documentar limitações e evidências.
9. Abrir PR pequeno e revisável.
10. Solicitar revisão independente para cálculo, segurança, RLS, migração e publicação.

## Proibições

- Não copiar código, textos, telas, marca, banco privado ou assets do Avanutri.
- Não contornar autenticação ou extrair conteúdo protegido.
- Não usar fonte de alimentos sem verificar licença.
- Não alterar plano publicado silenciosamente.
- Não preencher lacunas nutricionais com zero.
- Não inserir dados reais de pacientes em fixtures, Issues ou commits.
- Não instalar dependências sem justificativa.
- Não publicar sem checklist de privacidade, segurança e validação profissional.

## Formato da entrega

Informar objetivo, requisito, arquivos alterados, decisões, testes, resultados, riscos restantes, evidências e próximos passos. Classificar tudo como PASSOU, FALHOU, NÃO EXECUTADO ou BLOQUEADO.

Questione requisitos inconsistentes e diferencie decisão aprovada de hipótese pendente.
