# 43 — Guia Técnico para Desenvolvedores

## Visão Arquitetural

**Importante:** A visão de monólito modular apresentada aqui é uma **hipótese inicial**, não um mandato. A arquitetura real será decidida com base em evidências, validação e ADRs. O programador pode propor alternativas justificadas.

### Hipótese Inicial: Monólito Modular

Um monólito modular é proposto como ponto de partida porque:
- Simplifica o desenvolvimento inicial para uma equipe pequena
- Reduz complexidade operacional (um único deploy, um banco)
- Permite extração de módulos para serviços futuros se necessário
- Facilita testes e depuração

Isso **não** significa que a aplicação deve ser um monólito para sempre. A decisão deve ser revista quando:
- A equipe crescer
- Os requisitos de escalabilidade mudarem
- Módulos específicos precisarem de isolamento

## Separação de Domínios

O sistema é organizado nos seguintes domínios lógicos:

### 1. Identity / Access
- Autenticação e autorização
- Perfis de usuário (nutricionista, paciente, administrador)
- Gestão de contas e permissões
- RBAC e verificação de vínculo profissional-paciente

### 2. Practice / Patient
- Gestão de pacientes (CRUD)
- Dados demográficos e de contato
- Histórico clínico resumido
- Vínculo nutricionista-paciente

### 3. Intake / Assessment
- Anamnese e histórico alimentar
- Avaliação antropométrica
- Exames e resultados
- Medidas e evolution

### 4. Food Catalog / Provenance
- Base de alimentos com proveniência rastreável
- Fontes, licenças, versões e qualidade dos dados
- Captura por código de barras e rótulo
- Dicionário de nutrientes

### 5. Diet Planning
- Planejamento e prescrição alimentar
- Templates e modelos de refeições
- Montador de dietas com poucos cliques
- Cálculos auditáveis

### 6. Substitutions
- Substituições alimentares
- Pedidos de revisão pelo paciente
- Aprovação profissional
- Regras de substituição automática (quando liberadas)

### 7. Recipes / Shopping
- Receitas e listas de compras
- conversão de medidas e unidades
- Porções e controle

### 8. Reports / Export
- Relatórios nutricionais
- Exportação em PDF e outros formatos
- Compartilhamento seguro
- Dashboards e evolução

### 9. Messaging / Notifications
- Comunicação profissional-paciente
- Notificações e lembretes
- Caixa de entrada
- Mensageria assíncrona

### 10. Audit / Jobs
- Auditoria de ações e mudanças
- Trilha de auditoria completa
- Jobs assíncronos (envio de email, relatórios, backup)
- Logging estruturado

## Proposta de Organização de Pastas

**Esta é uma sugestão substituível.** O programador pode reorganizar conforme necessário, desde que justifique em ADR.

```
src/
├── domains/
│   ├── identity/
│   │   ├── domain/
│   │   ├── application/
│   │   └── infrastructure/
│   ├── practice/
│   ├── intake/
│   ├── food-catalog/
│   ├── diet-planning/
│   ├── substitutions/
│   ├── recipes/
│   ├── reports/
│   ├── messaging/
│   └── audit/
├── shared/
│   ├── kernel/
│   ├── types/
│   └── utils/
├── api/
│   ├── controllers/
│   ├── middleware/
│   └── routes/
└── infrastructure/
    ├── database/
    ├── storage/
    ├── cache/
    └── external/
```

## Limites entre Camadas

### UI (Interface)
- Componentes de apresentação
- Não contém lógica de negócio
- Apenas renderiza dados e emite eventos
- Pode consumir múltiplos use cases

### Domain (Domínio)
- Regras de negócio puras
- Entidades e value objects
- Sem dependência de infraestrutura
- Invariáveis do domínio

### Application (Aplicação)
- Orquestra casos de uso
- Coordena repositórios e serviços
- Define fronteiras transacionais
- Não contém regras de negócio

### Infrastructure (Infraestrutura)
- Implementação de repositórios
- Acesso a banco de dados
- Integração com serviços externos
- Implementação de gateways

## Regras para Dependências

- **UI** → pode depender de **Application**
- **Application** → pode depender de **Domain**
- **Domain** → não depende de nenhuma outra camada
- **Infrastructure** → implementa interfaces do **Domain** e **Application**
- Nunca importar de camada superior
- Nunca importar infraestrutura em domain
- Dependências sempre apontam "para dentro" (hexagonal/clean architecture)

## Contratos

- Toda interface entre camadas deve ser tipada
- Contratos documentados (OpenAPI para API, TypeScript types para interno)
- Mudanças em contratos exigem versionamento e deprecação gradual
- Nunca quebrar contrato sem migração planejada

## Tipos, Unidades e Decimais

- **NUNCA** representar dado ausente como zero
- Todo nutriente tem: unidade, fonte, versão, status e regra de cálculo
- Usar `null` vs `0` explicitamente — zero é um valor clínico válido
- Decimais: usar tipos apropriados (Decimal, não float) para valores monetários e nutricionais
- Unidades: armazenar em unidade canônica, converter na apresentação
- Precisão: definir casas decimais por tipo de dado e documentar

## Validação

- Validar na borda (API/input) e no domínio (regras de negócio)
- Validar tipos, formatos, faixas e obrigatoriedade
- Nunca confiar em validação apenas no frontend
- Mensagens de erro não devem vazar detalhes internos
- Validação de dados clínicos exige regras específicas (ex: IMC fora de faixa lógica)

## Tratamento de Erros

