# 20 — Receitas, biblioteca culinária e lista de compras

## 1. Objetivo

Transformar receitas em objetos reutilizáveis e calculáveis, não apenas textos anexados. A receita deve poder entrar no plano, ser entendida pelo paciente, gerar compras e preservar composição nutricional com proveniência.

## 2. Campos da receita

- nome e descrição;
- categoria/refeição;
- autoria e fonte;
- direitos/licença da receita e imagem;
- ingredientes;
- quantidade e unidade;
- estado do ingrediente;
- preparo;
- rendimento final;
- porções;
- tamanho de porção;
- tempo ativo/total;
- equipamentos;
- dificuldade;
- instruções numeradas;
- armazenamento/reaquecimento quando fornecido por fonte autorizada;
- alergênicos e avisos cadastrados;
- tags;
- foto licenciada ou própria;
- versão e data.

## 3. Busca e filtros

Pesquisar por:
- ingrediente incluído;
- ingrediente excluído;
- categoria/refeição;
- tempo de preparo;
- equipamento;
- cozinha/região;
- porções;
- tags alimentares configuradas;
- alergênicos/restrições;
- intervalo de energia/macros/micros disponíveis;
- ingredientes que o paciente tem em casa, se informado.

Filtros devem ser claros. Um filtro de alergênico precisa operar de modo conservador e considerar ingredientes compostos, marcas e qualidade do cadastro. “Sem ingrediente conhecido” não equivale a garantia de ausência de traços.

## 4. Cálculo da receita

- somar nutrientes dos ingredientes com suas quantidades;
- aplicar fator de parte comestível e rendimento somente quando disponível e documentado;
- calcular por receita e por porção;
- guardar composição original e resultado;
- manter nutrientes ausentes como ausentes;
- exibir cobertura do cálculo;
- qualquer mudança de ingrediente/quantidade gera nova versão.
- não apresentar valor nutricional de foto/IA como verdade.

## 5. Reutilização

- adicionar receita completa a uma refeição;
- ajustar porção mantendo fator de escala;
- adaptar com ingrediente substituto apenas quando regra aprovada;
- duplicar e criar versão própria;
- compartilhar com paciente;
- salvar em coleção do nutricionista;
- filtrar por receitas usadas recentemente.

## 6. Lista de compras

Geração automática a partir do plano e período:
1. escolher dias/refeições incluídos;
2. coletar ingredientes;
3. consolidar duplicatas por identidade e unidade válida;
4. converter unidades somente com fator conhecido;
5. separar itens sem conversão segura;
6. agrupar por categoria;
7. mostrar quantidades totais e origem;
8. permitir marcar comprado e adicionar item manual;
9. imprimir ou exportar PDF.

Não somar “uma unidade” com “120 g” sem fator específico. Não arredondar para quantidade enganosa. O paciente pode ajustar quantidades de compra sem alterar a prescrição.

## 7. Direitos autorais

Não copiar receitas, textos ou imagens de portais sem permissão/licença. Fonte da receita e direito de redistribuição devem ser registrados. Conteúdo gerado por usuário pertence conforme termos futuros, mas deve ter atribuição e status de revisão.

## 8. Critérios de aceite

Receita versionada, ingredientes com origem, cálculo reproduzível, instruções simples, licença registrada, lista de compra consolida apenas unidades compatíveis e o usuário pode marcar compra sem alterar o plano alimentar.
