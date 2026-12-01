# Paris Saint-Germain — Site Educativo

Site estático com 5 páginas sobre o Paris Saint-Germain (PSG), feito apenas com **HTML** e **CSS**.

## Páginas

| Página | Arquivo | Conteúdo |
|--------|---------|----------|
| Início | `index.html` | Apresentação do clube e destaques |
| História | `historia.html` | Origem, evolução e marcos |
| Elenco | `elenco.html` | Principais jogadores e posições |
| Títulos | `titulos.html` | Conquistas nacionais e internacionais |
| Estádio | `estadio.html` | Parc des Princes |

## Características

- HTML semântico (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Boas práticas de acessibilidade (skip link, `aria-current`, `aria-label`, `scope` em tabelas, foco visível)
- CSS próprio, organizado com variáveis e responsivo
- Sem JavaScript

## Como visualizar

Abra o arquivo `index.html` no navegador ou use um servidor local:

```bash
# Exemplo com Python
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Estrutura

```
psg-site/
├── index.html
├── historia.html
├── elenco.html
├── titulos.html
├── estadio.html
├── css/
│   └── style.css
└── README.md
```

## Créditos

Projeto educativo. Não é o site oficial do Paris Saint-Germain.
