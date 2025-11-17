# PROMPT 2: ARQUEOLOGIA MENTAL
## Cognitive Clone System v3.5 Web - Fase 1

> **ATENÇÃO:** Esta fase NUNCA avança automaticamente. Sempre pausar após operações críticas e aguardar comando do usuário.

---

## 🎯 OBJETIVO DESTA FASE

Extrair e organizar a **fundação biográfica** do target:
- Processar sources `-raw.md` (NÃO baixar novamente)
- Criar `-knowledge-v1.md` com: timeline, decisões críticas, quotes
- Atualizar `sources-index.json`
- Gerar `usage-report.md` (parcial)
- Checkpoint duplo

**Rate limit:** 20 requisições/hora (processamento moderado)

---

## 📋 INPUTS NECESSÁRIOS

- ✅ `sources/*-raw.md` (8 arquivos da Fase 0)
- ✅ `kb_sources.yaml` (catálogo de sources)
- ✅ `priority_matrix.yaml` (priorização)
- ✅ `sources/sources-index.json` (índice)

---

## 🔍 PASSO 1: PROCESSAR SOURCES -RAW.MD

### 1.1 Estratégia de Processamento

```python
# LER priority_matrix para ordem de processamento
with open("fase0_mapeamento/priority_matrix.yaml", "r") as f:
    matrix = yaml.safe_load(f)

sources_prioritarias = matrix["priority_matrix"]["fase1_arqueologia"]["sources_prioritarias"]
# Exemplo: ["T1-001", "T1-002", "T2-001"]

# Processar na ordem de prioridade
for source_id in sources_prioritarias:
    processar_source_fase1(source_id)
```

### 1.2 Função de Processamento

```python
def processar_source_fase1(source_id):
    """
    Extrai de -raw.md:
    1. Timeline events (cronológico)
    2. Critical decisions (momentos-chave)
    3. Direct quotes (voz do target)
    4. Behavioral patterns (macro)
    """
    
    # 1. Ler arquivo -raw.md
    raw_file = encontrar_raw_file(source_id)
    with open(raw_file, "r", encoding="utf-8") as f:
        raw_content = f.read()
    
    # 2. Extrair metadados YAML
    yaml_match = re.match(r'^---\n(.*?)\n---', raw_content, re.DOTALL)
    if yaml_match:
        metadata = yaml.safe_load(yaml_match.group(1))
    
    # 3. Extrair timeline events
    timeline_events = extrair_timeline(raw_content, metadata)
    
    # 4. Extrair critical decisions
    decisoes_criticas = extrair_decisoes(raw_content, metadata)
    
    # 5. Extrair quotes
    quotes = extrair_quotes(raw_content, metadata)
    
    # 6. Extrair patterns macro
    patterns = extrair_patterns_macro(raw_content, metadata)
    
    # 7. Criar -knowledge-v1.md
    criar_knowledge_v1(
        source_id,
        metadata,
        timeline_events,
        decisoes_criticas,
        quotes,
        patterns
    )
    
    return {
        "source_id": source_id,
        "timeline_events_count": len(timeline_events),
        "decisoes_count": len(decisoes_criticas),
        "quotes_count": len(quotes),
        "patterns_count": len(patterns)
    }
```

### 1.3 Extração de Timeline

```python
def extrair_timeline(raw_content, metadata):
    """
    Extrair eventos cronológicos com:
    - Data/período
    - Evento
    - Contexto
    - Impacto
    """
    
    timeline_events = []
    
    # Regex para detectar datas (simplificado)
    date_pattern = r'(19|20)\d{2}|[Ii]n \d{4}|[Aa]ge \d+'
    
    # Buscar contextos com datas
    paragraphs = raw_content.split("\n\n")
    
    for para in paragraphs:
        if re.search(date_pattern, para):
            # Extrair ano/período
            year_match = re.search(r'(19|20)\d{2}', para)
            year = year_match.group(0) if year_match else "Unknown"
            
            # Determinar tipo de evento
            event_type = classificar_evento(para)
            
            timeline_events.append({
                "period": year,
                "event": para[:200],  # Primeiras 200 chars
                "type": event_type,
                "source": metadata["source_id"],
                "context": para
            })
    
    # Ordenar cronologicamente
    timeline_events.sort(key=lambda x: x["period"])
    
    return timeline_events

def classificar_evento(texto):
    """Classificar tipo de evento"""
    texto_lower = texto.lower()
    
    if any(word in texto_lower for word in ["born", "birth", "childhood"]):
        return "childhood"
    elif any(word in texto_lower for word in ["founded", "started", "launched"]):
        return "founding"
    elif any(word in texto_lower for word in ["fired", "left", "resigned"]):
        return "career_change"
    elif any(word in texto_lower for word in ["died", "death", "passed"]):
        return "death"
    else:
        return "professional"
```

