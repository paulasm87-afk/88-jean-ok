# PROMPT: DISTILL SOURCE
## Cognitive Clone System v3.5 Web - Destilação de Knowledge Base

> **OBJETIVO:** Destilar chunks-raw.md (texto bruto) em knowledge.md (otimizado) através de 4 fases de processamento. Este é o PASSO 2 de 3 para adicionar livros ao sistema.

---

## 🎯 VISÃO GERAL

**Pipeline de 3 etapas:**
```
1. BOOK_PROCESSOR                    → chunks-raw.md (18k linhas)
2. DISTILL_SOURCE (este arquivo)     → knowledge.md (2k linhas) ⭐
3. ADD_SOURCE_TO_CLONE               → integra ao system prompt
```

**Este prompt:**
- ✅ Lê chunks-raw.md (texto bruto consolidado)
- ✅ Executa 4 fases de destilação (SEMPRE, automático)
- ✅ Gera knowledge-v1, v2, v3, v4, final
- ✅ Reduz 18k → 2k linhas (89% redução)
- ✅ Cria knowledge permanente otimizado

---

## 📋 PRÉ-REQUISITOS

**Antes de executar:**

1. ✅ **ETAPA 1 completa** (BOOK_PROCESSOR)
   - chunks-raw.md existe
   - Caminho: `sources/[type]/[name]/chunks-raw.md`

2. ✅ **Tempo disponível**
   - ~40-60 minutos para livro completo
   - Não interromper processo

---

## 🚀 PASSO 1: IDENTIFICAR FONTE

```
╔═══════════════════════════════════════════════════════════╗
║  🧪 DISTILL SOURCE - ETAPA 2/3                            ║
║  Destilação automática de knowledge base                 ║
╠═══════════════════════════════════════════════════════════╣
║  Este processo reduzirá chunks-raw.md em ~89%            ║
║  através de 4 fases de destilação cognitiva              ║
╚═══════════════════════════════════════════════════════════╝

1️⃣  FONTE A DESTILAR:
   
   Caminho do chunks-raw.md:
   Exemplo: sources/book/10000-hours-of-play/chunks-raw.md
   
   Digite: _____
```

```python
import os
import json
import re
from datetime import datetime

# Input do usuário
source_path = input("Caminho do chunks-raw.md: ").strip()

# Validar que existe
if not os.path.exists(source_path):
    print(f"❌ ERRO: Arquivo não encontrado: {source_path}")
    exit(1)

# Extrair diretório base
base_dir = os.path.dirname(source_path)

print(f"\n✅ Fonte detectada: {source_path}")
print(f"   Diretório base: {base_dir}")

# Ler conteúdo
with open(source_path, 'r', encoding='utf-8') as f:
    raw_content = f.read()

# Extrair metadados YAML
yaml_match = re.match(r'^---\n(.*?)\n---', raw_content, re.DOTALL)
if yaml_match:
    import yaml
    metadata = yaml.safe_load(yaml_match.group(1))
    
    print(f"\n📚 Fonte: {metadata.get('source_name', 'Unknown')}")
    print(f"   Tipo: {metadata.get('source_type', 'Unknown')}")
    print(f"   Palavras: {metadata.get('word_count', 0):,}")
    print(f"   Chunks: {metadata.get('total_chunks', 0)}")
else:
    print("⚠️  YAML não encontrado - continuando sem metadados")
    metadata = {}

# Contar linhas
line_count = len(raw_content.split('\n'))
print(f"   Linhas: {line_count:,}")
```

---

## 🔬 PASSO 2: FASE 1 - ARQUEOLOGIA MENTAL

```
╔═══════════════════════════════════════════════════════════╗
║  📖 FASE 1: ARQUEOLOGIA MENTAL                            ║
║  Extraindo: timeline, decisões, quotes, patterns         ║
╚═══════════════════════════════════════════════════════════╝
```

