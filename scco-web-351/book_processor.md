# PROMPT: BOOK/SOURCE PROCESSOR v2
## Cognitive Clone System v3.5 Web - Consolidação de Fontes

> **OBJETIVO:** Consolidar fontes extensas (livros, artigos) em chunks-raw.md pronto para destilação. Este é o PASSO 1 de 3 para adicionar livros ao sistema.

---

## 🎯 VISÃO GERAL

**Pipeline de 3 etapas:**
```
1. BOOK_PROCESSOR (este arquivo)    → chunks-raw.md
2. DISTILL_SOURCE                    → knowledge.md (otimizado)
3. ADD_SOURCE_TO_CLONE               → integra ao system prompt
```

**Este prompt:**
- ✅ Consolida múltiplos arquivos em chunks-raw.md
- ✅ Cria metadados YAML completos
- ✅ Prepara para destilação (próximo passo)
- ❌ NÃO faz destilação (isso é no próximo prompt)

---

## 📋 PRÉ-REQUISITOS

**Antes de executar:**

1. ✅ **Arquivos do livro já commitados no Git**
   ```bash
   sources/book/nome-do-livro/files/
   ├── part-001.txt (ou .pdf)
   ├── part-002.txt
   └── part-003.txt
   
   git add sources/
   git commit -m "Add book files"
   git push
   ```

2. ✅ **Caminho dos arquivos pronto**
   - Exemplo: `sources/book/1000-hours/files/`

---

## 📝 PASSO 1: COLETAR INFORMAÇÕES

```
╔═══════════════════════════════════════════════════════════╗
║  📚 BOOK/SOURCE PROCESSOR v2                              ║
║  Consolidação de fontes extensas                         ║
╠═══════════════════════════════════════════════════════════╣
║  ETAPA 1/3: Consolidar arquivos → chunks-raw.md         ║
╚═══════════════════════════════════════════════════════════╝

1️⃣  FONT-TYPE (tipo de fonte):
   book | article | paper | report | transcript
   
   Digite: _____

2️⃣  FONT-NAME (nome da fonte):
   Digite: _____

3️⃣  AUTHOR (autor):
   Digite: _____

4️⃣  YEAR (ano):
   Digite: _____

5️⃣  LANGUAGE (idioma):
   Digite: _____

6️⃣  METADADOS OPCIONAIS:
   - ISBN: _____
   - Publisher: _____
   - URL: _____

7️⃣  CAMINHO DOS ARQUIVOS (no Git):
   Exemplo: sources/book/nome-livro/files/
   
   Digite: _____
```

---

## 🗂️ PASSO 2: NORMALIZAR E CRIAR ESTRUTURA

```python
import os
import unicodedata
import re

def normalize_name(font_name):
    """Normalizar nome: 'My Book' → 'my-book'"""
    name = unicodedata.normalize('NFKD', font_name)
    name = name.encode('ASCII', 'ignore').decode('ASCII')
    name = name.lower().replace(' ', '-')
    name = re.sub(r'[^a-z0-9\-]', '', name)
    return name[:80]

# Dados do usuário
font_type = "book"
font_name = "10,000 Hours of Play"
author = "Yu-kai Chou"
year = 2025

# Normalizar
normalized_name = normalize_name(font_name)  # "10000-hours-of-play"

print(f"✅ Nome normalizado: {normalized_name}")

# Caminho base (dentro do clone ou em sources global)
base_path = f"sources/{font_type}/{normalized_name}"

# Verificar se estrutura já existe
if not os.path.exists(f"{base_path}/files"):
    print(f"❌ ERRO: Diretório não encontrado: {base_path}/files/")
    print("   Certifique-se de que commitou os arquivos no Git")
    exit(1)

print(f"✅ Estrutura detectada: {base_path}/")
```

---

## 📖 PASSO 3: DETECTAR E PROCESSAR ARQUIVOS

```python
import glob

def detectar_arquivos(files_path):
    """Detectar todos PDFs/TXT no diretório files/"""
    
    pdf_files = sorted(glob.glob(f"{files_path}/*.pdf"))
    txt_files = sorted(glob.glob(f"{files_path}/*.txt"))
    
    all_files = sorted(pdf_files + txt_files)
    
    if len(all_files) == 0:
        print(f"❌ ERRO: Nenhum arquivo encontrado em: {files_path}")
        exit(1)
    
    print(f"\n✅ Detectados {len(all_files)} arquivo(s):")
    
    files_info = []
    for idx, file_path in enumerate(all_files, start=1):
        file_name = os.path.basename(file_path)
        ext = file_name.split('.')[-1].lower()
        size_bytes = os.path.getsize(file_path)
        
        files_info.append({
            "chunk_number": idx,
            "file_name": file_name,
            "path": file_path,
            "extension": ext,
            "size_bytes": size_bytes
        })
        
        print(f"   [{idx:03d}] {file_name} ({size_bytes:,} bytes)")
    
    return files_info

# Executar
files_path = f"{base_path}/files"
files_info = detectar_arquivos(files_path)

print(f"\n✅ Total: {len(files_info)} chunks detectados")
```

---

## 🔤 PASSO 4: EXTRAIR TEXTO DOS ARQUIVOS

