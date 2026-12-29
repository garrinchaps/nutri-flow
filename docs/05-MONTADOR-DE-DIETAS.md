# 05 — Montador de dietas: ferramenta central

## Objetivo

Fazer da montagem de dieta o fluxo mais simples e confiável do produto. Reduzir alternância entre páginas, retrabalho e erros de unidade, mantendo transparência do cálculo e controle profissional.

## Fluxo principal

1. Abrir paciente.
2. Conferir resumo e avisos.
3. Escolher novo plano, duplicar ou começar de modelo.
4. Definir nome, período, dias e refeições.
5. Adicionar refeições.
6. Buscar alimentos e receitas.
7. Ajustar quantidade e medida.
8. Definir instruções e substituições.
9. Conferir resumo e inconsistências.
10. Salvar rascunho.
11. Revisar.
12. Aprovar e publicar nova versão.

O usuário pode interromper e continuar sem perder trabalho.

## Modelo mental

Plano → dia → refeição → alimento/receita → quantidade/unidade → instrução.

Cada camada possui poucos campos essenciais e detalhes avançados opcionais. O nutricionista pode começar por “Almoço”, incluir alimentos e quantidades e seguir sem preencher dezenas de parâmetros.

## Inserção de alimento

A linha exibe nome, preparo, quantidade, unidade, medida caseira disponível, ação de substituição e remover/duplicar. Quantidade inicial sugerida deve ser rotulada como sugestão e revisada pelo profissional.

## Unidades e conversões

- unidade interna canônica;
- preservar unidade de apresentação;
- fator de conversão, fonte e contexto;
- não converter colher/xícara/unidade sem dimensão específica;
- não assumir densidade genérica para ml ↔ g;
- medida ausente ou aproximada recebe aviso;
- arredondamento só na apresentação;
- cálculos mantêm precisão interna definida e testada.

## Cálculo nutricional

Para cada item:
- buscar composição por base;
- converter quantidade à mesma base;
- aplicar parte comestível/rendimento quando disponível;
- somar nutrientes com unidade compatível;
- propagar ausência.

Distinguir valor conhecido, calculado, estimado e desconhecido. Não apresentar precisão falsa. Total incompleto deve indicar cobertura e nutrientes desconhecidos.

## Resumo

Exibir energia, macronutrientes, fibras, sódio e demais nutrientes configurados. Comparação com parâmetros definidos pelo profissional é referência de trabalho, não juízo automático de adequação.

## Templates

Modelos podem ser estrutura, refeição, receita ou instrução padrão. Possuir versão, data, autor e escopo. Não carregar metas, alertas, alergias ou dados pessoais de outro paciente. Ao aplicar, revisar contexto do paciente atual.

## Copiar e adaptar

Duplicar cria rascunho independente. Copiar refeição permite trocar itens. Alterar template não altera plano publicado. Mostrar origem do conteúdo copiado. Detectar conflitos e não copiar contexto clínico silenciosamente.

## Validações antes de publicar

Paciente, período, versão, unidades ausentes, alimento desativado, dado insuficiente, restrições, substituições incompletas, totais parciais, instruções legíveis e correspondência entre PDF e app. Avisos devem ter motivo e regra; não inventar limite universal.

## Publicação

Estados: rascunho → em revisão → aprovado → publicado → substituído/arquivado.

Publicar cria snapshot imutável com profissional, autor, horário, motivo e versão. Nova alteração cria outra versão. Paciente é notificado. Versão anterior fica consultável conforme política.

## Recuperação e concorrência

Autosave com estados “Salvo”, “Salvando”, “Sem conexão”, “Falha ao salvar”. Recuperar rascunho após interrupção. Detectar duas abas concorrentes e mostrar conflito. Ações críticas não podem ser silenciosamente sobrescritas.

## Metas técnicas iniciais

Medir em ambiente realista. Hipóteses: busca local aquecida p95 < 500 ms; recálculo de refeição típica < 300 ms; autosave sem travar digitação; plano grande não bloqueia UI. Metas finais dependem de benchmark.

## Casos de teste de referência

Nutriente completo; nutriente ausente; porção decimal; unidade válida; conversão não suportada; preparo distinto; receita/rendimento; arredondamento; edição concorrente; cópia com restrição; publicação e restauração.

Cada caso deve ter entrada, fonte, resultado esperado, tolerância e aprovação do nutricionista.
