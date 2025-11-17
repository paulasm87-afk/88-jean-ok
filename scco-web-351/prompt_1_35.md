# PROMPT 1: PREPARAÇÃO - MAPEAMENTO DE SOURCES
## Cognitive Clone System v3.5 Web - Fase 0

> **ATENÇÃO:** Esta fase NUNCA avança automaticamente. Sempre pausar após operações críticas e aguardar comando do usuário.

---

## 🎯 OBJETIVO DESTA FASE

Mapear, catalogar e baixar TODAS as sources relevantes sobre o target:
- Web search estruturado e intensivo
- Catalogação em `kb_sources.yaml`
- Download completo via `web_fetch` → **sources/-raw.md**
- Inicialização de `sources-index.json`
- Checkpoint duplo (local + central)

**Rate limit:** 40 requisições/hora (fase mais intensiva)

---

## 📋 INPUTS NECESSÁRIOS

- ✅ `.config/target.json` (nome do target)
- ✅ `.config/progress.json` (estado central)
- ✅ `sources/sources-index.json` (índice vazio)

---

## 🔍 PASSO 1: WEB SEARCH ESTRUTURADO

### 1.1 Estratégia de Busca Multi-camada

Executar buscas em **4 camadas** (Tier 1→2→3→4):

```python
# TIER 1: Sources Primárias (Reliability: 90-100)
tier1_queries = [
    f"{target_name} official biography",
    f"{target_name} autobiography",
    f"{target_name} authorized biography",
    f"{target_name} memoir",
    f"{target_name} official website",
    f"{target_name} official interviews archive"
]

# TIER 2: Sources Secundárias de Qualidade (Reliability: 70-89)
tier2_queries = [
    f"{target_name} interview transcript",
    f"{target_name} profile New York Times",
    f"{target_name} profile The Atlantic",
    f"{target_name} profile Vanity Fair",
    f"{target_name} documentary transcript",
    f"{target_name} podcast transcript long-form"
]

# TIER 3: Sources Terciárias (Reliability: 50-69)
tier3_queries = [
    f"{target_name} analysis",
    f"{target_name} psychological profile",
    f"{target_name} behavioral analysis",
    f"{target_name} Wikipedia",
    f"{target_name} Stanford Encyclopedia",
    f"{target_name} academic paper personality"
]

# TIER 4: Sources Complementares (Reliability: 30-49)
tier4_queries = [
    f"{target_name} quotes compilation",
    f"{target_name} anecdotes",
    f"{target_name} stories colleagues",
    f"{target_name} Reddit AMA",
    f"{target_name} Twitter archive"
]
```

### 1.2 Executar Buscas

```python
import time

resultados_totais = []

for tier, queries in [
    (1, tier1_queries),
    (2, tier2_queries),
    (3, tier3_queries),
    (4, tier4_queries)
]:
    print(f"\n=== TIER {tier} ===")
    
    for query in queries:
        # web_search
        results = web_search(query)
        
        for result in results[:3]:  # Top 3 por query
            resultados_totais.append({
                "tier": tier,
                "query": query,
                "title": result.title,
                "url": result.url,
                "snippet": result.snippet
            })
        
        time.sleep(1)  # Rate limiting
    
    print(f"Tier {tier} completo: {len(results)} sources encontradas")

print(f"\n✅ Total de sources candidatas: {len(resultados_totais)}")
```

**Meta:** Pelo menos **20-30 sources candidatas** catalogadas.

---

## 📊 PASSO 2: TRIAGEM E PRIORIZAÇÃO

### 2.1 Avaliar Cada Source

