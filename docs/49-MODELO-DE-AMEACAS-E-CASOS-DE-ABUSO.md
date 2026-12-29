# 49 — Modelo de ameaças e casos de abuso

**Status:** baseline de análise para revisão técnica; não é auditoria de segurança nem prova de conformidade.
**Objetivo:** transformar os requisitos de segurança dos docs/09 e 35 em cenários verificáveis de ataque, abuso, falha e teste.

## 1. Escopo protegido

Ativos prioritários:
- dados de identificação e contato;
- anamnese, medidas, exames e demais dados de saúde;
- planos alimentares, receitas e substituições;
- credenciais, sessões, tokens e convites;
- arquivos, PDFs, fotos e anexos;
- versões da base alimentar e resultados calculados;
- logs de auditoria e evidências de aprovação;
- backups, chaves, variáveis e infraestrutura.

Ameaças devem ser avaliadas tanto no navegador quanto na API, banco, storage, e-mail, ferramentas de suporte, analytics, pipeline de CI/CD e backups.

## 2. Atores e níveis de confiança

Atores legítimos:
- nutricionista titular;
- paciente vinculado;
- futuro assistente com permissão limitada;
- administrador técnico sem acesso clínico padrão;
- fornecedor de hospedagem, e-mail, armazenamento e monitoramento.

Atores adversariais ou situações de abuso:
- usuário externo sem sessão;
- paciente autenticado tentando acessar outro paciente;
- paciente tentando executar ação reservada ao profissional;
- conta profissional comprometida;
- colaborador interno curioso ou mal-intencionado;
- fornecedor comprometido ou configuração incorreta;
- agente automatizado que envia payloads inesperados;
- fonte externa maliciosa ou com dados incorretos;
- pessoa com acesso físico a dispositivo desbloqueado.

Nunca assumir que estar logado equivale a estar autorizado para qualquer paciente, arquivo ou operação.

## 3. Fronteiras de confiança

1. Navegador/dispositivo ↔ aplicação/API.
2. Aplicação/API ↔ banco de dados.
3. Aplicação/API ↔ storage de arquivos.
4. Aplicação ↔ serviços de e-mail/notificação.
5. Aplicação ↔ ferramentas de analytics/monitoramento.
6. Pipeline de dados externos ↔ staging de alimentos.
7. Staging alimentar ↔ catálogo publicado.
8. CI/CD ↔ repositório, secrets e infraestrutura.
9. Backup ↔ ambiente de restauração.
10. Conteúdo fornecido por usuário ↔ qualquer recurso automatizado futuro de IA.

Cada fronteira deve documentar autenticação, autorização, criptografia, validação, logging e comportamento em falha.

## 4. Casos de ameaça prioritários

