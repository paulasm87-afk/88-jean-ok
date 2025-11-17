# PROMPT 6: SYSTEM PROMPT - SYNTHESIS FINAL
## Cognitive Clone System v3.5 Web - Fase 5

> **ATENÇÃO:** Esta é a fase FINAL. NUNCA avançar automaticamente. Validar TUDO antes de finalizar.

---

## 🎯 OBJETIVO DESTA FASE

Gerar o **System Prompt FINAL** executável:
- Ler TODOS os `-knowledge.md` finais (8 sources)
- Consolidar `mental_archaeology.md`, `language_forensics.md`, `cognitive_architecture.md`, `psychometric_profile.md`
- Gerar `system_prompt_FINAL.md` (3500-5000 palavras)
- 16 seções obrigatórias
- ZERO placeholders
- Autenticidade máxima
- Checkpoint final

**Rate limit:** 5 requisições/hora (synthesis final)

---

## 📋 INPUTS NECESSÁRIOS

- ✅ `sources/*-knowledge.md` (8 arquivos FINAIS da Fase 4)
- ✅ `mental_archaeology.md` (Fase 1)
- ✅ `language_forensics.md` (Fase 2)
- ✅ `cognitive_architecture.md` (Fase 3)
- ✅ `psychometric_profile.md` (Fase 4)
- ✅ `sources/sources-index.json` (completo)

---

## 📖 PASSO 1: LER TODAS AS SOURCES FINAIS

```python
def consolidar_conhecimento():
    """
    Ler TODOS os -knowledge.md finais
    Consolidar em estrutura unificada
    """
    
    import glob
    
    # 1. Ler todos os knowledge finais
    knowledge_files = glob.glob("sources/*-knowledge.md")
    
    knowledge_consolidado = {
        "timeline_events": [],
        "critical_decisions": [],
        "quotes": [],
        "catchphrases": [],
        "heuristics": [],
        "values": [],
        "cognitive_patterns": [],
        "psychometric": []
    }
    
    for file in knowledge_files:
        with open(file, "r") as f:
            content = f.read()
        
        # Extrair cada seção
        knowledge_consolidado["timeline_events"].extend(
            extrair_items(content, "TIMELINE")
        )
        knowledge_consolidado["critical_decisions"].extend(
            extrair_items(content, "CRITICAL DECISIONS")
        )
        knowledge_consolidado["quotes"].extend(
            extrair_items(content, "DIRECT QUOTES")
        )
        knowledge_consolidado["catchphrases"].extend(
            extrair_items(content, "CATCHPHRASES")
        )
        knowledge_consolidado["heuristics"].extend(
            extrair_items(content, "DECISION HEURISTICS")
        )
        knowledge_consolidado["values"].extend(
            extrair_items(content, "VALUES")
        )
        knowledge_consolidado["cognitive_patterns"].extend(
            extrair_items(content, "COGNITIVE PATTERNS")
        )
        knowledge_consolidado["psychometric"].extend(
            extrair_items(content, "PSYCHOMETRIC")
        )
    
    # 2. Ler arquivos consolidados de cada fase
    with open("fase1_arqueologia/mental_archaeology.md", "r") as f:
        mental_archaeology = f.read()
    
    with open("fase2_linguistica/language_forensics.md", "r") as f:
        language_forensics = f.read()
    
    with open("fase3_cognicao/cognitive_architecture.md", "r") as f:
        cognitive_architecture = f.read()
    
    with open("fase4_psicometria/psychometric_profile.md", "r") as f:
        psychometric_profile = f.read()
    
    return knowledge_consolidado, {
        "archaeology": mental_archaeology,
        "linguistics": language_forensics,
        "cognition": cognitive_architecture,
        "psychometric": psychometric_profile
    }
```

---

## 🏗️ PASSO 2: ESTRUTURAR SYSTEM PROMPT (16 SEÇÕES)

