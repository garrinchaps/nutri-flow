# 35 — Identidade, permissões e segurança por perfil

## 1. Objetivo

Definir, de forma compreensível, quem pode ver e fazer cada coisa. “Tem login” não significa “está autorizado”. A autorização verifica usuário, papel, vínculo, paciente, recurso e ação.

## 2. Papéis previstos

### Nutricionista responsável
Pode ver pacientes vinculados, criar anamnese, avaliações, planos, alimentos privados, regras de substituição, relatórios, responder solicitações e publicar planos.

### Paciente
Pode ver seus dados permitidos, plano publicado, receitas, compras, mensagens e solicitações próprias. Pode editar perfil/preferências e enviar informações dentro dos campos liberados. Não edita prescrição publicada.

### Assistente/secretaria (futuro)
Pode gerenciar agenda, convites e dados administrativos mínimos. Não acessa anamnese, exames ou plano clínico sem permissão formal e necessidade justificada.

### Administrador técnico
Gerencia configuração e infraestrutura. Não deve ter acesso rotineiro ao conteúdo clínico. Acesso excepcional deve ser temporário, justificado e auditado.

### Revisor clínico (futuro)
Pode revisar itens de um escopo específico sem adquirir acesso global automático.

## 3. Matriz de permissões resumida

| Recurso | Nutricionista | Paciente | Assistente futuro | Admin técnico |
|---|---|---|---|---|
| Perfil próprio | Editar | Editar campos liberados | Próprio | Conta técnica |
| Dados clínicos do paciente | Vinculados | Próprios e liberados | Não por padrão | Não por padrão |
| Anamnese | Criar/revisar | Responder campos | Sem acesso padrão | Sem acesso |
| Avaliações/exames | Criar/ver | Ver conforme política | Sem acesso | Sem acesso |
| Dieta publicada | Criar/editar nova versão | Ver | Sem acesso | Sem acesso |
| Rascunho | Editar | Não ver | Não | Não |
| Substituição | Configurar/aprovar | Solicitar/selecionar pré-aprovada | Não | Não |
| Mensagens | Conversar com vinculados | Próprias | Apenas administrativas se permitido | Sem acesso |
| Exportação clínica | Com auditoria | Dados próprios conforme direito | Não | Não |
| Configuração técnica | Limitada | Não | Não | Administrar sem conteúdo clínico |

A matriz deverá ser refinada com o consultório e revisão jurídica. Privilégios reais não podem depender de tabela pública editável pelo usuário.

## 4. Login e convites

- e-mail individual e verificado;
- convite de uso único;
- expiração e revogação;
- recuperação sem enumerar contas;
- MFA para profissionais/admin;
- proteção contra brute force;
- revogação de sessões;
- registro de dispositivos;
- reautenticação para exportação/alteração crítica.

Evitar login compartilhado entre família ou equipe.

## 5. Paciente menor de idade ou representante

O produto precisa prever que dados de crianças/adolescentes e representantes exigem análise específica. Guardar responsável legal e escopo de acesso apenas se necessário e validado. Não presumir que responsável vê tudo automaticamente em qualquer contexto. Fluxo será aprovado juridicamente e pelo profissional.

## 6. Compartilhamento

O paciente pode receber plano por app. Compartilhar para familiar, escola, treinador ou outro profissional exige fluxo de autorização, finalidade, destinatário, escopo, prazo e auditoria. Link público aberto não é padrão.

## 7. Acesso excepcional

Suporte ou administrador não deve navegar em prontuário por conveniência. Qualquer “break glass” precisa:
- motivo;
- ticket/solicitação;
- autorização;
- janela curta;
- escopo limitado;
- log append-only;
- notificação ao responsável quando apropriado;
- revisão posterior.

## 8. Critérios de aceite

Testes de autorização cobrem todas as operações e documentos. Alterar IDs não concede acesso. Papel técnico não dá automaticamente acesso ao prontuário. Convite é revogável e não reutilizável.
