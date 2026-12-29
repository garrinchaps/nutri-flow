# 51 — Modelo de parecer de auditoria técnica e de produto

**Status:** formato de trabalho para os pareceres iniciais; não é uma decisão de arquitetura.
**Objetivo:** padronizar a saída de Claude Code e dos revisores humanos para que o responsável pelo produto consiga comparar recomendações, encontrar evidências e decidir sem depender de opiniões vagas.

## 1. Regra de evidência

Toda conclusão material deve ser classificada e sustentada.

- **FATO:** observado diretamente em arquivo, configuração, protótipo, histórico, teste ou fonte oficial.
- **HIPÓTESE:** inferência plausível ainda não comprovada.
- **LACUNA:** informação necessária que não foi encontrada.
- **CONTRADIÇÃO:** duas fontes do projeto dizem coisas incompatíveis.
- **RISCO:** cenário que pode causar dano, falha, custo ou retrabalho.
- **DECISÃO:** escolha que depende de responsável identificado.

Para cada FATO, registrar fonte verificável: caminho do arquivo, seção/linha quando possível, URL do recurso ou nome do teste executado. Para cada HIPÓTESE, dizer como confirmá-la. Não apresentar inferência como observação.

Não alegar ter aberto um frame, executado um teste, conferido uma configuração ou lido um arquivo se isso não ocorreu. Quando acesso ou ferramenta falhar, registrar como **NÃO VERIFICADO** e explicar o limite.

## 2. Capa e identificação

Todo parecer deve começar com:

- Projeto e repositório;
- branch e commit exatos analisados;
- data e fuso da análise;
- nome/função do revisor;
- documentos, diretórios e protótipo efetivamente inspecionados;
- ferramentas e testes executados;
- itens não acessíveis ou não verificados;
- conflito de interesse ou limitação relevante.

Não atribuir à main uma alteração que exista apenas em outra branch. Não assumir que PR em rascunho foi aprovado, mesclado ou publicado.

## 3. Veredito executivo

Escolher um estado principal:

- **GO PARA PR DE FUNDAÇÃO:** auditoria encontrou base suficiente para propor uma primeira fatia técnica, mas não significa autorização para dados reais ou uso clínico.
- **GO CONDICIONAL:** pode avançar somente depois de condições explícitas, verificáveis e com responsáveis.
- **NO-GO:** riscos, lacunas ou contradições impedem a etapa proposta.
- **INCONCLUSIVO:** evidência insuficiente para recomendar avanço ou bloqueio.

Responder em até uma página:
1. O que o NutriFlow é hoje, com evidência?
2. Qual problema principal o produto deve resolver primeiro?
3. Qual é o estado real de prontidão?
4. Quais são os cinco maiores riscos ou bloqueios?
5. O que deve ser cortado ou adiado?
6. Qual é a próxima ação mais segura e útil?
7. O que não foi possível verificar?

Separar explicitamente:
- prontidão documental;
- prontidão de protótipo;
- prontidão técnica;
- prontidão de segurança/privacidade;
- prontidão clínica;
- prontidão para piloto.

Um desses níveis não implica os demais.

## 4. Registro de achados

Todo achado deve usar ID estável e conter:

| Campo | Conteúdo exigido |
|---|---|
| ID | Ex.: AUD-001 |
| Categoria | Produto, UX, arquitetura, dados, cálculo, clínica, segurança, privacidade, operação, custo, legal/licença ou colaboração |
| Severidade | CRÍTICA, ALTA, MÉDIA, BAIXA ou OBSERVAÇÃO |
| Estado | CONFIRMADO, PROVÁVEL, NÃO VERIFICADO ou RESOLVIDO |
| Evidência | Caminho, linha/seção, frame, teste ou fonte |
| Fato observado | O que está realmente presente |
| Problema | Por que isso é inadequado ou incompleto |
| Impacto | Usuário e consequência concreta |
| Abrangência | MVP, piloto, produção ou evolução futura |
| Recomendação | Correção menor, alternativa ou decisão |
| Critério de aceite | Como demonstrar que foi resolvido |
| Teste/evidência | Teste positivo, negativo, revisão ou medição |
| Responsável | Produto, nutricionista, técnico, segurança ou jurídico |
| Dependências | O que precisa acontecer antes |
| Reversão | Como desfazer ou conter a mudança |

### Severidade

- **CRÍTICA:** pode expor dado de saúde, permitir acesso cruzado, alterar/publicar conduta clínica sem aprovação, corromper plano ou causar perda irrecuperável. Bloqueia piloto/produção.
- **ALTA:** risco relevante de segurança, cálculo, privacidade, integridade, entrega ou operação. Bloqueia o módulo ou etapa afetada.
- **MÉDIA:** gera erro ou retrabalho significativo, mas há contenção possível. Deve ser priorizado antes de ampliar escopo.
- **BAIXA:** melhoria real, sem risco imediato material.
- **OBSERVAÇÃO:** contexto ou oportunidade que ainda não constitui defeito.

