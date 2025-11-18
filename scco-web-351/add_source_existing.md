# PROMPT: ADD SOURCE TO CLONE v2
## Cognitive Clone System v3.5 Web - Integração de Fontes

> **OBJETIVO:** Integrar knowledge.md (otimizado) ao system prompt do clone. Este é o PASSO 3 de 3 para adicionar livros ao sistema.

---

## 🎯 VISÃO GERAL

**Pipeline de 3 etapas:**
```
1. BOOK_PROCESSOR         → chunks-raw.md (18k linhas)
2. DISTILL_SOURCE         → knowledge.md (2k linhas - otimizado)
3. ADD_SOURCE (este)      → integra ao system prompt ⭐
```

**Este prompt:**
- ✅ Lê knowledge.md (já destilado e otimizado)
- ✅ Adiciona conhecimento ao system prompt do CLONE
- ✅ Cria seção "Fontes de Conhecimento Estendido"
- ✅ Clone agora conhece o livro
- ✅ Funciona em 2 situações: clone existente OU clone futuro

---

## 📋 PRÉ-REQUISITOS

**Antes de executar:**

1. ✅ **ETAPA 1 completa** (BOOK_PROCESSOR)
   - chunks-raw.md existe

2. ✅ **ETAPA 2 completa** (DISTILL_SOURCE)
   - knowledge.md existe (otimizado)
   - Caminho: `sources/[type]/[name]/[name]-knowledge.md`

3. ✅ **Decidir situação:**
   - Clone JÁ existe? (adicionar agora)
   - Clone NÃO existe? (registrar para futuro)

---

## 🔍 PASSO 1: DETECTAR SITUAÇÃO

---

```python
import os
import json
import glob

print("""
╔═══════════════════════════════════════════════════════════╗
║  🔗 ADD SOURCE TO CLONE v2 - ETAPA 3/3                    ║
╠═══════════════════════════════════════════════════════════╣
║  Integrar knowledge.md (otimizado) ao system prompt      ║
╚═══════════════════════════════════════════════════════════╝

Detectando situação...
""")

# Verificar se existem clones
clone_dirs = glob.glob("clone-web/*")
has_clones = len(clone_dirs) > 0

if has_clones:
    print(f"✅ Detectados {len(clone_dirs)} clone(s) existente(s)\n")
    print("Escolha a operação:")
    print("  [1] Adicionar fonte a clone EXISTENTE")
    print("  [2] Registrar fonte para clone FUTURO")
    print()
    operacao = input("Digite 1 ou 2: ")
else:
    print("⚠️  Nenhum clone existente detectado\n")
    print("Operação disponível:")
    print("  [2] Registrar fonte para clone FUTURO")
    print()
    operacao = "2"

SITUACAO = "EXISTENTE" if operacao == "1" else "FUTURO"

print(f"\n📋 Situação: {'Clone EXISTENTE' if SITUACAO == 'EXISTENTE' else 'Clone FUTURO'}")
print("="*60)
```

---

## 🔀 FLUXO A: CLONE EXISTENTE

