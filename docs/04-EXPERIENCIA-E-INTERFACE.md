# 04 — Experiência e interface

## Direção

A interface deve parecer um assistente de trabalho, não uma planilha clínica. O nutricionista entende onde está e o que falta; o paciente encontra a próxima ação sem aprender o sistema.

Não criar uma tela lotada de cards. Usar hierarquia, detalhes progressivos e espaço em branco funcional.

## Navegação do nutricionista

- Visão geral
- Pacientes
- Dietas
- Alimentos
- Receitas
- Solicitações
- Relatórios
- Configurações

Dentro do paciente:
- Resumo
- Anamnese
- Avaliações
- Plano alimentar
- Diário/retorno, se habilitado
- Arquivos
- Histórico

Preservar contexto entre abas e oferecer retorno ao paciente sem nova busca.

## Dashboard

Responder:
- Quem precisa de ação?
- Quais solicitações estão pendentes?
- Quais planos estão em rascunho ou revisão?
- Quais compromissos/tarefas estão próximos?
- Há falhas de sincronização ou avisos?

Cada card deve abrir o item correspondente. Evitar gráficos decorativos.

## Tela do paciente

Cabeçalho compacto com nome, estado do vínculo e ações. Não expor dado sensível desnecessário.

Resumo:
- plano vigente e data;
- última avaliação;
- próximas tarefas;
- alertas de informação a confirmar;
- solicitações abertas.

Avisos específicos e neutros. Exemplo: “Restrição informada: amendoim — confirmar em consulta”. Nunca parecer diagnóstico automático.

## Tela do montador

Três áreas adaptáveis:
1. estrutura do dia e refeições;
2. conteúdo da refeição;
3. resumo nutricional e avisos.

Painel de resumo recolhível. Em telas menores, priorizar refeição e busca.

## Busca de alimentos

Busca incremental, sinônimos, preparo visível, favoritos, recentes, filtros por categoria e estado, diferença entre genérico e marca, origem/qualidade em detalhes e ação de adicionar sem sair do contexto.

## Interações para velocidade

- atalho para abrir pesquisa;
- Enter para selecionar resultado com foco;
- Tab para quantidade, unidade e ação;
- duplicar refeição;
- copiar dia e adaptar;
- aplicar template;
- desfazer ações reversíveis;
- itens recentes e favoritos;
- navegar sem perder estado;
- recalcular após edição com feedback.

Atalhos não publicam nem excluem informação crítica.

## Linguagem

Para o nutricionista: termos técnicos permitidos, mas siglas explicadas.

Para o paciente:
- “Quantidade” em vez de “gramatura prescrita”.
- “Medida caseira” em vez de “equivalência volumétrica”.
- “Alternativas liberadas” em vez de “substituição isocalórica”.
- “Pedir ajuda com esta refeição” em vez de “abrir ocorrência”.

Evitar classificar comida como boa, ruim, proibida ou culpada. Linguagem neutra.

## Estados de UI

Cada tela prevê carregando, conteúdo, vazio, erro recuperável, offline, acesso negado, sessão expirada, salvamento pendente, sucesso confirmado, conflito de edição, dado incompleto e dado desatualizado.

## Acessibilidade

WCAG 2.2 AA como alvo: contraste, foco visível, navegação por teclado, labels, erros associados ao campo, alvo de toque confortável, zoom/reflow, leitor de tela, redução de movimento e alternativa a drag-and-drop.

## Componentes

Busca; seletor de unidade; cartão de alimento; linha de refeição; aviso contextual; status de salvamento; comparação lado a lado; histórico de versão; solicitação; banner de conexão; confirmação; skeleton; estado vazio.

## Validação

Profissional deve localizar paciente, adicionar alimento, ajustar porção, comparar e salvar sem ajuda. Paciente deve localizar refeição, entender quantidade e solicitar alternativa sem ajuda. Registrar tempo, erros e compreensão; não somente satisfação.
