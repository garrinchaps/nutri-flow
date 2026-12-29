# 19 — Relatórios, PDF, e-mail e compartilhamento no aplicativo

## Objetivo

O nutricionista deve conseguir entregar a dieta de um paciente específico pelo aplicativo, por e-mail ou em PDF. O formato precisa ser profissional, legível, personalizável e coerente com a versão efetivamente aprovada.

A entrega é funcionalidade central, não um botão de exportação improvisado.

## 1. Três canais de entrega

### A. Publicar no aplicativo (canal preferencial)

- Publica a versão aprovada no portal autenticado do paciente.
- O paciente recebe notificação genérica: “Seu plano foi atualizado”.
- O aplicativo passa a exibir a versão atual e mantém histórico conforme política.
- O nutricionista visualiza data, status e evento de publicação.
- O paciente nunca vê rascunhos nem versões não aprovadas.
- Se publicação falhar, manter o plano aprovado sem declarar que o paciente recebeu.

### B. Enviar por e-mail

Fluxo:
1. Nutricionista escolhe paciente e versão aprovada.
2. Confirma endereço previamente verificado ou solicita confirmação.
3. Escolhe o conteúdo: link privado (padrão) ou PDF anexo (opcional e sujeito a política).
4. Pré-visualiza destinatário e mensagem.
5. Confirma envio.
6. Sistema registra solicitação, provedor, status de entrega/bounce e horário sem armazenar conteúdo sensível em logs.
7. Paciente recebe instrução para acessar pelo portal quando o conteúdo exigir autenticação.

**Padrão de privacidade:** enviar link privado autenticado; evitar anexar informação de saúde por padrão. Se o profissional habilitar anexo, aplicar consentimento/base legal e política específica, controle de destinatário, aviso e auditoria. Links não devem ser públicos, previsíveis ou permanentes.

Não colocar diagnóstico, objetivo clínico, exames, detalhes da dieta ou dado sensível no assunto. Exemplo de assunto: “Seu documento do NutriFlow está disponível”. Não usar tracking pixel de abertura por padrão. Não afirmar que o destinatário abriu ou leu se o provedor não comprovar.

### C. Gerar PDF

- Gerar a partir de uma versão aprovada e imutável.
- Permitir visualizar antes de baixar.
- Salvar como arquivo privado, ou gerar em memória e entregar por link temporário.
- Registrar quem gerou, qual versão, data e perfil de exportação.
- Permitir imprimir.
- Manter layout acessível e legível em A4.
- PDF deve identificar claramente versão/data e profissional responsável.
- PDF não deve conter conteúdo de outro paciente, rascunho ou dado de teste.

## 2. Tipos de PDF

### 2.1 Plano alimentar do paciente

Objetivo: ajudar a seguir a orientação sem sobrecarregar com números clínicos.

Conteúdo configurável:
- capa/cabeçalho com marca do consultório e identificação mínima;
- nome do paciente conforme preferência de privacidade;
- nome e contato do profissional;
- data de emissão, período e versão;
- instrução inicial e observações aprovadas;
- programação diária, refeição, horário;
- alimento com nome e preparo;
- quantidade em g/ml;
- medida caseira quando validada;
- instrução de preparo e modo de uso;
- receitas associadas;
- substituições previamente liberadas e limites;
- lista de compras, se desejada;
- resumo nutricional se o profissional habilitar;
- orientações de contato e como pedir revisão;
- paginação e rodapé com versão.

Evitar jargão, dados desnecessários e alertas internos do sistema. Não incluir recomendações não aprovadas.

### 2.2 Relatório técnico do nutricionista

Objetivo: apoiar conferência e documentação do trabalho profissional.

Pode incluir, conforme configuração:
- estrutura do plano por dia/refeição;
- quantidade e unidade por alimento;
- energia e macronutrientes por refeição/dia;
- micronutrientes disponíveis e configurados;
- cobertura de dados por nutriente;
- itens com dados ausentes/estimados;
- fonte e versão de composição usada;
- conversões e fatores aplicados;
- referência/objetivo configurado pelo profissional;
- diferenças e avisos;
- observações técnicas;
- autoria, aprovação, data e versão;
- metodologia e limites da análise.

Não exibir ao paciente uma aparência de precisão que os dados não sustentam.

### 2.3 Relatório de evolução

- intervalo de datas;
- avaliações e métodos usados;
- evolução de medidas;
- gráficos com escalas e unidades explícitas;
- contexto e observações do profissional;
- fonte e data de cada avaliação;
- sem inferir causalidade ou diagnóstico.

### 2.4 Receita individual

- título, rendimento, porções;
- ingredientes e quantidades;
- modo de preparo numerado;
- tempo e equipamentos quando cadastrados;
- substituições permitidas;
- nutrientes calculados e cobertura;
- fonte e versão;
- notas do profissional.

### 2.5 Lista de compras

- período;
- agrupamento por categoria;
- ingrediente e quantidade consolidada;
- unidade e conversão;
- indicação de item opcional;
- observação;
- possibilidade de marcar comprado no app.

## 3. Personalização do PDF

- logotipo e dados do consultório;
- paleta discreta e acessível;
- cabeçalho/rodapé;
- capa opcional;
- perfil do documento (paciente, técnico, receita, evolução);
- mostrar/ocultar energia e nutrientes;
- mostrar/ocultar substituições;
- mostrar/ocultar lista de compras;
- idioma e unidades;
- nome de arquivo sem diagnóstico ou dado clínico sensível.

Não permitir editar o PDF manualmente sem indicar que ele deixou de ser uma reprodução fiel da versão oficial. Correções são feitas no plano e geram nova versão.

## 4. Acessibilidade e integridade

- texto selecionável e pesquisável (não só imagem);
- fontes incorporadas quando permitido;
- ordem de leitura e tags quando biblioteca suporta;
- títulos semânticos;
- contraste;
- tamanho de texto legível;
- tabelas que não cortem colunas;
- cabeçalhos repetidos em tabelas longas;
- paginação sem separar conteúdo de forma confusa;
- metadados mínimos;
- hash/checksum do arquivo quando armazenado;
- versão de template registrada.

## 5. Estados de entrega

Rascunho → pronto para compartilhar → aguardando envio → aceito pelo provedor → entregue (quando confirmação disponível) / bounce / falha / cancelado.

“Entregue” por servidor não significa “lido”. No app, distinguir publicado, disponível e visualizado somente se evento de acesso for confiável e a política de privacidade permitir.

## 6. Reenvio e duplicidade

- chave idempotente para impedir múltiplos envios acidentais;
- reenvio exige ação explícita;
- manter histórico de tentativas;
- não sobrescrever versão original;
- link expirado pode ser renovado após autenticação;
- endereço alterado exige verificação.

## 7. Critérios de aceite

- as três formas (app, e-mail, PDF) estão disponíveis para a versão aprovada;
- PDF reproduz exatamente o snapshot;
- destinatário e paciente são confirmados antes do envio;
- e-mail padrão não expõe dado clínico no assunto/corpo;
- links privados expiram e exigem autenticação quando apropriado;
- falha não é apresentada como sucesso;
- exportação é auditada;
- documento é legível em A4 e celular;
- paciente não acessa documento de terceiro;
- conteúdo do PDF é configurável e revisado pelo profissional.