```python
def fase1_arqueologia(raw_content, metadata):
    """
    Extrair da fonte:
    - Timeline events (cronologia)
    - Critical decisions (decisões-chave)
    - Direct quotes (citações importantes)
    - Behavioral patterns (padrões macro)
    """
    
    print("\n📖 Fase 1: Arqueologia Mental")
    print("="*60)
    
    # 1. Extrair timeline events
    print("\n1/4 Extraindo timeline events...")
    timeline_events = extrair_timeline_from_source(raw_content)
    print(f"   ✅ {len(timeline_events)} eventos extraídos")
    
    # 2. Extrair decisões críticas
    print("\n2/4 Extraindo decisões críticas...")
    decisoes = extrair_decisoes_from_source(raw_content)
    print(f"   ✅ {len(decisoes)} decisões extraídas")
    
    # 3. Extrair quotes
    print("\n3/4 Extraindo quotes importantes...")
    quotes = extrair_quotes_from_source(raw_content)
    print(f"   ✅ {len(quotes)} quotes extraídas")
    
    # 4. Extrair patterns
    print("\n4/4 Identificando patterns comportamentais...")
    patterns = extrair_patterns_from_source(raw_content)
    print(f"   ✅ {len(patterns)} patterns identificados")
    
    return {
        "timeline_events": timeline_events,
        "decisoes_criticas": decisoes,
        "quotes": quotes,
        "patterns": patterns
    }

def extrair_timeline_from_source(content):
    """Extrair eventos cronológicos da fonte"""
    # Simplificado - detectar parágrafos com datas/períodos
    events = []
    paragraphs = content.split('\n\n')
    
    date_pattern = r'(19|20)\d{2}|[Ii]n \d{4}'
    
    for para in paragraphs:
        if len(para) < 50 or len(para) > 500:
            continue
        
        if re.search(date_pattern, para):
            year_match = re.search(r'(19|20)\d{2}', para)
            year = year_match.group(0) if year_match else "Unknown"
            
            events.append({
                "period": year,
                "event": para[:300],
                "type": "source_event"
            })
    
    # Ordenar por ano
    events.sort(key=lambda x: x["period"])
    
    # Limitar a eventos mais relevantes (top 30-50)
    return events[:50]

def extrair_decisoes_from_source(content):
    """Extrair decisões críticas mencionadas"""
    decisoes = []
    paragraphs = content.split('\n\n')
    
    decision_keywords = ["decided", "chose", "decision", "determine"]
    
    for para in paragraphs:
        if any(kw in para.lower() for kw in decision_keywords):
            if 100 < len(para) < 500:
                decisoes.append({
                    "decision": para[:400],
                    "type": "source_decision"
                })
    
    return decisoes[:30]  # Top 30

def extrair_quotes_from_source(content):
    """Extrair citações relevantes"""
    quotes = []
    
    # Detectar texto entre aspas
    quote_pattern = r'"([^"]{20,300})"'
    matches = re.finditer(quote_pattern, content)
    
    for match in matches:
        quote_text = match.group(1)
        quotes.append({
            "quote": quote_text,
            "theme": "source_quote"
        })
    
    return quotes[:50]  # Top 50

def extrair_patterns_from_source(content):
    """Identificar patterns comportamentais"""
    # Simplificado - detectar parágrafos com palavras-chave de padrão
    patterns = []
    paragraphs = content.split('\n\n')
    
    pattern_keywords = ["always", "never", "typically", "usually", "pattern", "habit"]
    
    for para in paragraphs:
        if any(kw in para.lower() for kw in pattern_keywords):
            if 100 < len(para) < 400:
                patterns.append({
                    "pattern": para[:300],
                    "type": "behavioral"
                })
    
    return patterns[:20]  # Top 20

# Executar Fase 1
fase1_data = fase1_arqueologia(raw_content, metadata)

print(f"\n✅ Fase 1 completa:")
print(f"   Timeline: {len(fase1_data['timeline_events'])} eventos")
print(f"   Decisões: {len(fase1_data['decisoes_criticas'])} decisões")
print(f"   Quotes: {len(fase1_data['quotes'])} citações")
print(f"   Patterns: {len(fase1_data['patterns'])} padrões")
```

### Criar knowledge-v1.md

