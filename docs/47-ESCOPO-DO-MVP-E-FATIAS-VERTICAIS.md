# 47 — Escopo proposto do MVP e fatias verticais

**Status:** proposta para revisão; não é decisão aprovada.
**Objetivo:** impedir que a primeira versão tente entregar todos os módulos descritos nos documentos 00–54 antes de provar o fluxo central do consultório.

## 1. Princípio de escopo

O primeiro produto útil deve resolver muito bem um fluxo de ponta a ponta para um consultório individual:

1. o nutricionista acessa o sistema;
2. localiza ou cadastra um paciente;
3. consulta informações fornecidas e confirmadas;
4. pesquisa um alimento com origem e dados verificáveis;
5. monta e revisa um plano alimentar;
6. confere cálculos, unidades, cobertura e avisos;
7. aprova e publica uma versão;
8. o paciente visualiza exatamente essa versão no celular e, quando solicitado, em PDF;
9. o profissional consegue recuperar o histórico e corrigir o plano por uma nova versão.

A primeira versão não precisa ter todos os recursos imagináveis. Ela precisa fazer esse fluxo com segurança, clareza, rastreabilidade e pouco atrito.

**Não confundir:** MVP não significa protótipo descartável, ausência de segurança ou uso de cálculo aproximado sem aviso. Os gates de privacidade, autorização, proveniência e revisão clínica continuam obrigatórios.

## 2. Usuários e cenário inicial

### Usuário profissional principal
Um nutricionista, responsável pela própria carteira de pacientes e pelas decisões clínicas. A interface deve priorizar velocidade de tarefas recorrentes, busca rápida, edição sem troca desnecessária de tela, salvamento confiável e histórico compreensível.

### Usuário paciente
Uma pessoa que precisa consultar o plano no celular, compreender alimentos, quantidades, medidas e instruções, e identificar quais alternativas estão previamente autorizadas ou dependem de resposta profissional.

### Limite organizacional inicial
Começar com um consultório/profissional principal é uma hipótese de redução de escopo. Não deve impedir uma futura evolução multi-profissional, mas não justifica implementar agora cobrança SaaS, organizações complexas, hierarquias de equipes ou billing.

## 3. Escopo por prioridade

### P0 — Obrigatório antes de qualquer dado real

- Identidade e autenticação reais, recuperação de conta e proteção de sessões.
- Modelo de autorização no servidor e isolamento testado entre pacientes.
- Perfil e vínculo profissional-paciente.
- Inventário de dados, finalidade, papéis LGPD, retenção e contratos a validar.
- Base alimentar inicial com licença aprovada, fonte, versão, unidade, estado de qualidade e cobertura.
- Regras de cálculo documentadas, casos de referência aprovados pelo nutricionista e tratamento explícito de valores ausentes.
- Rascunho, revisão, aprovação, publicação e histórico de versões.
- Auditoria de acesso e de operações sensíveis.
- Storage privado, backup e restauração testada.
- Tratamento de erros e status honestos; nunca informar “salvo”, “enviado” ou “publicado” sem confirmação.
- Ambiente de teste com dados sintéticos; nenhuma informação real em logs, Issues, screenshots ou prompts externos.

### P1 — Núcleo funcional do MVP

- Dashboard enxuto com tarefas pendentes e atalhos acionáveis.
- Cadastro e busca de pacientes.
- Perfil do paciente com dados mínimos necessários e indicação da origem/estado de confirmação.
- Montador de plano por dias e refeições.
- Pesquisa de alimentos sem abandonar o contexto de edição da refeição.
- Quantidades e medidas com conversões válidas e rastreáveis.
- Resumo nutricional com cobertura, ausência de dados e avisos inteligíveis.
- Modelos, duplicação de refeição/dia e reaproveitamento de planos, desde que não carreguem dados de um paciente para outro.
- Prévia do plano como o paciente verá.
- Publicação explícita, versionada e imutável.
- Portal web responsivo/PWA de leitura para o paciente.
- PDF do paciente com a mesma versão publicada; relatório técnico separado quando necessário.
- Link privado com prazo, revogação e escopo de acesso definido.
- Fluxo básico de suporte/contato sem prometer resposta instantânea.

### P2 — Evolução depois da validação do núcleo

- Solicitações de substituição com estado, motivo, histórico e resposta profissional.
- Alternativas pré-aprovadas com condições estritas, validade e nova checagem no servidor.
- Receitas com rendimento, porções e cálculo rastreável.
- Lista de compras consolidada sem somar unidades incompatíveis.
- Agenda e tarefas pré/pós-consulta.
- Preferências de comunicação e notificações.
- Importação/exportação assistida e portabilidade.
- Métricas de produtividade com dados minimizados.

### Fora do primeiro MVP, salvo decisão documentada em contrário

- IA generativa para criar dietas, alterar prescrições ou responder clinicamente ao paciente.
- Diagnóstico, triagem clínica autônoma ou classificação automática de risco.
- Publicação automática de planos ou mudanças clínicas.
- Reconhecimento de refeições por imagem como fonte de cálculo confiável.
- OCR de rótulos com publicação automática.
- Marketplace, comunidade, gamificação, pontos ou feed social.
- Faturamento, assinatura, cobrança recorrente e gestão financeira completa.
- Multi-organização complexa, white-label e permissões corporativas extensas.
- Integrações com wearables, prontuários externos ou interoperabilidade ampla sem demanda confirmada.
- Microserviços, arquitetura distribuída ou infraestrutura de grande escala sem evidência.
- Múltiplas aplicações nativas separadas quando um portal web responsivo atender ao cenário validado.

