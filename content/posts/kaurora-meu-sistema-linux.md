---
title: "kaurora: meu sistema Linux pessoal"
date: 2027-01-01
lastmod: 2027-01-02
draft: false
tags: ["linux", "kde", "aurora", "universal-blue", "bluebuild", "sistemas-atomicos"]
categories: ["Linux"]
author: "Karllos"
showToc: true
TocOpen: true
summary: "Como criei o kaurora, minha imagem pessoal do Aurora (Universal Blue) com KDE, variantes empilháveis e identidade própria."
cover:
  image: "/karllos.log/img/kaurora.png"
  alt: "kaurora"
---

Sempre gostei de deixar o sistema do meu jeito, mas também queria parar de
configurar tudo de novo a cada instalação. A solução que encontrei foi criar
minha própria imagem do sistema: o **kaurora**.

## O que é

O kaurora é uma imagem pessoal baseada no [Aurora](https://getaurora.dev),
do projeto Universal Blue — um sistema atômico/imutável com KDE Plasma,
atualizado como imagem de contêiner (bootc/ostree). Uso o
[BlueBuild](https://blue-build.org) para montar a imagem e o GitHub Actions
para construí-la e publicá-la automaticamente.

Na prática: meu notebook atualiza sozinho para a imagem nova, e se algo
quebrar, volto para a versão anterior no menu de boot.

## Empilhável

A parte que mais gosto é a organização em camadas:

```
receita = canal (estável / mais recente / DX) + comum + host + perfil
```

- **comum**: tudo que compartilho entre máquinas — aplicativos, identidade,
  ajustes de energia, snapshots
- **host**: o específico de cada máquina (hoje, meu ThinkPad T14)
- **perfil/dotfiles**: minhas configurações pessoais (chezmoi opcional, pra quem quiser ligar)

Isso gera seis variantes publicadas, e adicionar uma máquina nova é só
criar um arquivo de host.

## O que vem dentro

- zsh com Oh My Zsh e Powerlevel10k, JetBrainsMono Nerd Font no sistema todo
- Papirus-Dark, cursor Bibata, Konsole como terminal padrão
- TLP automático para bateria, zram com 50% da RAM
- Snapshots semanais da home com Btrfs
- Aplicativos Flatpak já configurados (Spotify, VS Code, Steam, OBS...)
- Identidade própria: logo, tela de splash, Plymouth com a logo do firmware
  do notebook e paleta de cores sincronizada

## Como testar

Quem já usa Aurora ou outro sistema Universal Blue pode trocar com um comando:

```bash
sudo bootc switch --transport registry ghcr.io/karll0s/kaurora:latest
sudo reboot
```

O código e a documentação estão em
[github.com/karll0s/kaurora](https://github.com/karll0s/kaurora).

Ainda é um projeto pessoal, feito para o meu uso — mas documentado para
qualquer pessoa (ou IA) entender e adaptar.