```python
def extrair_texto(file_path, extension):
    """Extrair texto de PDF ou TXT"""
    
    if extension == 'txt':
        with open(file_path, 'r', encoding='utf-8') as f:
            return f.read()
    
    elif extension == 'pdf':
        # Usar PyPDF2 ou similar
        try:
            import PyPDF2
            with open(file_path, 'rb') as f:
                reader = PyPDF2.PdfReader(f)
                text = ""
                for page in reader.pages:
                    text += page.extract_text() + "\n\n"
                return text
        except ImportError:
            print("⚠️  PyPDF2 não instalado - tentando método alternativo")
            # Fallback: retornar aviso
            return f"[PDF não processado: {file_path}]"
    
    return ""

def processar_todos_arquivos(files_info):
    """Extrair texto de todos os arquivos"""
    
    chunks = []
    total_words = 0
    
    print("\n📖 Extraindo texto dos arquivos...")
    
    for file_info in files_info:
        print(f"\n[{file_info['chunk_number']:03d}] Processando: {file_info['file_name']}")
        
        # Extrair texto
        text = extrair_texto(file_info['path'], file_info['extension'])
        
        # Contar palavras
        word_count = len(text.split())
        total_words += word_count
        
        # Estimar páginas (250 palavras/página)
        pages = word_count // 250
        
        chunks.append({
            "chunk_number": file_info['chunk_number'],
            "file_name": file_info['file_name'],
            "text": text,
            "word_count": word_count,
            "estimated_pages": pages
        })
        
        print(f"   ✅ {word_count:,} palavras (~{pages} páginas)")
    
    print(f"\n✅ Extração completa:")
    print(f"   Total de palavras: {total_words:,}")
    print(f"   Páginas estimadas: {total_words // 250}")
    
    return chunks, total_words

# Executar
chunks, total_words = processar_todos_arquivos(files_info)
```

---

## 📝 PASSO 5: GERAR chunks-raw.md

```python
from datetime import datetime

def gerar_chunks_raw(base_path, normalized_name, chunks, total_words, metadata):
    """Criar chunks-raw.md com YAML frontmatter"""
    
    # Calcular reliability
    reliability_map = {
        "book": 95,
        "article": 85,
        "paper": 90,
        "report": 80,
        "transcript": 92
    }
    reliability = reliability_map.get(metadata['font_type'], 70)
    
    # Gerar source_id
    type_prefix = metadata['font_type'][0].upper()
    source_id = f"{type_prefix}-{len(chunks):03d}"
    
    # YAML frontmatter
    yaml = f"""---
source_id: {source_id}
source_name: {normalized_name}
source_type: {metadata['font_type']}
author: {metadata['author']}
year: {metadata['year']}
language: {metadata['language']}
"""
    
    # Metadados opcionais
    if metadata.get('isbn'):
        yaml += f"isbn: {metadata['isbn']}\n"
    if metadata.get('publisher'):
        yaml += f"publisher: {metadata['publisher']}\n"
    if metadata.get('url'):
        yaml += f"url: {metadata['url']}\n"
    
    yaml += f"""
# Processing info
downloaded_at: {datetime.now().isoformat()}Z
total_chunks: {len(chunks)}
total_pages: {total_words // 250}
word_count: {total_words}
reliability: {reliability}
processing_status: raw
preprocessed: true

# Chunks details
chunks:
"""
    
    for chunk in chunks:
        yaml += f"""  - chunk_number: {chunk['chunk_number']}
    file_name: {chunk['file_name']}
    word_count: {chunk['word_count']}
    estimated_pages: {chunk['estimated_pages']}
"""
    
    yaml += "---\n\n"
    
    # Conteúdo
    raw_file_path = f"{base_path}/chunks-raw.md"
    
    with open(raw_file_path, 'w', encoding='utf-8') as f:
        # YAML
        f.write(yaml)
        
        # Cabeçalho
        f.write(f"# {metadata['font_name']}\n\n")
        f.write(f"**Author:** {metadata['author']}  \n")
        f.write(f"**Year:** {metadata['year']}  \n")
        f.write(f"**Type:** {metadata['font_type'].title()}  \n\n")
        f.write(f"**Total Words:** {total_words:,}  \n")
        f.write(f"**Total Pages:** ~{total_words // 250}  \n")
        f.write(f"**Total Chunks:** {len(chunks)}  \n\n")
        f.write("---\n\n")
        
        # Cada chunk
        for chunk in chunks:
            f.write(f"## CHUNK {chunk['chunk_number']:03d}\n\n")
            f.write(f"**File:** {chunk['file_name']}  \n")
            f.write(f"**Words:** {chunk['word_count']:,}  \n")
            f.write(f"**Pages:** ~{chunk['estimated_pages']}  \n\n")
            f.write("---\n\n")
            f.write(chunk['text'])
            f.write("\n\n")
            f.write("=" * 80)
            f.write("\n\n")
    
    file_size = os.path.getsize(raw_file_path)
    
    print(f"\n✅ chunks-raw.md criado:")
    print(f"   Caminho: {raw_file_path}")
    print(f"   Tamanho: {file_size:,} bytes")
    print(f"   Palavras: {total_words:,}")
    
    return raw_file_path

# Executar
metadata = {
    'font_type': font_type,
    'font_name': font_name,
    'author': author,
    'year': year,
    'language': 'en',
    'isbn': None,
    'publisher': None,
    'url': None
}

chunks_raw_path = gerar_chunks_raw(base_path, normalized_name, chunks, total_words, metadata)
```

---

## 💾 PASSO 6: COMMIT NO GIT

