# 41 — Evolução SaaS: multi-profissional, organizações e planos

## 1. Escopo futuro

A primeira implantação é para um nutricionista e seus pacientes. A arquitetura deve evitar decisões que impeçam expansão, mas o MVP não deve implementar billing, multi-clínica ou permissões complexas sem demanda.

## 2. Conceitos futuros

- Organization/Practice;
- Practitioner;
- Staff member;
- Patient;
- Membership;
- Role;
- Subscription;
- Entitlement;
- Storage quota;
- Audit scope.

Paciente pode ter vínculo com consultório/profissional conforme regra definida; não assumir que uma conta de paciente pode ser compartilhada entre clínicas sem controle.

## 3. Isolamento multi-tenant

- tenant_id/organization_id onde aplicável;
- autorização server-side;
- RLS por tenant e vínculo;
- não compartilhar cache;
- arquivos com caminho e política do tenant;
- exports filtrados por tenant;
- chaves de idempotência escopadas;
- auditoria;
- migração testada;
- backup/restore por escopo quando possível.

Não confiar somente em tenant_id enviado pelo navegador.

## 4. Papéis organizacionais

- owner;
- admin;
- nutricionista;
- assistente;
- financeiro;
- suporte limitado;
- auditor/revisor.

Cada papel tem permissões configuradas e minimizadas. Assistente não vê dados clínicos por padrão.

## 5. Planos comerciais futuros

Possibilidades:
- individual;
- equipe;
- consultório;
- organização multiunidade.

Métricas para preço:
- profissionais ativos;
- pacientes ativos;
- armazenamento;
- volume de e-mails/PDF;
- histórico e anexos;
- suporte.
Não precificar antes de conhecer custo real e disposição a pagar.

## 6. Entitlements e limites

- recursos habilitados;
- número de profissionais;
- pacientes ativos;
- storage;
- retenção;
- exportação;
- suporte.

Limites não devem bloquear acesso do paciente a um plano já publicado por falha de cobrança sem política clara e aviso.

## 7. Migração e saída

Permitir exportação segura, mudança de organização, revogação de acesso e transição sem perda silenciosa. Histórico de autor/aprovador é preservado.

## 8. Critérios de aceite do futuro

Testes cross-tenant, contrato, billing, cancelamento, exportação, restauração e portabilidade. Nenhum recurso comercial deve comprometer a segurança clínica.