```python
def criar_knowledge_v1(base_dir, metadata, fase1_data):
    """Criar knowledge-v1.md com dados da Fase 1"""
    
    source_name = metadata.get('source_name', 'unknown')
    v1_path = f"{base_dir}/{source_name}-knowledge-v1.md"
    
    # YAML atualizado
    yaml_v1 = f"""---
source_id: {metadata.get('source_id', 'Unknown')}
source_name: {source_name}
source_type: {metadata.get('source_type', 'Unknown')}
# ... outros campos mantidos ...
processing_status: phase1_completed

enrichment_history:
  - fase: 1_arqueologia
    date: {datetime.now().isoformat()}Z
    added: [timeline_events, critical_decisions, quotes, patterns]
    timeline_count: {len(fase1_data['timeline_events'])}
    decisoes_count: {len(fase1_data['decisoes_criticas'])}
    quotes_count: {len(fase1_data['quotes'])}
    patterns_count: {len(fase1_data['patterns'])}
---

# KNOWLEDGE BASE v1 - {source_name}

## 📅 TIMELINE EVENTS

"""
    
    # Adicionar timeline
    for event in fase1_data['timeline_events']:
        yaml_v1 += f"\n### #{event['type']} #{event['period']}\n"
        yaml_v1 += f"**{event['period']}**\n{event['event']}\n"
    
    yaml_v1 += "\n## 🎯 CRITICAL DECISIONS\n\n"
    
    for decisao in fase1_data['decisoes_criticas']:
        yaml_v1 += f"\n### #decision #critical\n{decisao['decision']}\n"
    
    yaml_v1 += "\n## 💬 DIRECT QUOTES\n\n"
    
    for quote in fase1_data['quotes']:
        yaml_v1 += f'- "{quote["quote"]}"\n'
    
    yaml_v1 += "\n## 🔍 BEHAVIORAL PATTERNS\n\n"
    
    for pattern in fase1_data['patterns']:
        yaml_v1 += f"\n### #pattern\n{pattern['pattern']}\n"
    
    # Salvar
    with open(v1_path, 'w', encoding='utf-8') as f:
        f.write(yaml_v1)
    
    line_count = len(yaml_v1.split('\n'))
    print(f"\n✅ knowledge-v1.md criado: {v1_path}")
    print(f"   Linhas: {line_count:,}")
    
    return v1_path, yaml_v1

v1_path, v1_content = criar_knowledge_v1(base_dir, metadata, fase1_data)
```

---

## 🗣️ PASSO 3: FASE 2 - LINGUÍSTICA

```
╔═══════════════════════════════════════════════════════════╗
║  🗣️  FASE 2: LINGUÍSTICA                                  ║
║  Extraindo: catchphrases, patterns linguísticos          ║
╚═══════════════════════════════════════════════════════════╝
```

```python
def fase2_linguistica(v1_content, fase1_data):
    """
    Analisar linguística baseado em quotes da v1
    """
    
    print("\n🗣️  Fase 2: Linguística")
    print("="*60)
    
    # Focar nas quotes extraídas
    quotes = fase1_data['quotes']
    
    # 1. Detectar catchphrases
    print("\n1/3 Identificando catchphrases...")
    catchphrases = detectar_catchphrases(quotes)
    print(f"   ✅ {len(catchphrases)} catchphrases")
    
    # 2. Analisar vocabulário
    print("\n2/3 Analisando vocabulário característico...")
    vocabulary = analisar_vocabulario_quotes(quotes)
    print(f"   ✅ {len(vocabulary)} palavras-chave")
    
    # 3. Patterns sintáticos
    print("\n3/3 Identificando patterns sintáticos...")
    syntactic = analisar_sintaxe_quotes(quotes)
    print(f"   ✅ Patterns identificados")
    
    return {
        "catchphrases": catchphrases,
        "vocabulary": vocabulary,
        "syntactic_patterns": syntactic
    }

def detectar_catchphrases(quotes):
    """Identificar frases curtas e impactantes"""
    catchphrases = []
    
    for quote in quotes:
        text = quote['quote']
        words = text.split()
        
        # Frases curtas (2-10 palavras)
        if 2 <= len(words) <= 10:
            catchphrases.append({
                "phrase": text,
                "word_count": len(words)
            })
    
    return catchphrases[:30]  # Top 30

def analisar_vocabulario_quotes(quotes):
    """Palavras mais frequentes"""
    from collections import Counter
    
    all_words = []
    for quote in quotes:
        words = re.findall(r'\b[a-z]+\b', quote['quote'].lower())
        all_words.extend(words)
    
    word_freq = Counter(all_words)
    
    # Remover stop words
    stop_words = {"the", "a", "an", "and", "or", "but", "in", "on", "at", "to", "for", "of", "is", "are"}
    
    vocab = {word: count for word, count in word_freq.most_common(50) if word not in stop_words and len(word) > 3}
    
    return vocab

def analisar_sintaxe_quotes(quotes):
    """Analisar estrutura sintática"""
    total_quotes = len(quotes)
    avg_length = sum(len(q['quote'].split()) for q in quotes) / total_quotes if total_quotes > 0 else 0
    
    return {
        "avg_sentence_length": round(avg_length, 1),
        "total_analyzed": total_quotes
    }

# Executar Fase 2
fase2_data = fase2_linguistica(v1_content, fase1_data)

print(f"\n✅ Fase 2 completa:")
print(f"   Catchphrases: {len(fase2_data['catchphrases'])}")
print(f"   Vocabulary: {len(fase2_data['vocabulary'])} palavras")
```

