# 09 — Privacidade, segurança e responsabilidade

## Estado e escopo

O sistema poderá tratar dados pessoais e dados referentes à saúde, classificados como sensíveis pela LGPD. É necessário definir finalidade, hipótese legal, controlador, operadores, retenção, acesso e direitos antes de dados reais.

Este documento é plano técnico, não parecer jurídico. Consultório e profissional devem validar responsabilidades com especialista.

## Princípios

Finalidade, adequação, necessidade, transparência, qualidade, segurança, prevenção, não discriminação e responsabilização. Consentimento não é solução universal: a hipótese legal deve ser analisada por finalidade.

## Inventário

Classificar identificação/contato, credenciais/sessões, anamnese, saúde, medidas/exames, planos, mensagens/arquivos, logs, metadados, cobrança futura.

Para cada classe: finalidade, base legal, origem, controlador, operador, sistemas, destinatários, retenção, acesso e descarte.

## Papéis e contratos

Avaliar controlador, operador e controlador independente conforme atividades reais. Formalizar contratos, suboperadores, transferências internacionais, suporte, exportação e exclusão.

## Acesso

- conta individual;
- MFA para nutricionista/admin;
- sessão segura e revogável;
- menor privilégio;
- paciente acessa somente seus registros;
- profissional vê somente pacientes vinculados;
- suporte sem acesso indiscriminado;
- exportações e ações críticas com reautenticação;
- auditoria de acesso privilegiado.

## Isolamento

Toda leitura/escrita verifica identidade, papel, vínculo, escopo, permissão e estado. Testes negativos alteram ID, URL, payload, sessão, convite e URL de arquivo para tentar acessar outro paciente.

## Storage

Buckets privados; URL assinada curta; limite e validação MIME; verificação de malware quando viável; nomes sem PII; política de retenção; controle de download.

## Logs e terceiros

Não registrar nome, e-mail, diagnóstico, exame, alimento consumido, mensagem ou plano por padrão. Usar IDs técnicos pseudonimizados, filtragem e sanitização. Avaliar SDK, região, retenção, DPA e subprocessadores de Sentry/PostHog ou similares.

Não enviar dados reais de paciente a IA externa no MVP.

## Auditoria

Login/falha, convite/vínculo, acesso/exportação sensível, publicação de plano, mudança de substituição, aprovação/recusa, mudança de privilégio, exportação/exclusão/restauração.

Logs protegidos contra alteração por usuário comum, com retenção definida e sem conteúdo clínico desnecessário.

## Direitos e retenção

Criar fluxo de verificação de identidade e atendimento a acesso, correção, portabilidade quando aplicável e eliminação conforme lei/obrigações. Não prometer exclusão imediata de registro que deva ser conservado. Política será aprovada.

## Incidentes

Classificação, responsáveis, contenção, evidência, risco aos titulares, decisão de notificação, comunicação conforme regras vigentes, recuperação, relatório e prevenção. Consultar regras atuais ANPD no momento; não codificar prazo baseado em memória.

## Responsabilidade profissional

Sistema organiza e calcula com base documentada. Não diagnostica, substitui consulta nem prescreve autonomamente. Normas CFN/CRN e regras de atendimento devem ser revisadas em fonte oficial e por responsável competente.

## Referências

LGPD: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm
ANPD: https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes
Incidentes: https://www.gov.br/anpd/pt-br/assuntos/incidente-de-seguranca
OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
Supabase Security: https://supabase.com/docs/guides/security
