# Governança do produto

## Responsabilidades

- **Responsável clínico:** nutricionista que valida anamnese, parâmetros, fórmulas, alimentos, equivalências, mensagens clínicas e mudanças de plano.
- **Responsável pelo produto:** organiza prioridades, pesquisa e critérios de aceite.
- **Responsável técnico:** arquitetura, segurança, confiabilidade e evolução.
- **Revisores independentes:** verificam cálculos, privacidade, segurança e regressões.
- **Pacientes participantes:** fornecem feedback voluntário de usabilidade; não aprovam recomendações clínicas.

Uma pessoa poderá acumular funções no início, mas aprovação e conflito de interesse precisam estar explícitos.

## Decisões

Decisões irreversíveis ou de alto custo de mudança serão registradas em docs/12-RISCOS-E-DECISOES.md ou ADRs numeradas.

## Mudanças clínicas

Nunca aprovadas exclusivamente por desenvolvedor ou agente de IA. Exigem responsável clínico identificado, justificativa, teste e registro da versão.

## Releases

Sem publicação clínica direta. Exigir staging, regressão, backup, rollback e autorização.

## Transparência

Código e especificação podem ser públicos; dados de produção, configurações sensíveis e dados pessoais nunca.
