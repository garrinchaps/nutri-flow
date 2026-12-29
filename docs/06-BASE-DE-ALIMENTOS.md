# 06 — Base de alimentos: qualidade, atualização e licença

## Objetivo

Criar base confiável, atualizável, pesquisável e rastreável. O diferencial não é somente ter milhares de registros, mas saber o que cada um representa e qual confiança merece.

## Modelo do alimento

Separar identidade canônica, nome, sinônimos, categoria, genérico/marca, marca e código, parte comestível, preparo, base de composição, nutrientes e unidades, porções, medidas caseiras, origem, licença, versão, captura, validação, revisor e histórico.

Cru, cozido, assado, drenado, com ou sem casca são registros distintos quando composição ou porção diferirem.

## Proveniência

Cada valor nutricional precisa ter fonte, identificador original, versão, data de acesso, base/unidade, transformação, qualidade e revisão. Se nutrientes de um registro vierem de fontes diferentes, manter a origem por nutriente.

## Governança de licença por fonte

Aplicar a matriz detalhada de docs/54 antes de baixar, copiar, armazenar, transformar, exibir ou distribuir qualquer conjunto de dados. Acesso livre no navegador não implica direito de replicação ou uso comercial. Em particular, não incorporar/espelhar a TBCA para uso comercial sem esclarecimento escrito dos coordenadores; usar TACO com a atribuição publicada pelo NEPA/UNICAMP; tratar FDC sob CC0 com chave/API protegida; e avaliar ODbL/DBCL e fotos CC BY-SA separadamente para Open Food Facts. Nenhum registro entra no catálogo publicável sem modalidade de uso aprovada.

## Fontes para avaliar

### TACO / NEPA-UNICAMP
Referência brasileira. Conferir edição, condições de reprodução, atribuição, formato e eventuais permissões. https://www.nepa.unicamp.br/taco/

### TBCA / USP
Fonte nacional importante. Conferir termos, limites de reprodução e autorização necessária para uso comercial. Não copiar em lote antes da revisão. https://www.tbca.net.br/

### USDA FoodData Central
Possui categorias de dados distintas e publica os dados em domínio público/CC0 1.0. Usar como complemento, não substituto de referência brasileira. https://fdc.nal.usda.gov/

### Open Food Facts
Pode ajudar em industrializados e códigos de barras. Observar ODbL, atribuição, compartilhamento e qualidade variável. https://world.openfoodfacts.org/terms-of-use

### Fabricantes e rótulos
Guardar origem e data. Não presumir que imagens ou rótulos autorizam redistribuição indiscriminada. Não fazer scraping sem revisar termos.

## Pipeline de ingestão

1. Registrar fonte/licença.
2. Obter dados por canal permitido.
3. Preservar bruto com checksum e data.
4. Importar para staging isolado.
5. Mapear colunas, unidades e IDs.
6. Validar esquema.
7. Normalizar nomes e unidades preservando origem.
8. Detectar duplicata e conflito.
9. Gerar relatório.
10. Revisar anomalias.
11. Publicar nova versão.
12. Manter rollback e histórico.

## Qualidade

Validar campos ausentes, unidade incompatível, energia versus macronutrientes conforme fonte, valores implausíveis, duplicatas, divergência entre versões, falta de licença, porção sem unidade, preparo indefinido e estimativas mal rotuladas.

Anomalia cria fila de revisão, não correção automática silenciosa.

## Ausência

- null/desconhecido não equivale a zero;
- zero só quando a fonte declarar valor zero de acordo com sua metodologia;
- não preencher ausências para facilitar soma;
- total indica cobertura;
- se algum item tem nutriente ausente, o total desse nutriente é incompleto;
- interpolação somente com método, justificativa e aprovação.

## Industrializados

Separar marca, nome comercial, porção de rótulo, porção padrão, base por 100 g/100 ml, país e data. Mudança de fórmula não sobrescreve histórico. Código de barras aponta candidato, não prova identidade.

## Medidas caseiras

Guardar nome, quantidade, unidade, peso/volume, alimento específico, preparo, referência e qualidade. “Uma colher” não é medida universal.

## Busca

Normalização de acento, sinônimos, tolerância a erros, prefixos e relevância. Priorizar resultado exato, preparo correspondente e fonte validada. Não ocultar marca ou genérico; permitir filtrar.

## Versionamento

Catálogo publicado é imutável. Dieta publicada referencia valores/versões vigentes na época. Atualização não altera retroativamente o plano.

## Atualização

Job importa, compara, valida e gera relatório. Não publica fonte nova automaticamente. Responsável aprova alterações críticas.

## Critérios de aceite

100% dos registros publicados têm fonte/licença; nutrientes têm unidade e status; ausência não vira zero; alterações preservam versão; amostra é revisada pelo nutricionista; pipeline é reproduzível.