### 1.4 Extração de Decisões Críticas

```python
def extrair_decisoes(raw_content, metadata):
    """
    Extrair decisões críticas com:
    - Contexto da decisão
    - Opções consideradas
    - Escolha feita
    - Resultado/impacto
    """
    
    decisoes = []
    
    # Palavras-chave de decisão
    decision_keywords = [
        "decided", "decision", "chose", "choice",
        "opted", "determined", "resolved"
    ]
    
    paragraphs = raw_content.split("\n\n")
    
    for para in paragraphs:
        if any(kw in para.lower() for kw in decision_keywords):
            # Extrair contexto (parágrafo anterior se disponível)
            # Simplificado aqui
            
            decisoes.append({
                "decision": para[:300],
                "year": extrair_ano_proximo(para),
                "source": metadata["source_id"],
                "type": classificar_decisao(para)
            })
    
    return decisoes

def classificar_decisao(texto):
    """Classificar tipo de decisão"""
    texto_lower = texto.lower()
    
    if any(word in texto_lower for word in ["product", "design", "feature"]):
        return "product"
    elif any(word in texto_lower for word in ["hire", "fire", "team"]):
        return "people"
    elif any(word in texto_lower for word in ["strategy", "pivot", "direction"]):
        return "strategy"
    else:
        return "operational"
```

### 1.5 Extração de Quotes

```python
def extrair_quotes(raw_content, metadata):
    """
    Extrair citações diretas do target:
    - Texto da quote
    - Contexto
    - Tema
    """
    
    quotes = []
    
    # Detectar quotes (simplificado - melhorar com NLP)
    quote_pattern = r'"([^"]{20,200})"'
    
    matches = re.finditer(quote_pattern, raw_content)
    
    for match in matches:
        quote_text = match.group(1)
        
        # Verificar se é do target (heurística simples)
        context_before = raw_content[max(0, match.start()-100):match.start()]
        
        if target_mentioned_in_context(context_before):
            quotes.append({
                "quote": quote_text,
                "source": metadata["source_id"],
                "theme": classificar_tema_quote(quote_text),
                "year": extrair_ano_proximo(context_before)
            })
    
    return quotes

def classificar_tema_quote(quote):
    """Classificar tema da quote"""
    quote_lower = quote.lower()
    
    if any(word in quote_lower for word in ["design", "beautiful", "simple"]):
        return "design_philosophy"
    elif any(word in quote_lower for word in ["innovation", "future", "change"]):
        return "innovation"
    elif any(word in quote_lower for word in ["people", "team", "hire"]):
        return "people_management"
    else:
        return "general"
```

---

## 📝 PASSO 2: CRIAR -KNOWLEDGE-V1.MD

### 2.1 Estrutura do Arquivo

