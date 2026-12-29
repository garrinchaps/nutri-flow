# 50 — Segurança clínica e validação de cálculos

**Status:** protocolo proposto para revisão do nutricionista e da equipe técnica.
**Objetivo:** evitar que erros de dados, unidades, fórmulas, recomendações ou publicação produzam uma aparência enganosa de precisão ou uma mudança clínica não aprovada.

Este documento não prescreve condutas nutricionais, não define metas universais e não substitui julgamento profissional.

## 1. Alegação de segurança pretendida

O sistema só deve apresentar um resultado nutricional como calculado quando:
- os alimentos e suas versões estão identificados;
- a base e a unidade são compatíveis;
- as conversões possuem fator válido e fonte;
- preparo, parte comestível e rendimento estão tratados quando aplicáveis;
- os dados ausentes permanecem desconhecidos;
- o algoritmo e o arredondamento estão versionados;
- o resultado pode ser reproduzido;
- a revisão profissional ocorreu quando requerida.

Um total parcial deve ser apresentado como parcial. Uma estimativa deve ser identificada como estimativa. Um resultado não calculável deve ser bloqueado ou explicado, nunca preenchido silenciosamente.

## 2. Fronteira entre software e decisão profissional

O NutriFlow pode organizar registros, executar cálculos determinísticos documentados, destacar inconsistências e apresentar sugestões auxiliares.

O NutriFlow não deve:
- diagnosticar;
- inferir doença a partir de dado isolado;
- criar prescrição individual automaticamente;
- alterar quantidade ou composição de plano aprovado sem ação profissional autorizada;
- afirmar adequação clínica universal;
- inventar valor nutricional, medida caseira, densidade, rendimento ou equivalência;
- converter informação ausente em zero;
- exibir estimativa com aparência de medição laboratorial;
- tratar regra de produto como substituta da avaliação clínica.

Toda mudança relevante de regra clínica requer responsável, justificativa, versão, testes, aprovação e plano de retorno.

## 3. Classes de perigo e falhas previsíveis

| ID | Falha perigosa | Possível consequência | Prevenção e detecção | Condição de bloqueio |
|---|---|---|---|---|
| CL-01 | Valor ausente preenchido como zero | Total subestimado e falsa sensação de completude | Tipos explícitos, cobertura por nutriente e teste de null | Qualquer conversão silenciosa de null em zero |
| CL-02 | Unidade incompatível (mg/µg/g) | Resultado em escala incorreta | Unidades canônicas, conversão tipada e validação dimensional | Conversão sem unidade/base conhecida |
| CL-03 | Quantidade por 100 g aplicada a porção em ml | Cálculo sem fundamento | Separar base de massa/volume; densidade apenas com fonte e alimento definidos | Não existir fator válido |
| CL-04 | Alimento cru confundido com cozido/preparado | Composição e quantidade divergentes | Preparação como atributo, fatores documentados e revisão | Correspondência de preparo ambígua |
| CL-05 | Parte comestível/rendimento aplicado duas vezes ou omitido | Erro sistemático de porção | Contrato único de conversão e testes de propriedade | Fator de rendimento sem definição/fonte |
| CL-06 | Energia recalculada com fórmula genérica sobre dado oficial | Divergência não explicada | Preservar energia da fonte; comparar e sinalizar conflito | Alteração silenciosa do valor da fonte |
| CL-07 | Fonte ou versão muda após publicação | Plano histórico deixa de ser reproduzível | Versionamento imutável e snapshot | Publicação depende de dado mutável sem snapshot |
| CL-08 | Arredondamento prematuro | Acúmulo de erro | Precisão interna definida, arredondamento apenas na apresentação | Diferença supera tolerância aprovada |
| CL-09 | Receita usa rendimento/porção incorretos | Total por porção enganoso | Peso inicial/final, rendimento e porções versionados | Porção/rendimento não definidos |
| CL-10 | Sinônimo liga alimento errado | Nutrientes atribuídos à opção incorreta | Confirmação de identidade e revisão de equivalência | Correspondência ambígua em contexto relevante |
| CL-11 | Substituição ignora restrição/condição | Opção incompatível com o plano | Regras explícitas, contexto e validação no servidor | Regra ausente, expirada ou não aprovada |
| CL-12 | Paciente recebe versão diferente da aprovada | Segue orientação obsoleta ou incoerente | Snapshot único para portal, link e PDF | Hash/identificador de versão divergente |
| CL-13 | Plano de um paciente aparece em outro | Dano de privacidade e confiança | Autorização e testes de isolamento | Qualquer evidência de acesso cruzado |
| CL-14 | Estimativa apresentada como fato medido | Interpretação incorreta | Proveniência, rótulo de estimativa e explicação | Método ou população válida desconhecida |
| CL-15 | Regra desatualizada permanece ativa | Resultado fora de contexto | Versão, fonte, revisão e expiração | Regra vencida sem revalidação |
| CL-16 | Recomendação automatizada é publicada sem revisão | Conduta clínica não autorizada | IA desligada por padrão; aprovação humana | Qualquer caminho de publicação autônoma |

