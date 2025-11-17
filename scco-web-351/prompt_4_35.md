# PROMPT 4: ARQUITETURA COGNITIVA
## Cognitive Clone System v3.5 Web - Fase 3

> **ATENÇÃO:** Esta fase NUNCA avança automaticamente. Sempre pausar após operações críticas e aguardar comando do usuário.

---

## 🎯 OBJETIVO DESTA FASE

Mapear a **arquitetura cognitiva** do target:
- Ler `-knowledge-v2.md` (⭐ NÃO processar v1 ou raw)
- Adicionar: decision heuristics, valores, modos operacionais
- Criar `-knowledge-v3.md` (v2 + cognitive data)
- **GERAR `conflicts-detected.json`** (detectar contradições entre sources)
- Atualizar index + report
- Checkpoint duplo

**Rate limit:** 15 requisições/hora

---

## 📋 INPUTS NECESSÁRIOS

- ✅ `sources/*-knowledge-v2.md` (8 arquivos da Fase 2)
- ✅ `mental_archaeology.md` (timeline e decisões)
- ✅ `priority_matrix.yaml`

---

## 🔍 PASSO 1: LER -KNOWLEDGE-V2.MD

```python
def processar_source_fase3(source_id):
    """
    Processar -knowledge-v2.md para adicionar cognitive data
    NÃO processar v1 ou raw novamente
    """
    
    # 1. Encontrar arquivo -knowledge-v2.md
    v2_file = encontrar_knowledge_v2(source_id)
    
    # 2. Ler conteúdo
    with open(v2_file, "r", encoding="utf-8") as f:
        v2_content = f.read()
    
    # 3. Extrair metadados
    yaml_match = re.match(r'^---\n(.*?)\n---', v2_content, re.DOTALL)
    metadata = yaml.safe_load(yaml_match.group(1))
    
    # 4. ⭐ FOCAR em:
    #    - Seção CRITICAL DECISIONS (já na v1/v2)
    #    - Seção BEHAVIORAL PATTERNS (já na v1/v2)
    #    - Seção QUOTES (contexto de decisões)
    
    decisoes_section = extrair_secao(v2_content, "CRITICAL DECISIONS")
    patterns_section = extrair_secao(v2_content, "BEHAVIORAL PATTERNS")
    quotes_section = extrair_secao(v2_content, "DIRECT QUOTES")
    
    # 5. Analisar arquitetura cognitiva
    cognitive_data = analisar_cognicao(
        decisoes_section,
        patterns_section,
        quotes_section,
        metadata
    )
    
    # 6. Criar -knowledge-v3.md
    criar_knowledge_v3(source_id, v2_content, metadata, cognitive_data)
    
    return cognitive_data
```

---

## 🧠 PASSO 2: ANÁLISE COGNITIVA

### 2.1 Extrair Decision Heuristics

