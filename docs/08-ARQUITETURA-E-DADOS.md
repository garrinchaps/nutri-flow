# 08 — Arquitetura e modelo de dados

## Direção

Começar com monólito modular, não microserviços prematuros. O cenário inicial é um consultório: simplicidade operacional, segurança, exportabilidade e custo previsível importam mais que distribuição sofisticada.

## Stack candidata

- Next.js + TypeScript para painel e PWA.
- PostgreSQL como fonte transacional.
- Supabase Auth, Postgres e Storage como opção gerenciada.
- Python para ingestão/validação e análises offline.
- GitHub Actions para CI.
- Sentry para erros/tracing com sanitização.
- Playwright para E2E, Vitest para lógica.
- Figma para protótipo antes de código.

Validar versões, contratos, região, backup/restore, segurança e custo antes de escolher.

## Módulos de domínio

identity_access, practitioner, patient, intake, assessment, food_catalog, diet_plan, recipe, substitution, recommendation, patient_request, communication, document_storage, audit, notification e import_pipeline.

Cada módulo deve ter interface clara e não realizar acesso cruzado sem controle.

## Entidades candidatas

users; practitioner_profiles; patient_profiles; practitioner_patient_links; invitations; consent_records; intake_templates; intake_submissions; clinical_observations; assessment_sessions; measurements; exam_documents; food_sources; food_source_versions; foods; food_nutrients; food_portions; food_synonyms; food_quality_reviews; food_import_runs; diet_plans; diet_plan_versions; diet_days; meals; meal_items; meal_instructions; recipes; recipe_ingredients; substitution_groups; substitution_options; substitution_rules; patient_requests; request_events; messages; attachments; notification_preferences; audit_events; export_jobs.

O modelo lógico final será desenhado e revisado antes de migrations.

## Regras de modelagem

- IDs aleatórios não substituem autorização.
- Registro de paciente guarda escopo/propriedade verificável.
- Data/hora em UTC e apresentação no fuso adequado.
- Quantidades nutricionais usam decimal apropriado, não float binário.
- Valores têm unidade.
- Dados brutos de fonte não são sobrescritos.
- Plano publicado referencia versão do alimento e do algoritmo usada à época.
- Exclusão/arquivamento respeita retenção e finalidade.
- Mudança sensível gera evento de auditoria com contexto mínimo.

## Supabase e RLS

Se adotado:
- RLS em todas as tabelas expostas;
- políticas baseadas em usuário autenticado, vínculo ativo e papel;
- testes de SELECT, INSERT, UPDATE e DELETE;
- políticas UPDATE com condição de leitura e verificação do novo valor;
- não confiar em metadata editável pelo usuário para privilégios;
- service role somente no servidor;
- views avaliadas quanto a bypass de RLS; preferir security invoker quando aplicável;
- políticas próprias para Storage;
- grants mínimos.

RLS é defesa em profundidade. Autorização da aplicação deve validar operação, vínculo e estado.

## Processos assíncronos

Jobs para importação, exportação, notificação, PDF e relatórios. Cada job precisa de estado, retry limitado, idempotência, log sanitizado, timeout e tratamento de falha. Importação pesada não pode ocorrer durante montagem de dieta.

## Cache

Cache de catálogo licenciado com versão. Nunca compartilhar cache de paciente entre usuários. Invalidar ao atualizar plano. Conteúdo sensível não pode escapar da autorização.

## Integrações

Adaptadores por provedor; validação de webhook; idempotência; timeout/backoff; monitoramento; credenciais secretas; fallback seguro sem duplicar/perder dados.

## Ambientes

- local: dados sintéticos;
- CI: ambiente efêmero;
- staging: somente dados sintéticos;
- produção: dados reais e acesso restrito.

Não copiar banco de produção para desenvolvimento.

## Backups

Backup automático, retenção documentada, cópia protegida, teste de restauração recorrente, RPO/RTO aprovados, runbook e consistência de banco/anexos verificada.

## Desempenho

Medir LCP/INP/CLS e p50/p95/p99 por operação. Paginar listas, evitar N+1 e não carregar histórico completo desnecessariamente. Proposta inicial: LCP p75 < 2,5 s em rede representativa; metas finais dependem de teste de campo.

## Decisões abertas

PWA ou nativo futuro; Supabase ou Postgres gerenciado próprio; e-mail transacional; notificações; região/contrato; custo mensal; necessidade multi-profissional.
