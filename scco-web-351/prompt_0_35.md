# PROMPT 0: INICIALIZAÇÃO DO SISTEMA
## Cognitive Clone System v3.5 Web

> **ATENÇÃO:** Este prompt NUNCA avança automaticamente. Sempre pausar após operações críticas.

---

## 🎯 OBJETIVO DESTA FASE

Criar a estrutura completa do projeto de clonagem cognitiva, incluindo:
- Branch dedicado no formato `clone-web/{nome-normalizado}-{session-id}`
- Diretórios de trabalho (incluindo `/sources/`)
- Arquivo de configuração central `.config/progress.json` (FONTE DA VERDADE)
- Session ID único no formato `YYYYMMDD-HHMM`
- Checkpoint inicial

---

## 📋 PRÉ-REQUISITOS

1. ✅ Acesso ao Claude Code Web
2. ✅ Repositório git inicializado
3. ✅ Arquivo `0_prompt_config_35.yaml` carregado
4. ✅ Nome do target definido pelo usuário

---

## 🚀 PASSO 1: GERAR SESSION ID

```python
from datetime import datetime

# Formato: YYYYMMDD-HHMM
session_id = datetime.now().strftime("%Y%m%d-%H%M")
# Exemplo: 20251116-1452

print(f"Session ID gerado: {session_id}")
```

**Salvar para uso em todos os próximos passos.**

---

## 🚀 PASSO 2: NORMALIZAR NOME DO TARGET

```python
def normalize_name(nome):
    """
    Converte nome para formato válido:
    - Lowercase
    - Remove acentos
    - Substitui espaços por hífens
    - Remove caracteres especiais
    """
    import unicodedata
    
    # Remover acentos
    nome = unicodedata.normalize('NFKD', nome)
    nome = nome.encode('ASCII', 'ignore').decode('ASCII')
    
    # Lowercase e hífens
    nome = nome.lower()
    nome = nome.replace(' ', '-')
    
    # Remover caracteres especiais
    import re
    nome = re.sub(r'[^a-z0-9\-]', '', nome)
    
    return nome

# Exemplo de uso
target_name = "Steve Jobs"
target_normalized = normalize_name(target_name)  # steve-jobs

print(f"Nome original: {target_name}")
print(f"Nome normalizado: {target_normalized}")
```

---

## 🚀 PASSO 3: CRIAR BRANCH

```bash
# Formato: clone-web/{nome-normalizado}-{session-id}
BRANCH_NAME="clone-web/${target_normalized}-${session_id}"

# Exemplo: clone-web/steve-jobs-20251116-1452

git checkout -b ${BRANCH_NAME}
git push -u origin ${BRANCH_NAME}

echo "Branch criado: ${BRANCH_NAME}"
```

**⚠️ IMPORTANTE:** Todo trabalho será feito neste branch. NUNCA commitar direto na main.

---

## 🚀 PASSO 4: CRIAR ESTRUTURA DE DIRETÓRIOS

```bash
# Diretório base
BASE_DIR="clone-web/${target_normalized}-${session_id}"
mkdir -p ${BASE_DIR}

# Estrutura completa
cd ${BASE_DIR}

# Config central
mkdir -p .config

# ⭐ Sistema de sources/knowledge
mkdir -p sources

# Fases de trabalho
mkdir -p fase0_mapeamento
mkdir -p fase1_arqueologia
mkdir -p fase2_linguistica
mkdir -p fase3_cognicao
mkdir -p fase4_psicometria
mkdir -p fase5_synthesis

echo "Estrutura criada em: ${BASE_DIR}"
```

**Verificar:**
```bash
tree -L 1
# Deve mostrar:
# ├── .config/
# ├── sources/          ⭐ NOVO
# ├── fase0_mapeamento/
# ├── fase1_arqueologia/
# ├── fase2_linguistica/
# ├── fase3_cognicao/
# ├── fase4_psicometria/
# └── fase5_synthesis/
```

---

## 🚀 PASSO 5: CRIAR target.json