```python
def criar_knowledge_v1(source_id, metadata, timeline, decisoes, quotes, patterns):
    """
    Criar arquivo -knowledge-v1.md com:
    - YAML frontmatter atualizado
    - Timeline organizada
    - Decisões críticas
    - Quotes temáticas
    - Patterns macro
    - Tags em TODO conteúdo
    """
    
    source_name = metadata["source_name"]
    knowledge_file = f"sources/{source_name}-knowledge-v1.md"
    
    # Atualizar YAML
    yaml_content = f"""---
source_id: {metadata["source_id"]}
source_name: {metadata["source_name"]}
source_type: {metadata["source_type"]}
author: {metadata["author"]}
year: {metadata["year"]}
url: {metadata["url"]}
downloaded_at: {metadata["downloaded_at"]}
word_count: {metadata["word_count"]}
language: {metadata["language"]}
reliability: {metadata["reliability"]}
processing_status: phase1_completed
tier: {metadata["tier"]}

# Enriquecimento v1 (Fase 1)
enrichment_history:
  - fase: 1_arqueologia
    date: {datetime.now().isoformat()}Z
    added: [timeline_events, critical_decisions, quotes, patterns_macro]
    timeline_events_count: {len(timeline)}
    decisoes_count: {len(decisoes)}
    quotes_count: {len(quotes)}
    patterns_count: {len(patterns)}
---

# KNOWLEDGE BASE v1 - {metadata["source_name"]}

**Source:** {metadata["source_type"]} | **Reliability:** {metadata["reliability"]}% | **Tier:** {metadata["tier"]}

---

"""
    
    # TIMELINE
    yaml_content += "\n## 📅 TIMELINE EVENTS\n\n"
    
    # Agrupar por década
    timeline_by_decade = {}
    for event in timeline:
        decade = f"{event['period'][:3]}0s" if event['period'] != "Unknown" else "Unknown"
        if decade not in timeline_by_decade:
            timeline_by_decade[decade] = []
        timeline_by_decade[decade].append(event)
    
    for decade in sorted(timeline_by_decade.keys()):
        yaml_content += f"\n### #{event['type']} #{decade.replace('s', '')}\n"
        yaml_content += f"**{decade}**\n\n"
        
        for event in timeline_by_decade[decade]:
            yaml_content += f"**{event['period']} - {event['type'].title()}**\n"
            yaml_content += f"{event['event'][:200]}...\n\n"
    
    # DECISÕES CRÍTICAS
    yaml_content += "\n## 🎯 CRITICAL DECISIONS\n\n"
    
    for decisao in decisoes:
        decisao_type = decisao["type"]
        year = decisao.get("year", "Unknown")
        
        yaml_content += f"\n### #decision #critical #{decisao_type} #{year}\n"
        yaml_content += f"**{year} - {decisao_type.title()} Decision**\n\n"
        yaml_content += f"{decisao['decision']}\n\n"
    
    # QUOTES
    yaml_content += "\n## 💬 DIRECT QUOTES\n\n"
    
    # Agrupar por tema
    quotes_by_theme = {}
    for quote in quotes:
        theme = quote["theme"]
        if theme not in quotes_by_theme:
            quotes_by_theme[theme] = []
        quotes_by_theme[theme].append(quote)
    
    for theme, theme_quotes in quotes_by_theme.items():
        yaml_content += f"\n### #quote #signature #{theme}\n"
        yaml_content += f"**{theme.replace('_', ' ').title()}**\n\n"
        
        for quote in theme_quotes:
            year = quote.get("year", "")
            yaml_content += f'- "{quote["quote"]}" ({year})\n'
    
    # PATTERNS MACRO
    yaml_content += "\n## 🔍 BEHAVIORAL PATTERNS (Macro)\n\n"
    
    for pattern in patterns:
        yaml_content += f"\n### #pattern #{pattern['type']}\n"
        yaml_content += f"**{pattern['type'].title()}**\n\n"
        yaml_content += f"{pattern['description']}\n\n"
    
    # Salvar arquivo
    with open(knowledge_file, "w", encoding="utf-8") as f:
        f.write(yaml_content)
    
    print(f"   ✅ Criado: {knowledge_file}")
    
    return knowledge_file
```

---

## 📊 PASSO 3: ATUALIZAR sources-index.json

```python
def atualizar_index_fase1(source_id, stats):
    """
    Atualizar sources-index.json com:
    - usage.fase1 = true
    - contribution counts
    - files.current_version = 1
    - status = "v1_completed"
    """
    
    with open("sources/sources-index.json", "r") as f:
        index = json.load(f)
    
    # Encontrar source
    for source in index["sources"]:
        if source["id"] == source_id:
            # Atualizar usage
            source["usage"]["fase1"] = True
            
            # Atualizar contribution
            source["contribution"] = {
                "timeline_events": stats["timeline_events_count"],
                "critical_decisions": stats["decisoes_count"],
                "quotes": stats["quotes_count"],
                "patterns_macro": stats["patterns_count"]
            }
            
            # Atualizar files
            source["files"]["current_version"] = 1
            source["files"]["knowledge"] = f"{source['name']}-knowledge-v1.md"
            
            # Atualizar status
            source["status"] = "v1_completed"
            
            break
    
    # Atualizar processing_status global
    index["processing_status"]["v1_created"] += 1
    index["last_update"] = datetime.now().isoformat() + "Z"
    
    # Salvar
    with open("sources/sources-index.json", "w") as f:
        json.dump(index, f, indent=2)
    
    print(f"   ✅ Index atualizado para {source_id}")
```