“Fora do MVP” significa adiado, não proibido para sempre. Cada item volta ao backlog com evidência de necessidade, custo, risco e responsável.

## 4. Fatias verticais sugeridas

Cada fatia deve entregar um caminho completo e demonstrável, não apenas tabelas ou telas isoladas.

| Fatia | Resultado demonstrável | Condições de aceite |
|---|---|---|
| V0 — ambiente seguro | Ambiente local/staging sem dados reais | Setup reproduzível, CI, segredos fora do Git, dados sintéticos |
| V1 — identidade e paciente | Profissional entra e acessa apenas pacientes vinculados | Testes de sessão, autorização horizontal/vertical e auditoria |
| V2 — catálogo mínimo | Profissional encontra alimento validado e sua proveniência | Licença revista, unidade/base, null preservado, versão rastreável |
| V3 — plano em rascunho | Profissional monta uma refeição e um dia | Salvamento confiável, porção correta, cálculo reproduzível e UX observada |
| V4 — revisão/publicação | Profissional aprova snapshot imutável | Aprovação identificada, histórico, bloqueio de edição retroativa |
| V5 — entrega ao paciente | Paciente lê a versão publicada no celular e em PDF | Mesmo snapshot nos canais, acesso privado, revogação e status honesto |
| V6 — acompanhamento controlado | Pedido de substituição sem alteração automática | Pedido separado da prescrição, resposta auditada e regras revalidadas |

A ordem é uma hipótese. O revisor técnico pode propor outra sequência, mas deve explicar dependências e demonstrar que nenhum gate de segurança/clínica foi removido.

## 5. Primeiro fluxo de demonstração

Usar somente dados inteiramente fictícios, marcados como demonstração.

**Caso:** um profissional cria paciente fictício, abre um plano em rascunho, adiciona alimentos com dados aprovados, ajusta porções, visualiza a cobertura nutricional, salva, fecha e reabre o plano, revisa, publica e abre a visão do paciente.

A demonstração só passa se:
- a origem e a versão dos dados forem consultáveis;
- os valores nulos continuarem desconhecidos;
- unidades e porções forem explicáveis;
- uma falha de rede não produza falso sucesso;
- o rascunho recuperado não perca alterações confirmadas;
- uma tentativa de alterar o ID do paciente não exponha outro registro;
- a publicação produza um snapshot reproduzível;
- a tela do paciente e o PDF usem o mesmo snapshot;
- uma edição posterior exija nova versão e não reescreva a anterior.

## 6. Métricas de validação

Medir com tarefas observadas, não por opiniões gerais.

### Para o nutricionista
- tempo para localizar paciente;
- tempo para montar e revisar plano;
- número de cliques/trocas de tela por tarefa;
- erros de unidade, porção ou seleção;
- quantidade de correções manuais;
- frequência de uso de modelos e duplicação;
- pontos em que a interface exige explicação.

### Para o paciente
- sucesso ao encontrar a próxima refeição;
- compreensão de quantidade e medida caseira;
- distinção entre alternativa liberada e pedido pendente;
- legibilidade no celular e em zoom;
- capacidade de identificar a versão vigente.

### Para confiabilidade
- taxa de falha de salvamento;
- divergências entre cálculo esperado e calculado;
- inconsistências entre plano, PDF e portal;
- erros de autorização;
- tempo de restauração;
- custo mensal real por usuário ativo.

Não interpretar “mais tempo no aplicativo”, número de notificações ou cliques como sucesso clínico.

## 7. Gates de saída

### Protótipo aprovado
O nutricionista consegue executar o fluxo sem orientação constante; problemas observados foram registrados; pacientes de teste compreendem as instruções.

### Fundação aprovada
Autenticação, autorização, isolamento, logs, storage, backup, restauração e incidentes passaram por revisão e testes.

### Núcleo clínico aprovado
Catálogo e cálculos passaram por amostra de revisão clínica, golden cases e testes de regressão. Não há valor inventado ou conversão sem base.

### Piloto aprovado
Aprovações clínica, técnica, privacidade e operação estão registradas; suporte e interrupção estão definidos; o piloto é limitado e reversível.

Nenhum gate é substituído por um checklist preenchido sem evidência.

## 8. Regras contra expansão de escopo

Toda nova funcionalidade deve responder:
1. Qual tarefa real do nutricionista ou paciente melhora?
2. Com que frequência ocorre?
3. Qual evidência demonstra a dor?
4. Qual é o menor desenho que resolve?
5. Que dados, permissões, integrações e custos acrescenta?
6. O que será adiado para abrir espaço?
7. Como será testada e revertida?

Uma funcionalidade não entra apenas porque é tecnicamente interessante, aparece em um concorrente ou pode ser gerada por IA.

## 9. Decisão solicitada aos revisores

- Confirmar, ajustar ou rejeitar o foco de consultório individual.
- Validar se o fluxo central está correto para o trabalho real.
- Identificar recursos que o nutricionista considera indispensáveis desde o primeiro uso.
- Propor cortes adicionais, não apenas acréscimos.
- Recomendar a primeira fatia implementável e suas dependências.
- Estimar custo e esforço em faixas, declarando premissas.

## 10. Relação com outros documentos

Complementa docs/03, 05, 06, 11, 13, 14, 15, 17, 23, 25, 27, 37, 53 e 54. A triagem das Issues em docs/53 deve ser confrontada com este escopo; não substitui os requisitos detalhados nem autoriza implementação.

**Regra final:** preservar a visão de produto, mas entregar primeiro o menor fluxo completo que seja seguro, útil e validável.