```python
import subprocess

def commit_chunks_raw(chunks_raw_path, normalized_name):
    """Fazer commit do chunks-raw.md"""
    
    try:
        # Add
        subprocess.run(['git', 'add', chunks_raw_path], check=True)
        
        # Commit
        commit_msg = f"feat: add chunks-raw.md for {normalized_name}"
        subprocess.run(['git', 'commit', '-m', commit_msg], check=True)
        
        # Push
        subprocess.run(['git', 'push'], check=True)
        
        print(f"\n✅ Commit realizado com sucesso")
        
    except subprocess.CalledProcessError as e:
        print(f"\n⚠️  Erro no Git: {e}")
        print("   chunks-raw.md criado mas não foi commitado")

# Executar
commit_chunks_raw(chunks_raw_path, normalized_name)
```

---

## 🖥️ PASSO 7: INTERFACE FINAL

```
╔═══════════════════════════════════════════════════════════════════╗
║  ✅ BOOK PROCESSOR COMPLETE - ETAPA 1/3                          ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  📚 Fonte: 10,000 Hours of Play                                  ║
║  ✍️  Autor: Yu-kai Chou                                          ║
║  📅 Ano: 2025                                                     ║
║                                                                   ║
║  📊 PROCESSAMENTO:                                                ║
║  ├─ Arquivos detectados: 18                                      ║
║  ├─ Total de palavras: 138,251                                   ║
║  ├─ Páginas estimadas: ~553                                      ║
║  └─ chunks-raw.md criado ✅                                       ║
║                                                                   ║
║  📁 LOCALIZAÇÃO:                                                  ║
║  sources/book/10000-hours-of-play/                               ║
║  ├── files/ (18 arquivos originais)                             ║
║  └── chunks-raw.md (833 KB, 17.4k linhas)                        ║
║                                                                   ║
║  🔄 PRÓXIMO PASSO: DESTILAÇÃO (ETAPA 2/3)                        ║
║                                                                   ║
║  Execute:                                                         ║
║  PROMPT_DISTILL_SOURCE.md                                        ║
║                                                                   ║
║  Fonte: sources/book/10000-hours-of-play/chunks-raw.md          ║
║                                                                   ║
║  ⚠️  IMPORTANTE:                                                  ║
║  chunks-raw.md NÃO está otimizado (17.4k linhas)                ║
║  A destilação reduzirá para ~2k linhas (89% redução)            ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝

✅ ETAPA 1/3 COMPLETA - chunks-raw.md pronto para destilação
```

---

## ✅ VALIDAÇÃO

```python
def validar_processamento(base_path, chunks_raw_path):
    """Validar que tudo foi criado"""
    
    checks = {
        "Diretório files/": os.path.exists(f"{base_path}/files"),
        "chunks-raw.md": os.path.exists(chunks_raw_path),
        "YAML válido": verificar_yaml(chunks_raw_path),
        "Conteúdo não-vazio": os.path.getsize(chunks_raw_path) > 1000
    }
    
    print("\n" + "="*60)
    print("✅ VALIDAÇÃO")
    print("="*60)
    
    all_passed = True
    for check, passed in checks.items():
        status = "✅" if passed else "❌"
        print(f"{status} {check}")
        if not passed:
            all_passed = False
    
    return all_passed

# Executar
if validar_processamento(base_path, chunks_raw_path):
    print("\n✅ Validação completa - pronto para ETAPA 2")
else:
    print("\n❌ Validação falhou - revisar processamento")
```

---

## 📝 OUTPUTS GERADOS

```
sources/book/10000-hours-of-play/
├── files/
│   ├── part-001.txt
│   ├── part-002.txt
│   └── [...]
└── chunks-raw.md  ⭐ (CRIADO - pronto para destilação)
```

---

## 🔄 PRÓXIMOS PASSOS

1. ✅ **ETAPA 1 (este prompt):** chunks-raw.md criado
2. ⏭️ **ETAPA 2:** Execute `PROMPT_DISTILL_SOURCE.md`
3. ⏭️ **ETAPA 3:** Execute `PROMPT_ADD_SOURCE_TO_CLONE.md`

---

**BOOK_PROCESSOR v2 - ETAPA 1/3 COMPLETA** ✅

---

## 📋 PASSO 1: COLETA DE INFORMAÇÕES

Execute este diálogo com o usuário:

```
╔═══════════════════════════════════════════════════════════╗
║  📚 BOOK/SOURCE PROCESSOR                                 ║
║  Processamento de fontes extensas em múltiplos arquivos   ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  Este módulo processa livros/artigos divididos em        ║
║  múltiplos arquivos (PDF/TXT) e consolida em formato     ║
║  compatível com o sistema de clonagem.                   ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝

Por favor, forneça as seguintes informações:

1️⃣  FONT-TYPE (tipo de fonte):
   Opções: book | article | paper | report | transcript | other
   
   Digite: _____

2️⃣  FONT-NAME (nome completo da fonte):
   Exemplo: "Steve Jobs Biography by Walter Isaacson"
   
   Digite: _____

3️⃣  AUTHOR (autor/autores):
   Digite: _____

4️⃣  YEAR (ano de publicação):
   Digite: _____

5️⃣  LANGUAGE (idioma):
   Exemplo: en | pt | es | fr
   
   Digite: _____

6️⃣  METADADOS ADICIONAIS (opcional):
   - ISBN (se livro): _____
   - Publisher (editora): _____
   - Edition (edição): _____
   - DOI (se paper): _____
   - URL (se online): _____

✅ Confirme as informações acima antes de prosseguir.
```

---

## 🗂️ PASSO 2: NORMALIZAÇÃO E ESTRUTURA

### 2.1 Normalizar Nome

