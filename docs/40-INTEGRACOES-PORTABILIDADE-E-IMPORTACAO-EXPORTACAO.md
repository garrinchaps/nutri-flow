# 40 — Integrações, portabilidade e importação/exportação

## 1. Objetivo

Permitir que o consultório traga e leve seus dados sem ficar preso ao NutriFlow, integrando serviços externos somente quando houver valor e segurança.

## 2. Princípios

- API/documentação oficial antes de integrar;
- consentimento/permissões adequados;
- mínimo escopo;
- token revogável;
- estado de sync transparente;
- idempotência;
- mapeamento de dados;
- logs sem conteúdo clínico;
- exportação em formato aberto;
- plano de saída de cada fornecedor.

## 3. Importação inicial de pacientes

Suportar CSV/XLSX somente após:
- layout documentado;
- pré-visualização;
- mapeamento de colunas;
- validação de e-mail/ID duplicado;
- detecção de dado sensível;
- relatório de linhas rejeitadas;
- consentimento/autorização e finalidade;
- confirmação humana antes de gravar.

Não fazer importação automática de um software concorrente sem exportação autorizada e revisão de termos.

## 4. Importação de alimentos

Pipeline descrito em docs/06. Fontes precisam de licença e versão. O catálogo nunca é sobrescrito diretamente por upload livre.

## 5. Exportação de dados do consultório

Formatos candidatos:
- CSV com dicionário de campos;
- JSON versionado;
- PDF de documentos;
- ZIP de anexos e manifesto/checksum quando autorizado.

Exportação deve permitir selecionar escopo e período, autenticar, auditar, expirar link e evitar exportação acidental de pacientes não incluídos.

## 6. Calendário

Integração futura com Google Calendar/Outlook:
- eventos de consulta;
- timezone;
- conflito e duplicidade;
- atualização/revogação de OAuth;
- tokens no servidor;
- sincronização controlada;
- opção iCalendar.

Não expor dados clínicos no título/descrição de eventos externos.

## 7. Mensageria

E-mail transacional é requisito de entrega e acesso. WhatsApp/SMS são opcionais até análise de contrato, templates, consentimento, subprocessadores, segurança e custo. Mensagem no app continua fonte principal de contexto.

## 8. Saúde digital e wearables

Integrações Apple Health, Health Connect ou dispositivos de medição são futuras e opt-in:
- mapear dados e unidade;
- identificar origem do usuário/dispositivo;
- confirmar consentimento e finalidade;
- permitir desligar;
- lidar com dados ausentes e sincronização;
- não usar dados brutos para decisão clínica automática.

## 9. Interoperabilidade clínica

Padrões como HL7 FHIR podem ser avaliados quando houver integração real com clínica/laboratório/prontuário. Não adotar FHIR inteiro por moda; começar com modelo interno bem documentado e mapeamento explícito.

## 10. Integrações comerciais e cobrança (futuro)

Provedores de pagamento e assinatura só depois de definir modelo de negócio, impostos, cancelamento, reembolso, emissão fiscal, proteção de dados e suporte. Não misturar pagamento com conteúdo clínico.

## 11. Critérios de aceite

Integração pode ser desativada sem perder dados do NutriFlow; exportação é completa para o escopo autorizado; importação tem preview e relatório; tokens são revogáveis; eventos externos não expõem dado clínico.
