# 48 — Registro de decisões abertas e evidências necessárias

**Status:** registro de trabalho; nenhuma opção abaixo está aprovada apenas por aparecer neste documento.
**Objetivo:** tornar visível o que falta decidir, quem deve validar e qual evidência deve sustentar cada decisão antes da implementação ou do piloto.

## 1. Como usar este registro

Cada decisão deve ter:
- identificador estável;
- pergunta objetiva;
- estado atual;
- opções plausíveis;
- critérios de comparação;
- responsável pela recomendação;
- responsável pela aprovação;
- evidência necessária;
- impacto se ficar sem decisão.

Estados permitidos:
- **ABERTA:** não há decisão.
- **EM ANÁLISE:** opções e evidências estão sendo comparadas.
- **PROPOSTA:** existe recomendação, ainda sem aprovação.
- **APROVADA:** responsável competente aprovou e a decisão foi registrada.
- **BLOQUEADA:** depende de informação, contrato, parecer ou teste.
- **SUPERADA:** substituída por decisão posterior, com referência.

Nunca inferir aprovação a partir de um comentário, conversa informal, escolha temporária em protótipo ou preferência de um agente.

## 2. Decisões bloqueadoras antes de dados reais

| ID | Decisão | Estado atual | Quem deve aprovar | Evidência mínima |
|---|---|---|---|---|
| DEC-01 | Escopo exato do MVP | ABERTA | Responsável do produto + nutricionista | Fluxo observado, lista P0/P1/P2 e não-objetivos |
| DEC-02 | Papel das partes na LGPD (controlador, operador, suboperadores) | ABERTA | Controlador do tratamento + assessoria competente | Mapa real de fluxos, contratos e finalidades |
| DEC-03 | Hipóteses legais por finalidade | ABERTA | Controlador + assessoria competente | Inventário de dados e finalidade por operação |
| DEC-04 | Fontes alimentares e direitos de uso | ABERTA | Responsável de dados + revisão jurídica quando necessário | Licença/termos, permissão comercial, redistribuição, cache e atribuição |

**Evidência complementar para DEC-04:** usar docs/54 como triagem das fontes. Em particular, manter TBCA bloqueada para cópia/embutimento comercial até esclarecimento escrito; guardar a orientação NEPA/UNICAMP para TACO; confirmar dataType/versão na FDC; e avaliar obrigações ODbL/DBCL e licença de imagens da Open Food Facts. A matriz é documental e não substitui avaliação jurídica.
| DEC-05 | Responsável clínico e processo de aprovação | ABERTA | Responsável do produto + nutricionista | Nomeação, escopo de revisão, evidências e substituto |
| DEC-06 | Política de dados de menores e representantes | ABERTA | Responsável clínico + privacidade/jurídico | Cenários de uso, representação, permissões e retenção |
| DEC-07 | Regras de cálculo e catálogo mínimo | ABERTA | Nutricionista responsável | Golden cases, fontes/versionamento e aprovação documentada |
| DEC-08 | Autenticação, autorização e isolamento | ABERTA | Responsável técnico + revisor de segurança | Modelo de ameaça, matriz de acesso e testes negativos |
| DEC-09 | Backup, RPO, RTO e retenção | ABERTA | Responsável técnico + responsável operacional | Necessidade do consultório, custo e teste de restauração |
| DEC-10 | Hospedagem, banco, região e suboperadores | ABERTA | Responsável técnico + privacidade/jurídico | Comparação de custo, segurança, região, contrato, backup e saída |
| DEC-11 | Canal de entrega e compartilhamento | ABERTA | Produto + responsável clínico + privacidade | Fluxo app/PWA, link privado, PDF, revogação e teste de acesso |
| DEC-12 | Licença do repositório e política de contribuição | ABERTA | Titular do projeto | Objetivo de publicação, direitos de contribuições e dependências |

Nenhum dado real deve ser carregado enquanto DEC-02 a DEC-09 e DEC-11 não tiverem uma solução aplicável aprovada e testada. A decisão sobre fonte específica também é bloqueadora para aquela fonte.

## 3. Decisões técnicas para a revisão independente