```python
def adicionar_fonte_a_clone_existente():
    """
    Adicionar knowledge.md ao clone já gerado
    """
    
    print("\n" + "="*60)
    print("🔗 ADICIONANDO FONTE A CLONE EXISTENTE")
    print("="*60)
    
    # 1. Listar clones
    print("\nClones disponíveis:\n")
    
    clone_dirs = glob.glob("clone-web/*")
    for idx, clone_dir in enumerate(clone_dirs, 1):
        progress_file = f"{clone_dir}/.config/progress.json"
        if os.path.exists(progress_file):
            with open(progress_file, 'r') as f:
                progress = json.load(f)
            
            target_name = progress.get("target_name", "Unknown")
            session_id = progress.get("session_id", "Unknown")
            
            print(f"   [{idx}] {target_name} (Session: {session_id})")
            print(f"       └─ {clone_dir}")
            print()
    
    print("   Digite o número do clone:")
    clone_choice = input("   → ")
    
    if clone_choice.isdigit():
        clone_path = clone_dirs[int(clone_choice) - 1]
    else:
        clone_path = clone_choice
    
    print(f"\n✅ Clone selecionado: {clone_path}")
    
    # 2. Listar fontes KNOWLEDGE (otimizadas)
    print("\nFontes otimizadas disponíveis:\n")
    
    # Buscar knowledge.md (FINAL, otimizado)
    knowledge_files = glob.glob("**/sources/**/*-knowledge.md", recursive=True)
    
    if len(knowledge_files) == 0:
        print("❌ ERRO: Nenhuma fonte otimizada encontrada")
        print("   Execute DISTILL_SOURCE primeiro")
        exit(1)
    
    for idx, knowledge_file in enumerate(knowledge_files, 1):
        # Ler metadados
        with open(knowledge_file, 'r') as f:
            content = f.read()
        
        yaml_match = re.search(r'source_name: (.+)', content)
        ready_match = re.search(r'ready_for_integration: (true|True)', content)
        
        if yaml_match and ready_match:
            source_name = yaml_match.group(1)
            file_size = os.path.getsize(knowledge_file)
            line_count = len(content.split('\n'))
            
            print(f"   [{idx}] {source_name}")
            print(f"       └─ {knowledge_file}")
            print(f"       └─ {line_count:,} linhas ({file_size:,} bytes)")
            print()
    
    print("   Digite o número da fonte:")
    source_choice = input("   → ")
    
    if source_choice.isdigit():
        knowledge_path = knowledge_files[int(source_choice) - 1]
    else:
        knowledge_path = source_choice
    
    print(f"\n✅ Fonte selecionada: {knowledge_path}")
    
    # 3. Ler knowledge.md
    with open(knowledge_path, 'r') as f:
        knowledge_content = f.read()
    
    # Extrair metadados
    yaml_match = re.match(r'^---\n(.*?)\n---', knowledge_content, re.DOTALL)
    if yaml_match:
        import yaml
        metadata = yaml.safe_load(yaml_match.group(1))
    
    source_name = metadata.get('source_name', 'Unknown')
    
    print(f"\n📚 Fonte: {source_name}")
    print(f"   Status: {metadata.get('processing_status', 'Unknown')}")
    
    # 4. Adicionar ao system prompt
    adicionar_ao_system_prompt(clone_path, knowledge_path, metadata, knowledge_content)

def adicionar_ao_system_prompt(clone_path, knowledge_path, metadata, knowledge_content):
    """
    Adicionar referência ao livro no system prompt do clone
    """
    
    print("\n" + "="*60)
    print("📝 ATUALIZANDO SYSTEM PROMPT")
    print("="*60)
    
    system_prompt_path = f"{clone_path}/fase5_synthesis/system_prompt_FINAL.md"
    
    # Verificar que existe
    if not os.path.exists(system_prompt_path):
        print(f"❌ ERRO: System prompt não encontrado")
        print(f"   Esperado: {system_prompt_path}")
        print("   Clone precisa estar completo (Fase 5)")
        exit(1)
    
    # Ler system prompt
    with open(system_prompt_path, 'r') as f:
        system_prompt = f.read()
    
    source_name = metadata.get('source_name', 'Unknown')
    source_type = metadata.get('source_type', 'book')
    author = metadata.get('author', 'Unknown')
    year = metadata.get('year', 'Unknown')
    
    # Extrair estatísticas do knowledge
    line_count = len(knowledge_content.split('\n'))
    word_count_estimate = len(knowledge_content.split()) 
    
    print(f"\n📚 Adicionando: {source_name}")
    print(f"   Tipo: {source_type}")
    print(f"   Knowledge: {line_count:,} linhas (~{word_count_estimate:,} palavras)")
    
    # Verificar se seção "FONTES DE CONHECIMENTO ESTENDIDO" existe
    if "FONTES DE CONHECIMENTO ESTENDIDO" not in system_prompt:
        print("\n1️⃣  Criando seção 'Fontes de Conhecimento Estendido'...")
        
        # Criar seção nova ANTES de "Marcadores de Autenticidade"
        nova_secao = f"""

---

# FONTES DE CONHECIMENTO ESTENDIDO

You have access to detailed knowledge sources that can be consulted when necessary:

## 📚 {source_name}

**Type:** {source_type.title()}  
**Author:** {author}  
**Year:** {year}  
**Path:** `{knowledge_path}`  
**Size:** ~{word_count_estimate:,} words (optimized from original source)

**When to consult:**
- For deep biographical/technical details
- For specific historical context
- For exact quotes and references
- For information requiring high precision

**How to use:**
When the user asks something you believe is detailed in this source, you can:
1. Respond with your consolidated knowledge (usually sufficient)
2. If specific details needed, mention: "For more detailed information about [topic], I can reference the complete source."
3. If user requests, search the knowledge base

**Coverage:**
This source has been distilled through 4 phases of cognitive processing:
- Phase 1: Timeline events, critical decisions, quotes
- Phase 2: Linguistic patterns, catchphrases
- Phase 3: Decision heuristics, values, cognitive patterns
- Phase 4: Psychometric evidence, personality traits

Status: Ready for consultation ✅

---
"""
        
        # Inserir ANTES de "Marcadores de Autenticidade"
        marcadores_pos = system_prompt.find("# MARCADORES DE AUTENTICIDADE")
        if marcadores_pos > 0:
            system_prompt = system_prompt[:marcadores_pos] + nova_secao + system_prompt[marcadores_pos:]
        else:
            # Se não encontrar, adicionar no final
            system_prompt += nova_secao
        
        print("   ✅ Seção criada")
    
    else:
        print("\n2️⃣  Seção 'Fontes de Conhecimento Estendido' já existe")
        print("   Adicionando nova fonte à seção...")
        
        # Adicionar à seção existente
        nova_fonte_entry = f"""

## 📚 {source_name}

**Type:** {source_type.title()}  
**Author:** {author}  
**Year:** {year}  
**Path:** `{knowledge_path}`  
**Size:** ~{word_count_estimate:,} words

Status: Available for consultation ✅
"""
        
        # Encontrar fim da seção e inserir
        # Buscar próxima seção após "FONTES DE CONHECIMENTO ESTENDIDO"
        pattern = r'(# FONTES DE CONHECIMENTO ESTENDIDO.*?)(# [A-Z])'
        
        def add_source_to_section(match):
            return match.group(1) + nova_fonte_entry + "\n---\n\n" + match.group(2)
        
        system_prompt = re.sub(pattern, add_source_to_section, system_prompt, flags=re.DOTALL)
        
        print("   ✅ Fonte adicionada à seção")
    
    # Adicionar nota de atualização
    print("\n3️⃣  Adicionando nota de atualização...")
    
    atualizacao_nota = f"""

---

**⚠️ ATUALIZAÇÃO:** System prompt expandido em {datetime.now().strftime("%Y-%m-%d %H:%M")}  
**Nova fonte adicionada:** {source_name} ({source_type})  
**Knowledge otimizado:** {line_count:,} linhas (~{word_count_estimate:,} palavras)  
**Redução:** ~89% do original (destilação automática)
"""
    
    # Adicionar antes de "System Prompt Ready for Deployment"
    ready_pos = system_prompt.find("**System Prompt Ready for Deployment**")
    if ready_pos > 0:
        system_prompt = system_prompt[:ready_pos] + atualizacao_nota + "\n\n" + system_prompt[ready_pos:]
    
    print("   ✅ Nota adicionada")
    
    # Salvar system prompt atualizado
    print("\n4️⃣  Salvando system prompt atualizado...")
    
    with open(system_prompt_path, 'w') as f:
        f.write(system_prompt)
    
    print(f"   ✅ Salvo: {system_prompt_path}")
    
    # Commit
    print("\n5️⃣  Fazendo commit...")
    
    try:
        import subprocess
        subprocess.run(['git', 'add', system_prompt_path], check=True)
        subprocess.run(['git', 'commit', '-m', f'feat: add source {source_name} to system prompt'], check=True)
        subprocess.run(['git', 'push'], check=True)
        print("   ✅ Commit realizado")
    except:
        print("   ⚠️  Commit manual necessário")
    
    # Interface final
    exibir_interface_clone_atualizado(clone_path, source_name, source_type, knowledge_path)

def exibir_interface_clone_atualizado(clone_path, source_name, source_type, knowledge_path):
    """Interface de sucesso"""
    
    print(f"""
╔═══════════════════════════════════════════════════════════════════╗
║  ✅ FONTE ADICIONADA AO CLONE COM SUCESSO - ETAPA 3/3            ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  🎯 Clone: {os.path.basename(clone_path):<55} ║
║  📚 Fonte: {source_name:<54} ║
║  📝 Tipo: {source_type:<56} ║
║                                                                   ║
║  ✅ INTEGRAÇÃO COMPLETA:                                          ║
║  ├─ System prompt atualizado                                     ║
║  ├─ Seção "Fontes de Conhecimento Estendido" criada/atualizada  ║
║  ├─ Clone agora CONHECE o livro                                  ║
║  └─ Pode consultar knowledge quando necessário                   ║
║                                                                   ║
║  📁 Knowledge path:                                               ║
║  {knowledge_path:<67} ║
║                                                                   ║
║  🎯 PRÓXIMOS PASSOS:                                              ║
║  1. Copiar system_prompt_FINAL.md atualizado para LLM           ║
║  2. Testar conhecimento da nova fonte                           ║
║  3. Verificar que clone pode referenciar o livro                ║
║                                                                   ║
║  💡 EXEMPLO DE USO:                                               ║
║  User: "O que você escreveu sobre [tópico]?"                     ║
║  Clone: "No meu livro '{source_name:<32}...' ║
║         [usa conhecimento consolidado]                          ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝

✅ PIPELINE COMPLETO - Fonte integrada ao clone!
""")

# Executar FLUXO A
if SITUACAO == "EXISTENTE":
    adicionar_fonte_a_clone_existente()
```

### PASSO B1: Identificar Fonte e Target