```python
def analisar_cognicao(decisoes, patterns, quotes, metadata):
    """
    Extrair:
    1. Decision heuristics (regras de decisão)
    2. Values manifestations (valores em ação)
    3. Cognitive patterns (modos de pensar)
    4. Operational modes (modos de trabalho)
    """
    
    # 1. Heurísticas de decisão
    heuristics = extrair_heuristics(decisoes, quotes)
    
    # 2. Manifestações de valores
    values = extrair_valores(decisoes, patterns, quotes)
    
    # 3. Padrões cognitivos
    cognitive_patterns = extrair_cognitive_patterns(patterns, quotes)
    
    # 4. Modos operacionais
    operational_modes = extrair_modos_operacionais(patterns)
    
    return {
        "decision_heuristics": heuristics,
        "values_manifestations": values,
        "cognitive_patterns": cognitive_patterns,
        "operational_modes": operational_modes
    }

def extrair_heuristics(decisoes_text, quotes_text):
    """
    Identificar heurísticas de decisão:
    - Regras implícitas
    - Princípios orientadores
    - Atalhos mentais
    """
    
    heuristics = []
    
    # Padrões de heurística
    heuristic_patterns = [
        r"always (.*?)\.",
        r"never (.*?)\.",
        r"if (.*?), then (.*?)\.",
        r"when (.*?), (.*?)\.",
    ]
    
    combined_text = decisoes_text + "\n" + quotes_text
    
    for pattern in heuristic_patterns:
        matches = re.finditer(pattern, combined_text, re.IGNORECASE)
        for match in matches:
            heuristics.append({
                "rule": match.group(0),
                "type": classificar_heuristic(match.group(0)),
                "source": "decision_pattern"
            })
    
    # Heurísticas derivadas de decisões críticas
    # Exemplo: "Fired everyone who didn't meet standards" → "Fire fast on underperformance"
    derived_heuristics = derivar_heuristics_de_decisoes(decisoes_text)
    heuristics.extend(derived_heuristics)
    
    return heuristics[:15]  # Top 15

def classificar_heuristic(rule):
    """Classificar tipo de heurística"""
    rule_lower = rule.lower()
    
    if any(word in rule_lower for word in ["product", "design", "quality"]):
        return "product_excellence"
    elif any(word in rule_lower for word in ["people", "hire", "fire"]):
        return "people_management"
    elif any(word in rule_lower for word in ["simple", "focus", "less"]):
        return "simplicity"
    elif any(word in rule_lower for word in ["fast", "quick", "now"]):
        return "speed"
    else:
        return "general"

def extrair_valores(decisoes_text, patterns_text, quotes_text):
    """
    Identificar valores manifestados em ações:
    - Core values
    - Trade-offs revelados
    - Prioridades
    """
    
    values = {
        "core_values": [],
        "trade_offs": [],
        "priorities": []
    }
    
    # Valores core (derivados de padrões recorrentes)
    combined = decisoes_text + patterns_text + quotes_text
    
    value_keywords = {
        "excellence": ["excellence", "best", "great", "insanely great"],
        "simplicity": ["simple", "simplicity", "minimal", "focus"],
        "innovation": ["innovation", "new", "different", "revolutionary"],
        "design": ["design", "beautiful", "aesthetic", "elegant"],
        "speed": ["fast", "quick", "now", "immediately"]
    }
    
    for value, keywords in value_keywords.items():
        count = sum(combined.lower().count(kw) for kw in keywords)
        if count > 3:  # Threshold
            values["core_values"].append({
                "value": value,
                "frequency": count,
                "evidence_count": count
            })
    
    # Trade-offs (decisões que revelam prioridades)
    values["trade_offs"] = extrair_tradeoffs(decisoes_text)
    
    return values

def extrair_cognitive_patterns(patterns_text, quotes_text):
    """
    Padrões de pensamento:
    - First principles thinking
    - Analogical reasoning
    - Systems thinking
    """
    
    patterns = {
        "first_principles": detectar_first_principles(quotes_text),
        "analogical_reasoning": detectar_analogias(quotes_text),
        "systems_thinking": detectar_systems_thinking(patterns_text)
    }
    
    return patterns

def extrair_modos_operacionais(patterns_text):
    """
    Modos de operação:
    - Deep work mode
    - Collaboration mode
    - Crisis mode
    """
    
    modes = []
    
    mode_indicators = {
        "deep_focus": ["focused", "obsessed", "intense", "detail"],
        "collaboration": ["team", "together", "we", "collaboration"],
        "crisis_management": ["crisis", "urgent", "emergency", "critical"]
    }
    
    for mode, keywords in mode_indicators.items():
        if any(kw in patterns_text.lower() for kw in keywords):
            modes.append({
                "mode": mode,
                "triggers": keywords,
                "description": f"Identified by keywords: {', '.join(keywords)}"
            })
    
    return modes
```

---

## 📝 PASSO 3: CRIAR -KNOWLEDGE-V3.MD