```bash
cat > .config/target.json << 'EOF'
{
  "target_name": "{NOME_ORIGINAL}",
  "target_normalized": "{NOME_NORMALIZADO}",
  "session_id": "{SESSION_ID}",
  "branch": "clone-web/{NOME_NORMALIZADO}-{SESSION_ID}",
  "created_at": "{ISO_TIMESTAMP}",
  "system_version": "3.5-web",
  
  "metadata": {
    "categoria": "tech_leader|entrepreneur|artist|scientist|etc",
    "periodo_principal": "1955-2011",
    "nacionalidade": "US",
    "areas_atuacao": ["technology", "design", "business"]
  },
  
  "configuracao": {
    "rate_limit_per_hour": 100,
    "pause_after_phase": true,
    "checkpoint_strategy": "dual",
    "sources_system": "enabled"
  }
}
EOF
```

**Substituir placeholders:**
- `{NOME_ORIGINAL}` → Nome completo (ex: "Steve Jobs")
- `{NOME_NORMALIZADO}` → Nome normalizado (ex: "steve-jobs")
- `{SESSION_ID}` → Session ID gerado (ex: "20251116-1452")
- `{ISO_TIMESTAMP}` → Timestamp atual ISO 8601

---

## 🚀 PASSO 6: CRIAR progress.json (⭐ FONTE DA VERDADE)

```bash
cat > .config/progress.json << 'EOF'
{
  "session_id": "{SESSION_ID}",
  "target_name": "{NOME_ORIGINAL}",
  "target_normalized": "{NOME_NORMALIZADO}",
  "branch": "clone-web/{NOME_NORMALIZADO}-{SESSION_ID}",
  "system_version": "3.5-web",
  
  "fase_atual": "0_mapeamento",
  "ultima_atualizacao": "{ISO_TIMESTAMP}",
  
  "fases": {
    "0_mapeamento": {
      "status": "pendente",
      "completion_pct": 0,
      "started_at": null,
      "completed_at": null,
      "checkpoint_local": "fase0_mapeamento/.checkpoint.json",
      "outputs_expected": [
        "kb_sources.yaml",
        "priority_matrix.yaml",
        "sources/*-raw.md",
        "sources/sources-index.json"
      ]
    },
    "1_arqueologia": {
      "status": "pendente",
      "completion_pct": 0,
      "started_at": null,
      "completed_at": null,
      "checkpoint_local": "fase1_arqueologia/.checkpoint.json",
      "outputs_expected": [
        "mental_archaeology.md",
        "sources/*-knowledge-v1.md",
        "sources/usage-report.md"
      ]
    },
    "2_linguistica": {
      "status": "pendente",
      "completion_pct": 0,
      "started_at": null,
      "completed_at": null,
      "checkpoint_local": "fase2_linguistica/.checkpoint.json",
      "outputs_expected": [
        "language_forensics.md",
        "sources/*-knowledge-v2.md"
      ]
    },
    "3_cognicao": {
      "status": "pendente",
      "completion_pct": 0,
      "started_at": null,
      "completed_at": null,
      "checkpoint_local": "fase3_cognicao/.checkpoint.json",
      "outputs_expected": [
        "cognitive_architecture.md",
        "sources/*-knowledge-v3.md",
        "sources/conflicts-detected.json"
      ]
    },
    "4_psicometria": {
      "status": "pendente",
      "completion_pct": 0,
      "started_at": null,
      "completed_at": null,
      "checkpoint_local": "fase4_psicometria/.checkpoint.json",
      "outputs_expected": [
        "psychometric_profile.md",
        "sources/*-knowledge-v4.md",
        "sources/*-knowledge.md"
      ]
    },
    "5_synthesis": {
      "status": "pendente",
      "completion_pct": 0,
      "started_at": null,
      "completed_at": null,
      "checkpoint_local": "fase5_synthesis/.checkpoint.json",
      "outputs_expected": [
        "system_prompt_FINAL.md",
        "test_scenarios.md"
      ]
    }
  },
  
  "sources": {
    "total_catalogadas": 0,
    "total_processadas": 0,
    "tier1_count": 0,
    "tier2_count": 0,
    "tier3_count": 0
  },
  
  "quality_metrics": {
    "overall_completion": 0,
    "fases_completas": 0,
    "sources_coverage": 0
  }
}
EOF
```

**Substituir placeholders e salvar.**

---

## 🚀 PASSO 7: CRIAR sources-index.json INICIAL