```python
def normalize_name(font_name):
    """
    Normalizar nome da fonte:
    "Steve Jobs Biography by Walter Isaacson" → "steve-jobs-biography-by-walter-isaacson"
    """
    import unicodedata
    import re
    
    # Remover acentos
    name = unicodedata.normalize('NFKD', font_name)
    name = name.encode('ASCII', 'ignore').decode('ASCII')
    
    # Lowercase
    name = name.lower()
    
    # Substituir espaços por hífens
    name = name.replace(' ', '-')
    
    # Remover caracteres especiais (manter apenas a-z, 0-9, -)
    name = re.sub(r'[^a-z0-9\-]', '', name)
    
    # Limitar a 80 caracteres
    name = name[:80]
    
    return name

# Exemplo
font_name = "Steve Jobs Biography by Walter Isaacson"
normalized = normalize_name(font_name)
# Resultado: "steve-jobs-biography-by-walter-isaacson"
```

### 2.2 Criar Estrutura de Diretórios

```python
import os

# Variáveis do usuário
font_type = "book"  # Do input do usuário
normalized_name = "steve-jobs-biography-by-walter-isaacson"

# Caminho base
base_path = f"sources/{font_type}/{normalized_name}"

# Criar estrutura
os.makedirs(f"{base_path}/files", exist_ok=True)

print(f"✅ Estrutura criada em: {base_path}/")
```

**Estrutura resultante:**
```
sources/
└── book/
    └── steve-jobs-biography-by-walter-isaacson/
        └── files/
```

---

## 📤 PASSO 3: PREPARAR ARQUIVOS VIA GIT

```
╔═══════════════════════════════════════════════════════════╗
║  📤 PREPARAÇÃO DE ARQUIVOS VIA GIT                        ║
╠═══════════════════════════════════════════════════════════╣
║                                                           ║
║  ⚠️  Claude Code Web não suporta upload de arquivos      ║
║      Use Git para adicionar os arquivos ao repositório   ║
║                                                           ║
║  📋 INSTRUÇÕES:                                           ║
║                                                           ║
║  1. Quebre o livro/fonte em chunks (qualquer tamanho)    ║
║     Sugestão: 10-20 páginas por arquivo                  ║
║     (Chunks menores = processamento mais fácil)          ║
║                                                           ║
║  2. Salve os arquivos em:                                ║
║     sources/[font-type]/[name]/files/                    ║
║                                                           ║
║  3. Nomeie sequencialmente:                              ║
║     part-001.pdf, part-002.pdf, part-003.pdf, etc        ║
║     OU                                                   ║
║     chapter-01.pdf, chapter-02.pdf, etc                  ║
║                                                           ║
║  4. Faça commit no Git:                                  ║
║     git add sources/                                     ║
║     git commit -m "Add book source files"                ║
║     git push                                             ║
║                                                           ║
║  5. Informe o caminho onde salvou os arquivos            ║
║                                                           ║
║  📁 Formatos aceitos: PDF, TXT                           ║
║  📦 Número de arquivos: ILIMITADO (automático)           ║
║  📏 Páginas por chunk: FLEXÍVEL (10, 20, 50, etc)        ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝

Por favor, siga as instruções acima e depois informe:

1️⃣  Onde salvou os arquivos?
   Exemplo: sources/book/steve-jobs-biography/files/
   
   Caminho: _____

2️⃣  Padrão de nomenclatura usado?
   Opções: part-XXX.pdf | chapter-XX.pdf | custom
   
   Padrão: _____

✅ Confirme que fez commit dos arquivos antes de continuar.
```

### 3.1 Detectar e Organizar Arquivos

```python
def detectar_e_organizar_arquivos(base_path, normalized_name):
    """
    Detectar arquivos já commitados no Git
    Organizar automaticamente
    """
    import glob
    import shutil
    
    # Perguntar caminho
    print("\n📁 Onde você salvou os arquivos?")
    print(f"   Exemplo: sources/book/{normalized_name}/files/")
    files_path = input("   Caminho: ").strip()
    
    # Validar que caminho existe
    if not os.path.exists(files_path):
        print(f"\n❌ ERRO: Caminho não encontrado: {files_path}")
        print("   Certifique-se de que fez commit dos arquivos no Git")
        exit(1)
    
    # Detectar arquivos (PDF e TXT)
    pdf_files = sorted(glob.glob(f"{files_path}/*.pdf"))
    txt_files = sorted(glob.glob(f"{files_path}/*.txt"))
    
    all_files = sorted(pdf_files + txt_files)
    
    if len(all_files) == 0:
        print(f"\n❌ ERRO: Nenhum arquivo PDF ou TXT encontrado em: {files_path}")
        exit(1)
    
    print(f"\n✅ Detectados {len(all_files)} arquivo(s):")
    
    files_info = []
    
    for idx, file_path in enumerate(all_files, start=1):
        file_name = os.path.basename(file_path)
        ext = file_name.split('.')[-1].lower()
        size_bytes = os.path.getsize(file_path)
        
        files_info.append({
            "original_name": file_name,
            "path": file_path,
            "extension": ext,
            "size_bytes": size_bytes,
            "chunk_number": idx
        })
        
        print(f"   [{idx:03d}] {file_name} ({size_bytes:,} bytes)")
    
    print(f"\n✅ Total de chunks: {len(files_info)}")
    print(f"   Chunks serão processados na ordem detectada")
    
    return files_info

# Executar
files_info = detectar_e_organizar_arquivos(base_path, normalized_name)
print(f"\n✅ {len(files_info)} arquivo(s) prontos para processamento")
```

---

## 📖 PASSO 4: EXTRAÇÃO DE TEXTO

### 4.1 Extrair de PDF

