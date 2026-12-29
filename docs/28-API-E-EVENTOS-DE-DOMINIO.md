# 28 — API, operações e eventos de domínio

## Objetivo

Definir contratos de aplicação antes de criar endpoints. A API deve ser previsível, idempotente onde necessário, autorizada no servidor e consistente com os estados do domínio.

Este é um mapa lógico; rotas, payloads, validação e nomes serão refinados conforme stack aprovada.

## 1. Padrões gerais

- prefixo e versão de API definidos;
- autenticação por sessão/token seguro;
- autorização server-side por recurso;
- schema de request/response validado;
- erros estruturados, sem revelar dados de outro paciente;
- paginação e filtros;
- limite/rate limit;
- idempotency key em operações críticas;
- request ID para rastreio;
- logs sanitizados;
- timestamps em UTC;
- unidades e decimais explícitos;
- nenhuma mutação clínica por GET.

## 2. Identidade e vínculo

Operações:
- iniciar sessão;
- encerrar sessão;
- listar sessões próprias;
- convidar paciente;
- aceitar/expirar convite;
- revogar vínculo;
- recuperar acesso;
- atualizar contato mediante verificação.

Cada operação verifica ator e vínculo. E-mail nunca é utilizado como autorização única.

## 3. Pacientes

- listar pacientes vinculados com filtros;
- obter resumo de paciente;
- atualizar campos autorizados;
- registrar observação;
- arquivar/desarquivar dentro da política;
- obter timeline;
- exportar dados via job.

Paciente só lê seu próprio perfil e campos permitidos. O profissional só vê pacientes vinculados.

## 4. Anamnese e avaliação

- listar templates autorizados;
- preencher/submeter;
- salvar rascunho;
- confirmar informação;
- marcar informação desatualizada;
- criar avaliação;
- adicionar medida;
- consultar evolução;
- anexar exame;
- revisar documento.

Toda alteração registra origem e autor.

## 5. Alimentos

- buscar;
- obter detalhe;
- listar por categoria;
- pesquisar sinônimos;
- criar cadastro privado;
- reportar erro;
- consultar versões;
- listar fontes;
- solicitar revisão;
- aprovar/rejeitar publicação.

Alteração do catálogo global não altera snapshots de dietas existentes.

## 6. Planos e montagem

- criar plano;
- obter rascunho;
- atualizar metadados;
- adicionar/remover dia;
- adicionar/remover refeição;
- adicionar/editar/remover item;
- duplicar dia/refeição;
- aplicar template;
- calcular resumo;
- validar;
- solicitar revisão;
- aprovar;
- publicar;
- listar versões;
- comparar versões;
- arquivar/encerrar.

A publicação deve ser transacional. Um plano não pode passar para publicado se validações obrigatórias ou autorização falharem.

## 7. Receitas

- buscar;
- obter detalhe;
- criar/duplicar;
- editar versão;
- calcular composição;
- adicionar a refeição;
- gerar lista de compras;
- exportar receita.

Mudança de ingredientes em receita publicada cria versão nova.

## 8. Substituições

- consultar alternativas elegíveis;
- selecionar alternativa liberada;
- criar solicitação;
- listar solicitações;
- abrir contexto;
- pedir informações;
- aprovar;
- aprovar com alteração;
- recusar;
- encerrar;
- publicar nova versão do plano quando necessário.

A operação “selecionar alternativa liberada” deve revalidar elegibilidade no servidor. Nunca confiar que o cliente enviou opção permitida.

## 9. Comunicação

- enviar mensagem;
- listar thread;
- marcar leitura conforme política;
- anexar documento;
- enviar notificação;
- consultar estado do job;
- editar preferências de notificação.

Notificação externa contém conteúdo mínimo.

## 10. Exportação e entrega

- criar PDF por versão aprovada;
- consultar status de exportação;
- obter link temporário;
- publicar no app;
- solicitar envio de e-mail;
- cancelar job quando permitido;
- listar entregas;
- reenviar explicitamente.

Cada exportação amarra patient_id, plan_version_id, template_version e requester_id. Conferir autorização antes de criar, armazenar e baixar.

## 11. Eventos de domínio

Eventos candidatos:
- patient.invited;
- patient.activated;
- patient.linked;
- intake.submitted;
- assessment.created;
- food.quality_flagged;
- food.version_published;
- diet.draft_saved;
- diet.review_requested;
- diet.approved;
- diet.published;
- diet.superseded;
- substitution.requested;
- substitution.info_requested;
- substitution.approved;
- substitution.rejected;
- recipe.version_created;
- export.requested;
- export.completed;
- email.requested;
- email.delivered;
- email.bounced;
- notification.failed;
- access.revoked.

Evento deve conter identificador, timestamp, ator, recurso, escopo e metadados mínimos. Não incluir payload clínico integral.

## 12. Consistência e idempotência

- publicação de dieta: transação e chave idempotente;
- criação de exportação: não duplicar por duplo clique;
- envio de e-mail: estado do provedor e tentativa;
- webhook: validar assinatura e rejeitar replay;
- importação: checksum e source version;
- atualização concorrente: versionamento otimista;
- retry apenas para falhas transitórias.

## 13. Contrato de erro

Categorias:
- VALIDATION_ERROR;
- UNAUTHENTICATED;
- FORBIDDEN;
- NOT_FOUND;
- CONFLICT;
- RATE_LIMITED;
- DEPENDENCY_UNAVAILABLE;
- INTEGRITY_ERROR;
- INTERNAL_ERROR.

Mensagens públicas não revelam existência de paciente/registro privado. Logs técnicos incluem request ID e contexto sanitizado.

## 14. Critérios de aceite

Todas as rotas têm autorização explícita, schemas, testes positivos/negativos, erros padronizados, logs sem PII e documentação. A API impede alteração silenciosa de versão publicada.
