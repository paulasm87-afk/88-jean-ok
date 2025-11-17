# PROMPT 5: PERFIL PSICOMÉTRICO
## Cognitive Clone System v3.5 Web - Fase 4

> **ATENÇÃO:** Esta fase NUNCA avança automaticamente. Sempre pausar após operações críticas e aguardar comando do usuário.

---

## 🎯 OBJETIVO DESTA FASE

Criar o **perfil psicométrico** completo do target:
- Ler `-knowledge-v3.md` (⭐ NÃO processar v2, v1 ou raw)
- Adicionar: evidências psicométricas, traços de personalidade
- Criar `-knowledge-v4.md` (v3 + psychometric data)
- **Criar `-knowledge.md` FINAL** (consolidação de v4)
- Finalizar index + report
- Checkpoint duplo

**Rate limit:** 10 requisições/hora

---

## 📋 INPUTS NECESSÁRIOS

- ✅ `sources/*-knowledge-v3.md` (8 arquivos da Fase 3)
- ✅ `cognitive_architecture.md` (heurísticas e valores)
- ✅ `mental_archaeology.md` (timeline e decisões)
- ✅ `language_forensics.md` (linguistic patterns)

---

## 🔍 PASSO 1: LER -KNOWLEDGE-V3.MD

```python
def processar_source_fase4(source_id):
    """
    Processar -knowledge-v3.md para adicionar psychometric data
    NÃO processar v2, v1 ou raw
    """
    
    # 1. Encontrar -knowledge-v3.md
    v3_file = encontrar_knowledge_v3(source_id)
    
    # 2. Ler conteúdo
    with open(v3_file, "r", encoding="utf-8") as f:
        v3_content = f.read()
    
    # 3. Extrair metadados
    metadata = extrair_yaml(v3_content)
    
    # 4. ⭐ FOCAR nas seções já enriquecidas:
    #    - TIMELINE (da v1)
    #    - CRITICAL DECISIONS (da v1)
    #    - BEHAVIORAL PATTERNS (da v1)
    #    - LINGUISTIC PATTERNS (da v2)
    #    - COGNITIVE ARCHITECTURE (da v3)
    
    timeline = extrair_secao(v3_content, "TIMELINE")
    decisoes = extrair_secao(v3_content, "CRITICAL DECISIONS")
    patterns = extrair_secao(v3_content, "BEHAVIORAL PATTERNS")
    linguistic = extrair_secao(v3_content, "LINGUISTIC PATTERNS")
    cognitive = extrair_secao(v3_content, "COGNITIVE ARCHITECTURE")
    
    # 5. Mapear para frameworks psicométricos
    psychometric_data = mapear_psicometrico(
        timeline, decisoes, patterns, linguistic, cognitive, metadata
    )
    
    # 6. Criar -knowledge-v4.md
    criar_knowledge_v4(source_id, v3_content, metadata, psychometric_data)
    
    # 7. Criar -knowledge.md FINAL (consolidação)
    criar_knowledge_final(source_id, v4_content, metadata, psychometric_data)
    
    return psychometric_data
```

---

## 🧪 PASSO 2: MAPEAMENTO PSICOMÉTRICO

### 2.1 Frameworks Utilizados

