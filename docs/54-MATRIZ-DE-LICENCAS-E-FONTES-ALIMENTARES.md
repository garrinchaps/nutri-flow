# 54 — Matriz de licenças e governança de fontes alimentares

**Data de verificação das páginas citadas:** 29/12/2026.
**Status:** avaliação documental preliminar; não é parecer jurídico nem autorização automática de incorporação.
**Objetivo:** distinguir acesso público, consulta online, uso em cálculo, cópia local, redistribuição, alteração e exploração comercial. Uma base ser gratuita ou consultável na web não significa que possa ser copiada, modificada, revendida ou embutida em um produto comercial.

## 1. Regra de decisão

Nenhuma fonte entra no catálogo publicável até que a equipe registre, por fonte e por tipo de dado:

1. titular e origem;
2. documento oficial de licença/termos e data de consulta;
3. versão/edição específica;
4. modalidade de acesso permitida (web, API, download, arquivo);
5. permissão para uso em software/produto digital;
6. permissão para uso comercial, inclusive em sistema usado por consultório pago ou SaaS;
7. permissão para cache, armazenamento local, indexação e cópia;
8. permissão para normalização, transformação, combinação e criação de base derivada;
9. obrigação de atribuição, aviso, link e texto de licença;
10. obrigação de disponibilizar melhorias/derivados ou compartilhar sob mesma licença;
11. direitos separados de fotos, marcas, rótulos e descrições;
12. limites de API, chave, frequência, quota e disponibilidade;
13. processo de atualização, retirada e correção;
14. decisão, responsável e eventual autorização escrita.

**Separar modalidades:** visualizar no navegador, consultar por API, copiar para staging, manter cache, incorporar ao catálogo, mostrar no app, incluir em PDF e redistribuir um dump são operações diferentes. A autorização para uma delas não comprova as demais.

## 2. Matriz preliminar das fontes candidatas

| Fonte | O que a página oficial informa | Implicação inicial para NutriFlow | Estado proposto |
|---|---|---|---|
| TACO / NEPA-UNICAMP | A orientação oficial do NEPA diz que a base da TACO, 4ª edição revisada e ampliada, pode ser utilizada por terceiros em aplicativos, plataformas e ferramentas para consulta, busca e cálculos nutricionais, com atribuição e referência bibliográfica; não é necessário procedimento adicional de licenciamento nas condições descritas. A fonte não deve ser apresentada como produto original do aplicativo. | Candidata prioritária para uso no aplicativo e cálculo, observando edição exata, atribuição visível, referência, integridade do dado e responsabilidade do NutriFlow pelo processamento e resultado. Não inferir que qualquer arquivo de terceiros chamado “TACO” seja uma cópia autorizada/íntegra. | **CANDIDATA LIBERADA COM CONDIÇÕES PUBLICADAS** — validar arquivo/edição, atribuição e forma de incorporação antes do primeiro carregamento. |
| TBCA / USP / FoRC | O site oficial informa que a divulgação é incentivada sem fins comerciais; para fins comerciais, é necessário contatar os coordenadores. Também declara que não é permitida reprodução total ou parcial do material, comercialização ou alteração total/parcial. O site informa que, quando os dados são usados para cálculo de informação nutricional, a citação da fonte é dispensada; isso não deve ser interpretado como autorização ampla para reprodução, cache ou uso comercial. | A consulta pública não autoriza presumir que seja permitido copiar a base para o NutriFlow, manter réplica local, redistribuir registros ou usá-la em um produto comercial. O projeto precisa esclarecer por escrito qual operação pretendida é permitida, inclusive para software de apoio ao atendimento profissional e futura cobrança. | **BLOQUEADA PARA INCORPORAÇÃO COMERCIAL/REPLICAÇÃO ATÉ ESCLARECIMENTO ESCRITO** — contactar os coordenadores e arquivar resposta/termo aplicável. Não fazer ingestão em lote enquanto isso. |
| USDA FoodData Central | O guia oficial informa que os dados do FoodData Central são domínio público e publicados sob CC0 1.0; solicita atribuição como fonte. A API exige chave data.gov, o titular deve protegê-la, e o limite padrão informado é 1.000 requisições por hora por IP, sujeito a bloqueio temporário quando excedido. | Candidata forte para complemento e validação cruzada. Usar dados/arquivos versionados; atribuir fonte conforme recomendação; proteger API key no servidor; respeitar limites e tratar 429/retry. Não confundir disponibilidade CC0 dos dados com licença de imagens de terceiros, marcas, interface ou outros conteúdos externos. | **CANDIDATA LIBERADA PARA DADOS FDC SOB CC0, COM CONTROLES DE API E PROVENIÊNCIA** — confirmar data type, versão e escopo de cada registro. |
| Open Food Facts | A documentação oficial distingue a base sob Open Database License (ODbL), conteúdos individuais sob Database Contents License (DBCL) e fotos de produtos sob Creative Commons Attribution-ShareAlike. A documentação também alerta que os dados são enviados voluntariamente e não têm garantia de precisão, completude ou confiabilidade. | Útil como fonte auxiliar para identificação de industrializados, EAN e rótulos, mas requer atribuição, análise de share-alike para base derivada, tratamento separado de fotos e validação do dado do produto exato. Não tratá-la como fonte analítica clínica primária nem incorporar automaticamente suas quantidades a cálculo publicado. | **CONDICIONAL** — revisar impacto ODbL/DBCL e imagens com especialista competente; usar como pista de identificação, com confirmação de rótulo e revisão humana. |
| Rótulo/fabricante | O NutriFlow pode receber informação declarada em embalagem, ficha técnica ou fonte oficial do fabricante; direitos de texto, marca, foto e documento podem ser diferentes. | Armazenar somente o necessário; registrar marca, produto, país, lote/versão quando disponível, data, porção, unidade, origem e imagem/autorização. Rótulo não substitui análise laboratorial e não deve ser tratado como dado universal da categoria. | **CONDICIONAL POR ITEM** — confirmar origem, correspondência e direitos de uso de imagem/documento. |