## 4. Estados obrigatórios de qualidade

Cada dado de composição e resultado deve distinguir, no mínimo:
- **VERIFICADO:** origem, unidade, versão e revisão conforme política definida.
- **IMPORTADO_NAO_REVISTO:** entrou no sistema, mas não está liberado para uso clínico.
- **ROTULO_DECLARADO:** originado de rótulo de produto, com método e ressalvas.
- **ESTIMADO:** obtido por método aproximado documentado.
- **PARCIAL:** parte dos componentes ou nutrientes está ausente.
- **DESATUALIZADO:** excedeu política de revisão.
- **CONFLITANTE:** fontes ou cálculos divergem além da tolerância.
- **BLOQUEADO:** não pode ser usado em cálculo/publicação.
- **DESCONHECIDO:** não há dado suficiente.

Os nomes finais podem mudar no modelo técnico, mas os significados não podem ser colapsados em um único indicador “completo”.

## 5. Contrato mínimo de cálculo

Cada execução de cálculo deve registrar:
1. identificador do plano e da versão;
2. alimento, variante, preparo e versão da fonte;
3. nutriente, unidade e base;
4. quantidade original e unidade digitada;
5. conversão aplicada, fator e fonte;
6. rendimento/parte comestível, quando aplicável;
7. regra/algoritmo e sua versão;
8. precisão interna e regra de arredondamento;
9. valor resultante ou motivo de não cálculo;
10. cobertura e campos ausentes;
11. warnings e conflitos;
12. data, executor técnico e revisão pertinente.

A gravação deve ser atômica para evitar que interface mostre combinação de valores calculados com versões diferentes.

## 6. Protocolo de golden cases

O nutricionista responsável cria ou aprova casos de referência com dados sintéticos ou dados publicados cujo uso seja permitido.

Cada caso contém:
- ID e objetivo;
- alimento/preparo/fonte/versão;
- entradas e unidades;
- fatores de conversão;
- regra de cálculo esperada;
- saída esperada por nutriente;
- tolerância e motivo;
- cobertura esperada;
- avisos esperados;
- resultado que deve ser bloqueado;
- aprovador e data.

Não usar LLM para inventar resultados esperados de golden cases. A equipe técnica pode gerar casos candidatos, mas os valores de referência precisam de fonte ou cálculo independente verificável e aprovação profissional.

Cobrir, no mínimo:
- cálculo por base de 100 g;
- cálculo por base de 100 ml, se houver fonte compatível;
- unidades g, mg e µg;
- alimento cru versus preparado;
- parte comestível e rendimento;
- medida caseira com fator específico;
- conversão impossível ou sem densidade;
- nutriente zero verdadeiro;
- nutriente ausente/null;
- total de refeição parcialmente conhecido;
- receita com rendimento e porções;
- múltiplas fontes e conflito;
- arredondamento em item e total;
- alteração de versão de fonte;
- reabertura de snapshot antigo;
- valores extremos e limites de entrada.

## 7. Testes de propriedade e regressão

Além dos golden cases:
- quantidade zero produz zero quando a composição e unidade são válidas;
- duplicar a quantidade dobra o resultado dentro da tolerância;
- somar itens compatíveis é associativo dentro da precisão definida;
- conversão de ida e volta não acumula erro fora da tolerância;
- mudar unidade sem mudar quantidade física não muda o resultado;
- null permanece null e afeta a cobertura;
- um item desconhecido não pode transformar o total em “completo”;
- mudar fonte ou regra não altera snapshots já publicados;
- reexecutar a mesma entrada e versões produz o mesmo resultado;
- arredondamento de exibição não altera armazenamento nem cálculos subsequentes.

A equipe precisa definir a precisão numérica, tolerâncias e quais propriedades são matematicamente aplicáveis; não presumir que toda conversão seja perfeitamente reversível.

