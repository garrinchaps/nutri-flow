# 10 — Qualidade, testes, bots e monitoramento

## Filosofia

Bots encontram problemas cedo, registram evidência e abrem alertas. Não aprovam decisões clínicas, alteram prontuários ou publicam mudanças sensíveis sem autorização.

## Pipeline de CI proposto

Em cada PR:
1. lint/formatação;
2. typecheck;
3. testes unitários;
4. domínio/cálculos;
5. autorização/RLS;
6. integração;
7. E2E das jornadas críticas;
8. scan de dependências e segredos;
9. verificação de migração;
10. build;
11. relatório/status.

Merge só com checks obrigatórios e revisão. Branch principal protegida.

## Bots

### Integridade
Compilação, tipos, lint e dependências. Abre Issue com evidência; não muda regra clínica.

### Dados nutricionais
Esquema, unidade, ausência, duplicata, plausibilidade e diferenças entre versões. Gera relatório; humano aprova alterações.

### Segurança
Secret scanning, vulnerabilidades, dependências, análise estática e permissões. Pentest antes de dados reais.

### Isolamento
Cenários com dois pacientes e profissional tentando acessar IDs, planos, mensagens e arquivos alheios. Qualquer acesso indevido bloqueia release.

### Regressão visual/funcional
Jornadas sintéticas em navegadores e telas. Diferenças visuais são triadas por humano.

### Disponibilidade
Verifica endpoint de saúde, latência e dependências, sem dados pessoais.

### Backup
Verifica idade/integridade e restaura em ambiente isolado.

### Atualização de fontes
Detecta nova versão, importa por canal autorizado, compara e prepara staging.

### Acessibilidade
Análise automatizada mais revisão manual com leitor de tela.

## Testes de domínio

Cálculo por 100 g/100 ml; conversão; medida caseira; nutriente desconhecido; total parcial; arredondamento; receita/rendimento; versão de alimento; plano publicado; substituição autorizada; solicitação; restrição; edição concorrente.

Casos de referência são aprovados pelo nutricionista antes de servirem como oráculo.

## Testes de segurança

Acesso horizontal/vertical, sessão revogada, token expirado, convite reutilizado, URL assinada expirada, arquivo de outro usuário, injeção, recuperação de senha, exportação sem autorização, vazamento em log, RLS em CRUD, views/functions/storage.

## Observabilidade

Disponibilidade, p50/p95/p99, taxa de erro, fila, falha de importação/notificação, latência de consulta, sucesso de autosave, idade do backup e falha de job. Não instrumentar conteúdo clínico.

## SLOs iniciais para validar

- disponibilidade de 99,5% mensal após MVP, com janela de manutenção documentada;
- sucesso de autosave > 99,9% nas condições cobertas;
- zero acesso cruzado conhecido;
- restauração testada ao menos trimestralmente;
- alertas de falha crítica em minutos;
- p95 dentro do orçamento de cada operação.

São metas, não desempenho já comprovado.

## Releases

Staging, smoke tests, revisão, backup, migração reversível quando possível, feature flags, publicação gradual, monitoramento e rollback.

## Severidade

- SEV-0: exposição de saúde, acesso cruzado ou plano alterado indevidamente.
- SEV-1: indisponibilidade ampla ou perda de dados.
- SEV-2: função crítica degradada com alternativa.
- SEV-3: problema visual/não crítico.

## Evidência por release

Commit, build, testes, scans, migrações, revisão clínica quando necessária, smoke test, métricas pós-release, decisão e rollback.
