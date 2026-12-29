# 03 — Requisitos funcionais e catálogo do produto

Prioridade: P0 = essencial para piloto seguro; P1 = importante para excelência; P2 = evolução após evidência; P3 = explorar apenas com necessidade validada.

## A. Acesso e identidade

- AUTH-001 [P0] Conta individual para nutricionista com e-mail verificado.
- AUTH-002 [P0] Convite de paciente por link de uso único e expiração.
- AUTH-003 [P0] Recuperação segura sem revelar se e-mail existe.
- AUTH-004 [P0] Encerrar sessão e revogar sessões ativas.
- AUTH-005 [P0] MFA para perfis privilegiados.
- AUTH-006 [P0] Papéis distintos: nutricionista, paciente, administrador.
- AUTH-007 [P0] Paciente não consegue elevar privilégio nem vincular-se a profissional sem fluxo autorizado.
- AUTH-008 [P1] Troca de e-mail com confirmação.
- AUTH-009 [P1] Gestão de dispositivos e sessões.
- AUTH-010 [P1] Reativação e desativação de paciente.
- AUTH-011 [P2] Preparar multi-profissional sem habilitar complexidade antes da hora.

Aceite: testes demonstram que usuário não autenticado não acessa dados privados e paciente A não lê/altera dados de B mesmo manipulando IDs ou URLs.

## B. Painel e pacientes

- PAT-001 [P0] Lista com busca, filtros e estado do vínculo.
- PAT-002 [P0] Perfil com dados mínimos necessários.
- PAT-003 [P0] Exibir plano vigente e última avaliação.
- PAT-004 [P0] Pendências e pedidos abertos.
- PAT-005 [P0] Linha do tempo de avaliações, planos e contatos.
- PAT-006 [P0] Observação com autoria/data.
- PAT-007 [P1] Etiquetas de organização não clínica.
- PAT-008 [P1] Arquivar sem apagar histórico que precise ser mantido.
- PAT-009 [P1] Exportação autenticada e auditada.
- PAT-010 [P2] Importação após análise de formato, licença e autorização.

## C. Anamnese

- ANA-001 [P0] Questionários configuráveis.
- ANA-002 [P0] Distinguir pergunta, resposta, unidade, data e autor.
- ANA-003 [P0] Texto livre sem substituir campos essenciais.
- ANA-004 [P0] Alergias/restrições informadas com destaque e estado de confirmação.
- ANA-005 [P0] Informação antiga aparece como antiga.
- ANA-006 [P1] Formulário pré-consulta.
- ANA-007 [P1] Comparação entre versões.
- ANA-008 [P2] Alertas configurados e revisados pelo nutricionista.

Não inferir diagnóstico. Dado autorrelatado deve ser identificado como tal.

## D. Avaliações e exames

- EVA-001 [P0] Medidas com unidade, método, data e responsável.
- EVA-002 [P0] Validar faixa plausível sem bloquear registro legítimo sem explicação.
- EVA-003 [P0] Evolução longitudinal.
- EVA-004 [P0] Não misturar métodos distintos sem identificá-los.
- EVA-005 [P1] Documentos de exames em storage privado.
- EVA-006 [P1] Transcrição manual com origem/data.
- EVA-007 [P2] Extração assistida somente com confirmação humana; OCR/IA não define conduta.

## E. Banco de alimentos

- FOOD-001 [P0] Buscar por nome, sinônimo, marca, categoria e código.
- FOOD-002 [P0] Filtrar estado: cru, cozido, assado, grelhado, drenado etc.
- FOOD-003 [P0] Exibir porção e base de cálculo.
- FOOD-004 [P0] Nutrientes com unidades e indicação de ausência.
- FOOD-005 [P0] Fonte, versão, importação e validação.
- FOOD-006 [P0] Distinguir alimento genérico e produto comercial.
- FOOD-007 [P0] Detectar duplicatas prováveis.
- FOOD-008 [P0] Cadastro manual com origem identificada.
- FOOD-009 [P0] Distinguir dado oficial, estimado, calculado e desconhecido.
- FOOD-010 [P1] Sinônimos e correção ortográfica.
- FOOD-011 [P1] Histórico de alterações.
- FOOD-012 [P1] Reportar alimento incorreto.
- FOOD-013 [P1] Fila para aprovar registros.
- FOOD-014 [P2] Código de barras respeitando licença e qualidade.

## F. Montador de dietas

