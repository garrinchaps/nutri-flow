# 22 — Análise nutricional e regras de cálculo

## 1. Princípio

O NutriFlow não deve prometer “precisão absoluta”. A qualidade do resultado depende da fonte, método, correspondência do alimento, preparo, porção, rendimento e dados ausentes. O sistema deve mostrar o que sabe, como calculou e o que não consegue afirmar.

## 2. Registro por nutriente

Cada nutriente deve ter:
- código canônico;
- nome;
- unidade;
- valor decimal ou null;
- base (ex.: por 100 g de parte comestível);
- alimento e preparo;
- fonte/versão;
- método (análise, rótulo, cálculo, estimativa);
- qualidade;
- data;
- observação e limite.

## 3. Cálculo por quantidade

Para um nutriente conhecido em base de referência:
- converter quantidade consumida para a mesma base de composição;
- aplicar proporcionalidade conforme o tipo de dado e unidade;
- aplicar fator de parte comestível/rendimento apenas quando documentado;
- somar valores compatíveis;
- manter null como desconhecido;
- guardar a versão da regra de cálculo.

A fórmula e o domínio válido devem ser escritos em código e documentação com casos de referência aprovados. Não inferir fator sem fonte.

## 4. Energia e macronutrientes

A relação entre energia e macronutrientes pode depender de fatores específicos, fibra, álcool, ácidos orgânicos, arredondamento e metodologia da fonte. Não recalcular automaticamente a energia de dados oficiais por uma regra genérica sem verificar a fonte e a base. Divergência gera alerta de qualidade, não substituição silenciosa.

## 5. Micros e compostos

Guardar vitaminas, minerais, ácidos graxos e outros compostos quando disponíveis. Unidades como mg, µg, g e equivalentes devem ser normalizadas com tabela canônica e validação. Não misturar forma química ou equivalente sem regra explícita.

## 6. Cobertura

Para cada cálculo:
- nutrientes disponíveis;
- nutrientes ausentes;
- proporção dos itens com informação;
- valor total conhecido;
- estado de total (completo/parcial/não calculável).

Não somar silenciosamente itens com dado faltante e apresentar como total completo.

## 7. Referências e metas

O software pode suportar referências configuradas pelo profissional, com fonte, versão, população/faixa e contexto. Não criar uma única meta universal para todos. Exibir origem e parâmetros usados. Não diagnosticar inadequação automaticamente.

## 8. Equações preditivas e estimativas

Se futuramente houver equações:
- guardar nome e versão da equação;
- fonte bibliográfica;
- população e faixa de validade;
- variáveis necessárias;
- unidade;
- fórmula codificada e testada;
- indicação de que é estimativa;
- resultado e parâmetros de entrada;
- revisão profissional.

Nenhuma estimativa vira prescrição automaticamente. Fórmulas de gasto energético, composição corporal, antropometria ou outros índices precisam ser escolhidas pelo profissional e atualizadas conforme evidência/regras aplicáveis.

## 9. Auditoria de cálculo

Cada publicação deve permitir reproduzir:
- catálogo e versões;
- alimentos/receitas;
- quantidades e unidades;
- fatores de conversão;
- fórmula;
- precisão;
- arredondamento de apresentação;
- saída.

## 10. Testes

Golden cases com expected result e tolerância documentada; testes de propriedades; casos nulos; valores extremos; mudanças de versão; conversão; rendimento; soma e arredondamento; comparação de fontes.

## 11. Critérios de aceite

Sem dado inventado; cada valor rastreável; total parcial identificado; método versionado; referência exibida; alteração da fonte não muda plano publicado; e nutricionista valida casos principais.
