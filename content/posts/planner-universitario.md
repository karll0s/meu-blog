---
title: "Planner Universitário: o app que fiz pra organizar minha faculdade"
date: 2027-01-01
lastmod: 2027-01-02
draft: false
description: "Como criei o Planner Universitário, um app web e Android pra organizar matérias, horários, tarefas e notas — e a reorganização mobile-first que fiz nele."
tags: ["react", "firebase", "web", "android", "produtividade", "projetos"]
categories: ["Projetos"]
author: "Karllos"
showToc: true
TocOpen: true
summary: "Um app web e Android pra organizar a vida na faculdade: matérias, horários, tarefas e notas num lugar só, pensado primeiro pro celular."
cover:
  image: "/karllos.log/img/planner.png"
  alt: "Planner Universitário"
---

Quem faz faculdade sabe: matéria, horário, tarefa, prova, nota... cada coisa
num lugar, e a cabeça tentando juntar tudo. Eu cansei de depender de planilha
e bloco de notas, então fiz meu próprio app: o **Planner Universitário**.

Ele está no ar em
[karll0s.github.io/planner-universitario](https://karll0s.github.io/planner-universitario/),
tem [APK pra Android](https://github.com/karll0s/planner-universitario/releases/download/android/planner-universitario.apk)
e o código é aberto no
[GitHub](https://github.com/karll0s/planner-universitario).

## O que ele faz

- **Matérias** — cadastro das disciplinas do semestre, com busca.
- **Horários** — a grade de aulas da semana; no celular, um seletor de dias
  com a lista de aulas do dia, sem precisar arrastar pro lado.
- **Tarefas** — trabalhos e prazos, com busca, alerta de atrasadas e as
  próximas entregas logo na tela inicial.
- **Notas** — registro e edição das notas por matéria.
- **Início pelo seu dia** — a tela principal abre com as aulas de hoje e o
  que vence em seguida, não com estatística. Estatística foi pro fim da
  página, onde ela pertence.

Cada usuário tem sua conta e seus dados ficam isolados: as regras do banco
garantem que ninguém acessa o documento de outra pessoa.

## Como ele é

{{< figure src="/karllos.log/img/planner-inicio.png" width="280" caption="Início: o dia primeiro" >}}

{{< figure src="/karllos.log/img/planner-horarios.png" width="280" caption="Horários por dia, sem arrastar pro lado" >}}

{{< figure src="/karllos.log/img/planner-tarefas.png" width="280" caption="Tarefas com atrasadas em destaque" >}}

## A stack

O planner é um app web feito com **React 19 + Vite**, com
**Firebase** por trás: Authentication pro login e Firestore como banco de
dados. O deploy é automático via GitHub Actions pro GitHub Pages — deu push,
o site atualiza.

Não tem servidor próprio pra manter, não tem custo de hospedagem, e consigo
abrir de qualquer lugar: no notebook em casa ou no celular no caminho pra
faculdade.

E agora ele também é um **app Android de verdade**: empacotei o mesmo código
com [Capacitor](https://capacitorjs.com/) e o APK é compilado
pelo GitHub Actions (workflow manual ou tag de versão), publicado na
[release do repositório](https://github.com/karll0s/planner-universitario/releases/tag/android).
É o mesmo app, com a mesma conta e os mesmos dados sincronizando entre o
site e o celular — e ele avisa dentro do app quando sai uma versão nova
do APK. Por enquanto o APK é assinado com a chave de debug do CI
(atualizar pode pedir desinstalar antes, sem perder os dados); assinatura de
release e Play Store ficam pra depois.

## De "UFC Planner" pra "Planner Universitário"

O app nasceu com o nome da minha universidade, mas nada nele é específico da
UFC: qualquer estudante pode usar. Então troquei o nome pra **Planner
Universitário** e aproveitei pra fazer a maior reorganização desde que ele
existe.

O problema era simples: ele era um layout de desktop (sidebar + grade de
horários larga) espremido no celular — e é no celular que eu mais uso.
A reorganização foi **mobile-first**:

- **Navegação inferior fixa** no celular (Início, Horários, Tarefas, Matérias
  e "Mais"), do jeito que o polegar espera. No desktop, a sidebar continua.
- **Horários legíveis** sem rolagem horizontal.
- **Botões e formulários grandes**, feitos pra toque, não pra mouse.
- **Manifest de PWA**, pra adicionar na tela inicial do celular e abrir como
  app.

Também corrigi uns bugs chatos pelo caminho — um redirecionamento errado no
login e um loop de escrita no Firestore que eu nem sabia que existia.

## Por que fazer o meu em vez de usar um pronto?

Porque organizar a faculdade do meu jeito, com as telas que fazem sentido pra
mim, vale mais que um app genérico cheio de recurso que eu não uso. E de
quebra é um projeto real pra praticar React, Firebase e deploy contínuo —
bem melhor que tutorial.

Se você também estuda e quer testar, é só
[criar uma conta](https://karll0s.github.io/planner-universitario/) no site ou
[baixar o APK](https://github.com/karll0s/planner-universitario/releases/download/android/planner-universitario.apk)
pro Android. E se tiver ideia de melhoria, o repositório está aberto.
