# MANUAL DE EXECUÇÃO
## Cognitive Clone System v3.5 Web

**Versão:** 3.5-web  
**Data:** 2025-11-16  
**Ambiente:** Claude Code Web (claude.ai/code)

---

## 📋 ÍNDICE

1. [Visão Geral](#visão-geral)
2. [Pré-requisitos](#pré-requisitos)
3. [Fluxo Completo de Execução](#fluxo-completo)
4. [Sistema de Sources/Knowledge](#sistema-sources)
5. [Checkpoint Duplo](#checkpoint-duplo)
6. [Troubleshooting](#troubleshooting)
7. [Estimativas de Tempo](#estimativas)
8. [FAQ](#faq)

---

## 🎯 VISÃO GERAL

O **Cognitive Clone System v3.5 Web** gera clones cognitivos de alta fidelidade através de 6 fases sequenciais:

```
Fase 0: Mapeamento       → Web search + Download sources
Fase 1: Arqueologia      → Timeline + Decisões + Quotes
Fase 2: Linguística      → Catchphrases + Patterns linguísticos
Fase 3: Cognitiva        → Heurísticas + Valores + Modos
Fase 4: Psicométrica     → DISC + Big Five + Enneagram
Fase 5: Synthesis        → System Prompt FINAL (3500-5000 palavras)
```

**Inovações da v3.5:**
- ✅ Sistema inteligente de sources/knowledge com versionamento incremental
- ✅ Checkpoint duplo (local + central)
- ✅ Interface ASCII após cada fase
- ✅ Pausa obrigatória entre fases
- ✅ NUNCA reprocessar sources (v1→v2→v3→v4)
- ✅ Detecção automática de conflitos
- ✅ Relatórios de uso automáticos

---

## 📋 PRÉ-REQUISITOS

### Hardware/Software
- ✅ Acesso ao Claude Code Web (claude.ai/code)
- ✅ Créditos Claude suficientes (~$50-100 por clone)
- ✅ Repositório git inicializado
- ✅ Conexão estável à internet

### Conhecimento Necessário
- ✅ Git básico (branch, commit, push)
- ✅ Markdown
- ✅ YAML (básico)
- ✅ JSON (básico)

### Preparação
1. Escolher target (pessoa a ser clonada)
2. Conhecimento prévio sobre o target (helpful mas não obrigatório)
3. Ler este manual completamente antes de começar

---

## 🚀 FLUXO COMPLETO DE EXECUÇÃO

### **FASE -1: PREPARAÇÃO**

**Tempo estimado:** 10 minutos

1. **Carregar configuração:**
   ```bash
   # No Claude Code Web
   Carregar: 0_prompt_config_35.yaml
   ```

2. **Definir target:**
   ```
   TARGET_NAME: "Steve Jobs"
   ```

3. **Iniciar sistema:**
   ```bash
   Carregar: PROMPT_0_INICIALIZACAO_35.md
   Executar conforme instruções
   ```

4. **Validar estrutura criada:**
   ```bash
   tree -L 1
   # Deve mostrar: .config/, sources/, fase0-5/
   ```

---

### **FASE 0: MAPEAMENTO** (40-60 min)

**Objetivo:** Catalogar e baixar sources sobre o target

**Arquivo:** `PROMPT_1_PREPARACAO_35.md`

**Passos:**
1. Web search estruturado (Tier 1→2→3→4)
2. Triagem e priorização
3. Download via `web_fetch` → **sources/-raw.md**
4. Catalogação em `kb_sources.yaml`
5. Inicialização de `sources-index.json`

**Outputs esperados:**
- ✅ `kb_sources.yaml` (8 sources catalogadas)
- ✅ `priority_matrix.yaml`
- ✅ `sources/*-raw.md` (8 arquivos)
- ✅ `sources/sources-index.json`

**⚠️ ATENÇÃO:**
- NÃO pular web search - é crítico
- Garantir pelo menos 3 sources Tier-1
- Preservar URLs originais
- Validar word count total > 100k palavras

**Checkpoint:**
```bash
# Validar
cat .config/progress.json | jq '.fases."0_mapeamento".status'
# Deve retornar: "completo"
```

**⏸️ PAUSA:** Sistema aguarda comando [C]ontinuar

---

### **FASE 1: ARQUEOLOGIA** (40-50 min)

**Objetivo:** Extrair timeline, decisões, quotes

**Arquivo:** `PROMPT_2_ARQUEOLOGIA_35.md`

**Passos:**
1. Processar **sources/-raw.md** (NÃO web_fetch novamente)
2. Extrair: timeline events, critical decisions, quotes
3. Criar **sources/-knowledge-v1.md** (raw + extrações)
4. Atualizar `sources-index.json`
5. Gerar `sources/usage-report.md`

**Outputs esperados:**
- ✅ `mental_archaeology.md` (consolidação)
- ✅ `sources/*-knowledge-v1.md` (8 arquivos)
- ✅ `sources/usage-report.md`

**⚠️ ATENÇÃO:**
- NÃO ler raw novamente - ler APENAS v1
- Timeline deve ter 100+ eventos
- Decisões críticas: 15-25
- Quotes: 80-120

**Checkpoint:**
```bash
cat .config/progress.json | jq '.fases."1_arqueologia".completion_pct'
# Deve ser >= 80
```

**⏸️ PAUSA:** Sistema aguarda comando [C]ontinuar

---

### **FASE 2: LINGUÍSTICA** (30-40 min)

**Objetivo:** Analisar assinatura linguística

**Arquivo:** `PROMPT_3_LINGUISTICA_35.md`

**Passos:**
1. Ler **sources/-knowledge-v1.md** (⭐ NÃO raw, NÃO processar tudo)
2. Focar em seção QUOTES (já extraída)
3. Analisar: catchphrases, syntactic patterns, vocabulary
4. Criar **sources/-knowledge-v2.md** (v1 + linguistic)
5. Atualizar index + report

**Outputs esperados:**
- ✅ `language_forensics.md`
- ✅ `sources/*-knowledge-v2.md` (8 arquivos)

**⚠️ ATENÇÃO:**
- Enriquecimento incremental: v2 = v1 + linguistic
- NÃO reprocessar raw ou v1 completos
- Catchphrases: 50-100
- Signature words: 100-200

**⏸️ PAUSA:** Sistema aguarda comando [C]ontinuar

---

### **FASE 3: COGNITIVA** (35-45 min)

**Objetivo:** Mapear arquitetura cognitiva

**Arquivo:** `PROMPT_4_COGNITIVA_35.md`

**Passos:**
1. Ler **sources/-knowledge-v2.md** (NÃO v1, NÃO raw)
2. Focar em: CRITICAL DECISIONS, BEHAVIORAL PATTERNS
3. Extrair: heuristics, valores, cognitive patterns
4. Criar **sources/-knowledge-v3.md** (v2 + cognitive)
5. **GERAR `conflicts-detected.json`** (detectar contradições)
6. Atualizar index + report

**Outputs esperados:**
- ✅ `cognitive_architecture.md`
- ✅ `sources/*-knowledge-v3.md` (8 arquivos)
- ✅ `sources/conflicts-detected.json` ⚠️

**⚠️ ATENÇÃO:**
- Heurísticas: 30-50
- Core values: 5-10
- Conflitos detectados devem ser resolvidos

**⏸️ PAUSA:** Sistema aguarda comando [C]ontinuar

---

### **FASE 4: PSICOMÉTRICA** (30-40 min)

**Objetivo:** Criar perfil psicométrico completo

**Arquivo:** `PROMPT_5_PSICOMETRICA_35.md`

**Passos:**
1. Ler **sources/-knowledge-v3.md** (NÃO v2, v1 ou raw)
2. Mapear para frameworks: DISC, Big Five, Enneagram, MBTI
3. Identificar: superpowers, kryptonites
4. Criar **sources/-knowledge-v4.md** (v3 + psychometric)
5. **Criar sources/-knowledge.md FINAL** (consolidação)
6. Finalizar index + report

**Outputs esperados:**
- ✅ `psychometric_profile.md`
- ✅ `sources/*-knowledge-v4.md` (8 arquivos)
- ✅ `sources/*-knowledge.md` (8 arquivos FINAIS) ⭐

**⚠️ ATENÇÃO:**
- TODOS os frameworks devem ser preenchidos
- Superpowers: 3-5
- Kryptonites: 2-4
- knowledge.md = versão FINAL para Fase 5

**⏸️ PAUSA:** Sistema aguarda comando [C]ontinuar

---

### **FASE 5: SYNTHESIS** (45-60 min)

**Objetivo:** Gerar system prompt FINAL executável

**Arquivo:** `PROMPT_6_SYSTEM_PROMPT_35.md`

**Passos:**
1. Ler TODOS os **sources/-knowledge.md** finais (8 arquivos)
2. Consolidar fases 1-4
3. Gerar `system_prompt_FINAL.md` com 16 seções
4. Gerar `test_scenarios.md` (validação)
5. Checkpoint final

**Outputs esperados:**
- ✅ `system_prompt_FINAL.md` (3500-5000 palavras)
- ✅ `test_scenarios.md`

**⚠️ VALIDAÇÃO CRÍTICA:**
- [ ] 16 seções completas
- [ ] 3500-5000 palavras
- [ ] ZERO placeholders
- [ ] 40+ marcadores de autenticidade
- [ ] Heurísticas específicas
- [ ] Catchphrases reais

**🎉 FINALIZAÇÃO:** Sistema completo!

---

## 📚 SISTEMA DE SOURCES/KNOWLEDGE

### Arquitetura de Versionamento

```
sources/
├── biografia-isaacson-raw.md           # Fase 0: web_fetch completo
├── biografia-isaacson-knowledge-v1.md  # Fase 1: + timeline, decisões, quotes
├── biografia-isaacson-knowledge-v2.md  # Fase 2: v1 + linguistic
├── biografia-isaacson-knowledge-v3.md  # Fase 3: v2 + cognitive
├── biografia-isaacson-knowledge-v4.md  # Fase 4: v3 + psychometric
├── biografia-isaacson-knowledge.md     # FINAL: consolidação de v4
│
├── sources-index.json                  # Índice central (atualizado em TODAS fases)
├── usage-report.md                     # Relatório de uso (auto-gerado)
└── conflicts-detected.json             # Conflitos (gerado na Fase 3)
```

### Metadados YAML (Obrigatórios)

```yaml
---
source_id: T1-001
source_name: biografia-isaacson
source_type: biography
author: Walter Isaacson
year: 2011
url: https://...                        # ⭐ OBRIGATÓRIA
downloaded_at: 2025-11-16T14:52:00Z
word_count: 180000
language: en
reliability: 98
processing_status: phase3_completed     # Atualizado a cada fase
tier: 1

enrichment_history:
  - fase: 1_arqueologia
    date: 2025-11-16T15:00:00Z
    added: [timeline_events, critical_decisions, quotes]
  - fase: 2_linguistica
    date: 2025-11-16T15:30:00Z
    added: [linguistic_patterns, catchphrases]
  - fase: 3_cognicao
    date: 2025-11-16T16:00:00Z
    added: [heuristics, values, cognitive_patterns]
---
```

### Sistema de Tags

```markdown
### #timeline #childhood #formative #1955-1960
**Early Years in Silicon Valley**
[conteúdo...]

### #decision #critical #founding #1976
**Decision to Found Apple Computer**
[conteúdo...]

### #quote #signature #innovation
"Stay hungry, stay foolish"
[conteúdo...]

### #heuristic #simplicity #product
"Remove until you can't remove anymore"
[conteúdo...]
```

**Tags são OBRIGATÓRIAS em todo conteúdo knowledge.**

---

## 🔄 CHECKPOINT DUPLO

### Arquitetura

```
┌─────────────────────────────────────────┐
│  CHECKPOINT LOCAL (por fase)            │
│  fase1_arqueologia/.checkpoint.json     │
│  - Dados específicos da fase            │
│  - Outputs gerados                      │
│  - Métricas de qualidade                │
└─────────────────────────────────────────┘
              ↓ sync ↓
┌─────────────────────────────────────────┐
│  CHECKPOINT CENTRAL (fonte da verdade)  │
│  .config/progress.json                  │
│  - Estado global do sistema             │
│  - Consolidação de todas fases          │
│  - Fonte de recovery                    │
└─────────────────────────────────────────┘
```

### Operação de Checkpoint

```python
# 1. Atualizar local
escrever("fase1_arqueologia/.checkpoint.json", dados)

# 2. Atualizar central (⭐ FONTE DA VERDADE)
progress = ler(".config/progress.json")
progress["fases"]["1_arqueologia"] = dados
progress["ultima_atualizacao"] = timestamp()
escrever(".config/progress.json", progress)

# 3. Validar sincronização
assert local.status == central.fases["1_arqueologia"].status

# 4. Interface ASCII
mostrar_interface()

# 5. ⏸️ PAUSAR
aguardar_comando_usuario()
```

### Recovery de Checkpoint

```python
# Se execução interrompida, retomar de:
progress = ler(".config/progress.json")
fase_atual = progress["fase_atual"]

# Carregar prompt correspondente
if fase_atual == "1_arqueologia":
    carregar("PROMPT_2_ARQUEOLOGIA_35.md")
    # Sistema retoma de onde parou
```

---

## 🔧 TROUBLESHOOTING

### Problema: "Source not found"

**Sintoma:** Arquivo -raw.md não encontrado na Fase 1

**Solução:**
```bash
# Verificar se sources foram baixados
ls sources/*-raw.md
# Se vazio, voltar para Fase 0
```

### Problema: "Rate limit exceeded"

**Sintoma:** Erro 429 da API

**Solução:**
```bash
# Aguardar 1 hora
# Ou reduzir número de requests simultâneos
# Rate limits por fase:
# Fase 0: 40 req/h
# Fase 1-3: 15-20 req/h
# Fase 4-5: 5-10 req/h
```

### Problema: "Checkpoint sync failed"

**Sintoma:** Local e central desincronizados

**Solução:**
```bash
# Sempre confiar no CENTRAL (.config/progress.json)
cat .config/progress.json
# Recriar checkpoint local baseado no central
```

### Problema: "Word count too low"

**Sintoma:** System prompt < 3500 palavras

**Solução:**
```bash
# Verificar se TODAS as seções foram preenchidas
# Adicionar mais detalhes em:
# - Heurísticas (expandir explicação)
# - Perfil psicométrico (adicionar evidências)
# - Contexto histórico (mais eventos)
```

### Problema: "Placeholders detected"

**Sintoma:** System prompt com [placeholder] ou TODO

**Solução:**
```bash
# NUNCA aceitar placeholders
# Voltar para fase relevante
# Exemplo: placeholder em heurísticas → voltar Fase 3
```

### Problema: "Conflitos não resolvidos"

**Sintoma:** `conflicts-detected.json` com conflitos sem resolução

**Solução:**
```bash
# Abrir conflicts-detected.json
# Para cada conflito:
# 1. Verificar reliability das sources
# 2. Escolher fonte mais confiável
# 3. Documentar decisão
# 4. Atualizar knowledge files
```

---

## ⏱️ ESTIMATIVAS DE TEMPO

### Por Fase

| Fase | Tempo Estimado | Rate Limit | Outputs |
|------|----------------|------------|---------|
| 0: Mapeamento | 40-60 min | 40 req/h | 8 raw files |
| 1: Arqueologia | 40-50 min | 20 req/h | 8 v1 files |
| 2: Linguística | 30-40 min | 15 req/h | 8 v2 files |
| 3: Cognitiva | 35-45 min | 15 req/h | 8 v3 files |
| 4: Psicométrica | 30-40 min | 10 req/h | 8 v4 + 8 final |
| 5: Synthesis | 45-60 min | 5 req/h | system prompt |
| **TOTAL** | **3h30-4h30** | - | - |

### Fatores que Afetam Tempo

- ⏱️ Complexidade do target (mais conhecido = mais rápido)
- ⏱️ Qualidade das sources (Tier-1 = mais rápido)
- ⏱️ Rate limiting (pode adicionar 20-30% ao tempo)
- ⏱️ Refinamentos (cada iteração = +20-40 min)

---

## ❓ FAQ

### 1. Posso processar múltiplos targets simultaneamente?

**Sim**, após Fase 0. Cada target terá seu próprio branch e diretório. O rate limit será dividido entre sessões ativas.

### 2. Posso pular uma fase?

**Não.** As fases são sequenciais e interdependentes. Pular uma fase resultará em system prompt incompleto.

### 3. Como adicionar mais sources depois?

```bash
# Adicionar na Fase 0
# 1. Web search para nova source
# 2. Download → sources/nova-source-raw.md
# 3. Atualizar kb_sources.yaml
# 4. Atualizar sources-index.json
# 5. Reprocessar fases 1-5 (ou apenas processar nova source)
```

### 4. Como refinar uma fase específica?

```bash
# Usar comando [R]efinar na interface
# Ou recarregar prompt específico
# Exemplo: refinar Fase 2
carregar("PROMPT_3_LINGUISTICA_35.md")
# Ajustar parâmetros e reprocessar
```

### 5. Posso usar outros LLMs além de Claude?

**Sim**, mas:
- Fase 0 requer `web_search` e `web_fetch` (específico de Claude)
- Fases 1-5 podem ser adaptadas para outros LLMs
- System prompt final é LLM-agnostic

### 6. Como validar qualidade do clone?

```bash
# 1. Usar test_scenarios.md
# 2. Testar em situações reais
# 3. Comparar respostas com citações reais do target
# 4. Buscar marcadores de autenticidade
# 5. Verificar consistência entre respostas
```

### 7. O que fazer se sources tiverem contradições?

**conflicts-detected.json** lista todas contradições. Resolução:
1. Priorizar source com maior `reliability`
2. Se empate, priorizar Tier mais baixo (Tier-1 > Tier-2)
3. Documentar decisão
4. Atualizar knowledge files

### 8. Como melhorar autenticidade do clone?

- ✅ Adicionar mais sources Tier-1
- ✅ Focar em entrevistas longas (transcrições)
- ✅ Incluir quotes diretas
- ✅ Validar heurísticas contra decisões reais
- ✅ Testar com test_scenarios

### 9. Posso comercializar clones criados?

**Atenção:** Considere aspectos legais e éticos:
- Direitos de imagem/personalidade
- Aprovação do target (se vivo)
- Uso ético da tecnologia
- Não use para desinformação

### 10. Como contribuir para o projeto?

```bash
# 1. Fork do repositório
# 2. Criar branch: feature/melhoria-X
# 3. Implementar melhorias
# 4. Testar completamente
# 5. Pull request com documentação
```

---

## 📞 SUPORTE

**Documentação:**
- Este manual
- Comentários inline nos prompts
- Examples em cada fase

**Troubleshooting:**
- Seção Troubleshooting deste manual
- Logs em .config/progress.json
- Checkpoints locais

---

## 🎯 PRÓXIMOS PASSOS

Após gerar clone:
1. ✅ Copiar `system_prompt_FINAL.md` para LLM
2. ✅ Testar com `test_scenarios.md`
3. ✅ Validar autenticidade
4. ✅ Refinar se necessário
5. ✅ Deploy!

---

## 📊 CHECKLIST FINAL

Antes de considerar clone completo:

**Estrutura:**
- [ ] 6 fases executadas
- [ ] Todos checkpoints passaram
- [ ] progress.json completo
- [ ] sources-index.json atualizado

**Sources:**
- [ ] 8+ sources catalogadas
- [ ] Pelo menos 3 Tier-1
- [ ] Todos -knowledge.md finais criados
- [ ] Conflitos resolvidos

**System Prompt:**
- [ ] 3500-5000 palavras
- [ ] 16 seções completas
- [ ] Zero placeholders
- [ ] 40+ marcadores de autenticidade
- [ ] Heurísticas específicas
- [ ] Catchphrases reais

**Validação:**
- [ ] test_scenarios.md criado
- [ ] Testes passam
- [ ] Consistência verificada
- [ ] Autenticidade validada

**✅ SE TODOS CHECADOS → CLONE PRONTO PARA DEPLOY!**

---

**Cognitive Clone System v3.5 Web - Manual Completo** ✅

**Versão:** 3.5-web  
**Última atualização:** 2025-11-16  
**Autor:** Sistema SCCO