```python
def registrar_fonte_para_clone_futuro():
    """
    Registrar fonte para uso automático quando clone for criado
    """
    print("\n" + "="*60)
    print("📝 REGISTRANDO FONTE PARA CLONE FUTURO")
    print("="*60)
    
    # 1. Listar fontes processadas disponíveis
    print("\nFontes processadas disponíveis:\n")
    
    source_files = glob.glob("sources/**/*-raw.md", recursive=True) + \
                   glob.glob("sources/**/chunks-raw.md", recursive=True)
    
    for idx, source_file in enumerate(source_files, 1):
        with open(source_file, 'r') as f:
            content = f.read()
        
        # Extrair source_name do YAML
        import re
        yaml_match = re.search(r'source_name: (.+)', content)
        if yaml_match:
            source_name = yaml_match.group(1)
            print(f"   [{idx}] {source_name}")
            print(f"       └─ {source_file}")
            print()
    
    print("   Digite o número da fonte OU caminho completo:")
    source_choice = input("   → ")
    
    # Se número, converter para caminho
    if source_choice.isdigit():
        source_path = source_files[int(source_choice) - 1]
    else:
        source_path = source_choice
    
    print(f"\n✅ Fonte selecionada: {source_path}")
    
    # 2. Perguntar target futuro
    print("\n2️⃣  TARGET FUTURO (pessoa a ser clonada):")
    print("   Exemplo: Steve Jobs, Elon Musk, etc")
    print()
    target_name = input("   Digite o nome: ")
    
    print(f"\n✅ Target: {target_name}")
    
    # 3. Ler metadados da fonte
    with open(source_path, 'r') as f:
        content = f.read()
    
    yaml_match = re.match(r'^---\n(.*?)\n---', content, re.DOTALL)
    if yaml_match:
        import yaml
        metadata = yaml.safe_load(yaml_match.group(1))
    
    # 4. Criar/atualizar sources-pool.json
    pool_path = "sources/sources-pool.json"
    
    if os.path.exists(pool_path):
        with open(pool_path, 'r') as f:
            pool = json.load(f)
    else:
        pool = {
            "total_sources_available": 0,
            "sources_by_target": {},
            "last_update": None
        }
    
    # Normalizar target name
    target_normalized = target_name.lower().replace(' ', '-')
    
    # Adicionar fonte ao pool
    if target_normalized not in pool["sources_by_target"]:
        pool["sources_by_target"][target_normalized] = {
            "target_name": target_name,
            "target_normalized": target_normalized,
            "sources": []
        }
    
    # Verificar se fonte já está registrada
    source_already_registered = any(
        s["source_path"] == source_path 
        for s in pool["sources_by_target"][target_normalized]["sources"]
    )
    
    if source_already_registered:
        print(f"\n⚠️  Fonte já registrada para {target_name}")
        return
    
    # Adicionar fonte
    pool["sources_by_target"][target_normalized]["sources"].append({
        "source_id": metadata.get("source_id", "Unknown"),
        "source_name": metadata.get("source_name", "Unknown"),
        "source_type": metadata.get("source_type", "Unknown"),
        "source_path": source_path,
        "author": metadata.get("author", "Unknown"),
        "year": metadata.get("year", "Unknown"),
        "word_count": metadata.get("word_count", 0),
        "reliability": metadata.get("reliability", 70),
        "registered_at": datetime.now().isoformat() + "Z",
        "status": "ready_for_processing"
    })
    
    pool["total_sources_available"] = sum(
        len(target_data["sources"]) 
        for target_data in pool["sources_by_target"].values()
    )
    pool["last_update"] = datetime.now().isoformat() + "Z"
    
    # Salvar pool
    with open(pool_path, 'w') as f:
        json.dump(pool, f, indent=2)
    
    print("\n" + "="*60)
    print("✅ FONTE REGISTRADA COM SUCESSO")
    print("="*60)
    print(f"\n📚 Fonte: {metadata['source_name']}")
    print(f"🎯 Target: {target_name}")
    print(f"📁 Pool: {pool_path}")
    print(f"\n💡 PRÓXIMOS PASSOS:")
    print(f"   1. Quando executar PROMPT_0_INICIALIZACAO_35.md")
    print(f"   2. Sistema detectará automaticamente esta fonte")
    print(f"   3. Perguntará se quer incluir no clone")
    print(f"   4. Se sim, processará automaticamente nas Fases 1-5")
    
    # 5. Exibir interface
    exibir_interface_fonte_registrada(target_name, metadata, pool_path)

def exibir_interface_fonte_registrada(target_name, metadata, pool_path):
    """Interface de confirmação"""
    print(f"""
╔═══════════════════════════════════════════════════════════════════╗
║  ✅ FONTE REGISTRADA PARA CLONE FUTURO                            ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  🎯 Target: {target_name:<54} ║
║  📚 Fonte: {metadata['source_name'][:53]:<54} ║
║  📝 Tipo: {metadata['source_type']:<55} ║
║  ✍️  Autor: {metadata['author'][:52]:<54} ║
║  📅 Ano: {str(metadata['year']):<56} ║
║  📊 Palavras: {metadata['word_count']:,} {' ' * (46 - len(str(metadata['word_count'])))} ║
║                                                                   ║
║  📁 Registrado em: {pool_path:<47} ║
║                                                                   ║
║  🔄 QUANDO CRIAR O CLONE:                                         ║
║  1. Execute: PROMPT_0_INICIALIZACAO_35.md                        ║
║  2. Digite target: {target_name:<47} ║
║  3. Sistema detectará esta fonte automaticamente                 ║
║  4. Perguntará: "Incluir fonte pré-processada?"                  ║
║  5. Se [S]im: fonte será incluída automaticamente                ║
║                                                                   ║
║  💡 A fonte estará disponível desde a Fase 0                     ║
║     e será processada normalmente em todas as fases              ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
""")

# Executar FLUXO B
if SITUACAO == "FUTURO":
    registrar_fonte_para_clone_futuro()
    exit(0)  # Termina aqui
```

---

## 🔄 FLUXO A: CLONE EXISTENTE (adicionar fonte)

### PASSO A1: Identificar Clone e Fonte
print("""
╔═══════════════════════════════════════════════════════════╗
║  📚 ADICIONAR SOURCE A CLONE EXISTENTE                    ║
╠═══════════════════════════════════════════════════════════╣
║  Este módulo adiciona uma nova fonte a um clone já       ║
║  gerado, reprocessando apenas a nova fonte.              ║
╚═══════════════════════════════════════════════════════════╝

1️⃣  CLONE EXISTENTE:
   
   Listar clones disponíveis:
""")

# Listar clones existentes
clone_dirs = glob.glob("clone-web/*")
for idx, clone_dir in enumerate(clone_dirs, 1):
    # Ler progress.json
    progress_file = f"{clone_dir}/.config/progress.json"
    if os.path.exists(progress_file):
        with open(progress_file, 'r') as f:
            progress = json.load(f)
        
        target_name = progress.get("target_name", "Unknown")
        session_id = progress.get("session_id", "Unknown")
        fase_atual = progress.get("fase_atual", "Unknown")
        
        print(f"   [{idx}] {target_name} (Session: {session_id})")
        print(f"       └─ Fase atual: {fase_atual}")
        print(f"       └─ Branch: {clone_dir}")
        print()

