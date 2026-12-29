# 42 — Captura de alimentos, código de barras e leitura de rótulos

## 1. Objetivo

Facilitar a atualização de alimentos industrializados sem transformar OCR ou código de barras em fonte automaticamente confiável.

## 2. Código de barras

- paciente/nutricionista escaneia código;
- sistema consulta fonte autorizada;
- apresenta candidatos com nome, marca, país e versão;
- permite confirmar embalagem exata;
- informa fonte e data;
- permite reportar item incorreto;
- não altera automaticamente alimento prescrito.

Código identifica um produto candidato; não garante composição atual nem correspondência da embalagem.

## 3. Leitura de rótulo

Fluxo:
1. capturar foto ou enviar imagem;
2. detectar campos possíveis;
3. apresentar texto extraído;
4. mostrar confiança por campo;
5. comparar com porção e unidade;
6. usuário revisa;
7. revisor aprova registro;
8. publicar em versão.

OCR/IA é assistência de digitação, não validação nutricional. Se a imagem estiver ilegível, campo não confirmado fica vazio. Não inferir valores ausentes.

## 4. Dados a extrair

- nome do produto;
- marca/fabricante;
- tamanho da porção;
- energia;
- carboidratos/açúcares;
- proteínas;
- gorduras/saturadas/trans;
- fibras;
- sódio;
- ingredientes;
- alergênicos declarados;
- lote/data/país quando visível.

O conjunto depende da legislação de rotulagem e do rótulo real. Não assumir que todos campos são obrigatórios ou comparáveis internacionalmente.

## 5. Foto de refeição (futuro)

O paciente pode enviar foto voluntariamente para diário ou comunicação. Não usar imagem para estimar gramas, calorias ou micronutrientes como valor final sem validação. Se houver estimativa experimental:
- rotular como estimativa;
- explicar limitações;
- pedir confirmação;
- não alterar plano;
- não inferir diagnóstico;
- remover metadados desnecessários e proteger imagem.

## 6. Imagens e direitos

- não reutilizar fotos de terceiros sem licença;
- evitar imagens de pacientes para publicidade;
- gerar assets demonstrativos sem simular resultados reais;
- registrar origem e direitos;
- apagar EXIF/metadata sensível quando apropriado.

## 7. Revisão e atualização

- registros identificados por marca e versão;
- alteração de rótulo cria nova versão;
- histórico mantém composição anterior;
- notificar o nutricionista se alimento usado em plano tiver alteração relevante;
- não mudar silenciosamente plano publicado.

## 8. Critérios de aceite

Captura gera rascunho, não publicação. Cada campo extraído é revisável. Produto e embalagem são confirmados. Dado incerto permanece pendente. Fotos permanecem privadas e não viram prescrição automática.