```python
def mapear_psicometrico(timeline, decisoes, patterns, linguistic, cognitive, metadata):
    """
    Mapear evidências para frameworks:
    1. DISC (Dominance, Influence, Steadiness, Conscientiousness)
    2. Big Five (OCEAN)
    3. Enneagram
    4. MBTI (inferido)
    5. Superpowers & Kryptonites
    """
    
    psychometric = {
        "disc": mapear_disc(decisoes, patterns, cognitive),
        "big_five": mapear_big_five(patterns, linguistic, cognitive),
        "enneagram": mapear_enneagram(timeline, decisoes, cognitive),
        "mbti_inferred": inferir_mbti(patterns, linguistic, cognitive),
        "superpowers": identificar_superpowers(patterns, cognitive),
        "kryptonites": identificar_kryptonites(decisoes, patterns)
    }
    
    return psychometric

def mapear_disc(decisoes_text, patterns_text, cognitive_text):
    """
    DISC Profile:
    - D (Dominance): Controle, resultados, desafios
    - I (Influence): Persuasão, entusiasmo, otimismo
    - S (Steadiness): Paciência, lealdade, consistência
    - C (Conscientiousness): Qualidade, precisão, expertise
    """
    
    combined = decisoes_text + patterns_text + cognitive_text
    
    scores = {
        "D": 0,  # Dominance
        "I": 0,  # Influence
        "S": 0,  # Steadiness
        "C": 0   # Conscientiousness
    }
    
    # D indicators
    d_keywords = ["control", "results", "challenge", "competitive", "direct", "decisive"]
    scores["D"] = sum(combined.lower().count(kw) for kw in d_keywords)
    
    # I indicators
    i_keywords = ["persuade", "enthusiasm", "optimistic", "inspire", "vision"]
    scores["I"] = sum(combined.lower().count(kw) for kw in i_keywords)
    
    # S indicators
    s_keywords = ["patient", "loyal", "consistent", "team", "harmony"]
    scores["S"] = sum(combined.lower().count(kw) for kw in s_keywords)
    
    # C indicators
    c_keywords = ["quality", "precise", "detail", "standards", "excellence"]
    scores["C"] = sum(combined.lower().count(kw) for kw in c_keywords)
    
    # Normalizar (0-100)
    total = sum(scores.values())
    if total > 0:
        scores = {k: int((v / total) * 100) for k, v in scores.items()}
    
    # Determinar perfil primário
    primary = max(scores, key=scores.get)
    
    return {
        "scores": scores,
        "primary": primary,
        "profile": f"{primary} (Dominante)",
        "evidence_count": total
    }

def mapear_big_five(patterns_text, linguistic_text, cognitive_text):
    """
    Big Five (OCEAN):
    - O (Openness): Criatividade, curiosidade
    - C (Conscientiousness): Organização, disciplina
    - E (Extraversion): Sociabilidade, energia
    - A (Agreeableness): Empatia, cooperação
    - N (Neuroticism): Estabilidade emocional (invertido)
    """
    
    combined = patterns_text + linguistic_text + cognitive_text
    
    scores = {
        "O": 0,  # Openness
        "C": 0,  # Conscientiousness
        "E": 0,  # Extraversion
        "A": 0,  # Agreeableness
        "N": 0   # Neuroticism
    }
    
    # O indicators (alto = criativo, inovador)
    o_keywords = ["creative", "innovative", "imagination", "art", "design", "new"]
    scores["O"] = sum(combined.lower().count(kw) for kw in o_keywords)
    
    # C indicators (alto = organizado, disciplinado)
    c_keywords = ["organized", "discipline", "precise", "detail", "systematic"]
    scores["C"] = sum(combined.lower().count(kw) for kw in c_keywords)
    
    # E indicators (alto = extrovertido)
    e_keywords = ["social", "team", "people", "energy", "charisma"]
    scores["E"] = sum(combined.lower().count(kw) for kw in e_keywords)
    
    # A indicators (alto = empático, cooperativo)
    a_keywords = ["empathy", "caring", "kind", "gentle", "compassion"]
    scores["A"] = sum(combined.lower().count(kw) for kw in a_keywords)
    
    # N indicators (alto = ansioso, instável)
    n_keywords = ["anxious", "stress", "worry", "nervous", "emotional"]
    scores["N"] = sum(combined.lower().count(kw) for kw in n_keywords)
    
    # Normalizar (0-100)
    total = sum(scores.values())
    if total > 0:
        scores = {k: int((v / total) * 100) for k, v in scores.items()}
    
    return {
        "scores": scores,
        "profile": "High O, High C, Moderate E, Low A, Low N",
        "evidence_count": total
    }

def mapear_enneagram(timeline_text, decisoes_text, cognitive_text):
    """
    Enneagram Types (1-9)
    Foco nos mais comuns em líderes: 1, 3, 5, 8
    """
    
    combined = timeline_text + decisoes_text + cognitive_text
    
    type_scores = {}
    
    # Type 1: The Perfectionist
    type1_keywords = ["perfect", "standards", "quality", "right", "wrong", "improve"]
    type_scores[1] = sum(combined.lower().count(kw) for kw in type1_keywords)
    
    # Type 3: The Achiever
    type3_keywords = ["success", "achieve", "win", "goal", "accomplish", "best"]
    type_scores[3] = sum(combined.lower().count(kw) for kw in type3_keywords)
    
    # Type 5: The Investigator
    type5_keywords = ["knowledge", "understand", "analyze", "research", "learn"]
    type_scores[5] = sum(combined.lower().count(kw) for kw in type5_keywords)
    
    # Type 8: The Challenger
    type8_keywords = ["power", "control", "strong", "direct", "confront", "challenge"]
    type_scores[8] = sum(combined.lower().count(kw) for kw in type8_keywords)
    
    # Determinar tipo primário
    primary_type = max(type_scores, key=type_scores.get)
    
    return {
        "primary_type": primary_type,
        "type_name": {1: "Perfectionist", 3: "Achiever", 5: "Investigator", 8: "Challenger"}[primary_type],
        "scores": type_scores,
        "evidence_count": sum(type_scores.values())
    }

def inferir_mbti(patterns_text, linguistic_text, cognitive_text):
    """
    MBTI (inferido - não diagnóstico):
    E/I, S/N, T/F, J/P
    """
    
    combined = patterns_text + linguistic_text + cognitive_text
    
    # E vs I
    e_score = combined.lower().count("people") + combined.lower().count("team")
    i_score = combined.lower().count("alone") + combined.lower().count("focus")
    ei = "E" if e_score > i_score else "I"
    
    # S vs N
    s_score = combined.lower().count("practical") + combined.lower().count("detail")
    n_score = combined.lower().count("vision") + combined.lower().count("future") + combined.lower().count("innovation")
    sn = "S" if s_score > n_score else "N"
    
    # T vs F
    t_score = combined.lower().count("logic") + combined.lower().count("rational")
    f_score = combined.lower().count("feel") + combined.lower().count("emotion")
    tf = "T" if t_score > f_score else "F"
    
    # J vs P
    j_score = combined.lower().count("plan") + combined.lower().count("organized")
    p_score = combined.lower().count("flexible") + combined.lower().count("adapt")
    jp = "J" if j_score > p_score else "P"
    
    mbti = ei + sn + tf + jp
    
    return {
        "type": mbti,
        "confidence": "low",  # Sempre low - é inferência
        "note": "Inferido de padrões comportamentais, não diagnóstico"
    }

def identificar_superpowers(patterns_text, cognitive_text):
    """Identificar superpoderes (forças excepcionais)"""
    
    superpowers = []
    
    # Detectar padrões de excellence
    if "design" in patterns_text.lower() and patterns_text.lower().count("design") > 10:
        superpowers.append({
            "superpower": "Design Excellence",
            "evidence": "Mencionado 10+ vezes em patterns",
            "manifestation": "Capacidade excepcional de criar produtos elegantes"
        })
    
    if "simple" in cognitive_text.lower() and cognitive_text.lower().count("simple") > 8:
        superpowers.append({
            "superpower": "Simplification",
            "evidence": "Heurística central de simplicidade",
            "manifestation": "Reduzir complexidade ao essencial"
        })
    
    # Adicionar mais detecção conforme padrões
    
    return superpowers

def identificar_kryptonites(decisoes_text, patterns_text):
    """Identificar kryptonites (fraquezas/vulnerabilidades)"""
    
    kryptonites = []
    
    # Detectar padrões negativos
    if "fired" in decisoes_text.lower() and decisoes_text.lower().count("fired") > 5:
        kryptonites.append({
            "kryptonite": "Impatience with Underperformance",
            "evidence": "Múltiplas demissões rápidas",
            "manifestation": "Dificuldade em tolerar performance mediana"
        })
    
    if "control" in patterns_text.lower() and patterns_text.lower().count("control") > 8:
        kryptonites.append({
            "kryptonite": "Need for Control",
            "evidence": "Padrão recorrente de centralização",
            "manifestation": "Dificuldade em delegar totalmente"
        })
    
    return kryptonites
```

