---
title: "Meu blog virou app: PWA instalável e APK Android"
date: 2027-01-01
lastmod: 2027-01-02
draft: false
description: "O karllos.log agora é um PWA instalável e também tem APK Android. Como fiz os dois, a diferença entre eles e qual vale mais a pena pra um blog."
tags: ["pwa", "android", "capacitor", "hugo", "web", "projetos"]
categories: ["Projetos"]
author: "Karllos"
showToc: true
TocOpen: true
summary: "O karllos.log virou app de dois jeitos: PWA instalável pelo navegador e APK Android. Conto como fiz e qual faz mais sentido pra um blog."
cover:
  image: "/karllos.log/img/blog-app.png"
  alt: "karllos.log como app: PWA e APK Android"
---

Depois que o [Planner Universitário](/karllos.log/posts/planner-universitario/)
ganhou um APK, veio a pergunta óbvia: **dá pro blog ser um app também?**

Dá. E fiz logo dos dois jeitos possíveis: **PWA instalável** e **APK Android**.
Aqui conto como cada um funciona e qual eu recomendo pra um blog.

## Jeito 1: PWA instalável

PWA (Progressive Web App) é o próprio site com duas peças a mais:

- Um **manifest** (`manifest.webmanifest`), que diz pro navegador o nome do
  app, o ícone, as cores e que ele deve abrir em tela cheia, sem barra de
  endereço.
- Um **service worker** (`sw.js`), um script que fica entre o site e a rede
  e guarda em cache o que você já visitou.

Com isso, abrindo o blog no Chrome do celular, aparece a opção de
**instalar**: vai um ícone "k.log" pra tela inicial, abre em tela cheia igual a
app nativo, e os posts que você já leu continuam acessíveis **offline**.

O melhor: é o site de verdade. Post novo aparece na hora, sem atualizar nada.

## Jeito 2: APK Android

O APK foi feito com **Capacitor**, o mesmo esquema do Planner: um app Android
de verdade, com ícone próprio, que por dentro carrega o site ao vivo numa
WebView em tela cheia. O build roda no GitHub Actions e o arquivo fica num
link fixo:

📱 [Baixar o APK do karllos.log](https://github.com/karll0s/karllos.log/releases/download/android/simples-nerd.apk)

Como ele carrega o site ao vivo em vez de embutir os posts, também está
sempre atualizado — o preço é precisar de internet, igual navegar no site.

O app também avisa dentro dele quando sai uma versão nova do APK.

Um detalhe honesto: o APK é assinado com chave de debug, que muda a cada
build. Se um dia eu gerar uma versão nova, atualizar pode exigir desinstalar
antes. Sem perda: é só o site, não tem dado local.

## Qual vale mais a pena?

Pra um **blog**, o PWA ganha fácil:

- Instala em segundos, sem baixar arquivo nem liberar "fontes desconhecidas".
- Sempre atualizado, com leitura offline do que já foi visitado.
- Funciona em qualquer plataforma, não só Android.

O APK faz sentido se você quer o arquivo pra distribuir, ou simplesmente
gosta de ter o app "de verdade" instalado. Como os dois custam pouco pra
manter — o APK recompila no CI quando eu disparo o workflow —, deixei os dois no ar.

## Como foi feito

- Ícones navy/teal gerados nas medidas que o Android pede (192, 512 e
  maskable).
- Service worker simples: páginas com *network-first* (busca a versão nova e
  cai pro cache se estiver offline) e assets com *cache-first*.
- Capacitor com `server.url` apontando pro blog publicado, compilado no
  GitHub Actions e publicado numa release fixa do repositório.

O código todo está no [repositório do blog](https://github.com/karll0s/karllos.log).
Se instalar aí, me conta o que achou. ☕
