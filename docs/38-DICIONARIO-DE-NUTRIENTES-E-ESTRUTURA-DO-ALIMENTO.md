# 38 — Dicionário de nutrientes e estrutura completa do alimento

## 1. Objetivo

Definir uma representação consistente para alimentos, preparações, produtos de marca, porções e nutrientes. A meta não é afirmar que cada alimento terá todos os nutrientes medidos; é ter estrutura capaz de armazenar o que a fonte realmente fornece, identificar ausências e mostrar qualidade sem inventar números.

## 2. Princípio essencial

“Banco completo” significa:
- categorias de nutrientes abrangentes;
- alimentos e preparos bem identificados;
- fontes e licenças rastreáveis;
- valores com unidade, base e método;
- cobertura explícita;
- atualizações controladas;
- nenhum campo ausente mascarado como zero.

Não significa que todos os compostos existam para todos os alimentos.

## 3. Entidade alimentar

Cada alimento deve guardar:
- ID interno estável;
- IDs originais das fontes;
- nome preferencial;
- nomes alternativos e regionais;
- país/locale;
- categoria e subcategoria;
- genérico, ingrediente, preparação ou produto de marca;
- espécie/variedade quando a fonte fornece;
- estado/preparo: cru, cozido, assado, grelhado, frito, drenado, seco, reconstituído etc.;
- parte comestível;
- presença de casca/semente/osso quando relevante;
- método de preparo e condições;
- base de composição: 100 g, 100 ml, unidade declarada ou porção de rótulo;
- peso/volume da porção;
- medidas caseiras;
- origem, licença e atribuição;
- data de fonte e importação;
- versão;
- qualidade e revisão;
- status ativo/retirado;
- notas de interpretação.

## 4. Dicionário de nutrientes

Manter tabela canônica versionada de nutrientes, com:
- código interno;
- identificador externo (por fonte);
- nome pt-BR;
- sinônimos;
- nome científico/inglês quando útil;
- grupo;
- unidade canônica;
- unidades alternativas permitidas;
- fator de conversão;
- base de expressão;
- método de análise;
- precisão e limites;
- referência metodológica;
- se é nutriente, composto, energia ou outro atributo;
- estado de validação.

Não mapear dois conceitos diferentes apenas porque possuem nomes parecidos.

## 5. Grupos nutricionais que o modelo deve suportar

### Energia
- energia em kcal;
- energia em kJ;
- fonte/metodologia da energia.

### Macronutrientes
- proteína;
- carboidrato total;
- gordura total;
- água;
- álcool, quando disponível e pertinente;
- fibra alimentar total;
- cinzas, quando fonte fornece.

### Carboidratos e fibras
Suportar componentes como açúcares totais, açúcares específicos, amido e frações de fibra quando a fonte disponibilizar. Registrar método e definição. Não somar subcomponentes duas vezes dentro do total.

### Lipídios
Suportar gordura saturada, monoinsaturada, poli-insaturada, trans e ácidos graxos individuais quando a fonte disponibilizar. Registrar se a fonte apresenta fração por diferença ou análise direta.

### Proteínas e aminoácidos
Suportar aminoácidos individuais e totais quando disponíveis. Não inferir perfil completo a partir de proteína total sem método e fonte.

### Vitaminas
Suportar vitaminas lipossolúveis e hidrossolúveis, formas químicas e equivalentes quando definidos pela fonte. Não converter retinol, carotenoides, folato, niacina ou outras formas sem fator oficial/contextual e documentação.

### Minerais e eletrólitos
Suportar minerais e elementos como cálcio, ferro, magnésio, fósforo, potássio, sódio, zinco e outros disponibilizados pelas fontes. Guardar µg/mg/g corretamente. Não inferir biodisponibilidade sem fonte.

### Outros componentes
Suportar cafeína, fitoquímicos, compostos bioativos, ácidos orgânicos, colesterol, polióis e outros atributos se existirem em fonte autorizada. Não misturar composição, alegação de marketing e dado analítico.

### Atributos não nutricionais
- densidade energética calculada;
- índice/carga glicêmica se fonte robusta e metodologia documentada;
- alergênicos declarados;
- aditivos;
- categoria NOVA/processamento ou classificação semelhante somente com método e fonte definidos;
- informações de rótulo;
- custo/preço informado pelo usuário, sem tratar preço como dado nutricional.

Cada atributo deve ter estado: medido, calculado, estimado, declarado em rótulo, derivado ou ausente.

## 6. Dados de marca e rótulo

Separar:
- nome comercial;
- marca;
- fabricante;
- país;
- código de barras;
- lote/versão quando informado;
- porção do rótulo;
- tabela nutricional original;
- por 100 g/100 ml, se declarada/calculada com método;
- ingredientes;
- alergênicos declarados;
- data de coleta;
- imagem do rótulo e licença;
- mudança histórica de fórmula.

Rótulos podem ter regras legais de arredondamento e tolerância. Exibir como informação de rótulo, não como análise laboratorial.

## 7. Porções e medidas

Uma porção precisa ser específica ao alimento e ao preparo. Campos:
- nome da medida;
- tamanho (rasa/cheia, pequena/média/grande quando houver fonte);
- quantidade;
- unidade;
- gramas/ml equivalentes;
- fonte;
- método;
- nível de confiança;
- país/locale;
- data/versão.

A mesma “colher de sopa” não pode ter o mesmo peso para arroz, óleo, farinha e pasta sem referência específica.

## 8. Qualidade por nutriente

Cada valor pode ter estado:
- validado por fonte oficial;
- importado de fonte autorizada;
- declarado em rótulo;
- cadastrado manualmente;
- calculado a partir de ingredientes;
- estimado por método;
- desconhecido;
- em revisão;
- contestado.

Qualidade não é número universal único. Exibir origem e status em linguagem simples.

## 9. Cobertura e totais

Em dieta, refeição ou receita:
- total de nutrientes conhecidos;
- quais nutrientes ausentes;
- percentual de itens com dado para cada nutriente;
- status de total;
- fonte e versão usadas.

Nunca chamar um total de “completo” se existe item relevante sem valor. Não converter missingness em zero, nem no banco, nem no cálculo, nem no PDF.

## 10. Busca e descoberta

Filtros:
- categoria;
- preparo;
- país;
- marca/genérico;
- fonte/qualidade;
- porção caseira;
- código de barras;
- dados completos/parciais;
- favoritos;
- recentes;
- alimentos customizados do consultório.

Ranking de busca:
1. correspondência exata;
2. preparo e variante exatos;
3. fonte e qualidade;
4. sinônimos;
5. uso recente/favorito como desempate;
6. relevância contextual.

Popularidade jamais deve substituir correspondência correta.

## 11. Cadastro e revisão

Paciente pode reportar erro, mas não publicar alteração. Nutricionista pode criar registro privado. Curador da base pode propor atualização global. Alteração nutricional global requer fonte/licença, relatório de diffs e revisão.

## 12. Critérios de aceite

- todos os valores têm unidade, base, fonte e estado;
- categorias de nutrientes suportadas com dicionário versionado;
- null permanece null;
- conversões são documentadas;
- produtos de marca são versionados;
- totais mostram cobertura;
- origem/licença é consultável;
- alterações não mudam planos publicados retroativamente.
