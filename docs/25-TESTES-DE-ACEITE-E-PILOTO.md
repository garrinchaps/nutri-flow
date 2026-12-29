# 25 — Testes de aceite e piloto

## 1. Gate de protótipo

- nutricionista faz uma dieta sintética do zero e a partir de modelo;
- pesquisa e inserção não exigem troca de tela;
- paciente entende quantidade e medida;
- troca liberada é distinguida de pedido;
- usuário identifica rascunho versus publicada;
- PDF e app apresentam mesma versão;
- fluxo de e-mail é compreendido e seguro.

## 2. Gate de fundação

- login, recuperação e MFA;
- RLS e autorização server-side;
- acesso negativo cruzado;
- storage privado;
- auditoria;
- secret scanning;
- backup/restauração;
- staging com dados sintéticos.

## 3. Gate de dados

- licença revisada;
- origem e versão presentes;
- unidades normalizadas;
- null não vira zero;
- duplicatas revisadas;
- medidas caseiras têm fator e fonte;
- amostra validada por nutricionista.

## 4. Gate de cálculo

- golden cases aprovados;
- conversões válidas;
- rendimento e parte comestível documentados;
- total parcial identificado;
- snapshot reproduzível;
- regressão automática.

## 5. Gate de fluxo clínico-operacional

- anamnese e avaliações são rastreáveis;
- plano tem autor, aprovador e versão;
- solicitação não altera plano;
- substituição pré-aprovada aplica apenas sob condição;
- publicação notifica corretamente;
- exportação não expõe paciente errado.

## 6. Gate de comunicação

- envio pelo app;
- link seguro por e-mail;
- PDF correto e acessível;
- status de envio honesto;
- reenvio não duplica;
- notificação sem dado sensível;
- logs sanitizados.

## 7. Gate de operação

- suporte e horário claros;
- runbook de incidente;
- política de backup;
- custo medido;
- canal para direitos LGPD;
- processo de onboarding;
- plano de descontinuação.

## 8. Piloto controlado

Iniciar apenas depois de aprovações clínica, técnica, privacidade e operação. Pacientes voluntários, suporte próximo, grupo limitado, dados reais estritamente necessários e monitoramento diário. Definir critério de interrupção e retorno ao processo anterior.

## 9. Critérios de interrupção imediata

- acesso cruzado;
- alteração de plano sem aprovação;
- cálculo divergente em caso de referência crítico;
- vazamento de dado sensível;
- inconsistência de versão entre app e PDF;
- backup/restauração não confiável;
- fonte sem licença comprovada;
- bug que cause interpretação perigosa.

## 10. Retrospectiva

Medir tempo de tarefas, erros, solicitações, satisfação, disponibilidade e custo. Não usar engajamento bruto como sinônimo de resultado nutricional. Priorizar o que reduz trabalho sem prejudicar atendimento.
