# 34 — Agenda, consultas e fluxo do atendimento

## 1. Objetivo

Organizar a relação entre consulta, tarefas pré-consulta, elaboração do plano, retorno e acompanhamento. Agenda é módulo operacional: não deve virar um calendário sofisticado que tire o foco do trabalho nutricional.

## 2. Escopo por fase

- P0: registrar data da consulta e próxima revisão no perfil, mesmo sem agenda completa.
- P1: agenda, lembretes, status, preparação pré-consulta e tarefas pós-consulta.
- P2: sincronização com calendários externos, disponibilidade online e agendamento pelo paciente.

## 3. Agenda do nutricionista

Visualizações:
- hoje;
- semana;
- mês;
- lista.

Cada compromisso:
- paciente;
- data/hora/fuso;
- duração;
- tipo (primeira consulta, retorno, acompanhamento, administrativo);
- estado;
- canal/local, quando aplicável;
- observação administrativa não clínica;
- link para perfil.

Estados:
- agendada;
- confirmada;
- aguardando confirmação;
- realizada;
- cancelada;
- remarcada;
- não compareceu.

Alterações ficam no histórico. Não apagar silenciosamente uma consulta cancelada/remarcada.

## 4. Fluxo pré-consulta

Ao abrir uma consulta:
- mostrar cadastro e vínculo;
- identificar se questionário foi respondido;
- apontar dados desatualizados;
- mostrar último plano e avaliação;
- listar solicitação pendente;
- permitir abrir formulário pré-consulta;
- gerar tarefas de revisão.

Não inferir diagnóstico nem classificar paciente por risco com base em regra sem aprovação.

## 5. Durante consulta

- abrir paciente e contexto;
- conferir identidade;
- registrar notas profissionais;
- atualizar anamnese;
- registrar medidas e exames;
- salvar rascunho;
- abrir montador de dieta;
- registrar decisões;
- finalizar consulta.

A interface deve preservar contexto, tempo e foco. Não forçar troca de módulo em cada tarefa.

## 6. Pós-consulta

- verificar plano em rascunho;
- revisar e publicar versão;
- compartilhar por app/e-mail/PDF;
- criar tarefa de acompanhamento;
- agendar retorno;
- registrar pendências;
- acompanhar entrega.

Publicar dieta e finalizar consulta são operações distintas; o profissional pode precisar terminar uma sem concluir a outra.

## 7. Lembretes

- confirmação de consulta;
- lembrete configurado;
- formulário pré-consulta;
- retorno;
- plano atualizado.

Notificações devem ser genéricas, configuráveis e consentidas conforme canal/finalidade. Não incluir detalhes clínicos na tela bloqueada.

## 8. Integração de calendário

Antes de integrar:
- definir qual calendário é fonte de verdade;
- tratar timezone e horário de verão;
- evitar duplicidade;
- limitar escopo de permissão;
- controlar tokens e revogação;
- definir sincronização unidirecional/bidirecional;
- lidar com conflitos;
- fornecer exportação iCalendar como alternativa.

## 9. Agendamento pelo paciente (futuro)

- mostrar somente horários efetivamente disponíveis;
- regras de duração e antecedência;
- confirmação de política de cancelamento;
- evitar exposição de agenda de outros pacientes;
- impedir agendamento duplicado;
- revisão e capacidade de bloqueio pelo profissional.

## 10. Critérios de aceite

O nutricionista consegue identificar consulta e pendências, iniciar contexto, abrir plano e concluir atendimento sem duplicar cadastros. Remarcações e cancelamentos deixam histórico. Lembretes não vazam dado sensível. Sincronização externa pode falhar sem perder registro local.
