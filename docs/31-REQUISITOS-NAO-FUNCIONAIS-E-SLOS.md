# 31 — Requisitos não funcionais e SLOs

## 1. Usabilidade

- tarefas comuns com fluxo curto;
- feedback de salvamento;
- recuperação de erros;
- linguagem adequada ao perfil;
- interfaces responsivas;
- acessibilidade WCAG 2.2 AA como alvo;
- foco e teclado;
- leitor de tela.

## 2. Desempenho

Definir orçamento por operação e medir em dispositivo/rede reais:
- carregamento do dashboard;
- busca de alimentos;
- abertura de paciente;
- edição de refeição;
- recálculo;
- autosave;
- geração de PDF;
- envio de mensagem.

Metas iniciais para protótipo: busca local aquecida p95 < 500 ms; recálculo de refeição típica < 300 ms; LCP p75 < 2,5 s em rede representativa. Ajustar depois de benchmarks reais. Não prometer números sem telemetria.

## 3. Disponibilidade e confiabilidade

SLO inicial proposto após piloto:
- disponibilidade mensal 99,5% com manutenção documentada;
- sucesso de autosave > 99,9% nas condições cobertas;
- 0 perda de plano publicado;
- 0 acesso cruzado conhecido;
- backup restaurado periodicamente.

Estabelecer RPO/RTO com o responsável do consultório e fornecedor.

## 4. Escalabilidade

Começar para consultório individual. Suportar crescimento por paginação, índices, filas e cache por versão. Não implementar microserviços por antecipação.

## 5. Observabilidade

Métricas por operação, status, latência e falha. Não capturar texto clínico. Sanitizar IDs e metadados. Traces não devem carregar payload.

## 6. Compatibilidade

Navegadores atuais suportados e PWA em iOS/Android. Testar devices modestos, viewport estreito, zoom e conexão ruim. Documentar browsers oficialmente suportados.

## 7. Recuperação

Rascunhos recuperáveis. Plano publicado imutável. Backups criptografados. Teste de restore em ambiente separado. Runbook.

## 8. Manutenibilidade

Código tipado, módulos de domínio, interfaces documentadas, testes, ADRs, lint e atualização dependências. Evitar abstração prematura e pacote desnecessário.

## 9. Critérios de aceite

Métrica coleta sem dado sensível, SLO tem fonte e janela, restauração testada, UI não quebra em telas pequenas e falhas não corrompem planos.
