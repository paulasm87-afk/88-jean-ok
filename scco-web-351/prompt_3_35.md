# PROMPT 3: LINGUÍSTICA - FORENSE DE LINGUAGEM
## Cognitive Clone System v3.5 Web - Fase 2

> **ATENÇÃO:** Esta fase NUNCA avança automaticamente. Sempre pausar após operações críticas e aguardar comando do usuário.

---

## 🎯 OBJETIVO DESTA FASE

Analisar e extrair a **assinatura linguística** do target:
- Ler `-knowledge-v1.md` (⭐ NÃO processar raw novamente)
- Adicionar: linguistic patterns, catchphrases, syntax, vocabulary
- Criar `-knowledge-v2.md` (v1 + linguistic data)
- Atualizar index + report
- Checkpoint duplo

**Rate limit:** 15 requisições/hora (análise linguística)

---

## 📋 INPUTS NECESSÁRIOS

- ✅ `sources/*-knowledge-v1.md` (8 arquivos da Fase 1)
- ✅ `priority_matrix.yaml` (sources prioritárias para linguística)
- ✅ `sources/sources-index.json`
- ✅ `sources/usage-report.md`

---

## 🔍 PASSO 1: LER -KNOWLEDGE-V1.MD (NÃO RAW)

### 1.1 Estratégia de Processamento Incremental

```python
# ⭐ IMPORTANTE: LER v1, NÃO raw
# Evitar reprocessamento desnecessário

def processar_source_fase2(source_id):
    """
    Processar -knowledge-v1.md para adicionar linguistic data
    NÃO processar -raw.md novamente
    """
    
    # 1. Encontrar arquivo -knowledge-v1.md
    v1_file = encontrar_knowledge_v1(source_id)
    
    if not v1_file:
        print(f"⚠️  {source_id}: knowledge-v1.md não encontrado!")
        return None
    
    # 2. Ler conteúdo existente
    with open(v1_file, "r", encoding="utf-8") as f:
        v1_content = f.read()
    
    # 3. Extrair metadados YAML
    yaml_match = re.match(r'^---\n(.*?)\n---', v1_content, re.DOTALL)
    if yaml_match:
        metadata = yaml.safe_load(yaml_match.group(1))
    
    # 4. ⭐ FOCAR APENAS em quotes (já extraídas na v1)
    quotes_section = extrair_secao(v1_content, "DIRECT QUOTES")
    
    # 5. Analisar linguistic patterns
    linguistic_data = analisar_linguistica(quotes_section, metadata)
    
    # 6. Criar -knowledge-v2.md (v1 + linguistic)
    criar_knowledge_v2(source_id, v1_content, metadata, linguistic_data)
    
    return linguistic_data

def encontrar_knowledge_v1(source_id):
    """Encontrar arquivo -knowledge-v1.md baseado em source_id"""
    import glob
    
    # Buscar em sources/
    pattern = f"sources/*-knowledge-v1.md"
    files = glob.glob(pattern)
    
    for file in files:
        with open(file, "r") as f:
            content = f.read()
            if f"source_id: {source_id}" in content:
                return file
    
    return None
```

---

## 📊 PASSO 2: ANÁLISE LINGUÍSTICA

### 2.1 Extrair Linguistic Patterns