| ID | Cenário de abuso/falha | Impacto | Controles requeridos | Teste/evidência |
|---|---|---|---|---|
| TH-01 | Paciente troca ID na URL/API e acessa outro paciente | Exposição de dados sensíveis | Autorização server-side por vínculo em cada operação; escopo no banco | Testes horizontais com dois pacientes e IDs válidos |
| TH-02 | Paciente chama endpoint de publicar/editar plano | Alteração clínica não autorizada | Papel e permissão no servidor; domínio rejeita ator indevido | Teste negativo em UI, API e chamada direta |
| TH-03 | Token/link de compartilhamento é copiado ou vazado | Acesso não autorizado ao plano | Token aleatório, escopo mínimo, expiração, revogação, rate limit e não indexação | Token expirado, revogado, alterado e tentativa de enumeração |
| TH-04 | Convite é aceito por conta errada ou reutilizado | Vínculo indevido | Convite de uso único, destinatário/identidade vinculados, expiração e revogação | Reuso, encaminhamento, troca de e-mail e concorrência |
| TH-05 | Sessão roubada em dispositivo compartilhado | Acesso a prontuário/plano | Cookies seguros, expiração, revogação, MFA profissional e reautenticação crítica | Logout, troca de senha, sessão revogada e dispositivo perdido |
| TH-06 | Recuperação de conta permite enumeração ou takeover | Tomada de conta | Respostas neutras, tokens curtos, limitação de tentativas e proteção de e-mail | Tentativas repetidas, usuário existente/inexistente e replay |
| TH-07 | PDF/arquivo acessado por URL pública ou previsível | Exposição de documento | Storage privado, autorização antes do download, URL curta/escopada | Acesso anônimo, URL antiga, URL alterada e cache |
| TH-08 | Upload de arquivo malicioso ou excessivo | Execução, abuso de storage ou exposição | Limite, MIME real, extensão, antivírus/quarentena quando viável, nomes aleatórios | Arquivos grandes, MIME falso, conteúdo ativo e malware de teste seguro |
| TH-09 | Exportação em massa por sessão legítima | Exfiltração de carteira de pacientes | Permissão específica, limite, auditoria, reautenticação e alerta | Exportação sem permissão, escopo alterado e volume anômalo |
| TH-10 | Suporte/admin usa acesso técnico para ler dados clínicos | Violação interna | Sem acesso padrão, acesso excepcional justificado, temporário e auditado | Revisão de permissões e teste de acesso de suporte |
| TH-11 | Dados de paciente aparecem em logs, métricas ou alertas | Exposição a terceiros | Sanitização central, allowlist, redaction e testes automáticos | Canary sintético e busca em logs/traces/analytics |
| TH-12 | Notificação push/e-mail revela condição ou conteúdo do plano | Exposição em tela bloqueada/caixa postal | Mensagem neutra, conteúdo no portal autenticado | Inspeção de payloads, assunto, preview e logs do provedor |
| TH-13 | Alteração de tenant/profissional no payload | Acesso entre consultórios | Não confiar em IDs enviados pelo cliente; derivar escopo da sessão e vínculo | Fuzz de IDs de conta/tenant e testes de autorização |
| TH-14 | Injeção em busca, filtros, campos ou exportação | Acesso ou execução indevida | Validação, queries parametrizadas, encoding contextual, CSP e rate limit | Testes de injeção, XSS e manipulação de filtros |
| TH-15 | Fonte alimentar externa altera ou injeta dados | Valores ou conteúdo incorretos no catálogo | Staging isolado, validação de schema, checksum, revisão e publicação versionada | Payload inválido, duplicata, mudança abrupta e rollback |
| TH-16 | Falha em backup expõe dados ou restauração | Perda/exposição em incidente | Criptografia, segregação de chaves, acesso restrito e restore isolado | Evidência de restore, permissões e eliminação segura |
| TH-17 | Segredo entra em commit, log ou build público | Comprometimento do ambiente | Secret scanning, least privilege, rotação e bloqueio de deploy | Teste com segredo fictício e validação do pipeline |
| TH-18 | Dependência comprometida ou atualização insegura | Comprometimento da aplicação | Lockfile, revisão de atualização, SCA, SBOM e processo de patch | Relatório automatizado e evidência de correção |
| TH-19 | Conteúdo do paciente tenta manipular automação/IA futura | Vazamento, instrução incorreta ou ação não autorizada | IA desativada no MVP; conteúdo tratado como dado não confiável; ferramentas com allowlist | Teste de prompt injection em ambiente isolado antes de qualquer ativação |
| TH-20 | Abuso de volume torna o serviço indisponível ou gera custo | Indisponibilidade e custo inesperado | Rate limit, quotas, alertas de custo, filas e limites por conta | Teste de carga controlado e simulação de limite |

## 5. Controles arquiteturais obrigatórios

### Autorização
- A autorização deve ocorrer no servidor em todo endpoint, ação, download e exportação.
- O identificador do usuário autenticado deve ser a fonte de identidade.
- Vínculo profissional-paciente e papel devem ser verificados para cada recurso.
- IDs difíceis de adivinhar não substituem autorização.
- A UI esconder um botão não constitui controle de segurança.
- Operações críticas devem ser transacionais, auditadas e revalidadas.

