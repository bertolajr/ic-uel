# Códigos e Algoritmos (`source/`)

Esta pasta reúne os códigos-fonte, algoritmos numéricos, simulações e scripts de análise desenvolvidos ao longo da Iniciação Científica em Física / Cosmologia Computacional.

> Esta pasta é versionada no Git junto com o restante do repositório, mas **não é publicada** no site do Quartz (que lê apenas `content/`).

## Organização sugerida

Agrupe cada estudo, método numérico ou experimento em sua própria subpasta, por exemplo:

```text
source/
├── <nome-do-experimento-cpp>/
│   ├── CMakeLists.txt
│   ├── src/
│   └── README.md
└── <nome-do-script-python>/
    ├── main.py
    └── requirements.txt
```

## Boas práticas de build e versionamento

- **C/C++ (CMake/GCC):** faça builds fora da árvore de código em uma pasta `build/` (ex.: `cmake -S . -B build && cmake --build build`). O `.gitignore` da raiz já ignora `build/`, arquivos objeto (`*.o`, `*.obj`), executáveis (`*.exe`, `*.out`) e artefatos do CMake.
- **Python:** crie ambientes virtuais em `.venv/` (também ignorado pelo `.gitignore`) e registre dependências em `requirements.txt` ou `pyproject.toml`.
- **Dados pesados:** evite commitar saídas volumosas de simulações (tabelas grandes, binários ou figuras geradas automaticamente); mantenha aqui o código capaz de reproduzi-las.