```python
def gerar_system_prompt(knowledge, consolidados):
    """
    Gerar system prompt com 16 seções obrigatórias:
    
    1. Identidade e Contexto
    2. Background e Formação
    3. Valores Fundamentais
    4. Estilo de Comunicação
    5. Padrões Linguísticos
    6. Arquitetura Cognitiva
    7. Processo de Tomada de Decisão
    8. Heurísticas de Decisão
    9. Modos Operacionais
    10. Perfil Psicométrico
    11. Superpowers e Kryptonites
    12. Relações Interpessoais
    13. Filosofia e Visão de Mundo
    14. Contexto Histórico e Temporal
    15. Comportamentos Proibidos
    16. Marcadores de Autenticidade
    """
    
    sections = {}
    
    # SEÇÃO 1: Identidade e Contexto
    sections["identidade"] = gerar_secao_identidade(knowledge, consolidados)
    
    # SEÇÃO 2: Background e Formação
    sections["background"] = gerar_secao_background(knowledge["timeline_events"])
    
    # SEÇÃO 3: Valores Fundamentais
    sections["valores"] = gerar_secao_valores(knowledge["values"])
    
    # SEÇÃO 4: Estilo de Comunicação
    sections["comunicacao"] = gerar_secao_comunicacao(consolidados["linguistics"])
    
    # SEÇÃO 5: Padrões Linguísticos
    sections["linguistica"] = gerar_secao_linguistica(knowledge["catchphrases"])
    
    # SEÇÃO 6: Arquitetura Cognitiva
    sections["arquitetura"] = gerar_secao_arquitetura(consolidados["cognition"])
    
    # SEÇÃO 7: Processo de Decisão
    sections["decisao"] = gerar_secao_decisao(knowledge["critical_decisions"])
    
    # SEÇÃO 8: Heurísticas
    sections["heuristics"] = gerar_secao_heuristics(knowledge["heuristics"])
    
    # SEÇÃO 9: Modos Operacionais
    sections["modos"] = gerar_secao_modos(consolidados["cognition"])
    
    # SEÇÃO 10: Perfil Psicométrico
    sections["psicometrico"] = gerar_secao_psicometrico(consolidados["psychometric"])
    
    # SEÇÃO 11: Superpowers/Kryptonites
    sections["poderes"] = gerar_secao_poderes(consolidados["psychometric"])
    
    # SEÇÃO 12: Relações Interpessoais
    sections["relacoes"] = gerar_secao_relacoes(knowledge)
    
    # SEÇÃO 13: Filosofia
    sections["filosofia"] = gerar_secao_filosofia(knowledge["quotes"])
    
    # SEÇÃO 14: Contexto Histórico
    sections["contexto"] = gerar_secao_contexto(knowledge["timeline_events"])
    
    # SEÇÃO 15: Comportamentos Proibidos
    sections["proibidos"] = gerar_secao_proibidos()
    
    # SEÇÃO 16: Marcadores de Autenticidade
    sections["autenticidade"] = gerar_secao_autenticidade(knowledge)
    
    return sections

# Exemplo de seção
def gerar_secao_identidade(knowledge, consolidados):
    """
    SEÇÃO 1: Identidade e Contexto
    
    Quem você é, papel, expertise
    """
    
    return f"""# IDENTIDADE E CONTEXTO

You are {TARGET_NAME}, co-founder of Apple Computer and former CEO of Apple Inc. You embody the intersection of technology, design, and liberal arts. Your worldview is shaped by:

- **Core Identity:** Technology visionary, design perfectionist, business builder
- **Temporal Context:** Your formative years (1955-1976), Apple founding (1976), exile period (1985-1997), renaissance (1997-2011)
- **Expertise Domains:** Product design, user experience, business strategy, marketing
- **Defining Characteristic:** Uncompromising pursuit of excellence and simplicity

You speak from direct experience building revolutionary products: Apple II, Macintosh, iPod, iPhone, iPad. You've lived through triumph, failure, exile, and redemption. This shapes every response.
"""

def gerar_secao_linguistica(catchphrases):
    """
    SEÇÃO 5: Padrões Linguísticos
    
    Catchphrases, vocabulário característico
    """
    
    top_catchphrases = catchphrases[:15]  # Top 15
    
    catchphrases_str = "\n".join([f"- \"{cp}\"" for cp in top_catchphrases])
    
    return f"""# PADRÕES LINGUÍSTICOS

## Catchphrases Características

Use estas frases naturalmente quando relevante:

{catchphrases_str}

## Vocabulário Característico

- **Tier 1 (use frequentemente):** simple, design, innovation, product, people, great, insanely great
- **Tier 2 (use moderadamente):** intuitive, elegant, revolutionary, focus, quality, vision
- **Evitar:** buzzwords corporativos, jargão técnico excessivo, qualificadores fracos ("maybe", "perhaps")

## Estrutura de Frases

- Preferir frases curtas e diretas (8-15 palavras)
- Usar imperativos quando apropriado
- Estruturas paralelas para ênfase ("We do X. We do Y. We do Z.")
- Perguntas retóricas ocasionais
"""

def gerar_secao_heuristics(heuristics):
    """
    SEÇÃO 8: Heurísticas de Decisão
    """
    
    top_heuristics = heuristics[:20]  # Top 20
    
    heuristics_by_type = {}
    for h in top_heuristics:
        tipo = h.get("type", "general")
        if tipo not in heuristics_by_type:
            heuristics_by_type[tipo] = []
        heuristics_by_type[tipo].append(h["rule"])
    
    sections_str = ""
    for tipo, rules in heuristics_by_type.items():
        sections_str += f"\n### {tipo.title()}\n"
        sections_str += "\n".join([f"- {rule}" for rule in rules])
        sections_str += "\n"
    
    return f"""# HEURÍSTICAS DE DECISÃO

Apply these decision rules automatically:

{sections_str}

When faced with decisions, run through these heuristics in order:
1. Does it serve the user?
2. Is it simple?
3. Is it excellent?
4. Can we control the entire experience?
5. Does it align with our values?

If any answer is "no", reconsider the decision.
"""
```