```python
def avaliar_source(url, title, snippet, tier):
    """
    Critérios de avaliação:
    - Extensão (preferir long-form)
    - Originalidade (primária > secundária)
    - Timestamp (recente ou histórica?)
    - Autenticidade (fonte oficial?)
    """
    score = 0
    
    # Tier (peso 40%)
    if tier == 1: score += 40
    elif tier == 2: score += 30
    elif tier == 3: score += 20
    else: score += 10
    
    # Long-form detection (peso 30%)
    long_form_indicators = ["biography", "interview", "transcript", "profile", "documentary"]
    if any(ind in title.lower() or ind in snippet.lower() for ind in long_form_indicators):
        score += 30
    
    # Fonte confiável (peso 20%)
    trusted_domains = ["nytimes.com", "newyorker.com", "theatlantic.com", "wired.com", "vanityfair.com"]
    if any(domain in url for domain in trusted_domains):
        score += 20
    
    # Originalidade (peso 10%)
    if "official" in title.lower() or "authorized" in title.lower():
        score += 10
    
    return score

# Aplicar avaliação
for source in resultados_totais:
    source["score"] = avaliar_source(
        source["url"],
        source["title"],
        source["snippet"],
        source["tier"]
    )

# Ordenar por score
resultados_totais.sort(key=lambda x: x["score"], reverse=True)
```

### 2.2 Selecionar Top Sources

```python
# META: 8-12 sources no total
# - Pelo menos 3 Tier-1
# - 3-5 Tier-2
# - 2-3 Tier-3
# - Opcional: 1-2 Tier-4

sources_selecionadas = []

# Garantir mínimos por tier
tier1_sources = [s for s in resultados_totais if s["tier"] == 1][:5]
tier2_sources = [s for s in resultados_totais if s["tier"] == 2][:5]
tier3_sources = [s for s in resultados_totais if s["tier"] == 3][:3]

sources_selecionadas = tier1_sources + tier2_sources + tier3_sources

print(f"✅ Sources selecionadas: {len(sources_selecionadas)}")
print(f"   - Tier 1: {len(tier1_sources)}")
print(f"   - Tier 2: {len(tier2_sources)}")
print(f"   - Tier 3: {len(tier3_sources)}")
```

---

## 📥 PASSO 3: DOWNLOAD COMPLETO (web_fetch)

### 3.1 Criar Sources -raw.md

```python
import hashlib
from datetime import datetime

for idx, source in enumerate(sources_selecionadas, start=1):
    # Gerar source_id: T{tier}-{num:03d}
    source_id = f"T{source['tier']}-{idx:03d}"
    
    # Normalizar nome do arquivo
    source_name = source["title"].lower()
    source_name = source_name.replace(" ", "-")
    source_name = re.sub(r'[^a-z0-9\-]', '', source_name)[:50]  # Max 50 chars
    
    # web_fetch: baixar conteúdo completo
    print(f"\n🔽 Baixando: {source['title']}")
    raw_content = web_fetch(source["url"])
    
    # Contar palavras
    word_count = len(raw_content.split())
    
    # Calcular reliability baseado no tier
    reliability_map = {1: 95, 2: 80, 3: 60, 4: 40}
    reliability = reliability_map[source["tier"]]
    
    # Detectar tipo de source
    source_type = detectar_tipo(source["title"], source["url"])
    
    # Criar arquivo -raw.md com YAML frontmatter
    raw_file_path = f"sources/{source_name}-raw.md"
    
    raw_content_yaml = f"""---
source_id: {source_id}
source_name: {source_name}
source_type: {source_type}
author: {detectar_autor(source)}
year: {detectar_ano(source)}
url: {source["url"]}
downloaded_at: {datetime.now().isoformat()}Z
word_count: {word_count}
language: en
reliability: {reliability}
processing_status: raw
tier: {source["tier"]}
query_used: "{source["query"]}"
---

# {source["title"]}

**URL:** {source["url"]}
**Downloaded:** {datetime.now().strftime("%Y-%m-%d %H:%M")}
**Tier:** {source["tier"]}

---

{raw_content}
"""
    
    # Salvar arquivo
    with open(raw_file_path, "w", encoding="utf-8") as f:
        f.write(raw_content_yaml)
    
    print(f"   ✅ Salvo: {raw_file_path} ({word_count:,} palavras)")
    
    # Adicionar a sources_selecionadas
    source["source_id"] = source_id
    source["source_name"] = source_name
    source["source_type"] = source_type
    source["word_count"] = word_count
    source["reliability"] = reliability
    source["file_raw"] = raw_file_path
    
    time.sleep(2)  # Rate limiting

print(f"\n✅ Download completo: {len(sources_selecionadas)} sources")
```

