# 36 — Notificações, comunicação e caixa de entrada

## 1. Objetivo

Reduzir mensagens perdidas sem transformar o NutriFlow em canal de atendimento ilimitado ou expor dados clínicos.

## 2. Caixa de entrada do nutricionista

Filtros:
- novas;
- em análise;
- aguardando paciente;
- respondidas;
- encerradas;
- por tipo;
- por data;
- por paciente.

Cada item mostra apenas prévia mínima e leva a contexto autorizado. Tipos:
- pedido de substituição;
- dúvida sobre refeição;
- problema com plano;
- atualização de informação;
- envio de documento;
- mensagem geral.

Estados:
- nova;
- em análise;
- precisa de informação;
- respondida;
- encerrada.

SLA exibido deve refletir a política real do consultório, não prometer resposta automática.

## 3. Comunicação contextual

A mensagem pode apontar para:
- plano e versão;
- dia/refeição;
- alimento;
- receita;
- avaliação;
- documento.
O contexto deve ser verificado no servidor e o paciente não pode citar ID de outro cliente para obter acesso.

## 4. Canais

- inbox do app como fonte de verdade;
- push com mensagem genérica;
- e-mail transacional com link privado;
- SMS/WhatsApp somente em fase futura, após avaliar contratos, consentimento, retenção, subprocessadores e segurança.

## 5. Preferências

Paciente pode escolher canais/horários permitidos e silenciar categorias não essenciais. Mensagem de segurança ou informação obrigatória pode ter tratamento distinto conforme política e lei. Preferência deve guardar versão e data.

## 6. Templates

Respostas rápidas aprovadas:
- pedido recebido;
- pedido em análise;
- necessidade de mais informação;
- alternativa aprovada;
- alternativa não aprovada;
- plano atualizado;
- documento disponível.

Templates não devem fornecer aconselhamento clínico genérico nem prometer resultado.

## 7. Proteção de informação

- assunto neutro;
- push sem alimento, peso, exame ou diagnóstico;
- nenhum anexo clínico via canal externo sem política;
- URLs temporárias;
- logs sanitizados;
- e-mail verificado;
- reenvio idempotente;
- auditoria de envio e status.

## 8. Limites de atendimento

Chat não é emergência nem substitui consulta. Horário de atendimento e expectativa de resposta devem ficar visíveis. Mensagens automáticas podem explicar que a resposta ocorrerá no horário definido pelo consultório.

## 9. Critérios de aceite

Mensagem aparece no inbox para ambos os lados; pedido fica ligado ao plano/refeição certo; paciente entende o estado; notificações não expõem dados sensíveis; falha de provedor não apaga mensagem; nenhum envio é marcado como lido sem evidência.