---

## 📄 PASSO 4: GERAR usage-report.md

```markdown
# RELATÓRIO DE UTILIZAÇÃO DE SOURCES

**Fase:** 1 - Arqueologia Mental
**Data:** 2025-11-16T15:30:00Z
**Sources processadas:** 8/8 (100%)

---

## ✅ Sources Utilizadas: 8/8 (100%)

### **biografia-isaacson (T1-001)**
- ✅ Timeline events: 47 extraídos
- ✅ Critical decisions: 8 documentados
- ✅ Direct quotes: 34 capturados
- ✅ Patterns: 5 identificados
- **Contribuição para fase:** 68%
- **Status:** v1_completed

### **entrevista-d8-2007 (T1-002)**
- ✅ Timeline events: 3 extraídos
- ✅ Critical decisions: 2 documentados
- ✅ Direct quotes: 12 capturados
- ✅ Patterns: 2 identificados
- **Contribuição para fase:** 18%
- **Status:** v1_completed

### **profile-nyt-2011 (T2-001)**
- ✅ Timeline events: 5 extraídos
- ✅ Critical decisions: 1 documentado
- ✅ Direct quotes: 8 capturados
- ✅ Patterns: 1 identificado
- **Contribuição para fase:** 8%
- **Status:** v1_completed

### **wikipedia-en (T3-001)**
- ✅ Timeline events: 15 extraídos
- ✅ Critical decisions: 0 documentados
- ✅ Direct quotes: 3 capturados
- ✅ Patterns: 0 identificados
- **Contribuição para fase:** 6%
- **Status:** v1_completed

---

## 📊 Estatísticas Consolidadas

| Métrica | Total |
|---------|-------|
| Timeline events | 127 |
| Critical decisions | 18 |
| Direct quotes | 89 |
| Behavioral patterns | 12 |

---

## 🎯 Cobertura Temporal

| Período | Eventos | Cobertura |
|---------|---------|-----------|
| 1955-1970 | 23 | 65% |
| 1971-1985 | 38 | 88% |
| 1986-2000 | 42 | 95% |
| 2001-2011 | 24 | 98% |

---

## ⚠️ Gaps Identificados

1. **Período 1972-1976:** Apenas 3 eventos documentados
   - Recomendação: Buscar sources específicas sobre Reed College
   
2. **Relações familiares:** Apenas fontes secundárias
   - Recomendação: Buscar entrevistas com familiares
   
3. **Primeiros anos na Apple (1976-1980):** Detalhamento limitado
   - Recomendação: Buscar documentação técnica da época

---

## 🔄 Próxima Fase

**Fase 2: Linguística**
- Processar: `-knowledge-v1.md` (NÃO raw)
- Adicionar: linguistic patterns, catchphrases, syntax
- Criar: `-knowledge-v2.md`
```

**Salvar:** `sources/usage-report.md`

---

## 💾 PASSO 5: CONSOLIDAR EM mental_archaeology.md

```markdown
# MENTAL ARCHAEOLOGY - Steve Jobs
## Cognitive Clone System v3.5 Web - Fase 1

**Data de processamento:** 2025-11-16
**Sources processadas:** 8
**Total de dados extraídos:** 246 items

---

## 📅 TIMELINE CONSOLIDADA (127 eventos)

[Consolidação de TODOS os timeline events de TODAS as sources -knowledge-v1.md]

### #timeline #childhood #1955-1965
[...]

### #timeline #founding #1976-1985
[...]

### #timeline #exile #1985-1997
[...]

### #timeline #renaissance #1997-2011
[...]

---

## 🎯 CRITICAL DECISIONS (18 total)

[Consolidação de TODAS as decisões críticas]

### #decision #critical #founding #1976
[...]

### #decision #critical #product #1984
[...]

---

## 💬 SIGNATURE QUOTES (89 total)

[Consolidação de TODAS as quotes por tema]

### #quote #design_philosophy
[...]

### #quote #innovation
[...]

---

## 🔍 BEHAVIORAL PATTERNS (12 macro patterns)

[Consolidação de TODOS os patterns identificados]

### #pattern #perfectionism
[...]

### #pattern #simplicity
[...]

---

## 📊 QUALITY METRICS

- Timeline completeness: 88%
- Decision documentation: 85%
- Quote authenticity: 95%
- Pattern confidence: 80%
```