- Erros de domínio: lançar exceções específicas (ex: `DietNotReadyToPublish`)
- Erros de infraestrutura: logar e tentar recovery
- Erros de validação: retornar 400 com detalhes sanitizados
- Nunca engolir exceções silenciosamente
- Erros críticos devem ser rastreáveis (trace ID)
- Distinguir erros recuperáveis de não-recuperáveis

## Migrations

- Toda mudança de schema deve ter migration com rollback
- Migrations são versionadas e sequenciais
- Nunca editar migration já aplicada em produção
- Migrar dados existentes quando schema muda (data migration)
- Testar migration em staging antes de produção
- Migração destrutiva exige backup, rollback e aprovação

## Jobs

- Jobs assíncronos para operações demoradas (emails, relatórios, backups)
- Idempotência obrigatória (job pode ser executado mais de uma vez)
- Dead letter queue para falhas
- Monitoramento de fila e tempo de processamento
- Retry com backoff exponencial
- Não bloquear request-response com jobs síncronos

## Storage

- Arquivos clínicos em storage privado com autorização
- Nunca expor URL direta de arquivo clínico
- URLs assinadas com expiração curta
- Backup automático e testado
- Verificação de integridade (checksum)

## Cache

- Cache para dados de leitura frequente (catálogo de alimentos, configurações)
- Invalidação explícita quando dados mudam
- TTL documentado por tipo de dado
- Nunca cachear dados sensíveis sem criptografia
- Cache não é fonte de verdade

## Acessibilidade

- WCAG 2.2 nível AA como meta
- Testes com leitores de tela
- Contraste adequado (4.5:1 para texto normal)
- Navegação por teclado completa
- Textos alternativos em imagens
- Formulários com labels e mensagens de erro claras
- Responsivo para mobile (paciente usa celular)

## Performance

- Definir SLOs por endpoint (docs/31)
- Monitoring de latência e throughput
- N+1 queries proibidas
- Paginação obrigatória em listagens
- Índices de banco para queries frequentes
- Compressão de resposta habilitada
- Lazy loading para componentes pesados

## Observability

- Logs estruturados (JSON) com trace ID
- Métricas: latência, erro, throughput, recursos
- Tracing distribuído para requests
- Alertas para erros críticos e degradação
- Não logar PII ou dados de saúde
- Dashboard de saúde do sistema

## Feature Flags

- Feature flags para funcionalidades em desenvolvimento
- Flags devem ser removidas após lançamento
- Não criar flag para bug fix simples
- Documentar cada flag e critério de remoção
- Flags não devem vazar para o usuário final

## Segurança

- Ver docs/09 e docs/35 integralmente
- Isolamento de acesso aplicado no servidor e provado por testes negativos; RLS obrigatória em todas as tabelas expostas se a tecnologia escolhida a utilizar
- Autorização server-side em ações sensíveis
- Nunca expor chave privilegiada no cliente
- Segredos em secret manager, nunca no Git
- Sanitizar inputs e outputs
- Rate limiting em endpoints públicos
- CORS configurado corretamente
- Headers de segurança (CSP, HSTS, etc.)

## Licenças

- Verificar licença de cada fonte de dados nutricional
- Nunca usar dados sem licença verificada
- Documentar licença e proveniência de cada fonte
- Respeitar termos de uso de APIs externas
- Ver LICENSE-DECISION.md para licença do projeto

## Estratégia de Testes

- **Unitários:** regras de negócio, cálculos, validações
- **Integração:** repositórios, serviços, APIs
- **E2E:** fluxos críticos (montar dieta, publicar plano)
- **Segurança:** RLS, autorização, injeção
- **Acessibilidade:** navegação, contraste, leitores de tela
- **Performance:** carga, stress, soak

Cada teste deve:
- Falhar antes da correção (quando aplicável)
- Ser determinístico
- Ter nome descritivo
- Cobrir casos extremos e bordas

## Critérios de Arquitetura

Uma mudança arquitetural é aceitável quando:
- Resolve um problema real e documentado
- Tem ADR registrado
- Não quebra contratos existentes sem migração
- Tem testes cobrindo o comportamento
- Tem rollback definido
- Foi revisada por pelo menos um programador humano

## ADRs (Architecture Decision Records)

- Toda decisão arquitetural significativa requer ADR
- Usar template em `docs/adr/0000-template.md`
- ADRs são imutáveis após aprovação (criar novo ADR para revisão)
- Incluir: status, contexto, decisão, alternativas, consequências, segurança, validação

## O que é Invariável

- Dados de pacientes são privados e isolados por conta
- Dado desconhecido não vira zero
- Recomendação incerta não vira certeza
- Mudança clínica nunca é publicada sem revisão profissional
- Substituição automática somente quando previamente liberada
- Todo nutriente tem unidade, fonte, versão, status e regra de cálculo
- Isolamento de acesso aplicado no servidor e provado por testes negativos; RLS obrigatória em todas as tabelas expostas se a tecnologia escolhida a utilizar
- Segredos nunca no repositório
- Autorização server-side em ações sensíveis

## O que o Programador Pode Mudar Justificadamente

- Organização de pastas e estrutura de módulos
- Escolha de frameworks e bibliotecas (com justificativa)
- Padrões de código e estilo (com lint/formatter)
- Estratégia de cache e otimização
- Divisão exata entre domínios
- Ferramentas de CI/CD
- Padrão de testes (unit/integration/e2e ratio)
- Qualquer decisão técnica que não viole os invariantes acima

---

*Este guia é um ponto de partida. O programador é encorajado a questionar, propor alternativas e documentar decisões.*