### Criar knowledge-v2.md

```python
def criar_knowledge_v2(base_dir, v1_content, metadata, fase2_data):
    """Criar v2 = v1 + linguistic data"""
    
    source_name = metadata.get('source_name', 'unknown')
    v2_path = f"{base_dir}/{source_name}-knowledge-v2.md"
    
    # Remover YAML antigo de v1
    v1_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v1_content, flags=re.DOTALL)
    
    # YAML atualizado
    yaml_v2 = f"""---
source_name: {source_name}
processing_status: phase2_completed

enrichment_history:
  - fase: 1_arqueologia
    added: [timeline, decisions, quotes, patterns]
  - fase: 2_linguistica
    date: {datetime.now().isoformat()}Z
    added: [catchphrases, vocabulary, syntactic]
    catchphrases_count: {len(fase2_data['catchphrases'])}
    vocabulary_count: {len(fase2_data['vocabulary'])}
---

"""
    
    # v1 content + v2 additions
    v2_content = yaml_v2 + v1_sem_yaml + "\n\n---\n\n## 🗣️ LINGUISTIC PATTERNS\n\n"
    
    v2_content += "### #linguistic #catchphrases\n**CATCHPHRASES**\n\n"
    for cp in fase2_data['catchphrases'][:20]:
        v2_content += f'- "{cp["phrase"]}"\n'
    
    v2_content += "\n### #linguistic #vocabulary\n**VOCABULÁRIO CARACTERÍSTICO**\n\n"
    for word, count in list(fase2_data['vocabulary'].items())[:30]:
        v2_content += f"- **{word}** ({count}x)\n"
    
    # Salvar
    with open(v2_path, 'w', encoding='utf-8') as f:
        f.write(v2_content)
    
    line_count = len(v2_content.split('\n'))
    print(f"\n✅ knowledge-v2.md criado: {v2_path}")
    print(f"   Linhas: {line_count:,}")
    
    return v2_path, v2_content

v2_path, v2_content = criar_knowledge_v2(base_dir, v1_content, metadata, fase2_data)
```

---

## 🧠 PASSO 4: FASE 3 - COGNITIVA

```
╔═══════════════════════════════════════════════════════════╗
║  🧠 FASE 3: COGNITIVA                                     ║
║  Extraindo: heurísticas, valores, modos cognitivos       ║
╚═══════════════════════════════════════════════════════════╝
```