### Banco e isolamento
- Se a tecnologia suportar RLS, aplicar políticas em todas as tabelas expostas ao cliente e provar por testes.
- Se outro modelo de acesso for escolhido, demonstrar controle equivalente e revisável.
- Testar leitura, escrita, update, delete, joins, views, RPCs e consultas indiretas.
- Não confiar em tenant_id, patient_id ou role fornecidos pelo cliente.

### Sessões e tokens
- Cookies com atributos de segurança apropriados.
- CSRF protegido quando aplicável.
- Rotação/revogação e prazo de vida documentados.
- Segredos de sessão não aparecem em logs ou analytics.
- Links compartilháveis têm escopo, expiração e mecanismo de revogação.

### Arquivos e mensagens
- Storage privado por padrão.
- Verificar autorização no momento do download.
- Mensagens no e-mail e push devem ser neutras.
- Evitar cache compartilhado de conteúdo privado.
- Reenvio de mensagem/PDF deve ser idempotente e auditável.

### Observabilidade
- Preferir allowlist de campos, não blacklist.
- Nunca incluir payload clínico em trace, erro, breadcrumb ou alerta.
- Usar identificadores técnicos pseudonimizados.
- Separar logs de auditoria de logs operacionais.
- Proteger logs de auditoria contra alteração pelo usuário comum.

## 6. Testes negativos obrigatórios antes de dados reais

Executar e guardar evidência para:
- dois pacientes e dois profissionais em contas separadas;
- tentativa de leitura e escrita cruzada por URL, API e exportação;
- tentativa de usar papel de paciente para executar função profissional;
- convite expirado, revogado, duplicado e reutilizado;
- sessão encerrada, roubada simuladamente e revogada;
- arquivo sem autenticação, com permissão errada e link expirado;
- token de compartilhamento inválido, expirado e revogado;
- payload com IDs de outra conta;
- consulta e exportação em massa;
- logs contendo valores-canário sintéticos;
- backup restaurado em ambiente isolado;
- indisponibilidade temporária de e-mail/storage/banco sem falso sucesso.

Registrar resultado PASSOU, FALHOU, NÃO EXECUTADO ou BLOQUEADO. Um teste não executado nunca equivale a aprovado.

## 7. Priorização de resposta

- **Crítico:** exposição cross-patient, publicação/alteração clínica indevida, vazamento de credenciais, perda irrecuperável ou acesso privilegiado não autorizado. Bloqueia piloto e produção.
- **Alto:** exportação indevida, falha de revogação, dados sensíveis em logs, token persistente ou vulnerabilidade de execução. Bloqueia o fluxo afetado.
- **Moderado:** abuso limitado, degradação não destrutiva ou ausência de controle compensatório. Exige mitigação e responsável antes de lançamento.
- **Baixo:** melhoria de endurecimento sem caminho plausível de impacto relevante. Registrar e priorizar.

A severidade final depende do ativo, probabilidade, exposição, facilidade de exploração e impacto; não deve ser atribuída somente por nome de vulnerabilidade.

## 8. Processo de revisão

Revisar o modelo:
- antes de selecionar arquitetura e fornecedor;
- antes de habilitar autenticação e compartilhamento;
- antes de carregar qualquer dado real;
- antes de piloto;
- após mudança de autorização, storage, integrações ou papéis;
- após incidente relevante;
- periodicamente, com responsável e data registrados.

## 9. Gate de segurança

O gate só passa quando:
- diagrama de fronteiras está atualizado;
- matriz de acesso está aprovada;
- ameaças críticas têm mitigação implementada;
- testes negativos são executados;
- logs e arquivos são inspecionados;
- backup/restore tem evidência;
- dependências e segredos são verificados;
- riscos residuais têm responsável e aprovação explícita.

## 10. Relação com outros documentos

Detalha docs/09, 10, 25, 31, 32, 35, 37, 43 e 44. Complementa a Issue #6. Não substitui pentest, revisão humana, avaliação jurídica ou controles do fornecedor.