## 8. Validação das substituições

Uma substituição não é apenas igualdade de calorias ou macronutrientes.

Antes de liberar uma opção, a regra precisa considerar o contexto que o nutricionista decidiu ser relevante, como:
- categoria/identidade do alimento;
- porção, preparo e unidade;
- nutrientes selecionados e tolerâncias aprovadas;
- restrições e preferências cadastradas;
- condições específicas da refeição/plano;
- disponibilidade e validade da regra;
- autoria, justificativa e revisão;
- versão do plano em que foi liberada.

O sistema não deve inferir restrições ou equivalências clínicas automaticamente. Falta de informação significa não liberar automaticamente. O paciente pode solicitar revisão, mas a solicitação não altera a prescrição.

## 9. Aprovação, publicação e correção

Estados sugeridos:
- RASCUNHO;
- EM_REVISAO;
- APROVADO;
- PUBLICADO;
- SUBSTITUIDO_POR_NOVA_VERSAO;
- REVOGADO;
- BLOQUEADO.

A transição para PUBLICADO exige:
- autor e aprovador identificados;
- versão do plano e das regras;
- warnings reconhecidos ou resolvidos;
- cálculo reproduzível;
- preview conferido;
- destinatário e escopo corretos;
- confirmação explícita.

Uma correção após publicação cria nova versão. Não reescreve silenciosamente o passado. Se uma falha crítica for encontrada, o sistema deve permitir bloquear/revogar uma versão e identificar os destinatários afetados, com histórico e orientação profissional adequada.

## 10. Linguagem e apresentação ao usuário

A interface deve evitar:
- “100% preciso”;
- “dieta perfeita”;
- “adequado para todos”;
- “diagnóstico automático”;
- porcentagem de cobertura sem explicar o denominador;
- total numérico sem mostrar nutrientes ausentes;
- aviso genérico que o usuário não consegue resolver.

Preferir mensagens acionáveis, como:
- “Não foi possível calcular este nutriente porque a fonte não informa o valor.”
- “O total está parcial; 2 dos 8 alimentos não possuem este dado.”
- “A conversão de ml para g não foi aplicada porque não há densidade validada para este alimento.”
- “Esta alternativa depende de aprovação do nutricionista.”
- “A fonte foi atualizada; esta versão publicada mantém os dados originais.”

O tom deve ser claro e não alarmista.

## 11. Processo de mudança das regras

Toda alteração de fórmula, tolerância, fonte prioritária, equivalência ou arredondamento deve:
1. abrir Issue;
2. explicar o problema com evidência;
3. indicar usuários e cenários afetados;
4. apresentar fórmula/regra anterior e proposta;
5. avaliar risco e impacto em dados históricos;
6. criar/atualizar golden cases;
7. obter aprovação do nutricionista;
8. obter revisão técnica;
9. registrar versão/ADR quando aplicável;
10. executar regressão;
11. definir rollout, rollback e comunicação.

Não atualizar regras silenciosamente.

## 12. Gate clínico antes do piloto

O piloto só pode começar quando:
- catálogo mínimo e licenças estiverem aprovados;
- amostra de alimentos/preparos estiver revisada;
- golden cases críticos passarem;
- null, unidade, rendimento e arredondamento estiverem validados;
- planos forem imutáveis por versão;
- substituições respeitarem aprovação;
- o nutricionista responsável aprovar o fluxo real;
- a equipe souber bloquear e revogar uma versão;
- riscos residuais estiverem registrados;
- o plano de interrupção e retorno ao processo anterior existir.

## 13. Evidência obrigatória

Para cada gate, guardar somente artefatos sintéticos ou devidamente autorizados:
- planilha/catálogo de golden cases;
- relatório de execução automatizada;
- aprovação profissional identificada;
- hash/versão das regras;
- amostra de snapshot e PDF de demonstração;
- registro de warnings e bloqueios;
- evidência de rollback/revogação.

Não armazenar dados reais de pacientes em repositório, Issue, log ou relatório de teste.

## 14. Relação com outros documentos

Complementa docs/05, 06, 07, 16, 21, 22, 25, 29, 33, 37, 38 e 39. Desenvolve os critérios das Issues #3, #5, #12, #29, #30, #34 e #35.

**Regra final:** quando houver dúvida clínica, falta de evidência ou conversão inválida, o sistema deve preservar a incerteza e solicitar revisão — nunca fabricar uma certeza.