**Salvar:** `fase1_arqueologia/mental_archaeology.md`

---

## 💾 PASSO 6: CHECKPOINT DUPLO

### 6.1 Local
```json
{
  "fase": "1_arqueologia",
  "status": "completo",
  "completion_pct": 88,
  "started_at": "2025-11-16T15:00:00Z",
  "completed_at": "2025-11-16T15:45:00Z",
  "duration_minutes": 45,
  
  "dados_processados": {
    "sources_processadas": 8,
    "timeline_events_total": 127,
    "decisoes_total": 18,
    "quotes_total": 89,
    "patterns_total": 12,
    "knowledge_v1_created": 8
  },
  
  "outputs_gerados": [
    "mental_archaeology.md",
    "sources/biografia-isaacson-knowledge-v1.md",
    "sources/entrevista-d8-2007-knowledge-v1.md",
    "sources/usage-report.md"
  ]
}
```

### 6.2 Central
```python
progress["fases"]["1_arqueologia"]["status"] = "completo"
progress["fases"]["1_arqueologia"]["completion_pct"] = 88
progress["ultima_atualizacao"] = datetime.now().isoformat() + "Z"
progress["sources"]["total_processadas"] = 8
```

---

## 🖥️ PASSO 7: INTERFACE ASCII

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - Steve Jobs                                 ║
║  🔖 Session: 20251116-1452                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  📊 PROGRESSO GLOBAL                                             ║
║  ██████░░░░░░░░░░░░░ 33% completo                                ║
║                                                                  ║
║  ⏱️  Tempo decorrido: 1h 37min                                   ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ Fase 0: Mapeamento (COMPLETO - 92%)                          ║
║     └─ Sources: 8 catalogadas (2 Tier-1, 4 Tier-2, 2 Tier-3)    ║
║                                                                  ║
║  ✅ Fase 1: Arqueologia (COMPLETO - 88%)                         ║
║     ├─ Sources processadas: 8/8 ✅                               ║
║     ├─ Knowledge v1: 8 criados                                  ║
║     ├─ Timeline events: 127                                     ║
║     ├─ Critical decisions: 18                                   ║
║     ├─ Direct quotes: 89                                        ║
║     └─ Behavioral patterns: 12                                  ║
║                                                                  ║
║  📁 Outputs:                                                     ║
║     ✅ mental_archaeology.md                                     ║
║     ✅ sources/*-knowledge-v1.md (8 files)                       ║
║     ✅ sources/usage-report.md                                   ║
║                                                                  ║
║  ⏸️  Fase 2: Linguística - PENDENTE                              ║
║  ⏸️  Fase 3: Cognitiva - PENDENTE                                ║
║  ⏸️  Fase 4: Psicométrica - PENDENTE                             ║
║  ⏸️  Fase 5: Synthesis - PENDENTE                                ║
╠══════════════════════════════════════════════════════════════════╣
║  COMANDOS: [C]ontinuar | [R]efinar | [V]er | [A]bortar          ║
╚══════════════════════════════════════════════════════════════════╝

⏸️  SISTEMA PAUSADO - Aguardando comando...
```

---

## ⏸️ PAUSA OBRIGATÓRIA

**Fase 1 concluída com sucesso.**

Aguardando comando do usuário:

```
COMANDOS:
[C] Continuar → Avançar para PROMPT_3_LINGUISTICA_35.md (Fase 2)
[R] Refinar → Melhorar extração de alguma source específica
[V] Ver → Visualizar knowledge-v1 criados
[A] Abortar → Cancelar execução

Digite seu comando:
```

**⚠️ NÃO AVANÇAR AUTOMATICAMENTE. Aguardar input do usuário.**

---

## 📝 OUTPUTS GERADOS

- ✅ `mental_archaeology.md` (consolidação)
- ✅ `sources/*-knowledge-v1.md` (8 arquivos)
- ✅ `sources/usage-report.md` (atualizado)
- ✅ `sources/sources-index.json` (atualizado)
- ✅ Checkpoint duplo

---

## 🔄 PRÓXIMA FASE

**PROMPT_3_LINGUISTICA_35.md** - Fase 2: Linguística
- Ler `-knowledge-v1.md` (NÃO raw)
- Adicionar: linguistic patterns, catchphrases
- Criar `-knowledge-v2.md`

---

**Sistema aguardando comando para avançar...**