Severidade não é prioridade. Informar separadamente urgência, esforço aproximado e dependências. Não inflar gravidade para ganhar prioridade.

## 5. Matriz de contradições e redundâncias

Criar uma tabela para cada conflito encontrado:

| ID | Fonte A | Fonte B | Natureza | Consequência | Proposta | Quem aprova |
|---|---|---|---|---|---|---|

Verificar especialmente:
- documentos 00–54 entre si;
- README, CLAUDE, AGENTS e DEVELOPMENT;
- prompts 18, 27, 45 e 46;
- requisitos versus Issues;
- especificação textual versus frames do Figma;
- decisões declaradas versus estado observado do GitHub.

Separar contradição real de diferença de nível de detalhe. Um recurso previsto para o futuro não contradiz necessariamente sua ausência no MVP.

Também apontar:
- requisito duplicado;
- documento redundante;
- decisão espalhada em muitos locais;
- link quebrado ou nome de arquivo inconsistente;
- termo ambíguo;
- requisito sem critério mensurável.

Não apagar ou consolidar documentação sem propor plano de migração e preservar histórico.

## 6. Avaliação do produto e do MVP

Analisar o fluxo principal como jornada real:

1. profissional entra;
2. encontra paciente;
3. revisa dados e sua origem;
4. busca alimento;
5. monta refeição/dia;
6. entende cálculos, ausências e alertas;
7. salva e recupera rascunho;
8. aprova e publica;
9. paciente consulta a versão vigente;
10. profissional corrige por nova versão e recupera histórico.

Para cada passo, indicar:
- necessidade do usuário;
- evidência de que foi pesquisado;
- telas/frames relacionados;
- requisitos e Issues relacionados;
- lacunas;
- cenário de erro;
- critério de sucesso;
- recurso que pode ser removido ou adiado.

Não presumir que mais funcionalidades significam produto melhor. Identificar recursos com baixa frequência, alto custo, alto risco ou pouca conexão com o fluxo principal.

## 7. Revisão técnica e arquitetural

Não escolher stack antes de comparar opções.

Para cada arquitetura candidata, avaliar:
- adequação à equipe e capacidade de manutenção;
- custo fixo e variável;
- autenticação e autorização;
- integridade transacional;
- isolamento por paciente/conta;
- migrações e backup/restore;
- storage privado;
- filas e tarefas assíncronas;
- observabilidade sem dados sensíveis;
- testes e CI/CD;
- acessibilidade e experiência mobile;
- portabilidade, lock-in e saída;
- manutenção, atualização e suporte.

Apresentar pelo menos uma alternativa à recomendação preferida. Explicar em quais condições a alternativa seria melhor. Indicar o que deve permanecer simples no começo e quais escolhas podem ser adiadas.

Quando propor tecnologia ou serviço, não afirmar preço, limite, disponibilidade ou conformidade sem fonte atual e data de verificação. Diferenciar preço promocional, preço de lista, camada gratuita e custo estimado.

## 8. Revisão de dados e cálculos

Verificar docs/54 em conjunto com docs/06, 14, 38 e 48. Confrontar as condições de uso de TACO, TBCA, FoodData Central e Open Food Facts com as fontes oficiais atuais. Separar acesso online, API, cache, cópia, uso em cálculo, uso comercial, redistribuição, base derivada e imagens.

Verificar:
- proveniência por alimento e nutriente;
- licença e permissão de uso;
- unidade e base;
- cru/cozido/preparado;
- porção e medida caseira;
- densidade, parte comestível e rendimento;
- null versus zero;
- estimativa versus medição;
- conflitos entre fontes;
- precisão e arredondamento;
- versão de catálogo e fórmula;
- reprodutibilidade do snapshot;
- equivalências e substituições.

Não inventar golden cases ou resultados nutricionais esperados. Listar quais casos precisam de dado publicado autorizado ou validação do nutricionista.

Para cada problema, indicar se impede:
- importação;
- cálculo;
- publicação;
- entrega;
- piloto com pacientes.

## 9. Segurança, privacidade e regulação

Avaliar docs/09, 33, 35, 49, 52 e 53, SECURITY.md e decisões de infraestrutura.

Cobrir:
- identidade e autorização server-side;
- isolamento horizontal e vertical;
- RLS ou controle equivalente comprovado;
- convites, sessões e recuperação;
- links privados, arquivos e PDFs;
- logs, analytics e suporte;
- exportações e exclusão;
- backups e incidentes;
- segredo e supply chain;
- suboperadores e transferências;
- dados de crianças/adolescentes;
- retenção e direitos;
- papéis e hipóteses legais por finalidade;
- requisitos éticos e profissionais aplicáveis.