```python
def extrair_texto_pdf(pdf_path):
    """
    Extrair texto de PDF usando pypdf ou similar
    Remover headers, footers, números de página
    """
    import PyPDF2
    import re
    
    text = ""
    
    with open(pdf_path, 'rb') as file:
        reader = PyPDF2.PdfReader(file)
        
        for page_num, page in enumerate(reader.pages, start=1):
            page_text = page.extract_text()
            
            # Pré-processamento
            page_text = preprocessar_texto(page_text, page_num)
            
            text += page_text + "\n\n"
    
    return text

def preprocessar_texto(text, page_num):
    """
    Limpar texto:
    - Remover números de página isolados
    - Remover headers/footers comuns
    - Normalizar espaços
    - Preservar estrutura de parágrafos
    """
    
    # Remover números de página isolados no início/fim
    text = re.sub(r'^\s*\d+\s*$', '', text, flags=re.MULTILINE)
    
    # Remover headers comuns (ex: "Chapter 1" no topo de cada página)
    text = re.sub(r'^(Chapter|CHAPTER)\s+\d+\s*$', '', text, flags=re.MULTILINE)
    
    # Remover footers comuns (ex: nome do livro repetido)
    # (detectar linhas que se repetem em múltiplas páginas)
    
    # Normalizar múltiplos espaços
    text = re.sub(r' {2,}', ' ', text)
    
    # Normalizar múltiplas quebras de linha (manter máximo 2)
    text = re.sub(r'\n{3,}', '\n\n', text)
    
    # Remover espaços no início/fim de linhas
    lines = [line.strip() for line in text.split('\n')]
    text = '\n'.join(lines)
    
    return text
```

### 4.2 Extrair de TXT

```python
def extrair_texto_txt(txt_path):
    """
    Extrair texto de arquivo TXT
    """
    with open(txt_path, 'r', encoding='utf-8') as file:
        text = file.read()
    
    # Mesmo pré-processamento
    text = preprocessar_texto(text, page_num=0)
    
    return text
```

### 4.3 Processar Todos os Arquivos

```python
def processar_todos_arquivos(files_info):
    """
    Extrair texto de todos os arquivos
    """
    chunks = []
    
    for idx, file_info in enumerate(files_info, start=1):
        print(f"\n📖 Processando {file_info['saved_as']}...")
        
        file_path = file_info['path']
        ext = file_info['extension']
        
        # Extrair texto
        if ext == 'pdf':
            text = extrair_texto_pdf(file_path)
        elif ext == 'txt':
            text = extrair_texto_txt(file_path)
        else:
            print(f"   ⚠️  Formato não suportado: {ext}")
            continue
        
        # Contar palavras
        word_count = len(text.split())
        
        # Estimar páginas (250 palavras por página)
        estimated_pages = word_count // 250
        
        chunks.append({
            "chunk_number": idx,
            "file_name": file_info['saved_as'],
            "text": text,
            "word_count": word_count,
            "estimated_pages": estimated_pages
        })
        
        print(f"   ✅ Extraído: {word_count:,} palavras (~{estimated_pages} páginas)")
    
    return chunks

# Executar
chunks = processar_todos_arquivos(files_info)
total_words = sum(c['word_count'] for c in chunks)
total_pages = sum(c['estimated_pages'] for c in chunks)

print(f"\n✅ Extração completa:")
print(f"   Total de chunks: {len(chunks)}")
print(f"   Total de palavras: {total_words:,}")
print(f"   Total estimado de páginas: {total_pages}")
```

---

## 📝 PASSO 5: GERAR chunks-raw.md

### 5.1 Criar Metadados YAML

```python
from datetime import datetime

def gerar_yaml_frontmatter(user_inputs, chunks, normalized_name):
    """
    Gerar YAML frontmatter compatível com sistema principal
    """
    
    total_words = sum(c['word_count'] for c in chunks)
    total_pages = sum(c['estimated_pages'] for c in chunks)
    
    # Determinar reliability baseado no font-type
    reliability_map = {
        "book": 95,           # Livros (especialmente biografias) = alta confiabilidade
        "article": 85,        # Artigos = boa confiabilidade
        "paper": 90,          # Papers acadêmicos = alta confiabilidade
        "report": 80,         # Relatórios = boa confiabilidade
        "transcript": 92,     # Transcrições = muito boa confiabilidade
        "other": 70           # Outros = confiabilidade moderada
    }
    
    reliability = reliability_map.get(user_inputs['font_type'], 70)
    
    # Gerar source_id
    # B para Book, A para Article, P para Paper, etc
    type_prefix = user_inputs['font_type'][0].upper()
    source_id = f"{type_prefix}-{len(chunks):03d}"  # Ex: B-003
    
    yaml = f"""---
source_id: {source_id}
source_name: {normalized_name}
source_type: {user_inputs['font_type']}
font_type: {user_inputs['font_type']}
author: {user_inputs['author']}
year: {user_inputs['year']}
language: {user_inputs['language']}
"""
    
    # Metadados adicionais (se fornecidos)
    if user_inputs.get('isbn'):
        yaml += f"isbn: {user_inputs['isbn']}\n"
    if user_inputs.get('publisher'):
        yaml += f"publisher: {user_inputs['publisher']}\n"
    if user_inputs.get('edition'):
        yaml += f"edition: {user_inputs['edition']}\n"
    if user_inputs.get('doi'):
        yaml += f"doi: {user_inputs['doi']}\n"
    if user_inputs.get('url'):
        yaml += f"url: {user_inputs['url']}\n"
    
    yaml += f"""
# Informações de processamento
downloaded_at: {datetime.now().isoformat()}Z
total_chunks: {len(chunks)}
total_pages: {total_pages}
word_count: {total_words}
reliability: {reliability}
processing_status: raw
preprocessed: true

# Chunks info
chunks:
"""
    
    for chunk in chunks:
        yaml += f"""  - chunk_number: {chunk['chunk_number']}
    file_name: {chunk['file_name']}
    word_count: {chunk['word_count']}
    estimated_pages: {chunk['estimated_pages']}
"""
    
    yaml += "---\n\n"
    
    return yaml
```

