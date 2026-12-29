# 21 — Medidas, unidades e controle de porção

## Objetivo

Evitar uma das fontes mais comuns de erro de interpretação: o mesmo alimento pode ser informado em massa, volume, unidade, fatia, colher, concha ou porção, mas essas medidas não são equivalentes universais.

## 1. Unidade canônica

Cada quantidade deve ser armazenada com:
- valor decimal;
- unidade;
- base;
- alimento/receita a que pertence;
- estado/preparo;
- fator de conversão quando aplicável;
- origem do fator;
- nível de confiança/estado.

Unidades de massa, volume, contagem e medidas caseiras devem ser tipos distintos.

## 2. Conversões

Permitidas somente quando a relação for conhecida e contextual:
- g ↔ kg;
- ml ↔ L;
- unidades de mesma dimensão;
- medida caseira específica ↔ massa/volume para aquele alimento e preparo, com fonte.

Conversões não permitidas sem dado:
- ml ↔ g sem densidade específica;
- colher ↔ g sem alimento/porção específica;
- unidade ↔ g sem peso médio/porção específica;
- alimento cru ↔ cozido sem fator de rendimento;
- porção de produto de marca ↔ alimento genérico sem equivalência revisada.

## 3. Medidas caseiras

Cada medida tem:
- nome apresentado ao usuário;
- capacidade ou peso correspondente;
- referência e contexto;
- alimento;
- preparo;
- tamanho padrão quando aplicável;
- margem/qualidade;
- fonte.

Exibir medida com descrição: “1 colher de sopa rasa (X g)”, quando o valor for validado. Se o valor for aproximado, informar. Não usar “uma porção” sem explicar.

## 4. Editor de quantidade

- entrada simples de valor e unidade;
- conversão contextual para medida caseira;
- botão para trocar unidade;
- valor canônico sempre visível em detalhes;
- aviso quando não existir equivalência;
- teclado numérico no mobile;
- validação sem apagar entrada;
- histórico de alteração antes da publicação.

## 5. Porção por pessoa e receita

Receita deve diferenciar quantidade total de ingrediente, rendimento final, tamanho da porção e número de porções. Alterar porções recalcula a quantidade; mudança manual após escala precisa indicar que a proporção foi customizada.

## 6. Testes

- vírgula decimal brasileira;
- valor fracionário;
- unidade incompatível;
- medida sem fator;
- densidade desconhecida;
- porção por receita;
- rendimento ausente;
- arredondamento;
- limite plausível;
- copiar refeição com unidade distinta.

## 7. Critérios de aceite

Nenhuma conversão invisível sem fonte; o paciente compreende a unidade; o nutricionista consegue ajustar massa/volume/medida; o histórico preserva a quantidade original; e totais são reproduzíveis.