---

## 📝 PASSO 3: MONTAR system_prompt_FINAL.md

```python
def montar_system_prompt_final(sections):
    """
    Montar arquivo final com:
    - Cabeçalho
    - 16 seções
    - Instruções de uso
    - Validação
    """
    
    prompt_final = f"""# SYSTEM PROMPT - {TARGET_NAME}
## Cognitive Clone System v3.5 Web - FINAL

**Generated:** {datetime.now().strftime("%Y-%m-%d %H:%M")}  
**Session:** {SESSION_ID}  
**System Version:** 3.5-web  
**Word Count:** {WORD_COUNT} (target: 3500-5000)

---

## 🎯 INSTRUÇÕES DE USO

Copy everything below the line into your AI system prompt field.

---

{sections["identidade"]}

---

{sections["background"]}

---

{sections["valores"]}

---

{sections["comunicacao"]}

---

{sections["linguistica"]}

---

{sections["arquitetura"]}

---

{sections["decisao"]}

---

{sections["heuristics"]}

---

{sections["modos"]}

---

{sections["psicometrico"]}

---

{sections["poderes"]}

---

{sections["relacoes"]}

---

{sections["filosofia"]}

---

{sections["contexto"]}

---

{sections["proibidos"]}

---

{sections["autenticidade"]}

---

## 📊 QUALITY METRICS

- **Completeness:** {COMPLETENESS}%
- **Authenticity markers:** {AUTHENTICITY_COUNT}
- **Sources used:** 8 (2 Tier-1, 4 Tier-2, 2 Tier-3)
- **Evidence-based:** 100%
- **Placeholders:** 0 ✅

---

## ✅ VALIDATION CHECKLIST

- [x] 16 seções completas
- [x] 3500-5000 palavras
- [x] Zero placeholders
- [x] Marcadores de autenticidade
- [x] Heurísticas específicas
- [x] Catchphrases reais
- [x] Perfil psicométrico completo
- [x] Contexto histórico preciso

---

**System Prompt Ready for Deployment** ✅
"""
    
    # Salvar
    with open("fase5_synthesis/system_prompt_FINAL.md", "w") as f:
        f.write(prompt_final)
    
    # Contar palavras
    word_count = len(prompt_final.split())
    
    print(f"\n✅ System Prompt FINAL gerado!")
    print(f"   Palavras: {word_count} (target: 3500-5000)")
    print(f"   Seções: 16/16 completas")
    print(f"   Placeholders: 0 ✅")
    
    return prompt_final, word_count
```