```python
def criar_knowledge_v3(source_id, v2_content, metadata, cognitive_data):
    """
    Criar -knowledge-v3.md:
    - COPIAR v2_content completo
    - ADICIONAR seções cognitivas
    - ATUALIZAR YAML
    """
    
    source_name = metadata["source_name"]
    v3_file = f"sources/{source_name}-knowledge-v3.md"
    
    # Atualizar YAML
    yaml_updated = atualizar_yaml_v3(metadata, cognitive_data)
    
    # Remover YAML antigo
    v2_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v2_content, flags=re.DOTALL)
    
    # Construir v3
    v3_content = f"""{yaml_updated}

{v2_sem_yaml}

---

## 🧠 COGNITIVE ARCHITECTURE (Fase 3)

### #cognitive #heuristics #decision_rules
**DECISION HEURISTICS**

{formatar_heuristics(cognitive_data["decision_heuristics"])}

### #cognitive #values #manifestations
**VALUES MANIFESTATIONS**

**Core Values:**
{formatar_core_values(cognitive_data["values_manifestations"]["core_values"])}

**Trade-offs Revelados:**
{formatar_tradeoffs(cognitive_data["values_manifestations"]["trade_offs"])}

### #cognitive #patterns #thinking
**COGNITIVE PATTERNS**

**First Principles Thinking:**
{formatar_first_principles(cognitive_data["cognitive_patterns"]["first_principles"])}

**Analogical Reasoning:**
{formatar_analogias(cognitive_data["cognitive_patterns"]["analogical_reasoning"])}

### #cognitive #modes #operational
**OPERATIONAL MODES**

{formatar_modos(cognitive_data["operational_modes"])}

---
"""
    
    # Salvar
    with open(v3_file, "w", encoding="utf-8") as f:
        f.write(v3_content)
    
    print(f"   ✅ Criado: {v3_file}")
    
    return v3_file

def atualizar_yaml_v3(metadata, cognitive_data):
    """YAML com enrichment v3"""
    
    return f"""---
source_id: {metadata["source_id"]}
source_name: {metadata["source_name"]}
source_type: {metadata["source_type"]}
# ... outros campos mantidos ...
processing_status: phase3_completed

enrichment_history:
  - fase: 1_arqueologia
    date: {metadata["enrichment_history"][0]["date"]}
    added: [timeline_events, critical_decisions, quotes, patterns_macro]
  
  - fase: 2_linguistica
    date: {metadata["enrichment_history"][1]["date"]}
    added: [linguistic_patterns, catchphrases, syntactic_patterns, signature_vocabulary]
  
  # ⭐ Enriquecimento v3 (Fase 3)
  - fase: 3_cognicao
    date: {datetime.now().isoformat()}Z
    added: [decision_heuristics, values_manifestations, cognitive_patterns, operational_modes]
    heuristics_count: {len(cognitive_data["decision_heuristics"])}
    core_values_count: {len(cognitive_data["values_manifestations"]["core_values"])}
    cognitive_patterns_count: {sum(len(p) for p in cognitive_data["cognitive_patterns"].values())}
---
"""
```

---

## 🔍 PASSO 4: DETECTAR CONFLITOS ENTRE SOURCES

### 4.1 Criar conflicts-detected.json