```bash
cat > sources/sources-index.json << 'EOF'
{
  "total_sources": 0,
  "total_words_raw": 0,
  "total_words_knowledge": 0,
  "compression_ratio": 0.0,
  "last_update": "{ISO_TIMESTAMP}",
  
  "sources": [],
  
  "quality_metrics": {
    "coverage_completeness": 0,
    "temporal_coverage": {},
    "domain_coverage": {}
  },
  
  "processing_status": {
    "raw_created": 0,
    "v1_created": 0,
    "v2_created": 0,
    "v3_created": 0,
    "v4_created": 0,
    "final_created": 0
  }
}
EOF
```

---

## 🚀 PASSO 8: COMMIT INICIAL

```bash
git add .
git commit -m "chore: inicialização clone cognitivo - ${target_name} [${session_id}]

- Branch: ${BRANCH_NAME}
- Estrutura criada
- Configuração inicial (target.json, progress.json)
- Sistema de sources inicializado
- Version: 3.5-web"

git push
```

---

## 🚀 PASSO 9: EXIBIR INTERFACE ASCII INICIAL

```
╔══════════════════════════════════════════════════════════════════╗
║  🧬 CLONE COGNITIVO - {NOME}                                     ║
║  🔖 Session: {SESSION_ID}                                        ║
║  🌿 Branch: clone-web/{nome}-{session}                           ║
╠══════════════════════════════════════════════════════════════════╣
║  ✅ INICIALIZAÇÃO COMPLETA                                       ║
║                                                                  ║
║  Estrutura criada:                                               ║
║  ✅ .config/ (target.json, progress.json)                        ║
║  ✅ sources/ (sistema de knowledge)                              ║
║  ✅ fase0_mapeamento/                                            ║
║  ✅ fase1_arqueologia/                                           ║
║  ✅ fase2_linguistica/                                           ║
║  ✅ fase3_cognicao/                                              ║
║  ✅ fase4_psicometria/                                           ║
║  ✅ fase5_synthesis/                                             ║
║                                                                  ║
║  📊 Sistema: v3.5 Web                                            ║
║  📦 Sources system: ATIVADO                                      ║
║  ⏸️  Checkpoint duplo: ATIVADO                                   ║
╠══════════════════════════════════════════════════════════════════╣
║  PRÓXIMO PASSO: PROMPT_1_PREPARACAO_35.md (Fase 0: Mapeamento)  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## ✅ VALIDAÇÃO FINAL

Executar checklist antes de avançar:

```bash
# 1. Branch criado
git branch --show-current
# Deve retornar: clone-web/{nome}-{session}

# 2. Estrutura completa
ls -la
# Deve mostrar: .config/, sources/, fase0-5/

# 3. Arquivos de config
ls -la .config/
# Deve mostrar: target.json, progress.json

# 4. Sources inicializado
ls -la sources/
# Deve mostrar: sources-index.json

# 5. Progress.json válido
cat .config/progress.json | jq '.fase_atual'
# Deve retornar: "0_mapeamento"
```

**Todos os checks devem passar antes de avançar para Fase 0.**

---

## ⏸️ PAUSA OBRIGATÓRIA

**Sistema inicializado com sucesso.**

Aguardando comando do usuário:

```
COMANDOS:
[C] Continuar → Avançar para PROMPT_1_PREPARACAO_35.md (Fase 0)
[V] Ver → Visualizar arquivos criados
[A] Abortar → Cancelar execução

Digite seu comando:
```

**⚠️ NÃO AVANÇAR AUTOMATICAMENTE. Aguardar input do usuário.**

---

## 📝 OUTPUTS GERADOS

- ✅ Branch: `clone-web/{nome-normalizado}-{session-id}`
- ✅ `.config/target.json`
- ✅ `.config/progress.json` (FONTE DA VERDADE)
- ✅ `sources/sources-index.json`
- ✅ Estrutura de diretórios completa
- ✅ Commit inicial no branch

---

## 🔄 PRÓXIMA FASE

**PROMPT_1_PREPARACAO_35.md** - Fase 0: Mapeamento
- Web search estruturado
- Criação de sources `-raw.md`
- Catalogação em `kb_sources.yaml`
- Atualização de `sources-index.json`

---

**Sistema aguardando comando para avançar...**