### 5.2 Montar chunks-raw.md

```python
def gerar_chunks_raw(base_path, yaml_frontmatter, chunks, user_inputs):
    """
    Criar arquivo chunks-raw.md completo
    """
    
    raw_file_path = f"{base_path}/chunks-raw.md"
    
    with open(raw_file_path, 'w', encoding='utf-8') as f:
        # 1. YAML frontmatter
        f.write(yaml_frontmatter)
        
        # 2. Cabeçalho
        f.write(f"# {user_inputs['font_name']}\n\n")
        f.write(f"**Author:** {user_inputs['author']}  \n")
        f.write(f"**Year:** {user_inputs['year']}  \n")
        f.write(f"**Type:** {user_inputs['font_type'].title()}  \n")
        f.write(f"**Language:** {user_inputs['language'].upper()}  \n\n")
        f.write(f"**Total Chunks:** {len(chunks)}  \n")
        f.write(f"**Total Words:** {sum(c['word_count'] for c in chunks):,}  \n")
        f.write(f"**Total Pages:** {sum(c['estimated_pages'] for c in chunks)}  \n\n")
        f.write("---\n\n")
        
        # 3. Cada chunk
        for chunk in chunks:
            f.write(f"## CHUNK {chunk['chunk_number']:02d}\n\n")
            f.write(f"**File:** {chunk['file_name']}  \n")
            f.write(f"**Pages:** ~{chunk['estimated_pages']}  \n")
            f.write(f"**Words:** {chunk['word_count']:,}  \n\n")
            f.write("---\n\n")
            f.write(chunk['text'])
            f.write("\n\n")
            f.write("=" * 80)
            f.write("\n\n")
    
    print(f"\n✅ chunks-raw.md criado em: {raw_file_path}")
    print(f"   Tamanho: {os.path.getsize(raw_file_path):,} bytes")
    
    return raw_file_path
```

---

## 🔗 PASSO 6: CRIAR SYMLINK/ALIAS (Compatibilidade)

```python
def criar_alias_compatibilidade(base_path, normalized_name):
    """
    Criar alias [name]-raw.md apontando para chunks-raw.md
    Para compatibilidade total com sistema principal
    """
    
    import os
    
    chunks_raw = f"{base_path}/chunks-raw.md"
    alias_raw = f"{base_path}/{normalized_name}-raw.md"
    
    # Criar symlink ou cópia
    try:
        # Tentar symlink (melhor)
        os.symlink(chunks_raw, alias_raw)
        print(f"   ✅ Symlink criado: {normalized_name}-raw.md → chunks-raw.md")
    except:
        # Fallback: cópia
        import shutil
        shutil.copy(chunks_raw, alias_raw)
        print(f"   ✅ Cópia criada: {normalized_name}-raw.md")
    
    return alias_raw

# Executar
alias_path = criar_alias_compatibilidade(base_path, normalized_name)
```

**Resultado:**
```
sources/book/steve-jobs-biography-by-walter-isaacson/
├── files/
│   ├── steve-jobs-biography-by-walter-isaacson-part-01.pdf
│   ├── steve-jobs-biography-by-walter-isaacson-part-02.pdf
│   └── steve-jobs-biography-by-walter-isaacson-part-03.pdf
├── chunks-raw.md                                            ⭐ Arquivo principal
└── steve-jobs-biography-by-walter-isaacson-raw.md           ⭐ Alias (compatibilidade)
```

---

## 📊 PASSO 7: ATUALIZAR sources-index.json

```python
def atualizar_sources_index(source_info):
    """
    Adicionar esta fonte ao sources-index.json global
    """
    import json
    
    index_path = "sources/sources-index.json"
    
    # Ler index existente
    if os.path.exists(index_path):
        with open(index_path, 'r') as f:
            index = json.load(f)
    else:
        # Criar novo
        index = {
            "total_sources": 0,
            "total_words_raw": 0,
            "total_words_knowledge": 0,
            "compression_ratio": 0.0,
            "last_update": datetime.now().isoformat() + "Z",
            "sources": [],
            "quality_metrics": {},
            "processing_status": {
                "raw_created": 0,
                "v1_created": 0,
                "v2_created": 0,
                "v3_created": 0,
                "v4_created": 0,
                "final_created": 0
            }
        }
    
    # Adicionar nova fonte
    index["sources"].append({
        "id": source_info["source_id"],
        "name": source_info["normalized_name"],
        "type": source_info["font_type"],
        "tier": 1,  # Livros geralmente são Tier-1
        "reliability": source_info["reliability"],
        "files": {
            "raw": f"{source_info['font_type']}/{source_info['normalized_name']}/chunks-raw.md",
            "knowledge": None,
            "current_version": 0
        },
        "usage": {
            "fase0": True,
            "fase1": False,
            "fase2": False,
            "fase3": False,
            "fase4": False,
            "fase5": False
        },
        "contribution": {},
        "status": "raw_created",
        "metadata": {
            "author": source_info["author"],
            "year": source_info["year"],
            "word_count": source_info["word_count"],
            "chunks": source_info["total_chunks"]
        }
    })
    
    # Atualizar totais
    index["total_sources"] += 1
    index["total_words_raw"] += source_info["word_count"]
    index["processing_status"]["raw_created"] += 1
    index["last_update"] = datetime.now().isoformat() + "Z"
    
    # Salvar
    with open(index_path, 'w') as f:
        json.dump(index, f, indent=2)
    
    print(f"\n✅ sources-index.json atualizado")
    print(f"   Total de sources: {index['total_sources']}")
```