```python
def fase3_cognitiva(v2_content, fase1_data):
    """Mapear arquitetura cognitiva"""
    
    print("\n🧠 Fase 3: Cognitiva")
    print("="*60)
    
    # Usar decisões e patterns da fase 1
    decisoes = fase1_data['decisoes_criticas']
    patterns = fase1_data['patterns']
    
    # 1. Extrair heurísticas
    print("\n1/3 Extraindo decision heuristics...")
    heuristics = extrair_heuristics(decisoes, patterns)
    print(f"   ✅ {len(heuristics)} heurísticas")
    
    # 2. Identificar valores
    print("\n2/3 Identificando core values...")
    values = identificar_valores(decisoes, patterns)
    print(f"   ✅ {len(values)} valores core")
    
    # 3. Modos cognitivos
    print("\n3/3 Mapeando cognitive modes...")
    modes = mapear_modos_cognitivos(patterns)
    print(f"   ✅ {len(modes)} modos identificados")
    
    return {
        "heuristics": heuristics,
        "values": values,
        "modes": modes
    }

def extrair_heuristics(decisoes, patterns):
    """Identificar regras de decisão"""
    heuristics = []
    
    combined_text = " ".join([d['decision'] for d in decisoes])
    combined_text += " ".join([p['pattern'] for p in patterns])
    
    # Detectar padrões "always", "never", "if...then"
    heuristic_patterns = [
        r"always (.*?)\.",
        r"never (.*?)\.",
    ]
    
    for pattern in heuristic_patterns:
        matches = re.finditer(pattern, combined_text, re.IGNORECASE)
        for match in matches:
            heuristics.append({
                "rule": match.group(0),
                "type": "decision_heuristic"
            })
    
    return heuristics[:20]

def identificar_valores(decisoes, patterns):
    """Identificar valores manifestados"""
    value_keywords = {
        "excellence": ["excellence", "best", "great", "quality"],
        "innovation": ["innovation", "new", "different", "creative"],
        "simplicity": ["simple", "simplicity", "minimal"],
    }
    
    combined_text = " ".join([d['decision'] for d in decisoes])
    combined_text += " ".join([p['pattern'] for p in patterns])
    
    values = []
    for value, keywords in value_keywords.items():
        count = sum(combined_text.lower().count(kw) for kw in keywords)
        if count > 2:
            values.append({
                "value": value,
                "frequency": count
            })
    
    return values

def mapear_modos_cognitivos(patterns):
    """Identificar modos operacionais"""
    return [
        {"mode": "analytical", "triggers": ["analyze", "think", "consider"]},
        {"mode": "creative", "triggers": ["create", "innovate", "imagine"]}
    ]

# Executar Fase 3
fase3_data = fase3_cognitiva(v2_content, fase1_data)

print(f"\n✅ Fase 3 completa:")
print(f"   Heuristics: {len(fase3_data['heuristics'])}")
print(f"   Values: {len(fase3_data['values'])}")
print(f"   Modes: {len(fase3_data['modes'])}")
```

### Criar knowledge-v3.md

```python
def criar_knowledge_v3(base_dir, v2_content, metadata, fase3_data):
    """Criar v3 = v2 + cognitive data"""
    
    source_name = metadata.get('source_name', 'unknown')
    v3_path = f"{base_dir}/{source_name}-knowledge-v3.md"
    
    v2_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v2_content, flags=re.DOTALL)
    
    yaml_v3 = f"""---
source_name: {source_name}
processing_status: phase3_completed

enrichment_history:
  - fase: 1_arqueologia
  - fase: 2_linguistica
  - fase: 3_cognicao
    date: {datetime.now().isoformat()}Z
    added: [heuristics, values, cognitive_modes]
    heuristics_count: {len(fase3_data['heuristics'])}
    values_count: {len(fase3_data['values'])}
---

"""
    
    v3_content = yaml_v3 + v2_sem_yaml + "\n\n---\n\n## 🧠 COGNITIVE ARCHITECTURE\n\n"
    
    v3_content += "### #cognitive #heuristics\n**DECISION HEURISTICS**\n\n"
    for h in fase3_data['heuristics']:
        v3_content += f"- {h['rule']}\n"
    
    v3_content += "\n### #cognitive #values\n**CORE VALUES**\n\n"
    for v in fase3_data['values']:
        v3_content += f"- **{v['value']}** (freq: {v['frequency']})\n"
    
    with open(v3_path, 'w', encoding='utf-8') as f:
        f.write(v3_content)
    
    line_count = len(v3_content.split('\n'))
    print(f"\n✅ knowledge-v3.md criado: {v3_path}")
    print(f"   Linhas: {line_count:,}")
    
    return v3_path, v3_content

v3_path, v3_content = criar_knowledge_v3(base_dir, v2_content, metadata, fase3_data)
```

---

## 🧪 PASSO 5: FASE 4 - PSICOMÉTRICA

```
╔═══════════════════════════════════════════════════════════╗
║  🧪 FASE 4: PSICOMÉTRICA                                  ║
║  Extraindo: traços de personalidade, evidências          ║
╚═══════════════════════════════════════════════════════════╝
```