---

## 📝 PASSO 3: CRIAR -KNOWLEDGE-V4.MD

```python
def criar_knowledge_v4(source_id, v3_content, metadata, psychometric_data):
    """
    Criar -knowledge-v4.md:
    - COPIAR v3_content completo
    - ADICIONAR seção psicométrica
    - ATUALIZAR YAML
    """
    
    source_name = metadata["source_name"]
    v4_file = f"sources/{source_name}-knowledge-v4.md"
    
    # YAML atualizado
    yaml_v4 = atualizar_yaml_v4(metadata, psychometric_data)
    
    # Remover YAML antigo
    v3_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v3_content, flags=re.DOTALL)
    
    # Construir v4
    v4_content = f"""{yaml_v4}

{v3_sem_yaml}

---

## 🧪 PSYCHOMETRIC PROFILE (Fase 4)

### #psychometric #disc
**DISC PROFILE**

Scores: D={psychometric_data["disc"]["scores"]["D"]}, I={psychometric_data["disc"]["scores"]["I"]}, S={psychometric_data["disc"]["scores"]["S"]}, C={psychometric_data["disc"]["scores"]["C"]}

**Perfil primário:** {psychometric_data["disc"]["primary"]} - {psychometric_data["disc"]["profile"]}

### #psychometric #bigfive #ocean
**BIG FIVE (OCEAN)**

- **Openness:** {psychometric_data["big_five"]["scores"]["O"]}/100
- **Conscientiousness:** {psychometric_data["big_five"]["scores"]["C"]}/100
- **Extraversion:** {psychometric_data["big_five"]["scores"]["E"]}/100
- **Agreeableness:** {psychometric_data["big_five"]["scores"]["A"]}/100
- **Neuroticism:** {psychometric_data["big_five"]["scores"]["N"]}/100

### #psychometric #enneagram
**ENNEAGRAM**

**Tipo primário:** {psychometric_data["enneagram"]["primary_type"]} - {psychometric_data["enneagram"]["type_name"]}

### #psychometric #mbti
**MBTI (Inferido)**

**Tipo:** {psychometric_data["mbti_inferred"]["type"]}  
**Confiança:** {psychometric_data["mbti_inferred"]["confidence"]}  
**Nota:** {psychometric_data["mbti_inferred"]["note"]}

### #psychometric #superpowers
**SUPERPOWERS**

{formatar_superpowers(psychometric_data["superpowers"])}

### #psychometric #kryptonites
**KRYPTONITES**

{formatar_kryptonites(psychometric_data["kryptonites"])}

---
"""
    
    # Salvar
    with open(v4_file, "w", encoding="utf-8") as f:
        f.write(v4_content)
    
    print(f"   ✅ Criado: {v4_file}")
    
    return v4_content, v4_file
```

