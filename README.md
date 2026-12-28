# IC — Física e Cosmologia Computacional

Repositório da minha Iniciação Científica em Física / Cosmologia Computacional, estruturado para manter no mesmo histórico Git:

- **Notas e registros científicos** editados no Obsidian e publicados automaticamente na web com **Quartz v5** via GitHub Pages.
- **Códigos e algoritmos numéricos** em C/C++ (CMake/GCC) e Python, isolados em uma pasta dedicada.

## Estrutura do repositório

```text
.
├── .github/workflows/deploy.yml   # Pipeline de build (Quartz v5) e deploy no GitHub Pages
├── content/                       # Notas Markdown (Obsidian) publicadas no site
│   ├── index.md                   # Página inicial do caderno
│   ├── reunioes/                  # Atas e registros de orientação
│   └── derivacoes/                # Deduções analíticas e notas teóricas
├── source/                        # Códigos-fonte, simulações e scripts (não publicados no site)
├── quartz.config.yaml             # Configuração enxuta do Quartz v5 (herda padrões via extends: default)
└── .gitignore                     # Regras para C/C++, CMake, Python, Obsidian e sistema
```

## Publicação (GitHub Pages)

O site é gerado automaticamente pelo GitHub Actions usando [`quartz-community/action@v1`](https://github.com/quartz-community/action) (sem clonar o código-fonte do Quartz dentro deste repositório) sempre que há `push` na branch `main` ou disparo manual via **Actions → workflow_dispatch**.

Após ativar o GitHub Pages com **Source: GitHub Actions** nas configurações do repositório, o site ficará disponível em:

```text
https://<seu-usuario>.github.io/<nome-do-repositorio>/
```

## Uso local

- **Notas (`content/`):** abra a pasta `content/` (ou a raiz do repositório) como vault no Obsidian para editar as notas em Markdown com suporte a wikilinks e LaTeX.
- **Códigos (`source/`):** desenvolva seus projetos C/C++ e Python dentro de `source/` seguindo as orientações em [`source/README.md`](./source/README.md).
