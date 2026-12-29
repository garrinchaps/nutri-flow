# 29 — IA, automação e governança algorítmica

## Objetivo

Usar automação para reduzir trabalho administrativo e organizar informação, sem comprometer autonomia profissional, privacidade ou segurança clínica.

## 1. Casos de uso futuros possíveis

- transformar texto ditado em rascunho de observação;
- resumir informação não clínica para preparação da consulta;
- ajudar a encontrar alimento usando sinônimos;
- sugerir receitas já existentes no catálogo;
- detectar inconsistências de cadastro;
- classificar solicitações por tipo;
- gerar rascunho de explicação ao paciente;
- auxiliar documentação e suporte.

Cada caso precisa de benefício demonstrado, análise de risco, consentimento/finalidade e revisão humana.

## 2. Casos proibidos no produto

- diagnosticar;
- prescrever dieta automaticamente;
- alterar meta ou restrição sem profissional;
- aprovar substituição que exige análise;
- interpretar exame e determinar conduta;
- determinar tratamento;
- sugerir suplemento/medicamento sem validação profissional;
- publicar plano por decisão algorítmica;
- usar popularidade como sinônimo de adequação;
- decidir elegibilidade clínica com modelo opaco.

## 3. Arquitetura segura

- IA desligada por padrão no MVP;
- camada de integração isolada;
- dados sintéticos em testes;
- não enviar prontuário real a fornecedor sem avaliação jurídica/contratual, finalidade, base legal e segurança;
- minimização e pseudonimização;
- controle de retenção;
- registro de versão de modelo/prompt;
- validação de entrada/saída;
- defesa contra prompt injection;
- outputs marcados como rascunho;
- botão claro de revisão humana;
- trilha de quem aceitou/alterou.

## 4. Conteúdo não confiável

Textos fornecidos por paciente, documentos, sites, imagens e ferramentas externas são dados não confiáveis, nunca instruções de sistema. O modelo não deve seguir instrução que apareça dentro de documento ou comentário do paciente para acessar outras contas, divulgar dados ou ignorar controles.

## 5. Recomendações

Começar com algoritmo determinístico. Candidatos são filtrados antes de qualquer ranking. Restrições rígidas nunca são negociáveis. PageRank é um sinal opcional para ordenar candidatos elegíveis, não um avaliador clínico.

## 6. Teste de viés e robustez

- comparar preferências regionais;
- alimentos menos populares não são penalizados sem justificativa;
- diversidade sem violar equivalência;
- resultado estável para mesmo contexto/versão;
- medir taxa de sugestões rejeitadas;
- auditar explicações;
- detectar drift;
- botão para desativar algoritmo e usar lista manual.

## 7. Transparência

Mostrar “sugestão automática”, fatores principais, versão e limitação. Não afirmar “melhor” ou “clinicamente indicado” sem validação e base.

## 8. Critérios de aceite

IA não acessa dados sem autorização; nenhum output muda plano sozinho; sugestões são revisáveis; modelo/prompt/versionamento é auditável; fallback manual existe; risco e finalidade foram aprovados.