| ID | Pergunta | Critérios de comparação | Resultado exigido |
|---|---|---|---|
| TEC-01 | Qual arquitetura minimiza custo e complexidade no consultório individual? | Simplicidade, isolamento, testabilidade, evolução, custo operacional e lock-in | Recomendação com alternativas e ADR proposto |
| TEC-02 | Qual stack atende experiência web/PWA e manutenção? | Disponibilidade de profissionais, tipagem, acessibilidade, ecossistema, testes, curva de aprendizado | Comparação de pelo menos duas opções reais |
| TEC-03 | Qual banco e estratégia de autorização? | Integridade relacional, políticas de acesso, transações, migrações, backup, observabilidade | Demonstração de um fluxo de autorização completo |
| TEC-04 | Como armazenar arquivos clínicos? | Privacidade, criptografia, URLs temporárias, retenção, malware, custos e restauração | Arquitetura e ameaça de exposição |
| TEC-05 | Como enviar e-mails e notificações? | Contrato, região, entrega, retry, custo, logs, proteção de dados e fallback | Matriz de canais e falhas |
| TEC-06 | Como gerar PDF reproduzível e acessível? | Mesma versão publicada, fontes, acessibilidade, layout, segurança e custo | Prova com snapshot sintético |
| TEC-07 | Quais ambientes e pipeline são suficientes? | Isolamento, deploy reversível, segredos, testes, custo e observabilidade | Fluxo local → CI → staging → produção |
| TEC-08 | Quais eventos devem ser auditados? | Impacto clínico, privacidade, suporte, investigação e volume | Catálogo de eventos sem dados excessivos |
| TEC-09 | Qual estratégia de busca alimentar? | Relevância, sinônimos, desempenho, filtros, licença e proveniência | Benchmark com conjunto de consulta aprovado |
| TEC-10 | Como versionar regras e resultados calculados? | Reprodutibilidade, precisão, migração, auditoria e legibilidade | Modelo de versão e exemplo reproduzível |

A resposta não deve ser simplesmente “usar a tecnologia X porque é moderna”. Deve explicar custo total, limitações, risco, plano de saída e o que a equipe precisará operar.

## 4. Decisões de produto e operação

| ID | Pergunta | Questões a resolver |
|---|---|---|
| PROD-01 | O paciente precisa criar senha no primeiro MVP? | Convite, recuperação, MFA quando aplicável, usabilidade e suporte |
| PROD-02 | Qual é o canal padrão de entrega? | Portal autenticado, link seguro, PDF e preferência do paciente |
| PROD-03 | Quais informações são necessárias no cadastro inicial? | Minimização, finalidade, obrigatoriedade e momento de coleta |
| PROD-04 | Como lidar com correções de plano publicado? | Nova versão, motivo, aprovação, notificação e histórico |
| PROD-05 | Quais ações podem ser feitas pelo paciente? | Leitura, confirmação, preferência, solicitação e limite da prescrição |
| PROD-06 | Como funciona o suporte? | Horário, expectativa de resposta, canal, urgência e incidente |
| PROD-07 | Qual é o orçamento sustentável? | Infraestrutura, banco, e-mail, storage, domínio, observabilidade e contingência |
| PROD-08 | Quais métricas são legítimas? | Produtividade e confiabilidade, sem transformar uso/engajamento em resultado clínico |
| PROD-09 | Quando ativar agenda, receitas, mensagens e OCR? | Frequência observada, custo e impacto no fluxo central |

## 5. Critérios transversais para escolher

Pontuar cada alternativa de 1 a 5 e registrar justificativa, não apenas nota:
- adequação ao fluxo real;
- segurança e privacidade;
- confiabilidade e recuperação;
- custo total mensal e de operação;
- complexidade de manutenção;
- capacidade de teste e auditoria;
- acessibilidade e experiência mobile;
- compatibilidade com requisitos clínicos;
- portabilidade e estratégia de saída;
- dependência de fornecedor.

Pesos não devem ser fixados por um agente sem decisão humana. Uma alternativa com nota alta em velocidade, mas que falha em autorização ou privacidade, deve ser eliminada, não compensada pela média.

## 6. Aprovação e registro

Para cada decisão aprovada, criar um ADR em docs/adr/ com:
1. título e número;
2. estado e data;
3. problema e contexto;
4. opções consideradas;
5. decisão e motivo;
6. consequências positivas e negativas;
7. impacto de segurança, privacidade e clínica;
8. custo e manutenção;
9. validação/testes;
10. plano de migração e rollback;
11. aprovadores e evidência.

Decisões clínicas têm aprovação do nutricionista responsável. Decisões de privacidade/jurídicas exigem revisão competente quando aplicável. Decisões técnicas devem ser revisadas por programador humano.

## 7. Perguntas que Claude e o programador precisam responder

- Quais decisões estão realmente bloqueando o primeiro PR?
- Quais podem ser adiadas com um default reversível?
- Alguma hipótese atual impõe complexidade desnecessária?
- Alguma decisão aparentemente pequena cria lock-in ou risco de segurança?
- Qual é a menor prova técnica que reduz maior incerteza?
- Quais decisões precisam de nutricionista, jurídico, segurança ou operação?
- Há dependências de fornecedor, custo ou licença que ainda não foram comprovadas?

## 8. Regras

- Não preencher estados como APROVADA sem evidência explícita.
- Não tratar protótipo Figma como contrato de API ou schema definitivo.
- Não escolher tecnologia por preferência pessoal sem comparação.
- Não criar ADR retroativo para justificar decisão que nunca foi aprovada.
- Não adiar questões legais, clínicas ou de segurança porque “o MVP é pequeno”.
- Não bloquear o projeto com decisões de escala futura que não sejam necessárias ao primeiro fluxo.

## 9. Relação com outros documentos

Complementa docs/08, 11, 12, 17, 27, 31, 32, 33, 40, 41, 43 e 44. A licença do projeto continua pendente conforme LICENSE-DECISION.md.