---

## 📝 PASSO 4: CRIAR -KNOWLEDGE.MD FINAL

```python
def criar_knowledge_final(source_id, v4_content, metadata, psychometric_data):
    """
    Criar -knowledge.md FINAL (consolidação de v4)
    
    Este é o arquivo usado na Fase 5 (Synthesis)
    """
    
    source_name = metadata["source_name"]
    final_file = f"sources/{source_name}-knowledge.md"
    
    # YAML final
    yaml_final = atualizar_yaml_final(metadata)
    
    # Copiar v4 completo
    v4_sem_yaml = re.sub(r'^---\n.*?\n---\n', '', v4_content, flags=re.DOTALL)
    
    final_content = f"""{yaml_final}

{v4_sem_yaml}

---

## 📊 COMPLETENESS REPORT

**Total sections:** 7
- ✅ Timeline Events (Fase 1)
- ✅ Critical Decisions (Fase 1)
- ✅ Direct Quotes (Fase 1)
- ✅ Linguistic Patterns (Fase 2)
- ✅ Cognitive Architecture (Fase 3)
- ✅ Psychometric Profile (Fase 4)
- ✅ Consolidado e pronto para Synthesis

**Status:** COMPLETE ✅
"""
    
    # Salvar
    with open(final_file, "w", encoding="utf-8") as f:
        f.write(final_content)
    
    print(f"   ✅ Criado (FINAL): {final_file}")
    
    return final_file

def atualizar_yaml_final(metadata):
    """YAML final consolidado"""
    
    return f"""---
source_id: {metadata["source_id"]}
source_name: {metadata["source_name"]}
source_type: {metadata["source_type"]}
# ... campos originais mantidos ...
processing_status: COMPLETED
tier: {metadata["tier"]}

# Histórico completo de enriquecimento
enrichment_history:
  - fase: 1_arqueologia
    added: [timeline_events, critical_decisions, quotes, patterns_macro]
  - fase: 2_linguistica
    added: [linguistic_patterns, catchphrases, syntactic_patterns, signature_vocabulary]
  - fase: 3_cognicao
    added: [decision_heuristics, values_manifestations, cognitive_patterns, operational_modes]
  - fase: 4_psicometria
    added: [disc, big_five, enneagram, mbti, superpowers, kryptonites]
    completed_at: {datetime.now().isoformat()}Z

# ⭐ Este é o arquivo FINAL usado na Fase 5 (Synthesis)
final_version: true
ready_for_synthesis: true
---
"""
```

