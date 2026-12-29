# 02 — Personas e jornadas

## Persona principal: nutricionista autônomo

Objetivo: atender bem, elaborar orientações coerentes, acompanhar pacientes e manter registros sem excesso de tarefas administrativas.

Necessidades: reconhecer paciente e contexto; encontrar alimento correto; montar plano; reutilizar estrutura; enxergar pendências; responder solicitações; recuperar histórico.

Dores a validar: busca, desatualização, duplicatas, unidades, lentidão, telas pouco usadas e comunicação fragmentada.

## Persona: paciente com rotina corrida

Objetivo: seguir plano realista sem precisar estudar nutrição.

Necessidades: próxima refeição, porções, receitas, substituições liberadas, botão de ajuda e lista de compras.

Riscos: notificação excessiva, culpa, linguagem técnica, plano rígido e barreira de login.

## Persona: paciente com baixa familiaridade digital

Precisa de botões com verbos claros, fontes legíveis, poucos passos, explicação de termos, recuperação fácil e ausência de menus profundos.

## Jornada do nutricionista

### Antes da consulta
1. Entrar com autenticação segura.
2. Ver pendências e compromissos.
3. Abrir paciente.
4. Conferir última avaliação, plano vigente, observações e solicitações.

### Durante
1. Confirmar paciente.
2. Atualizar anamnese/avaliação.
3. Registrar observações estruturadas e texto livre.
4. Definir contexto e objetivos profissionalmente.
5. Abrir montador.
6. Criar do zero, duplicar ou usar template.
7. Inserir alimentos e porções.
8. Conferir dados e avisos.
9. Salvar rascunho.

### Depois
1. Revisar alertas.
2. Aprovar plano.
3. Publicar versão imutável.
4. Notificar paciente sem conteúdo sensível na tela bloqueada.
5. Tratar solicitações pendentes.

## Jornada do paciente

### Primeiro acesso
1. Receber convite de uso único.
2. Confirmar identidade.
3. Criar acesso seguro.
4. Ler informações de privacidade.
5. Abrir plano vigente.

### Uso diário
1. Ver próxima refeição.
2. Abrir detalhes.
3. Entender quantidade, medida e preparo.
4. Consultar alternativas liberadas.
5. Registrar refeição se habilitado.
6. Informar dificuldade sem julgamento.

### Solicitar ajuste
1. Abrir alimento/refeição.
2. Selecionar “Não tenho este alimento” ou “Quero conversar sobre esta refeição”.
3. Escolher opção ou descrever contexto.
4. Enviar e acompanhar estado.
5. Receber atualização somente após aprovação/regra autorizada.

## Estados da solicitação

Nova → em análise → precisa de informação → aprovada / aprovada com alteração / recusada / encerrada.

Cada transição guarda autor, horário, motivo e versão. Solicitação nunca altera plano por si.

## Estados de interface

Carregando, conteúdo, vazio, erro recuperável, offline, acesso negado, sessão expirada, salvamento pendente, sucesso confirmado, conflito, dados incompletos e desatualizados.

Nunca mostrar sucesso antes da confirmação do servidor em ação crítica.

## Acessibilidade

WCAG 2.2 AA como referência: navegação por teclado, labels, contraste, foco, alvos de toque, leitores de tela, datas no padrão brasileiro e unidade familiar.
