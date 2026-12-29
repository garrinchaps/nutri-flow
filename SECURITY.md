# Política de segurança

## Estado

O NutriFlow ainda é uma especificação. Não há aplicação de produção nem dados clínicos autorizados neste repositório.

## Reporte responsável

Não publique detalhes exploráveis de vulnerabilidades em Issues públicas. Será criado um canal privado de reporte antes do piloto. Não anexe prontuários, tokens ou credenciais.

## Riscos críticos

- paciente acessando dados de outro paciente;
- exposição de prontuário, exames, fotos ou dados de saúde;
- elevação de privilégio;
- segredo ou chave privilegiada exposta;
- bypass de RLS/autorização;
- alteração de dieta sem autoria/aprovação;
- exportação ou URL privada indevida;
- dados sensíveis em logs ou analytics.

## Requisitos antes de produção

Threat model, inventário de dados, MFA, sessões seguras, RLS e testes, rate limiting, proteção de upload, gestão de segredos, criptografia, backups e restauração, auditoria, gestão de dependências, plano de incidentes e pentest independente.

Consulte docs/09-PRIVACIDADE-E-SEGURANCA.md.
