# epilef-azuos.github.io
 
Portfólio de **Felipe Assis de Souza**, desenvolvedor .NET Pleno (APIs, integrações e mensageria).
 
**Acesse:** [epilef-azuos.github.io](https://epilef-azuos.github.io)
 
## O que tem no site
 
- **Sobre e competências:** experiência em plataformas SaaS de RH e Admissão Digital, integrações, SQL Server e mensageria.
- **Projetos:** FreightHub (em desenvolvimento), OrderEngine, Users API, Data Access Bench (em desenvolvimento), NanoLink e SmartExchange, cada um com descrição, tecnologias e link para o repositório.
- **Experiência:** linha do tempo profissional.
- **Contato:** e-mail, LinkedIn, GitHub e currículo em PDF.
- **Diagrama animado** do fluxo do OrderEngine (idempotência, Outbox, RabbitMQ e worker).
 
## Como foi feito
 
- Um único `index.html`, com HTML semântico, CSS próprio e um pouco de JavaScript puro. Não há build nem dependências.
- Tema claro e escuro: segue o sistema e lembra a escolha manual.
- Responsivo, com foco visível no teclado, e respeita a preferência de movimento reduzido.
- Prévia de compartilhamento (Open Graph) com imagem para LinkedIn e WhatsApp.
- Publicado pelo GitHub Pages a partir da branch `main`.
 
## Estrutura
 
```text
epilef-azuos.github.io/
├── index.html                  # Página completa (estrutura, estilos e scripts)
├── curriculo-felipe-assis.pdf  # Currículo para download
├── og-image.png                # Imagem de prévia ao compartilhar o link (1200×627)
└── README.md
```
 
## Rodar localmente
 
Abra o `index.html` no navegador, ou sirva a pasta:
 
```bash
python -m http.server 8000
# http://localhost:8000
```
 