As classificações são estados de trabalho, não parecer jurídico. A equipe deve revisar novamente a página oficial e o texto legal da licença antes da incorporação efetiva.

## 3. Leitura específica das fontes

### 3.1 TACO / NEPA-UNICAMP

Página oficial de orientação para utilização e reprodução:
https://nepa.unicamp.br/publicacoes/

A orientação publicada em 2026 afirma expressamente a possibilidade de uso da base TACO, 4ª edição revisada e ampliada, por terceiros para aplicativos, plataformas digitais e ferramentas de consulta/busca/cálculo, com a atribuição e referência bibliográfica indicadas.

Implementação recomendada:
- armazenar a referência exata da edição e a data de aquisição/consulta;
- manter nome NEPA/UNICAMP e referência bibliográfica na tela de fonte/metodologia e documentação técnica;
- não apresentar os dados como desenvolvidos originalmente pelo NutriFlow;
- preservar os valores originais e registrar qualquer transformação por nutriente;
- não misturar registros de outra edição ou de cópia não identificada com o conjunto atribuído à TACO;
- manter responsabilidade do NutriFlow pela qualidade de importação, interpretação, cálculo e apresentação;
- se a utilização pretendida for diferente da abrangida pela orientação publicada, pedir esclarecimento ao NEPA.

O texto de orientação é mais específico e atual para aplicativos que a simples leitura da capa de um PDF antigo; guardar ambos quando necessário, mas dar prioridade à orientação vigente para definir o uso autorizado.

### 3.2 TBCA / USP / FoRC

Página oficial:
https://www.tbca.net.br/

A página oficial apresenta condições que precisam ser tratadas separadamente:
- acesso e consulta online;
- divulgação sem fins comerciais, com citação;
- necessidade de contatar coordenadores para fins comerciais;
- proibição declarada de reprodução total/parcial, comercialização e alteração do material;
- dispensa de citação quando os dados são usados para cálculo de informação nutricional.

Não inferir que a dispensa de citação em cálculo revogue as demais condições de reprodução/comercialização. Também não inferir que consultar a TBCA pela interface web permite:
- copiar todo o catálogo;
- criar uma réplica local;
- distribuir arquivo convertido;
- expor os registros por API própria;
- alterar ou mesclar dados em catálogo proprietário;
- incluir a base em produto cobrado.

Ação bloqueadora:
1. descrever ao coordenador o contexto de NutriFlow: software de apoio profissional, consultório individual inicial, possível oferta comercial/SaaS no futuro;
2. listar exatamente as operações pretendidas: consulta online, uso de valores em cálculos, cache, armazenamento local, transformação, exibição e exportação;
3. pedir confirmação escrita de cada operação e condições de atribuição/redistribuição;
4. guardar resposta/contrato e versão consultada;
5. só então alterar o estado de bloqueio.

### 3.3 USDA FoodData Central

