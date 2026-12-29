# 39 — Calculadoras, antropometria e planejamento energético

## 1. Objetivo

Especificar ferramentas de cálculo para apoiar o nutricionista sem transformar o aplicativo em prescritor automático. Cada ferramenta deve ser configurável, documentada, validada e identificada como cálculo, estimativa ou medida observada.

## 2. Separação dos tipos de informação

- **Medida observada:** valor medido e registrado com método/data.
- **Valor informado:** paciente relata, sem verificação.
- **Valor calculado:** resultado de fórmula determinística a partir de entradas.
- **Estimativa:** resultado de equação com limitações de população e erro.
- **Interpretação profissional:** observação do nutricionista.
- **Recomendação:** decisão aprovada pelo profissional.

Não misturar esses tipos na mesma coluna sem rótulo.

## 3. Registro antropométrico

O sistema deve suportar, quando escolhido pelo nutricionista:
- peso;
- estatura;
- comprimentos e circunferências;
- dobras cutâneas;
- medidas segmentares;
- composição corporal por método;
- dados de equipamento;
- observações de técnica e condições.

Cada medida:
- valor decimal;
- unidade;
- data/hora;
- método;
- equipamento quando aplicável;
- profissional/responsável;
- lado/local;
- número de repetições e média, se a metodologia definir;
- posição/condição;
- observação;
- estado de qualidade;
- fonte/protocolo.

Não assumir que métodos e equipamentos diferentes são diretamente comparáveis.

## 4. Calculadora de IMC e índices derivados

O sistema pode oferecer cálculo de indicadores antropométricos quando o nutricionista habilitar e inserir dados necessários. Deve:
- armazenar fórmula/versão;
- exibir entradas e unidades;
- mostrar resultado e limite de interpretação;
- considerar população/idade e exceções;
- impedir aplicação automática de classificação não apropriada;
- permitir ignorar/ocultar indicador;
- não gerar diagnóstico automático.

Fórmulas e faixas serão aprovadas por profissional e atualizadas conforme fonte/legislação vigente.

## 5. Composição corporal

Se houver suporte a medidas por dobras, bioimpedância ou outros métodos:
- identificar equação e versão;
- armazenar local anatômico e protocolo;
- identificar instrumento;
- explicar que métodos não são intercambiáveis;
- registrar estimativa e erro/limitação da fonte;
- evitar gráficos que misturem métodos sem aviso;
- não afirmar precisão não sustentada.

Não desenvolver cálculo proprietário de composição corporal sem validação e bibliografia.

## 6. Planejamento energético

A plataforma deve poder organizar:
- dados de entrada selecionados;
- equação usada;
- população/faixa e limites de validade;
- coeficiente ou fator aplicado;
- atividade/rotina, se o profissional configurar;
- resultado calculado;
- margem/limitação;
- ajuste profissional documentado;
- versão da equação e data.

Não escolher automaticamente uma equação como universal. Não gerar prescrição calórica a partir de sexo/idade/peso sem contexto clínico. O profissional seleciona a ferramenta e decide se o resultado é aplicável.

## 7. Distribuição de macronutrientes

O sistema pode permitir que o nutricionista configure:
- parâmetros por percentual, massa ou intervalo;
- distribuição por dia/refeição;
- referência utilizada;
- mínimo/máximo ou tolerância;
- objetivo/justificativa;
- restrições de aplicabilidade;
- versão.

A interface deve mostrar diferenças aritméticas, não declarar adequação clínica sem análise.

## 8. Micronutrientes e referências

Permitir selecionar referências/valores de referência com:
- fonte;
- publicação/versão;
- população;
- faixa etária;
- sexo/grupo quando a fonte define;
- condição;
- unidade;
- período;
- limitações.

Não impor uma única referência a todos. Não classificar automaticamente deficiência ou excesso clínico.

## 9. Registro de exames

- valor e unidade original;
- data da coleta;
- laboratório;
- referência apresentada no laudo;
- anexo original;
- transcrição e autor;
- estado de confirmação;
- comparação ao longo do tempo;
- restrição de acesso.

O sistema não interpreta exames como diagnóstico nem gera conduta clínica autônoma.

## 10. Calculadoras adicionais

Possíveis ferramentas após validação:
- conversão de unidades;
- rendimento e parte comestível;
- densidade alimentar;
- composição da receita;
- ajuste de porções;
- planejamento de refeições;
- estimativa de custo;
- comparação de versões de plano.

Cada uma precisa de regra explícita, teste e fonte quando houver interpretação técnica.

## 11. Motor de fórmulas

Criar registro de formula:
- id;
- nome;
- versão;
- equação;
- bibliografia;
- autor/responsável clínico;
- entradas/unidades;
- populações válidas;
- exclusões;
- tolerância;
- testes;
- data de revisão;
- estado (rascunho, aprovado, descontinuado).

Não editar fórmula em produção sem nova versão.

## 12. Critérios de aceite

- fórmulas não são hardcoded sem versão;
- resultados são reproduzíveis;
- entradas, unidades e fontes são visíveis;
- estimativa é identificada;
- paciente não recebe diagnóstico automático;
- medida antiga ou de outro método não é tratada como atual;
- profissional pode revisar e justificar.