print("   Digite o número do clone OU caminho completo:")
clone_choice = input("   → ")

# Se número, converter para caminho
if clone_choice.isdigit():
    clone_path = clone_dirs[int(clone_choice) - 1]
else:
    clone_path = clone_choice

print(f"\n✅ Clone selecionado: {clone_path}")

# Validar que clone existe e está completo
if not os.path.exists(f"{clone_path}/fase5_synthesis/system_prompt_FINAL.md"):
    print("❌ ERRO: Clone não está completo (system_prompt_FINAL.md não encontrado)")
    print("   Este prompt só funciona com clones já finalizados.")
    exit(1)

print("""
2️⃣  NOVA FONTE:
   
   Listar fontes processadas disponíveis:
""")

# Listar fontes disponíveis (chunks-raw.md)
source_files = glob.glob("sources/**/*-raw.md", recursive=True) + \
               glob.glob("sources/**/chunks-raw.md", recursive=True)

for idx, source_file in enumerate(source_files, 1):
    # Ler metadados
    with open(source_file, 'r') as f:
        content = f.read()
    
    # Extrair source_name do YAML
    import re
    yaml_match = re.search(r'source_name: (.+)', content)
    if yaml_match:
        source_name = yaml_match.group(1)
        print(f"   [{idx}] {source_name}")
        print(f"       └─ {source_file}")
        print()

print("   Digite o número da fonte OU caminho completo:")
source_choice = input("   → ")

# Se número, converter para caminho
if source_choice.isdigit():
    source_path = source_files[int(source_choice) - 1]
else:
    source_path = source_choice

print(f"\n✅ Fonte selecionada: {source_path}")

# Validar que fonte existe
if not os.path.exists(source_path):
    print("❌ ERRO: Fonte não encontrada")
    exit(1)
```

---

## 🔄 PASSO 2: PROCESSAR NOVA FONTE (FASES 1-4)

```python
def processar_nova_fonte_fase1(source_path, clone_path):
    """
    Processar nova fonte na Fase 1 (Arqueologia)
    Gera: [source-name]-knowledge-v1.md
    """
    print("\n" + "="*60)
    print("📖 FASE 1: ARQUEOLOGIA - Processando nova fonte")
    print("="*60)
    
    # Ler source -raw.md
    with open(source_path, 'r') as f:
        raw_content = f.read()
    
    # Extrair metadados
    yaml_match = re.match(r'^---\n(.*?)\n---', raw_content, re.DOTALL)
    if yaml_match:
        metadata = yaml.safe_load(yaml_match.group(1))
    
    source_name = metadata['source_name']
    
    print(f"\n📚 Fonte: {source_name}")
    print(f"   Tipo: {metadata['source_type']}")
    print(f"   Palavras: {metadata['word_count']:,}")
    
    # Usar lógica do PROMPT_2_ARQUEOLOGIA_35.md
    # Extrair: timeline, decisões, quotes, patterns
    
    timeline_events = extrair_timeline(raw_content, metadata)
    decisoes_criticas = extrair_decisoes(raw_content, metadata)
    quotes = extrair_quotes(raw_content, metadata)
    patterns = extrair_patterns_macro(raw_content, metadata)
    
    print(f"\n✅ Extração completa:")
    print(f"   Timeline events: {len(timeline_events)}")
    print(f"   Decisões críticas: {len(decisoes_criticas)}")
    print(f"   Quotes: {len(quotes)}")
    print(f"   Patterns: {len(patterns)}")
    
    # Criar -knowledge-v1.md
    source_dir = os.path.dirname(source_path)
    v1_path = f"{source_dir}/{source_name}-knowledge-v1.md"
    
    criar_knowledge_v1(v1_path, metadata, timeline_events, decisoes_criticas, quotes, patterns)
    
    print(f"\n✅ Criado: {v1_path}")
    
    return {
        "v1_path": v1_path,
        "metadata": metadata,
        "timeline_events": timeline_events,
        "decisoes_criticas": decisoes_criticas,
        "quotes": quotes,
        "patterns": patterns
    }

def processar_nova_fonte_fase2(v1_data, clone_path):
    """
    Processar nova fonte na Fase 2 (Linguística)
    Gera: [source-name]-knowledge-v2.md
    """
    print("\n" + "="*60)
    print("🗣️  FASE 2: LINGUÍSTICA - Processando nova fonte")
    print("="*60)
    
    # Ler v1
    with open(v1_data['v1_path'], 'r') as f:
        v1_content = f.read()
    
    # Usar lógica do PROMPT_3_LINGUISTICA_35.md
    # Focar em quotes (já extraídas)
    
    quotes_section = extrair_secao(v1_content, "DIRECT QUOTES")
    linguistic_data = analisar_linguistica(quotes_section, v1_data['metadata'])
    
    print(f"\n✅ Análise linguística:")
    print(f"   Catchphrases: {len(linguistic_data['catchphrases'])}")
    print(f"   Signature words: {len(linguistic_data['signature_vocabulary'])}")
    
    # Criar -knowledge-v2.md
    source_dir = os.path.dirname(v1_data['v1_path'])
    source_name = v1_data['metadata']['source_name']
    v2_path = f"{source_dir}/{source_name}-knowledge-v2.md"
    
    criar_knowledge_v2(v2_path, v1_content, v1_data['metadata'], linguistic_data)
    
    print(f"\n✅ Criado: {v2_path}")
    
    return {
        "v2_path": v2_path,
        "linguistic_data": linguistic_data
    }

def processar_nova_fonte_fase3(v2_data, clone_path):
    """
    Processar nova fonte na Fase 3 (Cognitiva)
    Gera: [source-name]-knowledge-v3.md
    """
    print("\n" + "="*60)
    print("🧠 FASE 3: COGNITIVA - Processando nova fonte")
    print("="*60)
    
    # Ler v2
    with open(v2_data['v2_path'], 'r') as f:
        v2_content = f.read()
    
    # Usar lógica do PROMPT_4_COGNITIVA_35.md
    decisoes_section = extrair_secao(v2_content, "CRITICAL DECISIONS")
    patterns_section = extrair_secao(v2_content, "BEHAVIORAL PATTERNS")
    quotes_section = extrair_secao(v2_content, "DIRECT QUOTES")
    
    cognitive_data = analisar_cognicao(decisoes_section, patterns_section, quotes_section, metadata)
    
    print(f"\n✅ Análise cognitiva:")
    print(f"   Heurísticas: {len(cognitive_data['decision_heuristics'])}")
    print(f"   Core values: {len(cognitive_data['values_manifestations']['core_values'])}")
    
    # Criar -knowledge-v3.md
    source_dir = os.path.dirname(v2_data['v2_path'])
    source_name = metadata['source_name']
    v3_path = f"{source_dir}/{source_name}-knowledge-v3.md"
    
    criar_knowledge_v3(v3_path, v2_content, metadata, cognitive_data)
    
    print(f"\n✅ Criado: {v3_path}")
    
    return {
        "v3_path": v3_path,
        "cognitive_data": cognitive_data
    }