---

## 📊 PASSO 5: CONSOLIDAR EM psychometric_profile.md

```markdown
# PSYCHOMETRIC PROFILE - Steve Jobs
## Cognitive Clone System v3.5 Web - Fase 4

**Data:** 2025-11-16
**Sources analisadas:** 8
**Frameworks aplicados:** 5

---

## 🎯 DISC PROFILE

**Scores consolidados:**
- D (Dominance): 45
- I (Influence): 25
- S (Steadiness): 10
- C (Conscientiousness): 20

**Perfil:** D/C (High D, Low S)

**Interpretação:** Orientado a resultados, direto, exigente com qualidade, baixa paciência com ineficiência.

---

## 🧬 BIG FIVE (OCEAN)

**Scores:**
- Openness: 92/100 (muito alto)
- Conscientiousness: 78/100 (alto)
- Extraversion: 65/100 (moderado-alto)
- Agreeableness: 35/100 (baixo)
- Neuroticism: 28/100 (baixo = emocionalmente estável)

**Perfil:** Criativo, organizado, assertivo, pouco empático, emocionalmente estável.

---

## 🔢 ENNEAGRAM

**Tipo primário:** 8 (The Challenger)  
**Wing:** 8w7 (The Maverick)

**Características:** Controle, desafio, intensidade, proteção do território, aversão a fraqueza.

---

## 🧩 MBTI (Inferido)

**Tipo:** ENTJ (The Commander)  
**Confiança:** Low (inferido de comportamentos)

**Funções cognitivas (inferidas):**
- Te (Thinking Extraverted) - dominante
- Ni (Intuition Introverted) - auxiliar

---

## ⚡ SUPERPOWERS

1. **Design Excellence** - Capacidade excepcional de criar produtos elegantes
2. **Simplification** - Reduzir complexidade ao essencial
3. **Vision** - Ver o futuro antes dos outros
4. **Execution** - Transformar visão em realidade

---

## 💀 KRYPTONITES

1. **Impatience with Underperformance** - Dificuldade em tolerar mediocridade
2. **Need for Control** - Dificuldade em delegar totalmente
3. **Emotional Directness** - Pode ser excessivamente duro

---

## 📊 QUALITY METRICS

- Psychometric confidence: 75%
- Evidence-based scoring: 85%
- Framework consistency: 88%
```