```python
def analisar_linguistica(quotes_section, metadata):
    """
    Analisar:
    1. Catchphrases (frases recorrentes)
    2. Syntactic patterns (estrutura de frases)
    3. Signature vocabulary (palavras-chave)
    4. Rhetorical devices (figuras de linguagem)
    """
    
    # Extrair todas as quotes
    quotes = extrair_quotes_da_secao(quotes_section)
    
    # 1. Catchphrases
    catchphrases = detectar_catchphrases(quotes)
    
    # 2. Syntactic patterns
    syntactic = analisar_sintaxe(quotes)
    
    # 3. Signature vocabulary
    vocabulary = analisar_vocabulario(quotes)
    
    # 4. Rhetorical devices
    rhetoric = detectar_retorica(quotes)
    
    return {
        "catchphrases": catchphrases,
        "syntactic_patterns": syntactic,
        "signature_vocabulary": vocabulary,
        "rhetorical_devices": rhetoric
    }

def detectar_catchphrases(quotes):
    """
    Detectar frases recorrentes e icônicas
    """
    catchphrases = []
    
    # Frases curtas e impactantes (< 10 palavras)
    for quote in quotes:
        words = quote.split()
        if 2 <= len(words) <= 10:
            # Verificar se aparece múltiplas vezes ou é impactante
            catchphrases.append({
                "phrase": quote,
                "word_count": len(words),
                "theme": classificar_tema_quote(quote)
            })
    
    # Remover duplicatas e ordenar por impacto
    catchphrases = list({c["phrase"]: c for c in catchphrases}.values())
    
    return catchphrases[:20]  # Top 20

def analisar_sintaxe(quotes):
    """
    Analisar padrões sintáticos:
    - Comprimento médio de frases
    - Uso de imperativos
    - Estruturas paralelas
    - Perguntas retóricas
    """
    
    patterns = {
        "avg_sentence_length": sum(len(q.split()) for q in quotes) / len(quotes),
        "imperative_usage": sum(1 for q in quotes if detectar_imperativo(q)),
        "question_usage": sum(1 for q in quotes if q.endswith("?")),
        "parallel_structures": detectar_paralelismos(quotes)
    }
    
    return patterns

def analisar_vocabulario(quotes):
    """
    Identificar palavras-chave recorrentes
    """
    from collections import Counter
    import re
    
    # Tokenizar todas as quotes
    all_words = []
    for quote in quotes:
        # Limpar e tokenizar
        words = re.findall(r'\b[a-z]+\b', quote.lower())
        all_words.extend(words)
    
    # Contar frequências
    word_freq = Counter(all_words)
    
    # Filtrar stop words
    stop_words = {"the", "a", "an", "and", "or", "but", "in", "on", "at", "to", "for"}
    signature_words = {
        word: count 
        for word, count in word_freq.most_common(50)
        if word not in stop_words and len(word) > 3
    }
    
    return signature_words

def detectar_retorica(quotes):
    """
    Detectar figuras de linguagem:
    - Metáforas
    - Analogias
    - Hipérboles
    - Repetições
    """
    
    devices = {
        "metaphors": [],
        "analogies": [],
        "repetitions": []
    }
    
    for quote in quotes:
        # Detectar "like" ou "as" (analogias)
        if " like " in quote.lower() or " as " in quote.lower():
            devices["analogies"].append(quote)
        
        # Detectar metáforas (simplificado)
        if "is " in quote or "are " in quote:
            devices["metaphors"].append(quote)
    
    return devices
```

---

## 📝 PASSO 3: CRIAR -KNOWLEDGE-V2.MD

### 3.1 Estrutura Incremental

```python
def criar_knowledge_v2(source_id, v1_content, metadata, linguistic_data):
    """
    Criar -knowledge-v2.md:
    - COPIAR v1_content completo
    - ADICIONAR seções linguísticas
    - ATUALIZAR YAML frontmatter
    """
    
    source_name = metadata["source_name"]
    v2_file = f"sources/{source_name}-knowledge-v2.md"
    
    # 1. Atualizar YAML frontmatter
    yaml_updated = atualizar_yaml_v2(metadata, linguistic_data)
    
    # 2. Remover YAML antigo de v1_content
    v1_content_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v1_content, flags=re.DOTALL)
    
    # 3. Construir v2_content
    v2_content = f"""{yaml_updated}

{v1_content_sem_yaml}

---

## 🗣️ LINGUISTIC PATTERNS (Fase 2)

### #linguistic #catchphrases
**CATCHPHRASES E FRASES ICÔNICAS**

{formatar_catchphrases(linguistic_data["catchphrases"])}

### #linguistic #syntax
**PADRÕES SINTÁTICOS**

- **Comprimento médio de frase:** {linguistic_data["syntactic_patterns"]["avg_sentence_length"]:.1f} palavras
- **Uso de imperativos:** {linguistic_data["syntactic_patterns"]["imperative_usage"]} vezes
- **Perguntas retóricas:** {linguistic_data["syntactic_patterns"]["question_usage"]} vezes
- **Estruturas paralelas:** {len(linguistic_data["syntactic_patterns"]["parallel_structures"])} identificadas

### #linguistic #vocabulary #signature
**VOCABULÁRIO CARACTERÍSTICO**

Top 20 palavras recorrentes:
{formatar_vocabulario(linguistic_data["signature_vocabulary"])}

### #linguistic #rhetoric
**FIGURAS DE LINGUAGEM**

**Metáforas:** {len(linguistic_data["rhetorical_devices"]["metaphors"])}
{formatar_lista(linguistic_data["rhetorical_devices"]["metaphors"][:5])}

**Analogias:** {len(linguistic_data["rhetorical_devices"]["analogies"])}
{formatar_lista(linguistic_data["rhetorical_devices"]["analogies"][:5])}

---
"""
    
    # 4. Salvar arquivo
    with open(v2_file, "w", encoding="utf-8") as f:
        f.write(v2_content)
    
    print(f"   ✅ Criado: {v2_file}")
    
    return v2_file

def atualizar_yaml_v2(metadata, linguistic_data):
    """Atualizar YAML com enrichment v2"""
    
    yaml_v2 = f"""---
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
processing_status: phase2_completed
tier: {metadata["tier"]}

# Enriquecimento v1 (Fase 1)
enrichment_history:
  - fase: 1_arqueologia
    date: {metadata.get("enrichment_history", [{}])[0].get("date")}
    added: [timeline_events, critical_decisions, quotes, patterns_macro]
  
  # ⭐ Enriquecimento v2 (Fase 2)
  - fase: 2_linguistica
    date: {datetime.now().isoformat()}Z
    added: [linguistic_patterns, catchphrases, syntactic_patterns, signature_vocabulary]
    catchphrases_count: {len(linguistic_data["catchphrases"])}
    signature_words_count: {len(linguistic_data["signature_vocabulary"])}
    rhetorical_devices_count: {sum(len(d) for d in linguistic_data["rhetorical_devices"].values())}
---
"""
    
    return yaml_v2

def formatar_catchphrases(catchphrases):
    """Formatar lista de catchphrases"""
    output = ""
    for cp in catchphrases[:10]:  # Top 10
        output += f"- \"{cp['phrase']}\" (tema: {cp['theme']})\n"
    return output

def formatar_vocabulario(vocab):
    """Formatar vocabulário característico"""
    output = ""
    for word, count in list(vocab.items())[:20]:
        output += f"- **{word}** ({count}x)\n"
    return output
```