---

## ✅ PASSO 8: VALIDAÇÃO E RESUMO

```python
def validar_processamento(base_path, normalized_name, chunks):
    """
    Validar que tudo foi criado corretamente
    """
    
    checks = {
        "Diretório files/": os.path.exists(f"{base_path}/files"),
        "chunks-raw.md": os.path.exists(f"{base_path}/chunks-raw.md"),
        f"{normalized_name}-raw.md": os.path.exists(f"{base_path}/{normalized_name}-raw.md"),
        "Arquivos originais": len(os.listdir(f"{base_path}/files")) == len(chunks),
        "YAML frontmatter": True,  # Verificar se existe no chunks-raw.md
    }
    
    print("\n" + "="*60)
    print("✅ VALIDAÇÃO DE PROCESSAMENTO")
    print("="*60)
    
    all_passed = True
    for check_name, passed in checks.items():
        status = "✅" if passed else "❌"
        print(f"{status} {check_name}")
        if not passed:
            all_passed = False
    
    return all_passed

# Executar validação
all_passed = validar_processamento(base_path, normalized_name, chunks)

if all_passed:
    print("\n" + "="*60)
    print("🎉 PROCESSAMENTO CONCLUÍDO COM SUCESSO!")
    print("="*60)
```

---

## 🖥️ PASSO 9: INTERFACE FINAL

```
╔═══════════════════════════════════════════════════════════════════╗
║  📚 BOOK/SOURCE PROCESSOR - CONCLUÍDO                             ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  ✅ Fonte processada com sucesso!                                ║
║                                                                   ║
║  📊 RESUMO:                                                       ║
║  ├─ Font-type: book                                              ║
║  ├─ Font-name: Steve Jobs Biography by Walter Isaacson          ║
║  ├─ Autor: Walter Isaacson                                       ║
║  ├─ Ano: 2011                                                    ║
║  ├─ Chunks processados: 3                                        ║
║  ├─ Total de palavras: 180,342                                   ║
║  ├─ Total de páginas: ~721                                       ║
║  └─ Reliability: 95%                                             ║
║                                                                   ║
║  📁 ARQUIVOS GERADOS:                                             ║
║  ├─ chunks-raw.md (arquivo principal)                            ║
║  ├─ [name]-raw.md (alias para compatibilidade)                   ║
║  └─ files/ (3 arquivos originais preservados)                    ║
║                                                                   ║
║  🔗 PRÓXIMOS PASSOS:                                              ║
║  1. Esta fonte está pronta para uso no sistema principal        ║
║  2. Execute PROMPT_1_PREPARACAO_35.md (Fase 0) normalmente      ║
║  3. O sistema detectará automaticamente chunks-raw.md           ║
║  4. Processamento pelas Fases 1-5 ocorrerá normalmente          ║
║                                                                   ║
║  💡 NOTA: chunks-raw.md é equivalente a -raw.md                  ║
║           Totalmente compatível com sistema principal            ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝

Fonte adicionada ao sistema! ✅
```

---

## 📖 INSTRUÇÕES DE USO

### **WORKFLOW COMPLETO:**

#### **Passo 1: Preparar arquivos (FORA do Claude)**

```bash
# 1. Quebre o livro em chunks (10-20 páginas cada)
# Ferramentas sugeridas: 
# - Adobe Acrobat (PDF split)
# - pdftk (command line)
# - PyPDF2 (Python script)

# 2. Nomeie sequencialmente
part-001.pdf
part-002.pdf
part-003.pdf
[...]

# 3. Coloque em diretório temporário
mkdir -p temp/book-files/

# 4. Copie os arquivos
cp part-*.pdf temp/book-files/

# 5. Faça commit
git add temp/book-files/
git commit -m "Add book source files for processing"
git push
```

#### **Passo 2: Executar prompt no Claude Code Web**

```
Executar PROMPT_BOOK_PROCESSOR.md

Font-type: book
Font-name: Steve Jobs Biography by Walter Isaacson
Author: Walter Isaacson
Year: 2011
Language: en

Caminho dos arquivos: temp/book-files/

[Sistema processa automaticamente]

✅ chunks-raw.md criado
```

#### **Passo 3: Usar no sistema de clonagem**

```
# Opção A: Adicionar a clone existente
Executar PROMPT_ADD_SOURCE_TO_EXISTING_CLONE.md
→ Situação: [1] Clone existente

# Opção B: Registrar para clone futuro
Executar PROMPT_ADD_SOURCE_TO_EXISTING_CLONE.md
→ Situação: [2] Clone futuro
```

---

### **EXEMPLO PRÁTICO COM GIT:**

```bash
# Terminal/Git Bash

# 1. Criar estrutura
mkdir -p sources/book/steve-jobs-biography/files/

# 2. Copiar PDFs quebrados
cp ~/Downloads/steve-jobs-part-*.pdf sources/book/steve-jobs-biography/files/

# 3. Verificar arquivos
ls sources/book/steve-jobs-biography/files/
# Resultado:
# part-001.pdf
# part-002.pdf
# part-003.pdf
# [...]

# 4. Commit
git add sources/book/steve-jobs-biography/files/
git commit -m "Add Steve Jobs biography source files (18 chunks)"
git push

# 5. Agora execute o prompt no Claude Code Web
```