```python
def detectar_conflitos_entre_sources():
    """
    Analisar TODAS as sources -knowledge-v3.md
    Detectar contradições factuais
    """
    
    import glob
    
    # Ler todas as v3
    v3_files = glob.glob("sources/*-knowledge-v3.md")
    
    sources_data = []
    for file in v3_files:
        with open(file, "r") as f:
            content = f.read()
            
        # Extrair timeline events e decisões
        yaml_match = re.match(r'^---\n(.*?)\n---', content, re.DOTALL)
        metadata = yaml.safe_load(yaml_match.group(1))
        
        timeline = extrair_secao(content, "TIMELINE")
        decisoes = extrair_secao(content, "CRITICAL DECISIONS")
        
        sources_data.append({
            "source_id": metadata["source_id"],
            "reliability": metadata["reliability"],
            "timeline": timeline,
            "decisoes": decisoes
        })
    
    # Detectar conflitos
    conflicts = []
    
    # 1. Conflitos de datas
    date_conflicts = detectar_conflitos_datas(sources_data)
    conflicts.extend(date_conflicts)
    
    # 2. Conflitos de fatos
    fact_conflicts = detectar_conflitos_fatos(sources_data)
    conflicts.extend(fact_conflicts)
    
    # Salvar
    conflicts_json = {
        "total_conflicts": len(conflicts),
        "detected_at": datetime.now().isoformat() + "Z",
        "conflicts": conflicts
    }
    
    with open("sources/conflicts-detected.json", "w") as f:
        json.dump(conflicts_json, f, indent=2)
    
    print(f"   ⚠️  Conflitos detectados: {len(conflicts)}")
    
    return conflicts_json

def detectar_conflitos_datas(sources_data):
    """Detectar contradições em datas de eventos"""
    
    conflicts = []
    
    # Simplificado: comparar datas de eventos similares
    # Exemplo: "founding of Apple" pode ter datas diferentes
    
    # Extrair eventos com anos
    events_by_description = {}
    
    for source in sources_data:
        # Parse timeline (simplificado)
        timeline_text = source["timeline"]
        
        # Regex para detectar: "YYYY - Event description"
        matches = re.finditer(r'(\d{4})\s*-\s*([^\n]+)', timeline_text)
        
        for match in matches:
            year = match.group(1)
            event_desc = match.group(2)[:50]  # Primeiros 50 chars
            
            # Normalizar descrição
            event_key = event_desc.lower()
            
            if event_key not in events_by_description:
                events_by_description[event_key] = []
            
            events_by_description[event_key].append({
                "source": source["source_id"],
                "year": year,
                "reliability": source["reliability"]
            })
    
    # Detectar conflitos (mesmo evento, anos diferentes)
    for event_desc, occurrences in events_by_description.items():
        if len(occurrences) > 1:
            years = list(set([occ["year"] for occ in occurrences]))
            
            if len(years) > 1:
                # Conflito detectado!
                conflicts.append({
                    "topic": event_desc,
                    "type": "date_conflict",
                    "sources_conflitantes": occurrences,
                    "resolution": f"Usar fonte mais confiável (reliability {max(occ['reliability'] for occ in occurrences)})",
                    "preserved_in_phase3": True
                })
    
    return conflicts

def detectar_conflitos_fatos(sources_data):
    """Detectar contradições factuais"""
    
    # Simplificado aqui - pode ser expandido
    return []
```

---

## 📊 PASSO 5: CONSOLIDAR EM cognitive_architecture.md

```markdown
# COGNITIVE ARCHITECTURE - Steve Jobs
## Cognitive Clone System v3.5 Web - Fase 3

**Data:** 2025-11-16
**Sources processadas:** 8
**Heurísticas identificadas:** 42
**Core values:** 8

---

## 🎯 DECISION HEURISTICS (42 total)

[Consolidação de TODAS as heurísticas]

### #heuristic #product_excellence
1. "Always ship something you'd want to use yourself"
2. "If it's not insanely great, don't ship it"
3. "Say no to 1000 things to say yes to the few that matter"

### #heuristic #people_management
4. "Fire fast on underperformance, hire slow"
5. "A players hire A players, B players hire C players"

### #heuristic #simplicity
6. "Remove until you can't remove anymore"
7. "Simple can be harder than complex"

[...]

---

## 💎 CORE VALUES (8 identificados)

1. **Excellence** (evidências: 127)
2. **Simplicity** (evidências: 98)
3. **Innovation** (evidências: 87)
4. **Design** (evidências: 76)
5. **Speed** (evidências: 54)
[...]

---

## ⚖️ TRADE-OFFS REVELADOS

1. **Perfeição vs. Prazos:** Sempre escolheu perfeição
2. **Controle vs. Parceria:** Preferiu controle total
3. **Features vs. Simplicidade:** Sempre simplicidade

---

## 🧩 COGNITIVE PATTERNS

**First Principles Thinking:** 15 exemplos
**Analogical Reasoning:** 23 exemplos
**Systems Thinking:** 12 exemplos

---

## 🎭 OPERATIONAL MODES

1. **Deep Focus Mode:** (triggers: product launches, critical decisions)
2. **Collaboration Mode:** (triggers: design reviews, strategic planning)
3. **Crisis Mode:** (triggers: existential threats)

---

## 📊 QUALITY METRICS

- Heuristics confidence: 82%
- Values manifestation accuracy: 88%
- Cognitive patterns reliability: 85%
```

