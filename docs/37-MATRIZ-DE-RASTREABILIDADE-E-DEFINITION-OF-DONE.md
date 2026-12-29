# 37 — Rastreabilidade, qualidade e Definition of Done

## 1. Objetivo

Manter ligação entre necessidade real, requisito, tela, implementação, teste, evidência e decisão de release. Assim evitamos implementar funcionalidades sem valor e perder requisitos importantes.

## 2. Registro de requisito

Cada requisito deve conter:
- ID estável;
- usuário;
- problema;
- evidência;
- prioridade;
- descrição;
- regra de negócio;
- fluxo feliz;
- exceções;
- segurança/privacidade;
- acessibilidade;
- dependências;
- tela/protótipo;
- teste(s);
- critério de aceite;
- responsável;
- estado;
- data de revisão.

## 3. Estados

- PROPOSTO: hipótese.
- EM_DESCOBERTA: sendo validado.
- APROVADO: confirmado pelo responsável.
- EM_DESIGN: prototipado.
- PRONTO_PARA_IMPLEMENTAR: critérios e dependências resolvidos.
- EM_IMPLEMENTACAO.
- EM_REVISAO.
- VALIDADO.
- BLOQUEADO.
- DEPRECADO.

Não saltar de PROPOSTO para VALIDADO.

## 4. Traceability matrix

| Artefato | Pergunta |
|---|---|
| Entrevista | Quem disse/observou e em qual contexto? |
| Requisito | Qual necessidade será resolvida? |
| Tela Figma | Onde e como o usuário realizará a tarefa? |
| Regra de negócio | Quais condições governam a ação? |
| API/domínio | Onde a regra é aplicada? |
| Teste | Como provar que funciona e falha quando deve? |
| Evidência | Qual execução/screenshot/resultado comprova? |
| Release | Em qual versão entrou? |

## 5. Definition of Ready

Antes de implementar:
- problema e usuário claros;
- hipótese validada ou risco explicitado;
- fluxo e estados;
- critérios de aceite;
- regra clínica aprovada se aplicável;
- fonte/licença aprovada se aplicável;
- segurança/privacidade analisadas;
- dependências identificadas.

## 6. Definition of Done

- requisitos cobertos;
- revisão visual;
- acessibilidade básica;
- teste unitário/integrado/E2E pertinente;
- autorização testada;
- dados/logs revisados;
- documentação atualizada;
- telemetria sanitizada;
- evidência registrada;
- regressões verificadas;
- responsável clínico aprovou se relevante;
- rollback/feature flag considerados.

## 7. Auditoria independente

A revisão independente deve:
- tentar reproduzir;
- inspecionar diff;
- validar testes e limitações;
- conferir fonte de dados;
- procurar falso positivo;
- olhar ameaças de privacidade;
- marcar PASSOU / FALHOU / NÃO EXECUTADO / BLOQUEADO.

Não confundir ausência de erro encontrado com prova de segurança.

## 8. Aplicação ao backlog atual

- Toda Issue deve estar associada a um requisito, usuário, evidência, prioridade proposta, tela/regra, critério de aceite e responsável.
- Usar docs/53 para relacionar as Issues abertas ao escopo proposto do MVP.
- A triagem de docs/53 não muda automaticamente prioridade, estado ou milestone; a equipe precisa aprovar a classificação.
- Não mover Issue para PRONTO_PARA_IMPLEMENTAR sem resolver dependências P0 e a Definition of Ready.

## 9. Métricas de valor

- minutos por montagem;
- ações por tarefa;
- alimentos corrigidos;
- tempo de resposta;
- taxa de exportação bem-sucedida;
- compreensão do paciente;
- erros evitados;
- custo por paciente;
- falhas/incidentes;
- uso de funções que justifiquem manutenção.

O produto deve remover funções sem uso e sem valor, preservando dados e histórico de modo seguro.
