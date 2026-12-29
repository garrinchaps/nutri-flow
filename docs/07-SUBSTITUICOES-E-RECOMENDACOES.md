# 07 — Substituições e recomendações

## Dois problemas diferentes

**Substituição:** alternativa compatível com porção e intenção definidas pelo nutricionista.

**Recomendação:** ordenar templates, receitas ou combinações que o profissional possa revisar.

Proximidade nutricional não é automaticamente equivalência clínica nem adequação individual.

## Grupo de substituição

Campos: finalidade, alimento base, alternativas, porções correspondentes, nutrientes comparados, tolerância justificada, condições, restrições, contexto/refeição, validade, autor, versão e estado.

Relações podem ser assimétricas: A substitui B em certo contexto sem presumir o inverso em qualquer situação.

## Estado da opção

- Pré-aprovada: paciente escolhe dentro das condições.
- Requer análise: paciente pede; não aplica.
- Não permitida: não aparece como alternativa.
- Indisponível: alimento desativado ou dado insuficiente.

## Fluxo do paciente

1. Abre refeição e escolhe “Ver alternativas”.
2. Vê apenas opções liberadas para o plano.
3. Compara quantidade, medida e observação.
4. Seleciona.
5. Se pré-aprovada, aplica segundo regra e registra evento; se requer análise, cria solicitação.
6. Recebe confirmação.

Pedido nunca altera plano sozinho.

## Fluxo do nutricionista

Abrir fila, ver paciente/plano/refeição, opção pedida, motivo e restrições relevantes. Aprovar, ajustar, pedir informação ou recusar. Justificar em linguagem clara. Se houver alteração, publicar nova versão e registrar decisão.

## Motor de recomendação

1. Contexto: refeição, plano, preferências, parâmetros e restrições.
2. Gerar candidatos aprovados.
3. Aplicar filtros rígidos.
4. Pontuar relevância, preferências, aderência aos parâmetros configurados, praticidade e custo opcional.
5. Promover diversidade.
6. Explicar resultados e limitações.
7. Nutricionista revisa.
8. Feedback melhora ordenação, nunca remove bloqueio clínico.

## PageRank / Personalized PageRank

PageRank mede relevância em um grafo; não mede segurança nem adequação nutricional. Pode ajudar a recuperar receitas e combinações relacionadas a um contexto, apenas após filtros rígidos.

Inaceitável: decidir dieta, inferir adequação a partir de popularidade, superar restrição, recomendar com dado crítico ausente ou publicar prescrição autonomamente.

## Baseline recomendado

Começar com regras determinísticas e score explicável:
- elegibilidade binária;
- correspondência com contexto;
- proximidade nutricional em dimensões escolhidas pelo nutricionista;
- preferência declarada;
- praticidade;
- diversidade;
- qualidade/proveniência.

Comparar posteriormente com Personalized PageRank em conjunto sintético. Só adotar se superar baseline sem reduzir segurança, clareza ou diversidade.

## Explicação ao usuário

Exemplos:
- “Está no modelo de café da manhã escolhido.”
- “Faz parte das alternativas liberadas pelo nutricionista.”
- “Possui composição cadastrada e porção revisada.”

Não dizer “melhor alimento” ou “indicado clinicamente” sem base válida e revisão profissional.

## Testes

Restrições nunca são ultrapassadas; dado desconhecido não vira equivalência; resultados são reproduzíveis por versão; ranking não altera prescrição; profissional aprova/rejeita; paciente não acessa opção fora do escopo; algoritmo fica versionado.