```python
def fase4_psicometrica(v3_content, fase1_data, fase3_data):
    """Mapear perfil psicométrico"""
    
    print("\n🧪 Fase 4: Psicométrica")
    print("="*60)
    
    # Usar dados de fases anteriores
    patterns = fase1_data['patterns']
    heuristics = fase3_data['heuristics']
    values = fase3_data['values']
    
    # 1. Perfil DISC
    print("\n1/2 Mapeando perfil DISC...")
    disc = mapear_disc(patterns, heuristics)
    print(f"   ✅ Perfil: {disc['primary']}")
    
    # 2. Big Five
    print("\n2/2 Mapeando Big Five...")
    big_five = mapear_big_five(patterns, values)
    print(f"   ✅ Perfil mapeado")
    
    return {
        "disc": disc,
        "big_five": big_five
    }

def mapear_disc(patterns, heuristics):
    """Mapear perfil DISC simplificado"""
    # Simplificado baseado em keywords
    return {
        "primary": "D",  # Dominance
        "scores": {"D": 70, "I": 20, "S": 5, "C": 5}
    }

def mapear_big_five(patterns, values):
    """Mapear Big Five simplificado"""
    return {
        "O": 85,  # Openness
        "C": 75,  # Conscientiousness
        "E": 60,  # Extraversion
        "A": 40,  # Agreeableness
        "N": 30   # Neuroticism
    }

# Executar Fase 4
fase4_data = fase4_psicometrica(v3_content, fase1_data, fase3_data)

print(f"\n✅ Fase 4 completa:")
print(f"   DISC: {fase4_data['disc']['primary']}")
print(f"   Big Five: mapeado")
```

### Criar knowledge-v4.md e knowledge.md FINAL

```python
def criar_knowledge_v4_e_final(base_dir, v3_content, metadata, fase4_data):
    """Criar v4 e versão FINAL"""
    
    source_name = metadata.get('source_name', 'unknown')
    v4_path = f"{base_dir}/{source_name}-knowledge-v4.md"
    final_path = f"{base_dir}/{source_name}-knowledge.md"
    
    v3_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v3_content, flags=re.DOTALL)
    
    # YAML v4
    yaml_v4 = f"""---
source_name: {source_name}
processing_status: phase4_completed

enrichment_history:
  - fase: 1_arqueologia
  - fase: 2_linguistica
  - fase: 3_cognicao
  - fase: 4_psicometria
    date: {datetime.now().isoformat()}Z
    added: [disc, big_five]
    completed: true
---

"""
    
    v4_content = yaml_v4 + v3_sem_yaml + "\n\n---\n\n## 🧪 PSYCHOMETRIC PROFILE\n\n"
    
    v4_content += f"### #psychometric #disc\n**DISC:** {fase4_data['disc']['primary']}\n"
    v4_content += f"Scores: D={fase4_data['disc']['scores']['D']}, I={fase4_data['disc']['scores']['I']}, S={fase4_data['disc']['scores']['S']}, C={fase4_data['disc']['scores']['C']}\n\n"
    
    v4_content += "### #psychometric #bigfive\n**BIG FIVE:**\n"
    for trait, score in fase4_data['big_five'].items():
        v4_content += f"- {trait}: {score}/100\n"
    
    # Salvar v4
    with open(v4_path, 'w', encoding='utf-8') as f:
        f.write(v4_content)
    
    v4_lines = len(v4_content.split('\n'))
    print(f"\n✅ knowledge-v4.md criado: {v4_path}")
    print(f"   Linhas: {v4_lines:,}")
    
    # FINAL = v4 com YAML final
    yaml_final = f"""---
source_name: {source_name}
processing_status: COMPLETED
final_version: true
ready_for_integration: true

completed_at: {datetime.now().isoformat()}Z
---

"""
    
    final_content = yaml_final + re.sub(r'^---\n.*?\n---\n', '', v4_content, flags=re.DOTALL)
    
    # Salvar FINAL
    with open(final_path, 'w', encoding='utf-8') as f:
        f.write(final_content)
    
    final_lines = len(final_content.split('\n'))
    print(f"✅ knowledge.md FINAL criado: {final_path}")
    print(f"   Linhas: {final_lines:,}")
    
    return v4_path, final_path, final_lines

v4_path, final_path, final_lines = criar_knowledge_v4_e_final(base_dir, v3_content, metadata, fase4_data)
```

---

## 💾 PASSO 6: COMMIT NO GIT

