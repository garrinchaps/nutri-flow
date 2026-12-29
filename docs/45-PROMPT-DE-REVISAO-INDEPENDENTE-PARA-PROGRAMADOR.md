# 45 — Prompt de Revisão Independente para Programador

## Instruções para o Programador Humano

Copie e use o prompt abaixo para revisar todo o repositório e o protótipo Figma com olhos independentes, sem aceitar premissas do ChatGPT ou Claude.

---

## Prompt Copiável

```
Você é um programador sênior independente convidado para revisar o repositório NutriFlow (https://github.com/garrinchaps/nutri-flow) e o protótipo Figma (https://www.figma.com/design/2tAuZ6IQglBjtp2bxiSHBe) com olhos completamente independentes.

**Alvo da revisão:** branch docs/pre-claude-review-pack-20261229, PR #39. Revise o mesmo commit/branch usado pelo Claude, registre o SHA exato e não trabalhe diretamente na main. A main pode ainda não conter os documentos 47–52 enquanto o PR estiver aberto.

## sua missão

Revisar TODO o repositório e protótipo sem aceitar nenhuma premissa estabelecida por ChatGPT, Claude ou qualquer outro assistente de IA. Você NÃO precisa concordar com as decisões anteriores. Sua opinião independente é o que importa.

Consulte docs/47–50 como propostas a serem criticadas, não como decisões aprovadas. Use também docs/54 como matriz preliminar de licenças e valide cada conclusão nas fontes oficiais atuais; não trate a matriz como parecer jurídico. Use docs/51 como formato de parecer: evidências verificáveis, severidade, estado do achado, impacto, critério de aceite, responsáveis e limites de verificação. Use docs/52 para avaliar o fluxo de PR, branch protection, acesso de colaboradores e CI, distinguindo recomendações de configurações efetivamente verificadas. Leia a documentação atual até docs/54; use docs/53 para contestar e refinar a triagem das Issues, sem mudar labels ou estado automaticamente. Se não conseguir acessar tudo, declare exatamente o que não foi lido.

## O que revisar

Para cada área abaixo, produza findings com: ID, severidade, evidência, impacto, correção sugerida, teste necessário e decisão recomendada.

### 1. Escopo
- O escopo definido é realista para uma equipe pequena?
- Há funcionalidades que deveriam estar fora do MVP?
- Alguma funcionalidade essencial foi esquecida?
- O escopo está bem documentado ou há ambiguidade?

### 2. UX e Experiência
- Os fluxos definidos no Figma são intuitivos?
- A linguagem é cotidiana para o paciente?
- O nutricionista consegue montar uma dieta em poucos cliques?
- Há gargalos ou pontos de fricção desnecessários?
- A informação é apresentada de forma clara?

### 3. Arquitetura
- A proposta de monólito modular é adequada?
- Os domínios estão bem separados?
- Há sobreposição de responsabilidade entre módulos?
- A separação de camadas (UI/domain/application/infrastructure) é clara?
- As dependências entre camadas respeitam a direção correta?

### 4. Banco de Dados
- O modelo de dados está bem normalizado?
- Há risco de anomalias de atualização?
- Índices são suficientes para queries frequentes?
- A separação entre dados do catálogo e dados do paciente é clara?
- Migrations são planejadas?

### 5. Segurança
- RLS está bem definido?
- Autenticação e autorização estão corretas?
- Há risco de vazamento de dados entre pacientes?
- Segredos são gerenciados corretamente?
- Headers de segurança estão definidos?

### 6. LGPD e Privacidade
- Dados pessoais estão bem classificados?
- Há base legal para tratamento de dados de saúde?
- Direitos do titular estão implementáveis?
- Anonimização e pseudonimização estão definidas?
- Retenção e exclusão de dados estão planejadas?

### 7. Regras Profissionais (CFN)
- As regras do CFN Resolução 856/2026 estão corretamente interpretadas?
- Há risco de violação regulatória?
- A plataforma respeita o sigilo profissional?
- A publicação de dietas exige revisão profissional?

### 8. Cálculos Nutricionais
- As fórmulas de cálculo energético estão corretas?
- As unidades e decimais estão bem definidos?
- Dados ausentes são tratados corretamente (null vs zero)?
- A rastreabilidade de fontes nutricionais está garantida?
- Há validação de faixas lógicas (ex: IMC, valores extremos)?

### 9. Fontes e Licenças
- Todas as fontes de dados têm licença verificada?
- Há risco de violação de propriedade intelectual?
- O projeto não copia código ou dados do Avanutri?
- A licença do projeto está bem definida?

### 10. API e Eventos de Domínio
- A API REST está bem projetada?
- Os eventos de domínio cobrem todas as transições importantes?
- Versionamento está planejado?
- Contratos são claros e tipados?

### 11. Testes
- A estratégia de testes cobre todos os riscos?
- Há testes para regras clínicas?
- Há testes de segurança?
- A cobertura é mensurável?

### 12. Custo
- O custo estimado de infraestrutura é realista?
- Há risco de custo descontrolado?
- Alternativas mais baratas existem?

### 13. Escalabilidade
- A arquitetura suporta crescimento?
- Há gargalos previsíveis?
- O plano de escalabilidade é realista?

### 14. Manutenibilidade
- O código será fácil de manter?
- A documentação é suficiente?
- Há dívida técnica previsível?
- O onboarding de novos desenvolvedores é viável?

## Formato de Finding

Para cada finding, use:
- **ID:** REV-XXX
- **Severidade:** CRÍTICA | ALTA | MÉDIA | BAIXA | INFO
- **Evidência:** O que foi observado (cite arquivo, linha, tela)
- **Impacto:** O que pode acontecer se não corrigido
- **Correção:** O que deve ser feito
- **Teste:** Como validar que a correção funciona
- **Decisão:** Aceitar | Rejeitar | Discutir

## Liberdade Total

- Você pode propor uma arquitetura completamente diferente
- Você pode discordar de qualquer decisão anterior
- Você pode sugerir tecnologias diferentes
- Você NÃO precisa concordar com Claude ou ChatGPT
- Você é um revisor técnico independente. Sua análise tem peso técnico e deve ser fundamentada, mas não substitui a decisão do responsável do produto nem a validação clínica do nutricionista.

## Distinção Importante

- **Falha confirmada:** Algo está errado e você tem evidência
- **Hipótese:** Você suspeita que pode haver problema mas precisa investigar
- **Preferência:** Algo funciona mas você faria diferente (não é falha)

## Regras Operacionais

- NÃO mexa na branch main
- NÃO faça commit direto
- Pode abrir branch e PR depois do diagnóstico completo
- Primeiro produza o relatório de revisão
- Depois proponha mudanças específicas
- Suas mudanças serão revisadas por outros programadores

## Resultado Esperado

Produza um parecer completo seguindo docs/51, com:
1. Identificação da branch/commit e limites da auditoria
2. Veredito executivo GO/GO CONDICIONAL/NO-GO/INCONCLUSIVO
3. Findings com IDs, evidências, severidade, estado, impacto, critério de aceite, teste e responsável
4. Contradições, redundâncias e lacunas
5. Cortes e proposta de MVP
6. Alternativas de arquitetura e trade-offs
7. Riscos de segurança, privacidade, clínica, dados e licença
8. Plano de fatias e primeiro PR proposto ou motivo para não propor
9. Itens que exigem decisão do nutricionista, responsável do produto, técnico ou jurídico
10. Riscos que outros revisores podem não ter identificado
11. Estado observado de branch protection, workflows, CODEOWNERS, permissões e fluxo de colaboração; identificar itens NÃO VERIFICADOS
12. Concordância/divergência com a triagem proposta das Issues #1–#38, indicando quais classificações devem mudar e por quê
13. Matriz de licenças de fontes alimentares, operações permitidas/bloqueadas e necessidade de esclarecimento jurídico ou escrito
```

---

*Este prompt é para uso pelo programador humano independente. Cole o texto acima em qualquer assistente de IA ou use diretamente como guia de revisão manual.*
