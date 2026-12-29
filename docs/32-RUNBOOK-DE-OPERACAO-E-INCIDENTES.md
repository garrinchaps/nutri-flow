# 32 — Runbook de operação e incidentes

## 1. Objetivo

Operar uma plataforma que contém dados sensíveis requer procedimentos simples e testados. Este runbook será completado com os fornecedores e responsáveis definidos.

## 2. Rotina diária

- verificar status geral de serviços;
- conferir fila de jobs com falha;
- revisar idade e status de backup;
- verificar alertas de segurança críticos;
- acompanhar falhas de e-mail/notificação;
- verificar custo e uso de recursos;
- revisar erros sem conteúdo clínico.

## 3. Falha de serviço

1. identificar serviço afetado;
2. verificar impacto e pacientes;
3. comunicar indisponibilidade em linguagem clara;
4. preservar acesso somente leitura quando seguro;
5. não permitir publicação sem integridade;
6. restaurar serviço;
7. validar dados;
8. registrar incidente e pós-mortem.

## 4. Suspeita de acesso cruzado

- SEV-0;
- interromper operação afetada;
- revogar sessões/tokens conforme orientação;
- preservar logs;
- identificar escopo;
- envolver responsável de segurança e controlador;
- avaliar comunicação conforme LGPD/ANPD;
- não apagar evidências;
- bloquear release até correção e reteste.

## 5. Cálculo incorreto

- desativar cálculo afetado ou sinalizar;
- impedir publicação de novos planos com cálculo comprometido;
- identificar versões impactadas;
- avisar nutricionista responsável;
- corrigir e rodar golden cases;
- revisar necessidade de notificar pacientes;
- criar nova versão/correção sem sobrescrever histórico.

## 6. Falha na base

- interromper publicação da versão da fonte;
- reverter catálogo ativo à versão anterior;
- preservar bruto e logs;
- comparar diffs;
- corrigir pipeline;
- obter aprovação antes de republicar.

## 7. E-mail/PDF

- marcar status falho, não entregue;
- impedir retry infinito;
- verificar destinatário;
- cancelar link se exposto;
- gerar novo link temporário após autenticação;
- manter histórico de entrega.

## 8. Backup e restauração

- backup não é considerado válido apenas por estar listado;
- confirmar integridade;
- restaurar em ambiente isolado;
- verificar banco e anexos;
- medir RPO/RTO;
- documentar versão e evidência;
- nunca restaurar sobre produção sem plano aprovado.

## 9. Comunicação de incidente

A decisão de comunicar ANPD/titulares cabe ao controlador com apoio jurídico e de segurança. Verificar regra vigente no evento. A Resolução CD/ANPD nº 15/2024 prevê regras de comunicação e registro de incidentes; não embutir prazo fixo sem revisar aplicabilidade e atualizações.

## 10. Pós-incidente

Registrar causa, impacto, tempo, ações, evidência, falha de detecção, correção estrutural e responsável. Aprendizados viram Issues com critérios.