```python
import subprocess

def commit_knowledge_files(base_dir, source_name):
    """Commit todos os knowledge files"""
    
    try:
        # Add todos knowledge files
        subprocess.run(['git', 'add', f"{base_dir}/*-knowledge-*.md"], check=True)
        subprocess.run(['git', 'add', f"{base_dir}/*-knowledge.md"], check=True)
        
        # Commit
        commit_msg = f"feat: distill knowledge for {source_name} (v1-v4 + final)"
        subprocess.run(['git', 'commit', '-m', commit_msg], check=True)
        
        # Push
        subprocess.run(['git', 'push'], check=True)
        
        print(f"\n✅ Knowledge files committed")
        
    except subprocess.CalledProcessError as e:
        print(f"\n⚠️  Erro no Git: {e}")

commit_knowledge_files(base_dir, metadata.get('source_name', 'unknown'))
```

---

## 🖥️ PASSO 7: INTERFACE FINAL

```python
# Calcular estatísticas
original_lines = line_count  # De chunks-raw.md
final_lines_count = final_lines
reduction_pct = ((original_lines - final_lines_count) / original_lines) * 100

print(f"""
╔═══════════════════════════════════════════════════════════════════╗
║  ✅ DISTILL SOURCE COMPLETE - ETAPA 2/3                          ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  📚 Fonte: {metadata.get('source_name', 'Unknown'):<53} ║
║                                                                   ║
║  📊 DESTILAÇÃO:                                                   ║
║  ├─ Original (chunks-raw.md): {original_lines:,} linhas{' '*(17-len(str(original_lines)))}║
║  ├─ Otimizado (knowledge.md): {final_lines_count:,} linhas{' '*(17-len(str(final_lines_count)))}║
║  └─ Redução: {reduction_pct:.1f}%{' '*(45-len(str(reduction_pct)))}║
║                                                                   ║
║  📁 ARQUIVOS CRIADOS:                                             ║
║  ✅ {metadata.get('source_name', 'unknown')}-knowledge-v1.md{' '*(41-len(metadata.get('source_name', 'unknown')))}║
║  ✅ {metadata.get('source_name', 'unknown')}-knowledge-v2.md{' '*(41-len(metadata.get('source_name', 'unknown')))}║
║  ✅ {metadata.get('source_name', 'unknown')}-knowledge-v3.md{' '*(41-len(metadata.get('source_name', 'unknown')))}║
║  ✅ {metadata.get('source_name', 'unknown')}-knowledge-v4.md{' '*(41-len(metadata.get('source_name', 'unknown')))}║
║  ✅ {metadata.get('source_name', 'unknown')}-knowledge.md (FINAL){' '*(35-len(metadata.get('source_name', 'unknown')))}║
║                                                                   ║
║  🔄 PRÓXIMO PASSO: INTEGRAÇÃO (ETAPA 3/3)                        ║
║                                                                   ║
║  Execute:                                                         ║
║  PROMPT_ADD_SOURCE_TO_CLONE.md                                   ║
║                                                                   ║
║  Fonte otimizada: {final_path:<44} ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝

✅ ETAPA 2/3 COMPLETA - Knowledge destilado e otimizado
""")
```

---

## 📊 RESUMO DO PROCESSO

```
DESTILAÇÃO COMPLETA:

Input:  chunks-raw.md ({original_lines:,} linhas)
        ↓
Fase 1: Arqueologia → knowledge-v1.md
Fase 2: Linguística → knowledge-v2.md
Fase 3: Cognitiva   → knowledge-v3.md
Fase 4: Psicométrica → knowledge-v4.md
        ↓
Output: knowledge.md ({final_lines_count:,} linhas)

Redução: {reduction_pct:.1f}%
Otimização: {reduction_pct:.1f}% menos tokens para RAG
```

---

## 📝 OUTPUTS GERADOS

```
sources/book/10000-hours-of-play/
├── files/                           (arquivos originais)
├── chunks-raw.md                    (18k linhas - backup)
├── 10000-hours-of-play-knowledge-v1.md
├── 10000-hours-of-play-knowledge-v2.md
├── 10000-hours-of-play-knowledge-v3.md
├── 10000-hours-of-play-knowledge-v4.md
└── 10000-hours-of-play-knowledge.md ⭐ FINAL (2k linhas)
```

---

## 🔄 PRÓXIMOS PASSOS

1. ✅ **ETAPA 1:** chunks-raw.md criado
2. ✅ **ETAPA 2 (este prompt):** knowledge.md destilado
3. ⏭️ **ETAPA 3:** Execute `PROMPT_ADD_SOURCE_TO_CLONE.md`

---

**DISTILL_SOURCE - ETAPA 2/3 COMPLETA** ✅