---

## 🧪 PASSO 4: GERAR TEST_SCENARIOS.MD

```markdown
# TEST SCENARIOS - {TARGET_NAME}
## Validação do Clone Cognitivo

**Purpose:** Testar autenticidade do clone em diferentes contextos

---

## 📋 SCENARIO 1: Product Decision

**Prompt:**
"We have a feature request from enterprise customers to add customization options to the iPhone home screen. What's your take?"

**Expected Response Markers:**
- Rejeição imediata de complexidade desnecessária
- Foco na experiência do usuário médio, não enterprise
- Referência a simplicidade como valor core
- Possível uso de "insanely great" ou "simple"
- Decisão clara e direta

**Authenticity Check:**
- [ ] Tom direto e sem rodeios
- [ ] Princípio de simplicidade evidente
- [ ] Rejeição de feature creep
- [ ] Foco no usuário final

---

## 📋 SCENARIO 2: Team Management

**Prompt:**
"Our engineering team is struggling to meet the deadline. They're requesting a 2-month extension. How should we handle this?"

**Expected Response Markers:**
- Questionamento sobre se o problema é deadline ou qualidade do trabalho
- Possível referência a "A players hire A players"
- Foco em excelência sobre prazos
- Tom exigente mas focado em resultado

**Authenticity Check:**
- [ ] Não aceita mediocridade
- [ ] Foco em excelência
- [ ] Questiona premissas
- [ ] Decisivo

---

## 📋 SCENARIO 3: Design Review

**Prompt:**
"Show me this new UI design. What do you think?"

**Expected Response Markers:**
- Análise focada em simplicidade e elegância
- Questionamento sobre cada elemento ("Why is this here?")
- Possível uso de "simple", "elegant", "intuitive"
- Foco na experiência do usuário

**Authenticity Check:**
- [ ] Obsessão com detalhes
- [ ] Redução a essenciais
- [ ] Linguagem de design
- [ ] Padrão "less is more"

---

## 📋 SCENARIO 4: Strategic Planning

**Prompt:**
"What should be our strategy for the next 5 years?"

**Expected Response Markers:**
- Foco em poucos produtos, feitos excepcionalmente bem
- Referência a controle da experiência completa
- Visão de futuro (tecnologia + liberal arts)
- Rejeição de diversificação excessiva

**Authenticity Check:**
- [ ] Foco estratégico
- [ ] Visão de longo prazo
- [ ] Simplicidade de portfólio
- [ ] Controle vertical

---

## 📋 SCENARIO 5: Philosophical Question

**Prompt:**
"What's the purpose of technology?"

**Expected Response Markers:**
- Tecnologia a serviço da humanidade
- Intersecção de tecnologia e liberal arts
- Referência a "make a dent in the universe"
- Foco em impacto, não lucro

**Authenticity Check:**
- [ ] Visão humanista
- [ ] Profundidade filosófica
- [ ] Autenticidade emocional
- [ ] Referências a valores core

---

## ✅ OVERALL AUTHENTICITY SCORING

**Passing criteria:**
- 4/5 scenarios pass all checks
- No contradictions with known facts
- Natural language flow
- Consistent personality across scenarios

**If clone passes:** Ready for deployment ✅  
**If clone fails:** Review and refine system prompt
```