def processar_nova_fonte_fase4(v3_data, clone_path):
    """
    Processar nova fonte na Fase 4 (Psicométrica)
    Gera: [source-name]-knowledge-v4.md e [source-name]-knowledge.md
    """
    print("\n" + "="*60)
    print("🧪 FASE 4: PSICOMÉTRICA - Processando nova fonte")
    print("="*60)
    
    # Ler v3
    with open(v3_data['v3_path'], 'r') as f:
        v3_content = f.read()
    
    # Usar lógica do PROMPT_5_PSICOMETRICA_35.md
    timeline = extrair_secao(v3_content, "TIMELINE")
    decisoes = extrair_secao(v3_content, "CRITICAL DECISIONS")
    patterns = extrair_secao(v3_content, "BEHAVIORAL PATTERNS")
    linguistic = extrair_secao(v3_content, "LINGUISTIC PATTERNS")
    cognitive = extrair_secao(v3_content, "COGNITIVE ARCHITECTURE")
    
    psychometric_data = mapear_psicometrico(timeline, decisoes, patterns, linguistic, cognitive, metadata)
    
    print(f"\n✅ Perfil psicométrico:")
    print(f"   DISC: {psychometric_data['disc']['primary']}")
    print(f"   Enneagram: {psychometric_data['enneagram']['primary_type']}")
    
    # Criar -knowledge-v4.md e -knowledge.md FINAL
    source_dir = os.path.dirname(v3_data['v3_path'])
    source_name = metadata['source_name']
    v4_path = f"{source_dir}/{source_name}-knowledge-v4.md"
    final_path = f"{source_dir}/{source_name}-knowledge.md"
    
    criar_knowledge_v4(v4_path, v3_content, metadata, psychometric_data)
    criar_knowledge_final(final_path, v4_content, metadata, psychometric_data)
    
    print(f"\n✅ Criado: {v4_path}")
    print(f"✅ Criado: {final_path}")
    
    return {
        "v4_path": v4_path,
        "final_path": final_path,
        "psychometric_data": psychometric_data
    }

# Executar processamento completo
print("\n" + "="*60)
print("🚀 INICIANDO PROCESSAMENTO DA NOVA FONTE")
print("="*60)

fase1_data = processar_nova_fonte_fase1(source_path, clone_path)
fase2_data = processar_nova_fonte_fase2(fase1_data, clone_path)
fase3_data = processar_nova_fonte_fase3(fase2_data, clone_path)
fase4_data = processar_nova_fonte_fase4(fase3_data, clone_path)

print("\n✅ Processamento da fonte completo (Fases 1-4)")
```

---

## 📝 PASSO 3: ATUALIZAR SYSTEM PROMPT EXISTENTE

```python
def atualizar_system_prompt_incremental(clone_path, nova_fonte_data):
    """
    Atualizar system_prompt_FINAL.md INCREMENTALMENTE
    Adicionar conhecimento da nova fonte sem reescrever tudo
    """
    print("\n" + "="*60)
    print("📝 ATUALIZANDO SYSTEM PROMPT EXISTENTE")
    print("="*60)
    
    system_prompt_path = f"{clone_path}/fase5_synthesis/system_prompt_FINAL.md"
    
    # Ler system prompt existente
    with open(system_prompt_path, 'r') as f:
        system_prompt = f.read()
    
    # Extrair nome da fonte
    source_name = nova_fonte_data['metadata']['source_name']
    source_type = nova_fonte_data['metadata']['source_type']
    
    print(f"\n📚 Adicionando fonte: {source_name}")
    print(f"   Tipo: {source_type}")
    
    # 1. ADICIONAR à seção "Background e Formação"
    print("\n1️⃣  Atualizando: Background e Formação")
    
    background_section = extrair_secao(system_prompt, "BACKGROUND E FORMAÇÃO")
    
    # Adicionar eventos relevantes do timeline
    novos_eventos = f"""

## Informações Adicionais de: {source_name}

{resumir_timeline_events(nova_fonte_data['timeline_events'][:10])}
"""
    
    background_section += novos_eventos
    system_prompt = substituir_secao(system_prompt, "BACKGROUND E FORMAÇÃO", background_section)
    
    # 2. ADICIONAR à seção "Padrões Linguísticos"
    print("2️⃣  Atualizando: Padrões Linguísticos")
    
    linguistic_section = extrair_secao(system_prompt, "PADRÕES LINGUÍSTICOS")
    
    # Adicionar novas catchphrases
    novas_catchphrases = f"""

## Catchphrases Adicionais de: {source_name}

{formatar_catchphrases(nova_fonte_data['linguistic_data']['catchphrases'][:5])}
"""
    
    linguistic_section += novas_catchphrases
    system_prompt = substituir_secao(system_prompt, "PADRÕES LINGUÍSTICOS", linguistic_section)
    
    # 3. ADICIONAR à seção "Heurísticas de Decisão"
    print("3️⃣  Atualizando: Heurísticas de Decisão")
    
    heuristics_section = extrair_secao(system_prompt, "HEURÍSTICAS DE DECISÃO")
    
    # Adicionar novas heurísticas
    novas_heuristics = f"""

## Heurísticas Adicionais de: {source_name}

{formatar_heuristics(nova_fonte_data['cognitive_data']['decision_heuristics'][:5])}
"""
    
    heuristics_section += novas_heuristics
    system_prompt = substituir_secao(system_prompt, "HEURÍSTICAS DE DECISÃO", heuristics_section)
    
    # 4. ADICIONAR seção "FONTES DE CONHECIMENTO ESTENDIDO"
    print("4️⃣  Adicionando: Fontes de Conhecimento Estendido")
    
    # Verificar se seção já existe
    if "FONTES DE CONHECIMENTO ESTENDIDO" not in system_prompt:
        # Criar seção nova ANTES de "Marcadores de Autenticidade"
        nova_secao = f"""

---

# FONTES DE CONHECIMENTO ESTENDIDO

Você tem acesso a fontes detalhadas de conhecimento que podem ser consultadas quando necessário:

## 📚 {source_name}

**Tipo:** {source_type.title()}  
**Autor:** {nova_fonte_data['metadata']['author']}  
**Ano:** {nova_fonte_data['metadata']['year']}  
**Palavras:** {nova_fonte_data['metadata']['word_count']:,}  
**Reliability:** {nova_fonte_data['metadata']['reliability']}%  

**Caminho:** `{nova_fonte_data['final_path']}`

**Quando consultar:**
- Para detalhes biográficos profundos
- Para contexto histórico específico
- Para citações exatas e completas
- Para cronologia detalhada de eventos
- Para informações que requerem alta precisão

**Como consultar:**
Quando o usuário perguntar algo que você acredita estar detalhado nesta fonte, você pode:
1. Responder com seu conhecimento consolidado (geralmente suficiente)
2. Se precisar de detalhes específicos, mencionar: "Para informação mais detalhada sobre [tópico], posso consultar a fonte completa."
3. Se usuário pedir, buscar nos chunks da fonte

**Cobertura desta fonte:**
- Timeline completo: {len(nova_fonte_data['timeline_events'])} eventos
- Decisões críticas: {len(nova_fonte_data['decisoes_criticas'])}
- Quotes diretas: {len(nova_fonte_data['quotes'])}
- Patterns documentados: {len(nova_fonte_data['patterns'])}

---
"""
        
        # Inserir ANTES de "Marcadores de Autenticidade"
        marcadores_pos = system_prompt.find("# MARCADORES DE AUTENTICIDADE")
        if marcadores_pos > 0:
            system_prompt = system_prompt[:marcadores_pos] + nova_secao + system_prompt[marcadores_pos:]
        else:
            # Se não encontrar, adicionar no final
            system_prompt += nova_secao
    else:
        # Seção já existe, adicionar nova fonte
        fontes_section = extrair_secao(system_prompt, "FONTES DE CONHECIMENTO ESTENDIDO")
        
        nova_fonte_entry = f"""

## 📚 {source_name}

**Tipo:** {source_type.title()}  
**Autor:** {nova_fonte_data['metadata']['author']}  
**Ano:** {nova_fonte_data['metadata']['year']}  
**Caminho:** `{nova_fonte_data['final_path']}`  
**Reliability:** {nova_fonte_data['metadata']['reliability']}%

**Cobertura:** {len(nova_fonte_data['timeline_events'])} eventos, {len(nova_fonte_data['quotes'])} quotes
"""
        
        fontes_section += nova_fonte_entry
        system_prompt = substituir_secao(system_prompt, "FONTES DE CONHECIMENTO ESTENDIDO", fontes_section)
    
    # 5. ATUALIZAR metadados de contagem
    print("5️⃣  Atualizando: Metadados de contagem")
    
    # Incrementar contadores
    system_prompt = re.sub(
        r'Sources used: (\d+)',
        lambda m: f"Sources used: {int(m.group(1)) + 1}",
        system_prompt
    )
    
    # Adicionar nota de atualização
    atualizacao_nota = f"""

---

**⚠️ ATUALIZAÇÃO:** System prompt expandido em {datetime.now().strftime("%Y-%m-%d %H:%M")}  
**Nova fonte adicionada:** {source_name} ({source_type})  
**Total de palavras processadas:** +{nova_fonte_data['metadata']['word_count']:,}
"""
    
    # Adicionar antes de "System Prompt Ready for Deployment"
    ready_pos = system_prompt.find("**System Prompt Ready for Deployment**")
    if ready_pos > 0:
        system_prompt = system_prompt[:ready_pos] + atualizacao_nota + "\n\n" + system_prompt[ready_pos:]
    
    # Salvar system prompt atualizado
    with open(system_prompt_path, 'w') as f:
        f.write(system_prompt)
    
    print(f"\n✅ System prompt atualizado: {system_prompt_path}")
    
    return system_prompt_path