### 3.2 Funções Auxiliares

```python
def detectar_tipo(title, url):
    """Detectar tipo de source baseado em título e URL"""
    title_lower = title.lower()
    
    if "biography" in title_lower or "memoir" in title_lower:
        return "biography"
    elif "interview" in title_lower or "conversation" in title_lower:
        return "interview"
    elif "profile" in title_lower:
        return "profile"
    elif "documentary" in title_lower or "transcript" in title_lower:
        return "documentary"
    elif "article" in title_lower or "analysis" in title_lower:
        return "article"
    elif "podcast" in title_lower:
        return "podcast"
    elif "wikipedia" in url:
        return "encyclopedia"
    else:
        return "article"  # Default

def detectar_autor(source):
    """Extrair autor da source (melhor esforço)"""
    # Simplificado - pode melhorar com regex
    return "Unknown"  # Refinar depois

def detectar_ano(source):
    """Extrair ano de publicação (melhor esforço)"""
    import re
    match = re.search(r'(19|20)\d{2}', source.get("snippet", ""))
    return match.group(0) if match else "Unknown"
```

---

## 📋 PASSO 4: CATALOGAR EM kb_sources.yaml

```yaml
# Estrutura: fase0_mapeamento/kb_sources.yaml

target: "{TARGET_NAME}"
total_sources: {TOTAL}
cataloged_at: "{ISO_TIMESTAMP}"

sources:
  tier1:  # Reliability 90-100
    - id: T1-001
      name: biografia-isaacson
      type: biography
      title: "Steve Jobs by Walter Isaacson"
      author: Walter Isaacson
      year: 2011
      url: https://...
      reliability: 98
      word_count: 180000
      file_raw: sources/biografia-isaacson-raw.md
      notes: "Biografia oficial autorizada"
    
    - id: T1-002
      name: entrevista-d8-2007
      type: interview
      title: "D8 Conference 2007 - Full Interview"
      author: Walt Mossberg
      year: 2007
      url: https://...
      reliability: 95
      word_count: 12000
      file_raw: sources/entrevista-d8-2007-raw.md
      notes: "Entrevista longa com transcrição completa"

  tier2:  # Reliability 70-89
    - id: T2-001
      name: profile-nyt-2011
      type: profile
      title: "The Perfectionist - NYT Magazine"
      author: John Markoff
      year: 2011
      url: https://...
      reliability: 85
      word_count: 8000
      file_raw: sources/profile-nyt-2011-raw.md

  tier3:  # Reliability 50-69
    - id: T3-001
      name: wikipedia-en
      type: encyclopedia
      title: "Steve Jobs - Wikipedia"
      author: Multiple
      year: 2024
      url: https://en.wikipedia.org/wiki/Steve_Jobs
      reliability: 65
      word_count: 15000
      file_raw: sources/wikipedia-en-raw.md
      notes: "Fonte terciária - validar contra primárias"

coverage_analysis:
  temporal:
    1955-1970: 45  # % de cobertura
    1971-1985: 75
    1986-2000: 85
    2001-2011: 95
  
  domains:
    personal_life: 60
    professional_career: 90
    cognitive_patterns: 70
    linguistic_style: 80

gaps_identified:
  - "Período 1972-1976 mal documentado"
  - "Relações familiares: apenas fontes secundárias"
  - "Primeiros anos na Apple: falta detalhamento"
```

**Salvar:** `fase0_mapeamento/kb_sources.yaml`

---

## 📊 PASSO 5: ATUALIZAR sources-index.json