- PLAN-001 [P0] Criar do zero, de modelo ou duplicando plano anterior.
- PLAN-002 [P0] Organizar por dia, refeição, horário e instrução.
- PLAN-003 [P0] Inserir alimento com busca contextual.
- PLAN-004 [P0] Ajustar quantidade em g, ml e medidas suportadas.
- PLAN-005 [P0] Converter unidades com fator explícito/testado.
- PLAN-006 [P0] Recalcular totais sem inconsistência de arredondamento.
- PLAN-007 [P0] Mostrar estado de salvamento.
- PLAN-008 [P0] Autosave de rascunho e recuperação.
- PLAN-009 [P0] Comparar composição de refeição e dia.
- PLAN-010 [P0] Destacar dados ausentes e conflitos com restrições registradas.
- PLAN-011 [P0] Revisão antes de publicar.
- PLAN-012 [P0] Publicar versão imutável com autor e horário.
- PLAN-013 [P0] Alteração cria versão nova.
- PLAN-014 [P0] Duplicar refeição/dia sem compartilhar edição.
- PLAN-015 [P1] Biblioteca de modelos reutilizáveis.
- PLAN-016 [P1] Copiar refeição anterior sem replicar alertas antigos silenciosamente.
- PLAN-017 [P1] Atalhos de teclado.
- PLAN-018 [P1] Edição em lote segura.
- PLAN-019 [P1] PDF limpo e acessível.
- PLAN-020 [P2] Visão semanal configurável.

## G. Substituições

- SUB-001 [P0] Grupos e relações definidos pelo nutricionista.
- SUB-002 [P0] Porções e equivalência utilizadas.
- SUB-003 [P0] Tolerância e nutrientes comparados.
- SUB-004 [P0] Condições e restrições.
- SUB-005 [P0] Marcar opção como pré-aprovada ou exige análise.
- SUB-006 [P0] Pedido não altera a dieta vigente.
- SUB-007 [P0] Decisão com justificativa.
- SUB-008 [P0] Notificar após resposta e nova versão.
- SUB-009 [P1] Substituição em lote com revisão.
- SUB-010 [P1] Identificar padrões de pedidos sem automatizar decisão clínica.

## H. Receitas e compras

- REC-001 [P1] Ingredientes, quantidades, rendimento e porções.
- REC-002 [P1] Cálculo por ingredientes com proveniência.
- REC-003 [P1] Preparo, tempo, equipamentos e alergênicos declarados.
- REC-004 [P1] Associar receita a refeição/plano.
- REC-005 [P1] Lista de compras agrupada.
- REC-006 [P1] Consolidar itens com conversão válida.
- REC-007 [P2] Ajustar porções sem perder regra de rendimento.

## I. Aplicativo do paciente

- APP-001 [P0] Início com plano vigente e próxima refeição.
- APP-002 [P0] Alimento, quantidade, medida e observação.
- APP-003 [P0] Alternativas autorizadas.
- APP-004 [P0] Pedir revisão/explicação.
- APP-005 [P0] Consultar versão/data.
- APP-006 [P1] Diário opcional habilitado pelo profissional.
- APP-007 [P1] Lista de compras.
- APP-008 [P1] Receitas.
- APP-009 [P1] Lembretes configuráveis e silenciáveis.
- APP-010 [P1] Mensagens e anexos autorizados.
- APP-011 [P1] Registrar dificuldade sem linguagem punitiva.
- APP-012 [P2] Acesso offline limitado a plano previamente carregado, com expiração e proteção.

## J. Comunicação

- COM-001 [P0] Caixa de entrada por paciente.
- COM-002 [P0] Mensagem ligada a refeição/alimento/plano.
- COM-003 [P0] Estados e confirmação sem prometer resposta imediata.
- COM-004 [P1] Respostas rápidas aprovadas.
- COM-005 [P1] Preferências/consentimentos de notificações.
- COM-006 [P2] Integração externa após análise de privacidade e termos.

## K. Relatórios

- REP-001 [P0] Histórico de planos e avaliações.
- REP-002 [P1] Resumo nutricional.
- REP-003 [P1] Relatório de adesão com método e limitações transparentes.
- REP-004 [P1] PDF com autoria e data.
- REP-005 [P2] Indicadores operacionais agregados.

## L. Administração

- ADM-001 [P0] Perfil profissional/consultório.
- ADM-002 [P0] Unidades, horários e notificações.
- ADM-003 [P0] Templates.
- ADM-004 [P0] Fontes e importações.
- ADM-005 [P1] Exportação e solicitações de titulares.
- ADM-006 [P1] Papéis, sessões, dispositivos e auditoria.
- ADM-007 [P2] Multi-profissional, agenda e pagamento após validar modelo.

## Requisitos transversais

- PERF: medir p50/p95 por operação.
- A11Y: WCAG 2.2 AA como alvo.
- REL: falhas recuperáveis sem perder rascunho.
- SEC: autorização server-side e RLS por registro.
- AUD: mudanças clínicas rastreáveis.
- DATA: proveniência, unidade e qualidade.
- PRIV: coleta mínima e finalidade documentada.
- INT: falha externa não corrompe plano.
- TEST: critérios de aceite com testes automatizados.

## Fora do MVP

Diagnóstico automatizado, prescrição autônoma, análise definitiva de refeição por foto, sugestão automatizada de suplemento/medicamento, marketplace, rede social, gamificação de perda de peso e integrações sem demanda comprovada.