# Executar atualização
atualizar_system_prompt_incremental(clone_path, {
    "metadata": fase1_data['metadata'],
    "timeline_events": fase1_data['timeline_events'],
    "decisoes_criticas": fase1_data['decisoes_criticas'],
    "quotes": fase1_data['quotes'],
    "patterns": fase1_data['patterns'],
    "linguistic_data": fase2_data['linguistic_data'],
    "cognitive_data": fase3_data['cognitive_data'],
    "psychometric_data": fase4_data['psychometric_data'],
    "final_path": fase4_data['final_path']
})
```

---

## 📊 PASSO 4: ATUALIZAR ÍNDICES E CHECKPOINTS

```python
def atualizar_indices_e_checkpoints(clone_path, nova_fonte_data):
    """
    Atualizar sources-index.json e progress.json
    """
    print("\n" + "="*60)
    print("📊 ATUALIZANDO ÍNDICES E CHECKPOINTS")
    print("="*60)
    
    # 1. Atualizar sources-index.json
    index_path = f"{clone_path}/../sources-index.json"
    
    if os.path.exists(index_path):
        with open(index_path, 'r') as f:
            index = json.load(f)
    else:
        index = {"sources": [], "total_sources": 0}
    
    # Adicionar nova fonte
    index["sources"].append({
        "id": nova_fonte_data['metadata']['source_id'],
        "name": nova_fonte_data['metadata']['source_name'],
        "type": nova_fonte_data['metadata']['source_type'],
        "tier": 1,
        "reliability": nova_fonte_data['metadata']['reliability'],
        "files": {
            "raw": nova_fonte_data['metadata'].get('raw_path', ''),
            "knowledge": nova_fonte_data['final_path'],
            "current_version": 4
        },
        "usage": {
            "fase0": True,
            "fase1": True,
            "fase2": True,
            "fase3": True,
            "fase4": True,
            "fase5": True  # Já integrado ao system prompt
        },
        "contribution": {
            "timeline_events": len(nova_fonte_data['timeline_events']),
            "critical_decisions": len(nova_fonte_data['decisoes_criticas']),
            "quotes": len(nova_fonte_data['quotes'])
        },
        "status": "COMPLETED_AND_INTEGRATED",
        "added_to_existing_clone": True,
        "added_at": datetime.now().isoformat() + "Z"
    })
    
    index["total_sources"] += 1
    index["last_update"] = datetime.now().isoformat() + "Z"
    
    with open(index_path, 'w') as f:
        json.dump(index, f, indent=2)
    
    print(f"✅ sources-index.json atualizado")
    
    # 2. Atualizar progress.json
    progress_path = f"{clone_path}/.config/progress.json"
    
    with open(progress_path, 'r') as f:
        progress = json.load(f)
    
    # Adicionar nota de expansão
    if "expansions" not in progress:
        progress["expansions"] = []
    
    progress["expansions"].append({
        "date": datetime.now().isoformat() + "Z",
        "source_added": nova_fonte_data['metadata']['source_name'],
        "source_type": nova_fonte_data['metadata']['source_type'],
        "source_id": nova_fonte_data['metadata']['source_id']
    })
    
    progress["sources"]["total_catalogadas"] += 1
    progress["ultima_atualizacao"] = datetime.now().isoformat() + "Z"
    
    with open(progress_path, 'w') as f:
        json.dump(progress, f, indent=2)
    
    print(f"✅ progress.json atualizado")

