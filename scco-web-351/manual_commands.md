# 📘 MANUAL DE COMANDOS - SCCO v3.5

## ESTRUTURA BASE
```
clone-web/[nome]-[session]/
├── .config/ (target.json + progress.json)
├── sources/ (raw → v1 → v2 → v3 → v4 → final)
└── faseX_nome/ (outputs + .checkpoint.json)
```

## EXECUÇÃO SEQUENCIAL
```bash
1. /iniciar [Nome do Alvo] [objetivo]
2. /fase0-mapear          # Mapeia todas as fontes disponíveis
3. /fase1-arqueologia     # Extrai timeline + decisões críticas
4. /fase2-linguistica     # Mapeia padrões de comunicação
5. /fase3-cognicao        # Arquitetura mental + heurísticas
6. /fase4-psicometria     # DISC + Enneagram + MBTI + Big5
7. /fase5-synthesis       # Gera system_prompt_FINAL.md
```

## COMANDOS ESSENCIAIS DURANTE FASES
- `[C]` - Continuar próxima fase
- `[R]` - Refinar fase atual
- `[V]` - Ver progresso completo
- `[A]` - Abortar sessão

## GESTÃO DE FONTES
```bash
/adicionar-source [arquivo] [categoria] [confiabilidade]
/enriquecer-source [nome] [fase]  # Adiciona camada (v1→v2→v3→v4)
```

Sistema SEMPRE pausa entre fases aguardando seu comando.