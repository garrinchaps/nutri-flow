# 30 — Internacionalização e localização

## Objetivo

Construir primeiro para o contexto brasileiro, mas evitar decisões que tornem expansão futura desnecessariamente difícil. “Produto global” exige adaptação real, não tradução automática de rótulos.

## 1. Primeiro mercado

- idioma pt-BR;
- datas e horários brasileiros;
- fuso configurável;
- separador decimal por vírgula na interface;
- unidade métrica como padrão;
- medidas caseiras brasileiras;
- alimentos e preparos locais;
- nomenclatura regional e sinônimos;
- moeda BRL apenas se houver módulo financeiro;
- dados e privacidade conforme lei aplicável.

## 2. Modelo preparado para múltiplos países

Separar:
- locale;
- país;
- idioma;
- unidade preferida;
- fuso;
- calendário;
- formatos numéricos;
- catálogo local;
- fonte alimentar;
- normas profissionais;
- política de privacidade;
- moeda.

Não assumir que uma porção, colher ou rótulo é igual em todo país.

## 3. Conteúdo alimentar por região

Um alimento pode ter nomes, preparos e composição diferentes conforme país. Guardar sinônimos regionais e locale de fonte. Não mesclar sem evidência.

## 4. Idiomas futuros

Português brasileiro primeiro. Inglês e espanhol somente quando existirem usuários e revisores que validem tradução técnica e cultural. Não traduzir nomes científicos, unidades ou termos de norma incorretamente.

## 5. Critérios de aceite

Interface não contém datas/unidades hardcoded; conteúdo de alimento mantém origem regional; traduções podem ser revisadas; regra local pode mudar sem duplicar todo o código.
