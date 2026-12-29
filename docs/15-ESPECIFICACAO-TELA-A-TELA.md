# 15 — Especificação de telas e fluxos

Este documento traduz requisitos em telas e tarefas. É uma especificação textual para posterior prototipação no Figma; não é ainda um design aprovado.

## 1. Princípio de navegação

Cada tela deve responder três perguntas: onde estou, o que posso fazer aqui e qual é a próxima ação segura? O sistema deve preservar contexto do paciente e plano atual. Ações frequentes ficam visíveis; ações raras e técnicas ficam em detalhes.

## 2. Login e convite

### Nutricionista
- e-mail e senha ou método suportado;
- MFA;
- recuperar acesso;
- alerta de sessão expirada;
- lista de sessões/dispositivos em configurações.

### Paciente
- convite claro, com nome do consultório e profissional;
- link de uso único e expiração;
- confirmar endereço e identidade conforme risco;
- configurar acesso;
- aceitar avisos e preferências;
- explicar em linguagem simples o que o profissional pode ver.

Nunca indicar se um e-mail está cadastrado em mensagens públicas de recuperação.

## 3. Dashboard do nutricionista

Topo: saudação discreta, busca global autorizada, perfil e status de sistema.

Conteúdo:
- “Precisa da sua atenção”: pedidos e planos em revisão;
- “Pacientes recentes”: atalho ao perfil;
- “Próximas consultas/tarefas”: somente se agenda estiver no escopo;
- “Rascunhos”: retomar trabalho;
- avisos técnicos importantes, separados das tarefas clínicas.

Não mostrar contagens ou gráficos que não levem a ação útil. Cards clicáveis devem ter rótulo claro e destino previsível.

## 4. Lista de pacientes

- busca por nome e identificador interno;
- filtros por status e pendência;
- paginação;
- resultado com próximo passo, plano vigente e última atividade;
- sem informação sensível na linha geral;
- botão “Adicionar paciente” com formulário em etapas;
- importação desativada até validar formato e autorização.

Estado vazio: explicar como adicionar o primeiro paciente. Erro: manter filtros e busca.

## 5. Perfil do paciente

Cabeçalho: nome, vínculo, contato permitido, ações.

Cartões:
- plano atual e versão;
- avaliação mais recente;
- observações pendentes de revisão;
- solicitações;
- atalhos de anamnese, avaliação e dieta.

Linha do tempo ordenada por data. Diferenciar evento do sistema, ação do profissional e informação enviada pelo paciente.

## 6. Anamnese

Apresentação em seções dobráveis: identificação essencial; histórico informado; hábitos/rotina; preferências; restrições/alergias; objetivos relatados; observações do profissional; documentos.

Cada resposta tem data e origem. O nutricionista pode marcar “confirmado em consulta”, “informado pelo paciente”, “não confirmado” ou “desatualizado”. Não criar pontuação automática de risco.

## 7. Avaliação

Formulário com data, método, medida, valor e unidade. Mostrar valores anteriores sem substituir entrada. Gráfico simples com período e unidades; não unir métodos diferentes sem legenda. Exportar com data/método.

## 8. Montador — layout proposto

### Cabeçalho
Paciente + título do plano + estado (Rascunho / Em revisão / Publicado) + última gravação.

Ações:
- Voltar ao perfil;
- Desfazer;
- Visualizar como paciente;
- Salvar/forçar salvamento se necessário;
- Revisar e publicar (ação destacada, porém com gate).

### Coluna esquerda — Estrutura
Lista de dias e refeições. Adicionar refeição. Arrastar para ordenar como conveniência, mas fornecer botões subir/descer acessíveis. Indicador de itens e avisos por refeição.

### Centro — Refeição atual
Nome/horário, observações e itens alimentares. Botão de adicionar alimento com busca. Cada alimento mostra nome + preparo, quantidade, unidade, medida caseira, editar, duplicar e remover. Alternativas e instruções aparecem em uma seção recolhível.

### Coluna direita — Resumo
Composição da refeição e do dia; nutrientes disponíveis; total incompleto; diferença para parâmetros definidos pelo nutricionista; avisos e fonte do dado. O painel recolhe em telas menores.

### Barra inferior / rodapé
Estado de salvamento, conexão e erros. Não sobrepor botões em mobile.

## 9. Pesquisa de alimento — interação ideal

1. O nutricionista digita parte do nome.
2. A busca apresenta resultados em menos de uma tela.
3. Cada linha distingue nome, preparo, genérico/marca e fonte.
4. Detalhe mostra nutrientes e porção.
5. Ao adicionar, inserir a linha na refeição sem abrir nova página.
6. O foco vai para quantidade, com valor atual selecionado.
7. Enter confirma edição, Esc cancela sem descartar o resto.
8. O resumo atualiza e mostra estado de cálculo.

Resultados ordenados por correspondência e qualidade, não apenas popularidade.

## 10. Modal de alimento

Mostrar composição por 100 g/100 ml, porção padrão, medidas caseiras específicas, origem, versão, status de qualidade e observação. Mostrar nutriente ausente claramente. Opção de reportar problema.

## 11. Revisão e publicação

Tela resumo:
- plano e período;
- dias e refeições;
- composição e cobertura;
- avisos de dados;
- restrições e substituições;
- prévia do paciente;
- autor e versão.

Aprovação exige confirmação explícita. Se houver bloqueio, explicar como resolver. Avisos não devem ser um checklist genérico sem contexto.

## 12. Caixa de solicitações

Lista com estados e filtros. Cada solicitação abre painel com contexto do plano/refeição, texto do paciente, alternativa pedida, informação relevante permitida e histórico. Ações: aprovar, editar e aprovar, pedir esclarecimento, recusar com explicação, encerrar sem alteração.

## 13. Paciente — início

Uma tela com:
- “Seu plano atual”;
- “Próxima refeição”;
- atalho “Ver meu plano”;
- pedidos em andamento;
- avisos úteis.
Não mostrar macros avançados como foco inicial, a menos que o profissional habilite.

## 14. Paciente — detalhe da refeição

Para cada alimento: nome simples, quantidade, medida caseira, preparo/instrução e alternativas liberadas. Mostrar explicação de medida quando útil. Evitar imagens enganosas sobre porção.

Botões: “Ver alternativas”, “Não tenho este alimento”, “Tenho uma dúvida”. Ações ficam diferenciadas para o paciente entender se está aplicando opção autorizada ou pedindo aprovação.

## 15. Paciente — progresso

Apresentar somente métricas definidas pelo profissional e autorizadas. Evitar rankings, comparação pública e metas de pressão. Explicar datas e medidas.

## 16. Design responsivo

Desktop: painel de trabalho com estrutura + conteúdo + resumo.
Tablet: duas áreas e resumo recolhível.
Celular do profissional: tarefas essenciais, sem tentar encaixar três colunas.
Celular do paciente: conteúdo linear, botões confortáveis e leitura simples.

## 17. Critérios de aceite visual

- usuário identifica ação principal sem procurar;
- não há campo sem rótulo;
- foco do teclado visível;
- erro próximo ao campo;
- estados vazio/offline/salvando tratados;
- layouts em viewport estreito sem rolagem horizontal indevida;
- contraste e leitura revisados;
- publicar não é confundido com salvar;
- paciente distingue “selecionar alternativa liberada” de “pedir revisão”.