Guia oficial da API:
https://fdc.nal.usda.gov/api-guide/

FAQ e documentação:
https://fdc.nal.usda.gov/faq/

Orientações:
- CC0 aplica-se aos dados disponibilizados pelo FoodData Central; manter a atribuição recomendada;
- cada data type (Foundation Foods, FNDDS, Branded Foods, SR Legacy etc.) tem finalidade, origem, campos e atualização diferentes;
- não colapsar todos os data types numa única categoria de confiança;
- guardar fdcId, dataType, publicação/versão, data de captura, unidade/base e payload bruto permitido;
- API key somente no backend/secret manager, nunca no navegador, repositório, logs ou screenshots;
- respeitar rate limit documentado, observar headers e tratar HTTP 429;
- cachear com política documentada quando permitido, para reduzir latência e dependência externa;
- preservar histórico de versão e não atualizar planos publicados retroativamente;
- distinguir valores analíticos, calculados, estimados e dados de produtos de marca;
- imagem, marca e demais conteúdos de terceiros precisam de avaliação própria; CC0 dos dados não torna todos os ativos associados livres.

### 3.4 Open Food Facts

Documentação oficial de licença:
https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/tutorials/license-be-on-the-legal-side/

Documentação oficial da API:
https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/

Licenças indicadas pela documentação:
- base de dados: Open Database License (ODbL);
- conteúdos individuais: Database Contents License (DBCL);
- fotos de produtos: Creative Commons Attribution-ShareAlike.

Consequências que exigem análise:
- separar o catálogo proprietário/canônico do NutriFlow de qualquer cópia ou base derivada de Open Food Facts;
- não assumir que combinar dados em um banco privado elimina obrigações da ODbL;
- obter orientação competente sobre atribuição, share-alike, disponibilização de base derivada e impacto em propriedade/segredo do banco;
- armazenar origem e identificador OFF em cada campo importado;
- separar direitos de fotografia dos direitos do texto/dados;
- não apresentar imagem como livre de direitos de marca/elementos gráficos;
- marcar a origem colaborativa e a ausência de garantia de precisão/completude;
- usar o código de barras como identificador candidato, conferindo produto, país, formulação, porção e rótulo atual;
- exigir revisão humana antes de um valor alimentar ser considerado adequado para cálculo clínico.

Para o MVP, pode ser mais seguro começar sem importar fotos e utilizar OFF somente como fonte auxiliar de descoberta, até a equipe definir a governança de dados derivados.

## 4. Registro de fonte por nutriente

A licença global de uma base não substitui proveniência granular. Para cada nutriente, preservar:
- source_id e nome da organização;
- dataset e dataType;
- versão/edição;
- identificador original do alimento;
- identificador/versão do nutriente;
- valor e unidade originais;
- base de referência (100 g, 100 ml, porção etc.);
- método, se fornecido;
- data de captura;
- hash/checksum do arquivo ou evidência de origem quando aplicável;
- licença/termos e versão consultada;
- transformações realizadas;
- qualidade e estado de revisão;
- responsável pela aprovação;
- status de comercialização/redistribuição.

Não transferir apenas o valor numérico para o catálogo canônico e descartar a origem.

## 5. Separação entre dados, fotos, marcas e conteúdo

Manter entidades/artefatos distintos para:
- composição nutricional;
- identificação comercial de produto;
- marca e código de barras;
- rótulo/ficha técnica;
- foto do produto;
- imagem genérica de alimento;
- texto, descrição e instruções;
- contribuições de usuário.

Cada tipo pode ter titular, licença, finalidade e prazo diferentes. Uma autorização para usar dados nutricionais não autoriza reproduzir foto ou logotipo.

Não usar scraping de sites de supermercado, fabricantes, aplicativos concorrentes ou bases sem revisar termos e direitos específicos.

## 6. Política de ingestão

Antes de qualquer ingestão:
1. registrar a fonte e a licença;
2. aprovar modalidade de acesso e uso;
3. registrar a edição/versão;
4. armazenar evidência de licença e data;
5. obter dado por canal permitido;
6. preservar bruto com checksum;
7. importar para staging isolado;
8. separar informações por campo/fonte;
9. validar schema e unidades;
10. criar relatório de qualidade e duplicatas;
11. marcar registros bloqueados quando licença, origem ou preparo forem ambíguos;
12. obter revisão técnica e clínica aplicável;
13. publicar uma versão controlada;
14. manter rollback, histórico e processo de retirada.

