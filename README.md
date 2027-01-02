# karllos.log

Meu blog pessoal sobre Linux, KDE, sistemas atômicos e qualquer outra coisa que me interesse — simples e
direto, do jeito que gosto de escrever.

🌐 **No ar:** https://karll0s.github.io/karllos.log/

## Posts atuais

- [kaurora: meu sistema Linux pessoal](https://karll0s.github.io/karllos.log/posts/kaurora-meu-sistema-linux/) — o sistema atômico/imutável com KDE que eu construo sobre o Aurora (Universal Blue).
- [Planner Universitário: o app que fiz pra organizar minha faculdade](https://karll0s.github.io/karllos.log/posts/planner-universitario/) — o app web e Android (APK) de matérias, horários, tarefas e notas.
- [Meu blog virou app: PWA instalável e APK Android](https://karll0s.github.io/karllos.log/posts/blog-virou-app/) — o blog como app de dois jeitos, e qual vale mais a pena.
- [Guia Completo de Instalação do Arch Linux](https://karll0s.github.io/karllos.log/posts/guia-instalacao-arch-linux/) — instalação manual do Arch, atualizada para 2027.

## Como o blog é

- [Hugo](https://gohugo.io/) (versão fixada no deploy: 0.174.0) com o tema
  [PaperMod](https://github.com/adityatelange/hugo-PaperMod) vendorizado em
  `themes/PaperMod`, com ajustes próprios de compatibilidade e visual.
- Tema escuro navy/teal, **mobile-first**, com busca, páginas de Tags e
  Arquivo, RSS e menu Posts / Tags / Arquivo / Buscar / Sobre.
- Posts em Markdown em `content/posts/`, imagens em `static/img/`.
- Publicação automática: todo push na `main` dispara o workflow de deploy,
  que compila com Hugo e publica no GitHub Pages (limpando o destino a cada
  build, para post apagado não continuar no ar).

## App (PWA e Android)

O blog é um **PWA instalável**: pelo navegador do celular, use "Adicionar à
tela inicial" / "Instalar app" para ter o karllos.log com ícone próprio, tela
cheia e leitura offline dos posts já visitados.

Também há um **APK Android** (Capacitor, carrega o site ao vivo, sempre
atualizado, com aviso dentro do app quando sai versão nova):
[baixar o APK](https://github.com/karll0s/karllos.log/releases/download/android/simples-nerd.apk).
Ele é assinado com a chave de debug do CI, então ao atualizar pode ser
preciso desinstalar a versão anterior antes.

## Estrutura

```
content/posts/    os posts (Markdown)
content/sobre.md  página Sobre
static/img/       capas e imagens dos posts
static/           manifest e service worker do PWA, favicons
layouts/          ajustes próprios sobre o tema (head, rodapé)
themes/PaperMod/  tema (vendorizado, com ajustes)
hugo.toml         configuração do site (pt-BR)
.github/workflows/  deploy automático (e build do APK)
```

## Rodar localmente

Pré-requisito: [Hugo](https://gohugo.io/installation/) (a versão do deploy é
a 0.174.0; versões muito diferentes podem quebrar o tema).

```bash
git clone https://github.com/karll0s/karllos.log.git
cd karllos.log
hugo server -D
```

Depois abra http://localhost:1313/karllos.log/.

## Novo post

Crie um Markdown em `content/posts/` com o front matter dos posts existentes
(título, data, descrição, tags e capa em `static/img/`), commite e dê push na
`main` — o deploy publica sozinho.