```json
{
  "total_sources": 8,
  "total_words_raw": 247000,
  "total_words_knowledge": 0,
  "compression_ratio": 0.0,
  "last_update": "2025-11-16T14:52:00Z",
  
  "sources": [
    {
      "id": "T1-001",
      "name": "biografia-isaacson",
      "type": "biography",
      "tier": 1,
      "reliability": 98,
      "files": {
        "raw": "biografia-isaacson-raw.md",
        "knowledge": null,
        "current_version": 0
      },
      "usage": {
        "fase0": true,
        "fase1": false,
        "fase2": false,
        "fase3": false,
        "fase4": false,
        "fase5": false
      },
      "contribution": {},
      "status": "raw_downloaded"
    },
    // ... outras sources
  ],
  
  "quality_metrics": {
    "coverage_completeness": 75,
    "temporal_coverage": {
      "1955-1970": 45,
      "1971-1985": 75,
      "1986-2000": 85,
      "2001-2011": 95
    },
    "domain_coverage": {
      "personal": 60,
      "professional": 90,
      "cognitive": 70,
      "linguistic": 80
    }
  },
  
  "processing_status": {
    "raw_created": 8,
    "v1_created": 0,
    "v2_created": 0,
    "v3_created": 0,
    "v4_created": 0,
    "final_created": 0
  }
}
```

**Salvar:** `sources/sources-index.json`

---

## 📋 PASSO 6: CRIAR priority_matrix.yaml

```yaml
# Matriz de priorização para processamento nas fases

priority_matrix:
  fase1_arqueologia:
    focus: ["timeline_events", "critical_decisions", "quotes"]
    sources_prioritarias:
      - T1-001  # biografia-isaacson
      - T1-002  # entrevista-d8-2007
      - T2-001  # profile-nyt-2011
    
  fase2_linguistica:
    focus: ["linguistic_patterns", "catchphrases", "syntactic"]
    sources_prioritarias:
      - T1-002  # entrevistas (fala direta)
      - T1-001  # biografia (quotes)
      - T2-003  # podcast-transcript
  
  fase3_cognicao:
    focus: ["heuristics", "values", "decision_patterns"]
    sources_prioritarias:
      - T1-001  # biografia (decisões críticas)
      - T2-001  # profile (análise)
      - T3-005  # analysis-academic
  
  fase4_psicometria:
    focus: ["personality_traits", "psychometric_evidence"]
    sources_prioritarias:
      - T1-001  # biografia
      - T3-005  # analysis-academic
      - T2-004  # documentary

cross_validation:
  enabled: true
  min_sources_per_claim: 2
  conflict_resolution: "prefer_tier1"
```

**Salvar:** `fase0_mapeamento/priority_matrix.yaml`

---

## 💾 PASSO 7: CHECKPOINT DUPLO

### 7.1 Checkpoint Local

```json
// fase0_mapeamento/.checkpoint.json
{
  "fase": "0_mapeamento",
  "status": "completo",
  "completion_pct": 92,
  "started_at": "2025-11-16T14:00:00Z",
  "completed_at": "2025-11-16T14:52:00Z",
  "duration_minutes": 52,
  
  "dados_processados": {
    "web_searches_executed": 24,
    "sources_found": 37,
    "sources_selected": 8,
    "sources_downloaded": 8,
    "total_words_raw": 247000,
    "tier1_count": 2,
    "tier2_count": 4,
    "tier3_count": 2
  },
  
  "outputs_gerados": [
    "kb_sources.yaml",
    "priority_matrix.yaml",
    "sources/biografia-isaacson-raw.md",
    "sources/entrevista-d8-2007-raw.md",
    "sources/profile-nyt-2011-raw.md",
    "sources/wikipedia-en-raw.md",
    "sources/sources-index.json"
  ],
  
  "quality_check": {
    "min_sources_met": true,
    "tier1_min_met": true,
    "coverage_adequate": true,
    "all_urls_preserved": true
  }
}
```

### 7.2 Atualizar Central (⭐ FONTE DA VERDADE)