---

## 📊 PASSO 4: CONSOLIDAR EM language_forensics.md

```markdown
# LANGUAGE FORENSICS - Steve Jobs
## Cognitive Clone System v3.5 Web - Fase 2

**Data de processamento:** 2025-11-16
**Sources processadas:** 8
**Total catchphrases:** 67
**Total signature words:** 160

---

## 🗣️ CATCHPHRASES CONSOLIDADAS (Top 30)

[Consolidação de TODAS as catchphrases de TODAS as sources -knowledge-v2.md]

### #catchphrase #design
1. "Stay hungry, stay foolish" (11x sources)
2. "Think different" (9x sources)
3. "Insanely great" (7x sources)

### #catchphrase #simplicity
4. "Simple can be harder than complex" (5x sources)
5. "Less is more" (4x sources)

[...]

---

## 📐 PADRÕES SINTÁTICOS CONSOLIDADOS

**Características gerais:**
- Comprimento médio de frase: 12.3 palavras
- Preferência por frases curtas e diretas
- Uso frequente de imperativos (24%)
- Perguntas retóricas: moderado (8%)

**Estruturas recorrentes:**
1. Frases declarativas diretas
2. Comandos/imperativos
3. Estruturas paralelas ("We do X. We do Y. We do Z.")

---

## 📚 VOCABULÁRIO CARACTERÍSTICO (Top 50)

**Tier 1 (> 50 ocorrências):**
- **simple/simplicity** (89x)
- **design** (76x)
- **innovation** (64x)
- **product** (58x)
- **people** (52x)

**Tier 2 (30-50 ocorrências):**
[...]

**Domínios semânticos:**
- Design & Estética: 35%
- Tecnologia & Produto: 28%
- Pessoas & Equipes: 18%
- Negócios & Estratégia: 12%
- Filosofia & Visão: 7%

---

## 🎭 FIGURAS DE LINGUAGEM

**Metáforas:** 34 identificadas
- "A dent in the universe"
- "The intersection of technology and liberal arts"
[...]

**Analogias:** 28 identificadas
- "Design is like architecture..."
- "Great artists steal, like Picasso said"
[...]

---

## 📊 QUALITY METRICS

- Catchphrases authenticity: 92%
- Syntactic pattern confidence: 85%
- Vocabulary coverage: 88%
- Rhetorical device accuracy: 80%
```

**Salvar:** `fase2_linguistica/language_forensics.md`

---

## 📊 PASSO 5: ATUALIZAR sources-index.json

```python
def atualizar_index_fase2(source_id, linguistic_stats):
    """Atualizar index com dados da Fase 2"""
    
    with open("sources/sources-index.json", "r") as f:
        index = json.load(f)
    
    for source in index["sources"]:
        if source["id"] == source_id:
            # Atualizar usage
            source["usage"]["fase2"] = True
            
            # Adicionar contribution linguística
            source["contribution"]["catchphrases"] = linguistic_stats["catchphrases_count"]
            source["contribution"]["signature_words"] = linguistic_stats["signature_words_count"]
            
            # Atualizar files
            source["files"]["current_version"] = 2
            source["files"]["knowledge"] = f"{source['name']}-knowledge-v2.md"
            
            # Atualizar status
            source["status"] = "v2_completed"
            
            break
    
    # Atualizar global
    index["processing_status"]["v2_created"] += 1
    index["last_update"] = datetime.now().isoformat() + "Z"
    
    with open("sources/sources-index.json", "w") as f:
        json.dump(index, f, indent=2)
```

