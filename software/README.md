# UrbanMind Software

Independent software development · Desenvolvimento independente de software

[Back to the research portfolio / Voltar ao portfólio de pesquisa](../README.md)

This is the catalog of an independent software initiative, separate from the public policy and data science research portfolio. Projects begin as personal tools and experimental prototypes. Inclusion here does not imply public availability, production readiness or a commercial release.

Esta é a área de catalogação de aplicativos independentes, separada do portfólio de ciência de dados e políticas públicas. Os projetos começam como ferramentas pessoais e protótipos experimentais. A inclusão neste catálogo não implica disponibilidade pública, maturidade comercial ou publicação definitiva.

## Product catalog / Catálogo de produtos

| Product / Produto | Platform / Plataforma | Scope / Finalidade | Planned repository / Repositório previsto | Stage / Etapa |
|---|---|---|---|---|
| Vita Silentium PRO | Android | Educational wellness and interval timer / Bem-estar educativo e cronômetro | `vita-silentium-pro` | Personal testing / Teste pessoal |
| TimeLounge | Web / Mobile | Offline travel pastimes / Passatempos offline para viajantes | `timelounge` | Prototype / Protótipo |
| UrbanMind Calculator | Desktop | Scientific calculator / Calculadora científica | `urbanmind-calculator` | Personal testing / Teste pessoal |
| Music Player | Android | Local audio player / Reprodutor de áudio local | `urbanmind-music-player` | Development / Desenvolvimento |
| Friends Challenge | Mobile | Social challenges / Desafios entre amigos | `friends-challenge` | Concept / Concepção |
| UrbanMind POS | Desktop | Small business point of sale / Gestão comercial e PDV | `urbanmind-pos` | Prototype / Protótipo |

These are proposed repository names, not download links. No product is published through this catalog yet. / Estes são nomes propostos, não links para download. Nenhum produto foi publicado por meio deste catálogo até o momento.

## Repository architecture / Arquitetura dos repositórios

Each product will have its own Git repository and release history. / Cada produto terá seu próprio repositório Git e histórico de versões.

```text
product-name/
├── README.md
├── CHANGELOG.md
├── LICENSE             # after rights and license review
├── PRIVACY.md          # when applicable
├── SECURITY.md
├── .gitignore
├── src/                # or platform-native project layout
├── assets/
├── docs/
├── screenshots/
├── tests/
└── scripts/
```

Platform-specific conventions take precedence over this example. Installable binaries should be attached to versioned GitHub Releases, not committed repeatedly to source history.

As convenções de cada plataforma têm precedência sobre o exemplo. Os instaladores devem ser anexados a versões do GitHub Releases, não gravados repetidamente no histórico do código.

## Publication checklist / Checklist de publicação

- Document actual test coverage and known limitations. / Documentar os testes efetivamente realizados e limitações.
- Keep reproducible build instructions, dependency versions and release notes. / Manter instruções de compilação, versões de dependências e notas de lançamento.
- Verify license and rights to third-party content, including illustrations, before public distribution. / Conferir licenças e direitos sobre conteúdo de terceiros, inclusive ilustrações, antes de distribuir.
- Never commit credentials, signing keys, personal records, exported backups or private logs. / Nunca publicar credenciais, chaves de assinatura, registros pessoais, backups ou logs privados.
- Review health, privacy and security claims before distribution where applicable. / Revisar alegações de saúde, privacidade e segurança quando aplicável.
- Keep tested releases and document checksums for downloadable installers. / Preservar versões testadas e documentar hashes dos instaladores.
- Start with private repositories if a product is intended solely for personal use. / Começar com repositórios privados quando o produto se destinar apenas ao uso pessoal.

## Institutional boundary / Separação institucional

UrbanMind Software is a proposed organizational home for these products. Until a separate GitHub organization is created, this catalog remains the entry point within the personal profile repository. Existing research repositories remain untouched.

UrbanMind Software é a proposta de espaço organizacional para os produtos. Até a criação de uma organização independente no GitHub, este catálogo será o ponto de entrada no repositório de perfil pessoal. Os repositórios de pesquisa permanecem intactos.