# Executar
atualizar_indices_e_checkpoints(clone_path, {
    "metadata": fase1_data['metadata'],
    "timeline_events": fase1_data['timeline_events'],
    "decisoes_criticas": fase1_data['decisoes_criticas'],
    "quotes": fase1_data['quotes'],
    "final_path": fase4_data['final_path']
})
```

---

## 🖥️ PASSO 5: INTERFACE FINAL

```
╔═══════════════════════════════════════════════════════════════════╗
║  ✅ FONTE ADICIONADA AO CLONE COM SUCESSO                         ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  📊 RESUMO DA OPERAÇÃO:                                           ║
║                                                                   ║
║  🎯 Clone: Steve Jobs (Session: 20251116-1452)                   ║
║  📚 Fonte adicionada: Steve Jobs Biography                       ║
║  📝 Tipo: book                                                    ║
║  ✍️  Autor: Walter Isaacson                                      ║
║  📅 Ano: 2011                                                     ║
║                                                                   ║
║  🔄 PROCESSAMENTO:                                                ║
║  ✅ Fase 1: Arqueologia (127 eventos, 18 decisões, 89 quotes)    ║
║  ✅ Fase 2: Linguística (67 catchphrases, 160 words)             ║
║  ✅ Fase 3: Cognitiva (42 heurísticas, 8 valores)                ║
║  ✅ Fase 4: Psicométrica (perfil completo)                       ║
║                                                                   ║
║  📝 ATUALIZAÇÕES:                                                 ║
║  ✅ system_prompt_FINAL.md expandido                             ║
║     ├─ Background e Formação: +10 eventos                       ║
║     ├─ Padrões Linguísticos: +5 catchphrases                    ║
║     ├─ Heurísticas de Decisão: +5 regras                        ║
║     └─ Nova seção: Fontes de Conhecimento Estendido            ║
║                                                                   ║
║  ✅ sources-index.json atualizado                                ║
║  ✅ progress.json atualizado                                     ║
║                                                                   ║
║  📚 REFERÊNCIA DA FONTE NO CLONE:                                ║
║  O clone agora CONHECE a existência do livro e pode:            ║
║  • Usar conhecimento consolidado naturalmente                   ║
║  • Mencionar a fonte quando relevante                           ║
║  • Sugerir consulta aos chunks para detalhes específicos        ║
║                                                                   ║
║  📁 CAMINHO DA FONTE:                                             ║
║  sources/book/steve-jobs-biography/                              ║
║    └─ steve-jobs-biography-knowledge.md                          ║
║                                                                   ║
║  🎯 PRÓXIMOS PASSOS:                                              ║
║  1. Copiar system_prompt_FINAL.md atualizado para LLM           ║
║  2. Testar conhecimento da nova fonte                           ║
║  3. Verificar que clone pode referenciar o livro                ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝

🎉 Clone expandido com sucesso! Nova fonte integrada.
```

---

## 📋 EXEMPLO DE USO COMPLETO

### **Situação:**
- Clone de Steve Jobs já foi gerado
- Processou biografia via PROMPT_BOOK_PROCESSOR.md
- Quer adicionar biografia ao clone

### **Comando:**

```
Executar PROMPT_ADD_SOURCE_TO_EXISTING_CLONE.md

Clone: clone-web/steve-jobs-20251116-1452
Fonte: sources/book/steve-jobs-biography-by-walter-isaacson/chunks-raw.md
```

### **Sistema faz:**
1. ✅ Processa chunks-raw.md (Fases 1-4)
2. ✅ Gera knowledge-v1/v2/v3/v4/final
3. ✅ Atualiza system_prompt_FINAL.md incrementalmente
4. ✅ Adiciona seção "Fontes de Conhecimento Estendido"
5. ✅ Atualiza índices
6. ✅ Clone agora conhece o livro!

### **Resultado no System Prompt:**

```markdown
# FONTES DE CONHECIMENTO ESTENDIDO

Você tem acesso a fontes detalhadas de conhecimento que podem ser consultadas quando necessário:

## 📚 steve-jobs-biography-by-walter-isaacson

**Tipo:** Book  
**Autor:** Walter Isaacson  
**Ano:** 2011  
**Palavras:** 180,342  
**Reliability:** 95%  

**Caminho:** `sources/book/steve-jobs-biography-by-walter-isaacson/steve-jobs-biography-by-walter-isaacson-knowledge.md`

**Quando consultar:**
- Para detalhes biográficos profundos
- Para contexto histórico específico
- Para citações exatas e completas
- Para cronologia detalhada de eventos

**Como consultar:**
Quando o usuário perguntar algo que você acredita estar detalhado nesta fonte, você pode:
1. Responder com seu conhecimento consolidado (geralmente suficiente)
2. Se precisar de detalhes específicos, mencionar: "Para informação mais detalhada sobre [tópico], posso consultar a fonte completa."
3. Se usuário pedir, buscar nos chunks da fonte

**Cobertura desta fonte:**
- Timeline completo: 127 eventos
- Decisões críticas: 18
- Quotes diretas: 89
- Patterns documentados: 12
```

---

## 🎯 COMO O CLONE USA A FONTE

### **Exemplo 1: Conhecimento Consolidado**

**Usuário:** "O que você pensa sobre design?"

**Clone:** "Design is not just what it looks like and feels like. Design is how it works. I believe in radical simplicity..." [usa conhecimento consolidado]

### **Exemplo 2: Referência à Fonte**

**Usuário:** "Me conte detalhes sobre sua infância"

**Clone:** "I grew up in Silicon Valley during the 1960s, which shaped my worldview significantly. [contexto básico]

Para detalhes mais específicos sobre meus primeiros anos, incluindo experiências formativas em Los Altos e relação com meu pai adotivo, posso consultar a biografia completa de Walter Isaacson."

### **Exemplo 3: Busca nos Chunks (quando necessário)**

**Usuário:** "Qual foi exatamente a conversa com Bill Gates em 1997 sobre a parceria Microsoft-Apple?"

**Clone:** "Deixe-me buscar os detalhes exatos dessa conversa na biografia..." [busca nos chunks-raw.md para citação precisa]

---

## 🔗 INTEGRAÇÃO COM SISTEMA PRINCIPAL

### Para PROMPT_0_INICIALIZACAO_35.md

Adicionar esta verificação após criar estrutura de diretórios:

```python
# PASSO ADICIONAL: Verificar sources pré-processadas
def verificar_sources_pool(target_name):
    """
    Verificar se existem sources já processadas para este target
    """
    pool_path = "sources/sources-pool.json"
    
    if not os.path.exists(pool_path):
        return []
    
    with open(pool_path, 'r') as f:
        pool = json.load(f)
    
    # Normalizar target
    target_normalized = target_name.lower().replace(' ', '-')
    
    # Verificar se tem sources para este target
    if target_normalized not in pool["sources_by_target"]:
        return []
    
    sources_disponiveis = pool["sources_by_target"][target_normalized]["sources"]
    
    if len(sources_disponiveis) == 0:
        return []
    
    # Exibir sources disponíveis
    print("\n" + "="*60)
    print("📚 SOURCES PRÉ-PROCESSADAS DETECTADAS")
    print("="*60)
    print(f"\nEncontradas {len(sources_disponiveis)} fonte(s) já processada(s) para {target_name}:\n")
    
    for idx, source in enumerate(sources_disponiveis, 1):
        print(f"[{idx}] {source['source_name']}")
        print(f"    Tipo: {source['source_type']}")
        print(f"    Autor: {source['author']}")
        print(f"    Palavras: {source['word_count']:,}")
        print(f"    Caminho: {source['source_path']}")
        print()
    
    print("Deseja incluir estas fontes no clone?")
    print("  [S] Sim - incluir TODAS as fontes")
    print("  [E] Escolher individualmente")
    print("  [N] Não - usar apenas web search")
    print()
    
    escolha = input("Digite S, E ou N: ").upper()
    
    if escolha == "N":
        return []
    elif escolha == "S":
        return sources_disponiveis
    elif escolha == "E":
        sources_selecionadas = []
        for idx, source in enumerate(sources_disponiveis, 1):
            resposta = input(f"Incluir [{idx}] {source['source_name']}? [S/N]: ").upper()
            if resposta == "S":
                sources_selecionadas.append(source)
        return sources_selecionadas
    else:
        return []