---

## 📄 PASSO 6: ATUALIZAR usage-report.md

```markdown
[... conteúdo anterior da Fase 1 mantido ...]

---

## Fase 2: Linguística

### Sources Utilizadas: 8/8 (100%)

**biografia-isaacson (T1-001):**
- ✅ Catchphrases: 23 identificadas
- ✅ Signature words: 45 extraídas
- ✅ Rhetorical devices: 12 detectadas
- Contribuição para fase: 65%

**entrevista-d8-2007 (T1-002):**
- ✅ Catchphrases: 15 identificadas
- ✅ Signature words: 32 extraídas
- ✅ Rhetorical devices: 8 detectadas
- Contribuição para fase: 20%

[...]

---

## 📊 Estatísticas Consolidadas (Fase 2)

| Métrica | Total |
|---------|-------|
| Catchphrases | 67 |
| Signature words | 160 |
| Rhetorical devices | 62 |

---

## 🔄 Próxima Fase

**Fase 3: Cognitiva**
- Processar: `-knowledge-v2.md` (NÃO v1)
- Adicionar: heurísticas, valores, modos cognitivos
- Criar: `-knowledge-v3.md`
- Gerar: `conflicts-detected.json`
```

---

## 💾 PASSO 7: CHECKPOINT DUPLO

### 7.1 Local
```json
{
  "fase": "2_linguistica",
  "status": "completo",
  "completion_pct": 85,
  "started_at": "2025-11-16T16:00:00Z",
  "completed_at": "2025-11-16T16:35:00Z",
  
  "dados_processados": {
    "sources_processadas": 8,
    "catchphrases_total": 67,
    "signature_words_total": 160,
    "rhetorical_devices_total": 62,
    "knowledge_v2_created": 8
  }
}
```

### 7.2 Central
```python
progress["fases"]["2_linguistica"]["status"] = "completo"
progress["fases"]["2_linguistica"]["completion_pct"] = 85
```

---

## 🖥️ PASSO 8: INTERFACE ASCII

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - Steve Jobs                                 ║
║  🔖 Session: 20251116-1452                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  📊 PROGRESSO GLOBAL                                             ║
║  ██████████░░░░░░░░░ 50% completo                                ║
║                                                                  ║
║  ⏱️  Tempo decorrido: 2h 12min                                   ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ Fase 0: Mapeamento (COMPLETO - 92%)                          ║
║  ✅ Fase 1: Arqueologia (COMPLETO - 88%)                         ║
║                                                                  ║
║  ✅ Fase 2: Linguística (COMPLETO - 85%)                         ║
║     ├─ Sources processadas: 8/8 ✅                               ║
║     ├─ Knowledge v2: 8 criados                                  ║
║     ├─ Catchphrases: 67                                         ║
║     ├─ Signature words: 160                                     ║
║     └─ Rhetorical devices: 62                                   ║
║                                                                  ║
║  📁 Outputs:                                                     ║
║     ✅ language_forensics.md                                     ║
║     ✅ sources/*-knowledge-v2.md (8 files)                       ║
║                                                                  ║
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

**Fase 2 concluída com sucesso.**

Aguardando comando do usuário:

```
COMANDOS:
[C] Continuar → Avançar para PROMPT_4_COGNITIVA_35.md (Fase 3)
[R] Refinar → Melhorar análise linguística
[V] Ver → Visualizar knowledge-v2 criados
[A] Abortar → Cancelar execução

Digite seu comando:
```

**⚠️ NÃO AVANÇAR AUTOMATICAMENTE. Aguardar input do usuário.**

---

## 📝 OUTPUTS GERADOS

- ✅ `language_forensics.md`
- ✅ `sources/*-knowledge-v2.md` (8 arquivos)
- ✅ `sources/usage-report.md` (atualizado)
- ✅ `sources/sources-index.json` (atualizado)
- ✅ Checkpoint duplo

---

## 🔄 PRÓXIMA FASE

**PROMPT_4_COGNITIVA_35.md** - Fase 3: Arquitetura Cognitiva
- Ler `-knowledge-v2.md` (NÃO v1)
- Adicionar: heurísticas, valores, modos
- Criar `-knowledge-v3.md`
- Gerar `conflicts-detected.json`

---

**Sistema aguardando comando para avançar...**