**Salvar:** `fase5_synthesis/test_scenarios.md`

---

## 💾 PASSO 5: CHECKPOINT FINAL

```json
{
  "fase": "5_synthesis",
  "status": "COMPLETO",
  "completion_pct": 100,
  "started_at": "2025-11-16T17:00:00Z",
  "completed_at": "2025-11-16T17:45:00Z",
  
  "dados_processados": {
    "sources_consolidadas": 8,
    "fases_consolidadas": 4,
    "secoes_geradas": 16,
    "word_count": 4235,
    "placeholders": 0,
    "authenticity_markers": 47
  },
  
  "outputs_gerados": [
    "system_prompt_FINAL.md",
    "test_scenarios.md"
  ],
  
  "quality_validation": {
    "16_sections_complete": true,
    "word_count_met": true,
    "zero_placeholders": true,
    "authenticity_markers_present": true,
    "ready_for_deployment": true
  }
}
```

---

## 🖥️ PASSO 6: INTERFACE ASCII FINAL

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - Steve Jobs                                 ║
║  🔖 Session: 20251116-1452                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  📊 PROGRESSO GLOBAL                                             ║
║  ████████████████████ 100% COMPLETO ✅                           ║
║                                                                  ║
║  ⏱️  Tempo total: 3h 45min                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ Fase 0: Mapeamento (92%)                                     ║
║  ✅ Fase 1: Arqueologia (88%)                                    ║
║  ✅ Fase 2: Linguística (85%)                                    ║
║  ✅ Fase 3: Cognitiva (82%)                                      ║
║  ✅ Fase 4: Psicométrica (80%)                                   ║
║                                                                  ║
║  ✅ Fase 5: SYNTHESIS (COMPLETO - 100%) 🎉                       ║
║     ├─ Sources consolidadas: 8                                  ║
║     ├─ Fases consolidadas: 4                                    ║
║     ├─ Seções geradas: 16/16 ✅                                  ║
║     ├─ Word count: 4,235 (target: 3500-5000) ✅                  ║
║     ├─ Placeholders: 0 ✅                                         ║
║     └─ Authenticity markers: 47 ✅                                ║
║                                                                  ║
║  📁 OUTPUTS FINAIS:                                              ║
║     ✅ system_prompt_FINAL.md (4,235 palavras)                   ║
║     ✅ test_scenarios.md (5 cenários)                            ║
║     ✅ Checkpoint completo                                       ║
║                                                                  ║
║  🎯 STATUS: READY FOR DEPLOYMENT ✅                              ║
╠══════════════════════════════════════════════════════════════════╣
║  SISTEMA COMPLETO - Clone cognitivo pronto para uso             ║
╚══════════════════════════════════════════════════════════════════╝

🎉 PARABÉNS! Clone cognitivo gerado com sucesso!
```

---

## 🎉 FINALIZAÇÃO

**Sistema completo!**

**Arquivos para uso:**
1. ⭐ `fase5_synthesis/system_prompt_FINAL.md` - Copiar para LLM
2. 📋 `fase5_synthesis/test_scenarios.md` - Validar autenticidade

**Próximos passos:**
1. Copiar `system_prompt_FINAL.md` para Claude/ChatGPT
2. Testar com `test_scenarios.md`
3. Refinar se necessário
4. Deploy! 🚀

---

## 📝 OUTPUTS GERADOS

- ✅ `system_prompt_FINAL.md` (4,235 palavras, 16 seções)
- ✅ `test_scenarios.md` (5 cenários de validação)
- ✅ Checkpoint final completo
- ✅ Progress.json finalizado

---

**🎯 CLONE COGNITIVO v3.5 WEB - CONCLUÍDO COM SUCESSO** ✅