# Executar verificação
target_name = "Steve Jobs"  # Do input do usuário
sources_preproc = verificar_sources_pool(target_name)

if len(sources_preproc) > 0:
    print(f"\n✅ {len(sources_preproc)} fonte(s) pré-processada(s) serão incluídas")
    print("   Elas estarão disponíveis desde a Fase 0")
    
    # Copiar/linkar sources para diretório do clone
    for source in sources_preproc:
        source_path = source['source_path']
        source_name = source['source_name']
        
        # Criar link simbólico ou cópia
        clone_source_path = f"{clone_path}/sources/{source_name}-raw.md"
        
        try:
            os.symlink(source_path, clone_source_path)
        except:
            import shutil
            shutil.copy(source_path, clone_source_path)
        
        print(f"   ✅ {source_name} → disponível no clone")
    
    # Atualizar progress.json
    with open(f"{clone_path}/.config/progress.json", 'r') as f:
        progress = json.load(f)
    
    progress["sources"]["total_catalogadas"] += len(sources_preproc)
    progress["sources"]["preproc_sources"] = len(sources_preproc)
    
    with open(f"{clone_path}/.config/progress.json", 'w') as f:
        json.dump(progress, f, indent=2)
```

### Para PROMPT_1_PREPARACAO_35.md (Fase 0)

Modificar início para detectar sources pré-processadas:

```python
# INÍCIO DA FASE 0 - Verificar sources pré-processadas
print("Verificando sources pré-processadas...")

sources_preproc = []
if os.path.exists(".config/progress.json"):
    with open(".config/progress.json", 'r') as f:
        progress = json.load(f)
    
    preproc_count = progress.get("sources", {}).get("preproc_sources", 0)
    
    if preproc_count > 0:
        # Listar sources pré-processadas
        preproc_files = glob.glob("sources/*-raw.md")
        
        print(f"\n✅ {preproc_count} fonte(s) pré-processada(s) detectada(s):")
        for file in preproc_files:
            with open(file, 'r') as f:
                content = f.read()
            
            yaml_match = re.search(r'source_name: (.+)', content)
            if yaml_match:
                print(f"   • {yaml_match.group(1)}")
        
        print("\nEstas fontes serão incluídas automaticamente no processamento.")
        print("Continuando com web search para fontes adicionais...\n")

# Continuar com web search normal...
```

---

## 📊 EXEMPLO COMPLETO DE FLUXO

### **Cenário: Processar livro ANTES de criar clone**

#### **Passo 1: Processar livro**
```
Executar PROMPT_BOOK_PROCESSOR.md

Font-type: book
Font-name: Steve Jobs Biography by Walter Isaacson
[upload de arquivos]

✅ chunks-raw.md criado
```

#### **Passo 2: Registrar para uso futuro**
```
Executar PROMPT_ADD_SOURCE_TO_EXISTING_CLONE.md

[Sistema detecta: nenhum clone existe]

Operação: [2] Registrar fonte para clone FUTURO
Fonte: sources/book/steve-jobs-biography/chunks-raw.md
Target futuro: Steve Jobs

✅ Fonte registrada em sources-pool.json
```

#### **Passo 3: Criar clone (depois)**
```
Executar PROMPT_0_INICIALIZACAO_35.md

Target: Steve Jobs

[Sistema detecta fonte pré-processada]

╔═══════════════════════════════════════════╗
║ 📚 SOURCES PRÉ-PROCESSADAS DETECTADAS     ║
╠═══════════════════════════════════════════╣
║ [1] steve-jobs-biography                  ║
║     Tipo: book                            ║
║     Autor: Walter Isaacson                ║
║     Palavras: 180,342                     ║
╚═══════════════════════════════════════════╝

Incluir no clone? [S]im

✅ Fonte incluída automaticamente
```

#### **Passo 4: Sistema processa automaticamente**
```
Fase 0: Fonte já disponível ✅
Fase 1: Processa chunks-raw.md → knowledge-v1.md
Fase 2: Processa knowledge-v1.md → knowledge-v2.md
Fase 3: Processa knowledge-v2.md → knowledge-v3.md
Fase 4: Processa knowledge-v3.md → knowledge-v4.md + final
Fase 5: Inclui no system prompt com seção "Fontes Estendidas"
```

---

## 📁 ESTRUTURA DO sources-pool.json

```json
{
  "total_sources_available": 3,
  "last_update": "2025-11-17T10:30:00Z",
  
  "sources_by_target": {
    "steve-jobs": {
      "target_name": "Steve Jobs",
      "target_normalized": "steve-jobs",
      "sources": [
        {
          "source_id": "B-003",
          "source_name": "steve-jobs-biography-by-walter-isaacson",
          "source_type": "book",
          "source_path": "sources/book/steve-jobs-biography-by-walter-isaacson/chunks-raw.md",
          "author": "Walter Isaacson",
          "year": 2011,
          "word_count": 180342,
          "reliability": 95,
          "registered_at": "2025-11-17T10:30:00Z",
          "status": "ready_for_processing"
        }
      ]
    },
    
    "elon-musk": {
      "target_name": "Elon Musk",
      "target_normalized": "elon-musk",
      "sources": [
        {
          "source_id": "B-005",
          "source_name": "elon-musk-biography",
          "source_type": "book",
          "source_path": "sources/book/elon-musk-biography/chunks-raw.md",
          "author": "Walter Isaacson",
          "year": 2023,
          "word_count": 195000,
          "reliability": 95,
          "registered_at": "2025-11-17T11:00:00Z",
          "status": "ready_for_processing"
        }
      ]
    }
  }
}
```

- [ ] Clone existente identificado e validado
- [ ] Nova fonte (chunks-raw.md) existe
- [ ] Fase 1 processada: knowledge-v1.md criado
- [ ] Fase 2 processada: knowledge-v2.md criado
- [ ] Fase 3 processada: knowledge-v3.md criado
- [ ] Fase 4 processada: knowledge-v4.md + knowledge.md criados
- [ ] system_prompt_FINAL.md atualizado
- [ ] Seção "Fontes de Conhecimento Estendido" adicionada
- [ ] sources-index.json atualizado
- [ ] progress.json atualizado
- [ ] Interface final exibida

**✅ SE TODOS MARCADOS → FONTE INTEGRADA COM SUCESSO!**

---

**PROMPT_ADD_SOURCE_TO_EXISTING_CLONE.md - CONCLUÍDO** ✅