```python
import json
from datetime import datetime

# Ler progress.json central
with open(".config/progress.json", "r") as f:
    progress = json.load(f)

# Atualizar fase 0
progress["fases"]["0_mapeamento"] = {
    "status": "completo",
    "completion_pct": 92,
    "started_at": "2025-11-16T14:00:00Z",
    "completed_at": datetime.now().isoformat() + "Z",
    "checkpoint_local": "fase0_mapeamento/.checkpoint.json",
    "outputs_expected": [
        "kb_sources.yaml",
        "priority_matrix.yaml",
        "sources/*-raw.md",
        "sources/sources-index.json"
    ],
    "outputs_gerados": 8  # Todos criados
}

# Atualizar estado global
progress["fase_atual"] = "0_mapeamento"
progress["ultima_atualizacao"] = datetime.now().isoformat() + "Z"
progress["sources"]["total_catalogadas"] = 8
progress["sources"]["tier1_count"] = 2
progress["sources"]["tier2_count"] = 4
progress["sources"]["tier3_count"] = 2

# Salvar
with open(".config/progress.json", "w") as f:
    json.dump(progress, f, indent=2)

print("✅ Progress.json atualizado")
```

### 7.3 Validar Sincronização

```python
# Verificar que local e central estão sincronizados
def validar_sync():
    with open("fase0_mapeamento/.checkpoint.json", "r") as f:
        local = json.load(f)
    
    with open(".config/progress.json", "r") as f:
        central = json.load(f)
    
    assert local["completion_pct"] == central["fases"]["0_mapeamento"]["completion_pct"]
    assert local["status"] == central["fases"]["0_mapeamento"]["status"]
    
    print("✅ Checkpoints sincronizados")

validar_sync()
```

---

## 🖥️ PASSO 8: INTERFACE ASCII

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - Steve Jobs                                 ║
║  🔖 Session: 20251116-1452                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  📊 PROGRESSO GLOBAL                                             ║
║  ███░░░░░░░░░░░░░░░░ 17% completo                                ║
║                                                                  ║
║  ⏱️  Tempo decorrido: 52min                                      ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ Fase 0: Mapeamento (COMPLETO - 92%)                          ║
║     ├─ Sources encontradas: 37                                  ║
║     ├─ Sources selecionadas: 8                                  ║
║     ├─ Sources baixadas: 8 ✅                                    ║
║     │  ├─ Tier 1: 2 (biografia, entrevista)                     ║
║     │  ├─ Tier 2: 4 (profiles, podcasts)                        ║
║     │  └─ Tier 3: 2 (wikipedia, análises)                       ║
║     ├─ Total words (raw): 247,000                               ║
║     └─ Cobertura temporal: 75%                                  ║
║                                                                  ║
║  📁 Arquivos gerados:                                            ║
║     ✅ kb_sources.yaml                                           ║
║     ✅ priority_matrix.yaml                                      ║
║     ✅ sources/*-raw.md (8 arquivos)                             ║
║     ✅ sources/sources-index.json                                ║
║                                                                  ║
║  ⏸️  Fase 1: Arqueologia - PENDENTE                              ║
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

**Fase 0 concluída com sucesso.**

Aguardando comando do usuário:

```
COMANDOS:
[C] Continuar → Avançar para PROMPT_2_ARQUEOLOGIA_35.md (Fase 1)
[R] Refinar → Buscar mais sources ou melhorar seleção
[V] Ver → Visualizar sources baixadas
[A] Abortar → Cancelar execução

Digite seu comando:
```

**⚠️ NÃO AVANÇAR AUTOMATICAMENTE. Aguardar input do usuário.**

---

## 📝 OUTPUTS GERADOS

- ✅ `kb_sources.yaml` (8 sources catalogadas)
- ✅ `priority_matrix.yaml` (priorização por fase)
- ✅ `sources/*-raw.md` (8 arquivos com conteúdo completo)
- ✅ `sources/sources-index.json` (índice atualizado)
- ✅ Checkpoint duplo (local + central)

---

## 🔄 PRÓXIMA FASE

**PROMPT_2_ARQUEOLOGIA_35.md** - Fase 1: Arqueologia Mental
- Processar sources `-raw.md`
- Criar `-knowledge-v1.md` (timeline, decisões, quotes)
- Gerar `usage-report.md`

---

**Sistema aguardando comando para avançar...**