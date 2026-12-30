# 33 — Regulamentação profissional: CFN 856/2026, tecnologia e privacidade

**Referência de atualização: 29/12/2026.** Este documento converte trechos da norma em requisitos de produto. Não é parecer jurídico; aplicabilidade e interpretação devem ser validadas com o nutricionista responsável e assessoria competente.

## 1. Norma de referência

A Resolução CFN nº 856, de 25 de abril de 2026, aprovou o Código de Ética e Conduta da(o) Nutricionista. Foi publicada no Diário Oficial da União em 28/04/2026, edição 78, seção 1, página 178. Seu artigo 117 prevê vigência após 90 dias da publicação.

> **AINDA NÃO VIGENTE (conferido no SisNormas/CFN em 30/12/2026).** A Resolução CFN nº 858, de 20/07/2026 (DOU nº 138, de 24/07/2026, seção 1, p. 156; https://sisnormas.cfn.org.br/viewPage.html?id=858), prorrogou a vacância por 180 dias a contar de 27/07/2026: a Resolução nº 856 **passa a viger em 23/01/2027**. A 858 também revogou o art. 117 citado acima. Até lá, vale a Resolução CFN nº 599/2018, com suas alterações (https://sisnormas.cfn.org.br/viewPage.html?id=599), cuja revogação está programada pelo art. 116 da nº 856. Como houve reabertura de consulta pública, reler o texto da nº 856 antes de 23/01/2027 para verificar alterações.

Fonte oficial certificada: https://www.in.gov.br/en/web/dou/-/resolucao-cfn-n-856-de-25-de-abril-de-2026-702049681

## 2. Dispositivos particularmente relevantes ao NutriFlow

### Art. 22 — consentimento informado
O nutricionista deve manter o indivíduo ou representante informado, mediante consentimento informado, sobre objetivos, procedimentos, benefícios e riscos relacionados à conduta profissional.

**Requisito de produto:**
- suportar registro de informação prestada e aceite quando aplicável;
- separar consentimento de atendimento, pesquisa, uso de imagem, comunicação e outras finalidades;
- guardar versão, data, responsável e evidência adequada;
- permitir revogação/atualização quando juridicamente aplicável;
- não tratar um checkbox genérico como autorização irrestrita.

### Art. 23 — sigilo, privacidade e segurança
O Código exige sigilo, privacidade e segurança das informações, e reconhece o direito ao consentimento informado quanto ao uso e compartilhamento de dados pessoais e sensíveis, observadas as leis, salvo exigência legal.

**Requisito de produto:**
- mínimo acesso necessário;
- isolamento por paciente;
- controle de acesso a mensagens, planos, anexos e relatórios;
- armazenamento privado;
- e-mail/notificação sem dados clínicos desnecessários;
- registro de acesso/alteração;
- política de retenção e resposta a incidente;
- transparência sobre fornecedores e compartilhamentos.

### Art. 24 — identificação profissional
O profissional deve identificar-se com profissão, nome e número de inscrição no CRN quando praticar/usar autoridade profissional em meios físicos ou virtuais, e declarar conflitos de interesse pertinentes.

**Requisito de produto:**
- perfil profissional com nome, título permitido, CRN/UF e dados de contato necessários;
- documentos e comunicações podem exibir identificação correta;
- não inventar nem assumir registro profissional;
- estados de validação de identidade e cadastro profissional.

### Arts. 34 e 35 — tecnologia e IA como apoio
O Código permite ferramentas tecnológicas e sistemas automatizados como apoio, sob uso ético, responsável, transparente e baseado em evidência; proteção e confidencialidade dos dados; o profissional responde por suas condutas. Ferramentas/IA não podem substituir interação direta, análise técnica ou autonomia profissional. Recomendações e predições devem ser avaliadas criticamente e validadas pelo nutricionista antes de orientar decisão.

**Requisito de produto:**
- IA não publica dietas nem executa conduta clínica;
- cada recomendação é identificada como sugestão;
- o profissional pode aceitar, editar ou rejeitar;
- grava modelo/versão/justificativa em decisões assistidas;
- fornece explicação dos fatores relevantes;
- mantém fallback manual;
- não esconde incerteza;
- não extrapola competência profissional.

### Art. 36 — proteção e minimização
O uso de tecnologias deve respeitar a proteção de dados pessoais, especialmente dados sensíveis e de crianças/adolescentes, com medidas técnicas/organizacionais de segurança, sigilo e minimização ou anonimização.

**Requisito de produto:**
- inventário e minimização de dados;
- identificação de menores e fluxo com representante legal quando aplicável;
- separação de dados de treino/analytics;
- logs sanitizados;
- storage protegido;
- threat model e testes de isolamento;
- acesso de suporte limitado e auditado.

### Art. 37 — transparência sobre uso de automação
Em comunicações, materiais ou pesquisas produzidos com suporte de IA ou automação, o Código exige indicação do uso de ferramentas automatizadas e declaração de patrocínios/conflitos pertinentes.

**Requisito de produto:**
- relatórios, documentos e materiais gerados com automação devem permitir sinalização clara e contextual;
- profissional decide quando incluir nota, conforme natureza do material e aplicação da norma;
- modelos de PDF/e-mail devem ter campo de transparência;
- não afirmar que conteúdo foi integralmente produzido pelo profissional quando houve geração automatizada;
- patrocínio/conflito não pode ser escondido.

### Art. 38 — simulações e resultados
O Código veda uso de IA generativa para criar/manipular imagens, vídeos ou áudios que simulem pessoas reais ou resultados clínicos de modo enganoso.

**Requisito de produto:**
- não gerar foto de paciente ou antes/depois fictício para parecer resultado real;
- imagens demonstrativas devem ser claramente identificadas;
- não criar imagens que prometam resultados;
- dados visuais de evolução devem vir de avaliações reais autorizadas e ter contexto.

### Art. 45 e art. 102, § 2º — Telenutrição
O Código reconhece o direito de atuação por Telenutrição desde que atendidas as normas que regulamentam a modalidade. O art. 102 exige inscrição regular no CRN da jurisdição e o § 2º determina que a(o) nutricionista que realiza Telenutrição esteja inscrita(o) no sistema e-Nutricionista do CFN.

**Requisito de produto, somente se o módulo de Telenutrição for habilitado:**
- não presumir que app, portal ou chat assíncrono substitui consulta;
- manter canais de atendimento e documentação de consulta separados de mensagens informais;
- validar regras específicas de Telenutrição e eventuais normas complementares antes de habilitar teleatendimento;
- exibir identificação profissional correta e estabelecer um processo de verificação, sem inventar ou declarar inscrição que não tenha sido comprovada;
- registrar que a habilitação do módulo depende da confirmação do registro no CRN e no e-Nutricionista, segundo procedimento aprovado pelo responsável do consultório.

## 3. LGPD e ANPD

Dados referentes à saúde são dados pessoais sensíveis na LGPD. A hipótese legal deve ser determinada por finalidade e contexto; consentimento não deve ser usado como resposta automática para todo tratamento.

A Resolução CD/ANPD nº 15, de 24/04/2024, determina comunicação à ANPD e aos titulares quando o incidente puder acarretar risco ou dano relevante. O art. 5º caracteriza esse risco quando houver impacto significativo sobre interesses e direitos fundamentais e, cumulativamente, pelo menos um critério listado no regulamento (como dados sensíveis, dados de crianças/adolescentes/idosos, dados financeiros, credenciais de autenticação, sigilo legal/profissional ou tratamento em larga escala). Para incidentes que atendam aos critérios, os arts. 6º e 9º estabelecem prazo de três dias úteis, contado do conhecimento pelo controlador de que o incidente afetou dados pessoais, ressalvado prazo específico em outra legislação. Os prazos de comunicação à ANPD e aos titulares são contados em dobro para agentes de tratamento de pequeno porte nos termos da regulamentação específica (arts. 6º, § 8º, e 9º, § 6º); não presumir que o consultório ou futuro fornecedor se enquadre nessa categoria sem verificar os critérios e condições aplicáveis. O art. 10 exige manter registro de todo incidente, inclusive daqueles não comunicados à ANPD e aos titulares, por pelo menos cinco anos, salvo obrigação de prazo maior. Se a comunicação pública aos titulares for necessária por inviabilidade de contato direto ou impossibilidade de identificação, o art. 9º, § 3º, prevê divulgação por pelo menos três meses; o art. 6º, § 3º, permite complementar informações de forma fundamentada em até vinte dias úteis. Portanto, nem toda falha técnica exige comunicação externa; todo incidente deve ser triado e registrado, e a decisão, o prazo e o conteúdo da comunicação devem seguir os critérios vigentes, o enquadramento do agente e orientação jurídica.

Fonte oficial: https://www.in.gov.br/en/web/dou/-/resolucao-cd/anpd-n-15-de-24-de-abril-de-2024-556243024

Referência de apoio: https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca

### Art. 69, § 2º — divulgação pública de resultados
O Código restringe a apresentação pública de resultados próprios ou de terceiros (por exemplo, imagens, composição corporal, dados laboratoriais, exames e gráficos) na divulgação de técnicas, métodos e protocolos, inclusive quando houver autorização. Essa regra deve ser interpretada no contexto de comunicação e divulgação profissional; não se deve confundir automaticamente a documentação privada do acompanhamento do próprio paciente com publicidade ao público.

**Requisito de produto:**
- manter relatórios clínicos privados separados de materiais públicos de marketing;
- não criar função de publicar automaticamente resultados de pacientes, fotos de evolução ou gráficos identificáveis em redes sociais;
- qualquer uso público de conteúdo derivado de atendimento exige revisão ética/jurídica específica e não pode ser presumido permitido por um checkbox genérico;
- exemplos demonstrativos devem ser fictícios e claramente identificados.

## 4. Controles antes do primeiro paciente real

- inventário de dados e finalidades;
- papel de controlador/operador definido;
- base legal por finalidade;
- contratos e suboperadores avaliados;
- política de privacidade;
- termos/consentimentos adequados;
- registro profissional correto;
- matriz de acesso;
- testes negativos de isolamento;
- logs e analytics sanitizados;
- storage privado;
- exportação e direitos do titular;
- retenção e descarte;
- resposta a incidentes;
- backups e restauração;
- validação de fluxo de Telenutrição, se habilitado;
- processo para aprovar conteúdo gerado por IA.

## 5. Gates de release

Nenhuma função com impacto clínico será publicada sem:
1. responsável clínico identificado;
2. norma/fonte revisada;
3. critérios de aceite;
4. casos de teste;
5. evidência de validação;
6. registro de versão;
7. plano de rollback.

## 6. Limites

Este documento é uma tradução de requisitos para o projeto. Não determina automaticamente a hipótese legal do consultório, não substitui parecer profissional e não atesta conformidade do sistema.