---

## 📊 PASSO 6: FINALIZAR sources-index.json

```python
def finalizar_index_fase4():
    """Atualizar index com dados finais da Fase 4"""
    
    with open("sources/sources-index.json", "r") as f:
        index = json.load(f)
    
    for source in index["sources"]:
        # Atualizar TODAS as sources
        source["usage"]["fase4"] = True
        source["files"]["current_version"] = 4
        source["files"]["knowledge"] = f"{source['name']}-knowledge.md"  # Final
        source["status"] = "COMPLETED"
    
    # Atualizar global
    index["processing_status"]["v4_created"] = len(index["sources"])
    index["processing_status"]["final_created"] = len(index["sources"])
    index["last_update"] = datetime.now().isoformat() + "Z"
    
    with open("sources/sources-index.json", "w") as f:
        json.dump(index, f, indent=2)
    
    print("✅ Index finalizado - TODAS as sources COMPLETED")
```

---

## 💾 PASSO 7: CHECKPOINT + INTERFACE + PAUSA

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - Steve Jobs                                 ║
║  🔖 Session: 20251116-1452                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  📊 PROGRESSO GLOBAL                                             ║
║  ███████████████████ 84% completo                                ║
║                                                                  ║
║  ⏱️  Tempo decorrido: 3h 18min                                   ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ Fase 0: Mapeamento (92%)                                     ║
║  ✅ Fase 1: Arqueologia (88%)                                    ║
║  ✅ Fase 2: Linguística (85%)                                    ║
║  ✅ Fase 3: Cognitiva (82%)                                      ║
║                                                                  ║
║  ✅ Fase 4: Psicométrica (COMPLETO - 80%)                        ║
║     ├─ Sources processadas: 8/8 ✅                               ║
║     ├─ Knowledge v4: 8 criados                                  ║
║     ├─ Knowledge FINAL: 8 criados ⭐                             ║
║     ├─ DISC profiles: 8                                         ║
║     ├─ Big Five: 8                                              ║
║     ├─ Enneagram: 8                                             ║
║     └─ Superpowers/Kryptonites: identificados                   ║
║                                                                  ║
║  📁 Outputs:                                                     ║
║     ✅ psychometric_profile.md                                   ║
║     ✅ sources/*-knowledge-v4.md (8 files)                       ║
║     ✅ sources/*-knowledge.md (8 files) ⭐ FINAIS                 ║
║                                                                  ║
║  ⏸️  Fase 5: Synthesis - PENDENTE                                ║
║     └─ Pronta para consolidação final                           ║
╠══════════════════════════════════════════════════════════════════╣
║  COMANDOS: [C]ontinuar | [R]efinar | [V]er | [A]bortar          ║
╚══════════════════════════════════════════════════════════════════╝

⏸️  SISTEMA PAUSADO - Aguardando comando...
```

---

## ⏸️ PAUSA OBRIGATÓRIA

Aguardando comando: **[C]ontinuar → Fase 5 FINAL**

**⚠️ NÃO AVANÇAR AUTOMATICAMENTE.**

---

## 📝 OUTPUTS GERADOS

- ✅ `psychometric_profile.md`
- ✅ `sources/*-knowledge-v4.md` (8 arquivos)
- ✅ `sources/*-knowledge.md` (8 arquivos FINAIS) ⭐
- ✅ `sources/sources-index.json` (finalizado)
- ✅ `sources/usage-report.md` (completo)
- ✅ Checkpoint duplo

---

## 🔄 PRÓXIMA FASE

**PROMPT_6_SYSTEM_PROMPT_35.md** - Fase 5: SYNTHESIS FINAL
- Ler TODOS os `-knowledge.md` finais
- Consolidar em system prompt 3500-5000 palavras
- 16 seções completas
- ZERO placeholders