---

## 💾 PASSO 6: CHECKPOINT DUPLO + INTERFACE + PAUSA

```json
// Local checkpoint
{
  "fase": "3_cognicao",
  "status": "completo",
  "completion_pct": 82,
  "dados_processados": {
    "sources_processadas": 8,
    "heuristics_total": 42,
    "core_values": 8,
    "knowledge_v3_created": 8,
    "conflicts_detected": 3
  }
}
```

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - Steve Jobs                                 ║
║  🔖 Session: 20251116-1452                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  📊 PROGRESSO GLOBAL                                             ║
║  ██████████████░░░░░ 67% completo                                ║
║                                                                  ║
║  ⏱️  Tempo decorrido: 2h 47min                                   ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ Fase 0: Mapeamento (92%)                                     ║
║  ✅ Fase 1: Arqueologia (88%)                                    ║
║  ✅ Fase 2: Linguística (85%)                                    ║
║                                                                  ║
║  ✅ Fase 3: Cognitiva (COMPLETO - 82%)                           ║
║     ├─ Sources processadas: 8/8 ✅                               ║
║     ├─ Knowledge v3: 8 criados                                  ║
║     ├─ Heurísticas: 42                                          ║
║     ├─ Core values: 8                                           ║
║     ├─ Cognitive patterns: 50                                   ║
║     └─ ⚠️  Conflitos detectados: 3                               ║
║                                                                  ║
║  📁 Outputs:                                                     ║
║     ✅ cognitive_architecture.md                                 ║
║     ✅ sources/*-knowledge-v3.md (8 files)                       ║
║     ✅ sources/conflicts-detected.json ⚠️                        ║
║                                                                  ║
║  ⏸️  Fase 4: Psicométrica - PENDENTE                             ║
║  ⏸️  Fase 5: Synthesis - PENDENTE                                ║
╠══════════════════════════════════════════════════════════════════╣
║  COMANDOS: [C]ontinuar | [R]efinar | [V]er | [A]bortar          ║
╚══════════════════════════════════════════════════════════════════╝

⏸️  SISTEMA PAUSADO - Aguardando comando...
```

---

## ⏸️ PAUSA OBRIGATÓRIA

Aguardando comando: **[C]ontinuar | [R]efinar | [V]er | [A]bortar**

**⚠️ NÃO AVANÇAR AUTOMATICAMENTE.**

---

## 📝 OUTPUTS GERADOS

- ✅ `cognitive_architecture.md`
- ✅ `sources/*-knowledge-v3.md` (8 arquivos)
- ✅ `sources/conflicts-detected.json` ⚠️
- ✅ Checkpoint duplo

---

## 🔄 PRÓXIMA FASE

**PROMPT_5_PSICOMETRICA_35.md** - Fase 4
- Ler `-knowledge-v3.md`
- Adicionar: psychometric evidence
- Criar `-knowledge-v4.md` e `-knowledge.md` final