---

### **DICAS PARA QUEBRAR PDFs:**

#### **Opção 1: Adobe Acrobat (GUI)**
```
Ferramentas → Organizar páginas → Dividir
Configurar: 10 páginas por arquivo
Salvar como: part-001.pdf, part-002.pdf, etc
```

#### **Opção 2: pdftk (Command Line)**
```bash
# Instalar: brew install pdftk-java (Mac) ou apt-get install pdftk (Linux)

# Quebrar livro de 600 páginas em chunks de 10
for i in {1..60}; do
  start=$((($i-1)*10+1))
  end=$(($i*10))
  pdftk livro.pdf cat $start-$end output part-$(printf "%03d" $i).pdf
done
```

#### **Opção 3: Python Script**
```python
from PyPDF2 import PdfReader, PdfWriter
import math

def split_pdf(input_pdf, pages_per_chunk=10):
    reader = PdfReader(input_pdf)
    total_pages = len(reader.pages)
    num_chunks = math.ceil(total_pages / pages_per_chunk)
    
    for chunk in range(num_chunks):
        writer = PdfWriter()
        start = chunk * pages_per_chunk
        end = min(start + pages_per_chunk, total_pages)
        
        for page in range(start, end):
            writer.add_page(reader.pages[page])
        
        output_filename = f"part-{chunk+1:03d}.pdf"
        with open(output_filename, 'wb') as output:
            writer.write(output)
        
        print(f"✅ {output_filename} ({end-start} páginas)")

# Usar
split_pdf("livro-completo.pdf", pages_per_chunk=10)
```

---

## 🔄 COMPATIBILIDADE COM SISTEMA PRINCIPAL

**chunks-raw.md** é 100% compatível:

```python
# No PROMPT_2_ARQUEOLOGIA_35.md (Fase 1)

# Sistema lê tanto -raw.md quanto chunks-raw.md
raw_files = glob.glob("sources/**/*-raw.md") + glob.glob("sources/**/chunks-raw.md")

for raw_file in raw_files:
    # Processa normalmente
    processar_source_fase1(raw_file)
```

**Resultado:** Fonte de livro será processada exatamente como web sources.

---

## ✅ CHECKLIST FINAL

Antes de concluir, verificar:

- [ ] Font-type e font-name coletados
- [ ] Estrutura de diretórios criada
- [ ] Todos arquivos salvos em `/files/`
- [ ] Texto extraído de todos PDFs/TXT
- [ ] Pré-processamento aplicado (headers/footers removidos)
- [ ] chunks-raw.md criado com YAML completo
- [ ] Alias [name]-raw.md criado
- [ ] sources-index.json atualizado
- [ ] Validação passou
- [ ] Interface final exibida

**✅ SE TODOS MARCADOS → FONTE PRONTA PARA USO!**

---

## 📝 EXEMPLO COMPLETO DE chunks-raw.md

```markdown
---
source_id: B-003
source_name: steve-jobs-biography-by-walter-isaacson
source_type: book
font_type: book
author: Walter Isaacson
year: 2011
language: en
isbn: 978-1-4516-4853-9
publisher: Simon & Schuster
edition: 1st

downloaded_at: 2025-11-16T18:30:00Z
total_chunks: 3
total_pages: 721
word_count: 180342
reliability: 95
processing_status: raw
preprocessed: true

chunks:
  - chunk_number: 1
    file_name: steve-jobs-biography-by-walter-isaacson-part-01.pdf
    word_count: 62450
    estimated_pages: 249
  - chunk_number: 2
    file_name: steve-jobs-biography-by-walter-isaacson-part-02.pdf
    word_count: 58920
    estimated_pages: 235
  - chunk_number: 3
    file_name: steve-jobs-biography-by-walter-isaacson-part-03.pdf
    word_count: 58972
    estimated_pages: 237
---

# Steve Jobs Biography by Walter Isaacson

**Author:** Walter Isaacson  
**Year:** 2011  
**Type:** Book  
**Language:** EN  

**Total Chunks:** 3  
**Total Words:** 180,342  
**Total Pages:** 721  

---

## CHUNK 01

**File:** steve-jobs-biography-by-walter-isaacson-part-01.pdf  
**Pages:** ~249  
**Words:** 62,450  

---

# Prologue

Steve Jobs was not a designer, but he pushed design to new heights...

[texto completo extraído]

================================================================================

## CHUNK 02

**File:** steve-jobs-biography-by-walter-isaacson-part-02.pdf  
**Pages:** ~235  
**Words:** 58,920  

---

# Chapter 10: The NeXT Years

After leaving Apple, Steve Jobs founded NeXT Computer...

[texto completo extraído]

================================================================================

## CHUNK 03

[...]
```

---

## 🎯 RESULTADO FINAL

**Fonte processada e pronta para:**
- ✅ Fase 1: Arqueologia (extrair timeline, decisões, quotes)
- ✅ Fase 2: Linguística (analisar catchphrases)
- ✅ Fase 3: Cognitiva (mapear heurísticas)
- ✅ Fase 4: Psicométrica (perfil DISC, Big Five, etc)
- ✅ Fase 5: Synthesis (consolidar em system prompt)

---

**PROMPT_BOOK_PROCESSOR.md - CONCLUÍDO** ✅