Sem aprovação de licença, a fonte não pode aparecer como disponível para uso em cálculo publicado, ainda que tenha sido possível baixar o arquivo.

## 7. Política de atualização e retirada

Se a fonte alterar licença, remover dados, corrigir valores ou mudar API:
- registrar data e diff;
- identificar registros, cálculos e planos afetados;
- avaliar se a mudança afeta somente dados futuros ou também uso contínuo;
- bloquear novas importações quando necessário;
- não alterar snapshot de planos já publicados;
- documentar eventual retirada e substituição;
- comunicar o nutricionista quando houver risco de cálculo;
- executar golden cases e revisão antes de republicar.

## 8. Decisões abertas associadas

| ID | Decisão | Bloqueio |
|---|---|---|
| SRC-01 | Aprovar uso de TACO, edição e forma de atribuição | Bloqueia ingestão da cópia específica até verificação |
| SRC-02 | Obter confirmação escrita para operações comerciais com TBCA | Bloqueia replicação, redistribuição e uso comercial não esclarecido |
| SRC-03 | Selecionar dataTypes FDC para o catálogo mínimo | Bloqueia integração FDC até mapear semântica e versão |
| SRC-04 | Definir estratégia de ODbL/DBCL e eventual base derivada OFF | Bloqueia incorporação ampla/local de OFF até revisão |
| SRC-05 | Definir política separada para imagens/rotulagem | Bloqueia redistribuição de imagens sem direitos documentados |
| SRC-06 | Definir política de cache/armazenamento e retenção por fonte | Bloqueia replicação/caching quando termos não forem claros |
| SRC-07 | Definir processo de aviso, correção e retirada de fonte | Bloqueia operação confiável sem responsável e histórico |

Responsáveis por aprovar:
- responsável de dados: proveniência, formato e integração;
- nutricionista: adequação alimentar e interpretação;
- responsável técnico: segurança, implementação e rastreabilidade;
- titular/controlador do produto e assessoria competente: licença, uso comercial, contratos e risco legal.

## 9. Critérios de aceite antes do primeiro catálogo

- [ ] Cada fonte tem registro de termos/licença com URL e data.
- [ ] A modalidade de uso está explicitamente aprovada.
- [ ] Fonte, edição, versão e data de captura são armazenadas.
- [ ] Permissão comercial, armazenamento, modificação e redistribuição foram avaliadas separadamente.
- [ ] TBCA não é copiada/embutida até esclarecimento escrito.
- [ ] TACO é apresentada com atribuição e referência exigidas.
- [ ] FDC mantém chave no backend e respeito aos limites de API.
- [ ] OFF está isolada de imagens e de fontes canônicas, com avaliação ODbL/DBCL.
- [ ] Cada nutriente mantém sua própria origem.
- [ ] Dados desconhecidos não viram zero.
- [ ] Preparação, densidade, base e porção são compatíveis.
- [ ] Nutricionista revisou amostra e casos críticos.
- [ ] Snapshot publicado é reproduzível e imutável.
- [ ] Existe procedimento de correção e retirada da fonte.

## 10. Fontes oficiais consultadas

- NEPA/UNICAMP — Orientações de utilização e reprodução da TACO: https://nepa.unicamp.br/publicacoes/
- TBCA/USP — Condições de utilização e citação: https://www.tbca.net.br/
- USDA FoodData Central — API Guide/licensing/rate limits: https://fdc.nal.usda.gov/api-guide/
- USDA FoodData Central — FAQ: https://fdc.nal.usda.gov/faq/
- Open Food Facts — License guidance: https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/tutorials/license-be-on-the-legal-side/
- Open Food Facts — API and data quality notice: https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/
- ODbL: https://opendatacommons.org/licenses/odbl/1-0/
- DBCL: https://opendatacommons.org/licenses/dbcl/1-0/
- Creative Commons BY-SA 3.0: https://creativecommons.org/licenses/by-sa/3.0/

Páginas consultadas em 29/12/2026. Termos, versões, APIs e legislação podem mudar; rever imediatamente antes da integração e de cada lançamento.

## 11. Relação com outros documentos

Complementa docs/03, 06, 14, 38, 48, 50 e 53. Desenvolve a decisão de fontes da Issue #3 e a governança do modelo alimentar da Issue #34.

**Regra final:** não converter acesso público em permissão presumida. Um registro nutricional só entra no produto quando sua origem, seus direitos, seu significado e sua qualidade forem conhecidos.
