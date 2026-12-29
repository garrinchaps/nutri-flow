# 23 — Aplicativo do paciente: especificação página a página

## Objetivo

O paciente deve conseguir consultar e entender seu plano sem treinamento e sem lidar com termos técnicos desnecessários. O app é a janela do paciente para a versão oficial do plano e para a comunicação com o profissional.

## 1. Boas-vindas e ativação

- identidade do consultório;
- nome do profissional;
- explicação de para que serve;
- ativação por convite individual;
- confirmação de identidade;
- criação/recuperação de acesso;
- preferências básicas de comunicação;
- link de privacidade e contato.

## 2. Início

Mostrar:
- saudação simples;
- estado do plano (“Seu plano está atualizado” / “Aguardando atualização”);
- próxima refeição e horário;
- atalho “Ver meu plano”;
- solicitação pendente;
- mensagem do nutricionista, se houver;
- notificação importante.
Não expor macros, peso ou metas na tela inicial sem configuração e finalidade.

## 3. Meu plano

Visualização por dia ou semana:
- data;
- refeições;
- horários;
- itens;
- quantidades;
- medidas caseiras;
- modo de preparo;
- notas do profissional;
- alternativas liberadas.

Permitir filtrar dias e localizar alimento. Indicar versão e data de atualização. Não misturar rascunho.

## 4. Detalhe da refeição

- nome/horário;
- alimentos;
- quantidade;
- medida;
- instrução;
- receita;
- alternativas;
- botão de pedir ajuda.
Se a medida caseira for aproximada, explicar. Se não houver, não inventar.

## 5. Alternativas

Listar somente o conjunto liberado para aquela refeição/plano. Exibir quantidade equivalente definida pelo nutricionista, condição e observação. Opção em análise não aparece como escolha automática; pode existir fluxo separado para pedir uma alternativa.

## 6. Solicitar substituição

- escolher alimento;
- motivo: não tenho / não gosto / dificuldade de preparo / outro;
- opcionalmente indicar alimento que gostaria;
- enviar;
- estado da solicitação;
- histórico de resposta.
Mensagem clara: “Seu plano não será alterado até a liberação do nutricionista”, exceto quando a opção estiver pré-aprovada.

## 7. Receitas

- nome;
- foto licenciada;
- ingredientes;
- medidas;
- preparo numerado;
- tempo/rendimento;
- receita associada ao plano;
- marcar favorita se habilitado.

## 8. Lista de compras

- escolher período;
- itens agrupados;
- quantidades;
- marcar comprado;
- adicionar itens pessoais;
- exportar/compartilhar lista.
Editar lista não altera dieta.

## 9. Diário alimentar

Opcional e individualmente habilitado. Registro simples, sem obrigação de contar calorias:
- refeição;
- alimentos relatados;
- quantidade aproximada opcional;
- foto opcional;
- comentário;
- estado de adesão (opcional).
Mostrar ao paciente para que o registro será usado. Evitar linguagem punitiva.

## 10. Minha evolução

Mostrar somente indicadores definidos e autorizados pelo profissional:
- medidas e datas;
- evolução;
- gráficos legíveis;
- explicações das unidades;
- sem comparação com outros pacientes;
- sem mensagens culpabilizantes;
- sem inferir diagnóstico.

## 11. Mensagens

- conversa com profissional;
- perguntas por refeição;
- anexos protegidos;
- status de envio;
- expectativa de tempo de resposta configurada;
- mensagens automáticas de horário/ausência aprovadas.
Não apresentar chat como serviço de emergência.

## 12. Notificações

Categorias independentes:
- plano atualizado;
- horário de refeição;
- lembrete de consulta;
- resposta a pedido;
- mensagem;
- lembrete de diário, se ativo.
Paciente pode gerenciar canal, horário e silenciar. Push e e-mail genéricos não devem mostrar alimento, exame ou dado clínico.

## 13. Perfil e privacidade

- dados básicos;
- e-mail e acesso;
- dispositivos/sessões;
- preferências;
- consentimentos e avisos;
- exportar/solicitar acesso a dados;
- canal de privacidade;
- encerrar sessão;
- solicitar suporte.

## 14. Estados e acessibilidade

Offline, erro, vazio, carregando, plano expirado, sessão expirada, pedido pendente, notificação desativada. Texto simples, áreas de toque confortáveis, leitor de tela e navegação sem depender de cor.

## 15. Critérios de aceite

Paciente consegue abrir seu plano, interpretar quantidade e medida, achar receita, ver substituição liberada e pedir ajuda. Não consegue mudar prescrição por acidente nem acessar conteúdo de outro paciente.
