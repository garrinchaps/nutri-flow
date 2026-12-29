# 16 — Modelo de domínio e invariantes de dados

Este é um mapa conceitual, não um schema SQL definitivo. Tipos, chaves, cardinalidade e normalização serão definidos em ADR/modelagem antes da implementação.

## 1. Identidade e vínculo

### User
Identidade autenticada: id, e-mail verificado, status, data de criação, última autenticação.

### PractitionerProfile
user_id, nome profissional, registro profissional quando aplicável, dados de contato, fuso, preferências e status.

### PatientProfile
user_id opcional até ativação, nome de exibição, identificador interno, contato mínimo, status e campos demográficos necessários à finalidade.

### PractitionerPatientLink
practitioner_id, patient_id, estado, data de início/fim, origem e autor da criação.

Invariante: paciente só vê o próprio perfil. Profissional só vê paciente com vínculo ativo ou acesso histórico permitido por política.

## 2. Anamnese e avaliação

### IntakeTemplate
proprietário, versão, seções, campos, obrigatoriedade e status.

### IntakeSubmission
paciente, template/versão, autor, respostas, data e estado de revisão.

### ClinicalObservation
paciente, texto, categoria, autor, data, origem, estado de confirmação.

### AssessmentSession
paciente, data, método, profissional, observações e status.

### Measurement
sessão, tipo, valor decimal, unidade, lado/local se aplicável, método e observação.

Invariante: medida sem unidade/método/data não é publicada como dado de avaliação completo.

## 3. Catálogo alimentar

### FoodSource
nome, organização, URL, licença, condições, atribuição, escopo permitido e estado de aprovação.

### FoodSourceVersion
fonte, versão, data de publicação, captura, checksum, observações e método de ingestão.

### Food
identificador canônico, nome, categoria, genérico/marca, preparo, estado, parte comestível, status.

### FoodNutrient
food_id, nutriente, valor decimal ou null, unidade, base, fonte, versão, método e qualidade.

### FoodPortion
alimento, medida, quantidade, unidade, equivalente em massa/volume, referência e confiabilidade.

### FoodSynonym
alimento, termo, idioma/região e origem.

### FoodQualityReview
alimento ou nutriente, motivo, evidência, revisor, resultado, data.

Invariantes:
- nutriente guarda unidade e proveniência;
- null significa ausência, não zero;
- nenhum registro publicado sem fonte/licença/status;
- duplicatas são resolvidas por revisão;
- versão antiga não é sobrescrita.

## 4. Plano alimentar

### DietPlan
paciente, profissional, título, estado, objetivo informado, datas, versão atual e metadados.

### DietPlanVersion
plano, número sequencial, autor, aprovador, status, criado_em, publicado_em, motivo e snapshot das referências usadas.

### DietDay
versão, data/ordem e nota.

### Meal
dia, nome, horário, ordem e instrução.

### MealItem
ref alimento/receita, quantidade, unidade, conversão, ordem, observação e estado.

Invariantes:
- somente plano rascunho pode ser editado;
- publicação cria versão imutável;
- plano publicado aponta para dados alimentares versionados;
- todas as escritas conferem paciente e profissional;
- total nutricional é reproduzível a partir do snapshot e regra de cálculo.

## 5. Receitas e ingredientes

Recipe: título, instruções, rendimento, porções, autor, versão e estado.
RecipeIngredient: receita, alimento, quantidade, unidade, perda/rendimento e origem.
RecipeNutrientSnapshot: resultado calculado, versão da regra e proveniência.

Invariante: alteração de ingrediente após publicação cria versão nova da receita e não muda retroativamente uma dieta publicada.

## 6. Substituição

SubstitutionGroup: nome, contexto, proprietário, versão e estado.
SubstitutionOption: alimento, quantidade, unidade, equivalência e ordem.
SubstitutionRule: condições, tolerância, dimensões comparadas, restrições e nível de aprovação.

Invariante: opção automática só fica visível se estiver aprovada, ativa e elegível para o plano/paciente.

## 7. Solicitação

PatientRequest: paciente, profissional, plano/versão, refeição/item, tipo, mensagem, estado e timestamps.
RequestEvent: evento, autor, estado anterior/novo, justificativa e data.

Invariante: solicitação não altera DietPlanVersion publicada; aprovação gera operação explícita e nova versão se houver mudança.

## 8. Mensagens e anexos

Message: remetente, destinatário, vínculo, corpo, timestamps, estado e referência de contexto.
Attachment: caminho privado, tipo, tamanho, checksum, status de verificação e política de retenção.

Invariante: autorização do anexo é verificada em cada acesso, não somente no envio.

## 9. Auditoria

AuditEvent: ator, ação, recurso, paciente/tenant, timestamp, resultado, motivo e metadados mínimos.

Não registrar conteúdo clínico integral sem necessidade. AuditEvent deve ser append-only para usuários comuns e protegido contra manipulação.

## 10. Notificações

NotificationPreference: canal, tipo, opt-in/opt-out e horário.
NotificationJob: evento de origem, destino, estado, tentativas, erro técnico sanitizado e idempotency key.

Invariante: conteúdo sensível não aparece em push/email padrão. Mensagem aponta o paciente a entrar com segurança.

## 11. Exportação

ExportJob: solicitante, escopo, finalidade, estado, destino privado, expiração e auditoria.

Invariante: exportação exige autorização, reautenticação e expiração automática.

## 12. Concorrência e integridade

- versionamento otimista para edição;
- transação para publicar;
- constraints de integridade;
- idempotência em jobs/webhooks;
- timestamps com timezone;
- valores de nutrientes e porções em decimal;
- migração com plano de rollback;
- integridade de anexos e banco incluída em testes de restauração.

## 13. Princípio de minimização

Não coletar CPF, endereço, telefone alternativo ou dados demográficos se a finalidade não exigir. Campos específicos serão decididos com o nutricionista e revisão de privacidade.