Não emitir parecer jurídico. Marcar claramente perguntas que dependem de jurídico, controlador, encarregado, CRN/CFN ou autoridade competente. Distinguir obrigação confirmada, interpretação provável e decisão de implementação.

## 10. Auditoria do protótipo Figma

Para cada frame que o revisor efetivamente conseguir abrir:
- nome e função;
- usuário-alvo;
- tarefa;
- estado representado;
- consistência com documentos;
- hierarquia e clareza;
- acessibilidade;
- mobile/responsividade quando aplicável;
- estados vazio, carregando, erro, sucesso e bloqueio;
- dúvidas de conteúdo ou interação.

Marcar frames não acessados como **NÃO VERIFICADOS**. Não declarar que todos os 16 frames foram inspecionados se isso não for verdade. Distinguir mockup visual de funcionalidade implementada.

## 11. Decisões pendentes

Agrupar por:
- produto;
- clínica;
- arquitetura;
- dados/licenças;
- privacidade/jurídico;
- segurança;
- operação/custo;
- design/UX.

Para cada item: pergunta, opções, recomendação, argumento contrário, evidência necessária, responsável por aprovar e data/condição de revisão. Sinalizar o que bloqueia o primeiro PR, o que bloqueia dados reais e o que pode ficar para depois.

## 12. Plano de ação por fatias

Apresentar:
- fatia;
- problema atendido;
- resultado demonstrável;
- pré-requisitos;
- arquivos/módulos prováveis;
- testes de aceite;
- teste de segurança;
- revisão clínica quando aplicável;
- risco;
- critério de conclusão;
- rollback.

O primeiro PR deve ser pequeno, revisável, executável e ligado a uma Issue. Não escolher “criar toda a estrutura” se não entregar comportamento verificável.

## 13. Proposta do primeiro PR

Especificar:
- título;
- Issue;
- objetivo;
- o que entra;
- o que fica fora;
- arquivos prováveis;
- comportamento observável;
- testes que falham antes e passam depois;
- critérios de aceite;
- revisão necessária;
- risco residual;
- rollback;
- evidências que o PR deve anexar.

Se não houver evidência suficiente para definir um PR, recomendar primeiro experimento de descoberta ou prova técnica sem dados reais.

## 14. Plano de validação com pessoas

Propor roteiro com tarefas observáveis para nutricionista e, depois, pacientes voluntários, sem coletar dados reais desnecessários.

Medir tempo, erros, dúvida, ajuda necessária, recuperação e compreensão. Não transformar uma sessão informal em validação estatística. Registrar consentimento e autorização adequada para observação/gravação. Distinguir hipótese de resultado validado.

## 15. Comparação entre revisores

Quando houver parecer de Claude e de programador humano, construir:

| Tema | Claude | Programador | Evidência | Concordância | Decisão recomendada | Aprovador |
|---|---|---|---|---|---|---|

Não fazer média de opiniões. Resolver conflitos por evidência, teste, impacto, custo e autoridade competente. Preservar opiniões minoritárias relevantes e explicar por que não foram escolhidas.

## 15.1 Triagem do backlog

Comparar as Issues atuais com docs/47 e docs/53. Indicar quais são gates, MVP, pós-MVP ou futuro; encontrar duplicatas e dependências; justificar qualquer divergência. Não aplicar labels nem mudar estados durante a auditoria.

## 16. Resultado final exigido

Encerrar com:
1. veredito GO/GO CONDICIONAL/NO-GO/INCONCLUSIVO;
2. até dez achados prioritários;
3. cortes recomendados no MVP;
4. decisões bloqueadoras;
5. riscos críticos sem mitigação;
6. plano de fatias;
7. primeiro PR proposto ou razão para não propor;
8. validações que exigem nutricionista;
9. validações que exigem especialista jurídico/privacidade;
10. itens não verificados;
11. nível de confiança e limitações.

A análise deve ser profunda, mas não repetir a documentação. O revisor deve avaliar, contestar e encontrar lacunas. Sempre que possível, apresentar caminho e evidência em vez de recontar texto.

## 17. Regras finais

- Não implementar, editar, instalar ou fazer deploy durante a auditoria inicial.
- Não usar dados reais de pacientes.
- Não marcar decisão aberta como aprovada.
- Não presumir proteção de branch, CI ou configuração que não tenha sido verificada.
- Não confundir protótipo com aplicação.
- Não confundir existência de requisito com implementação.
- Não confundir teste planejado com teste executado.
- Não confundir conformidade documental com conformidade efetiva.
- Não recomendar microserviços, IA, billing ou multi-tenancy sem necessidade demonstrada.
- Não esconder incerteza, objeção ou resultado negativo.

**Resultado esperado:** um parecer que ajude o responsável pelo produto a tomar decisões conscientes e que possa ser confrontado, item por item, com o parecer de outro revisor.
