# 🌳 SkillForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/skillforge/actions/workflows/ci.yml/badge.svg)

**Editor de árvore de habilidades para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça da família Forge que define **como o herói progride** — o CharForge cria os personagens, o BossForge os inimigos, e o SkillForge as habilidades que ligam os dois.

![Demo](assets/demo.gif)

## ✨ O que ele faz

- **Editor de habilidades** — nome, descrição, ramo, tipo, ícone, custo em pontos por rank, rank máximo, nível mínimo, pré-requisito, efeito (ATQ/DEF/VEL/HP/MP/Crítico) com valor por rank, mana e recarga.
- **4 ramos** (Combate, Magia, Suporte, Furtivo), **3 tipos** (ativa, passiva, ultimate) e **8 ícones pixel art 16×16 desenhados por código** (espada, chama, gelo, raio, cura, escudo, flecha, veneno), todos distintos.
- **Árvore visual** — as habilidades se organizam por profundidade do pré-requisito, com linhas ligando quem desbloqueia quem; clicar num nó seleciona para editar.
- **Proteção contra ciclos** — o seletor de pré-requisito nunca oferece a própria habilidade nem seus descendentes, e a importação recusa árvores com ciclo.
- **Testar build** — escolha o nível do personagem (1 ponto por nível), clique nas habilidades para investir ranks e veja os bônus somados; pré-requisito, nível mínimo, rank máximo e pontos são validados, com registro de cada passo e devolução de rank pelo botão direito (sem quebrar dependências).
- **Estatísticas** — total de habilidades, custo para maximizar a árvore inteira e cadeia mais longa.
- **Biblioteca + autosave** — várias árvores salvas no `localStorage`, exemplo genérico **“Árvore de Aurel”** (8 habilidades, não é cânone de Lia Adventure) e exportar/importar **JSON** próprio com validação (`{app:"skillforge", …}`).
- Busca e filtros por ramo/tipo, habilidade aleatória, duplicar e excluir (limpando pré-requisitos quebrados). Mascote Lia no cabeçalho, no mesmo mapa 16×16 dos outros Forges.

![Editor](assets/print-editor.png)
![Testar build](assets/print-build.png)

## ▶️ Como usar

Abra o `index.html` no navegador ou use a versão publicada: **https://allyxzs.github.io/skillforge/**. Não precisa instalar nada. Para conferir a verificação embutida, abra `index.html?selftest` — são 21 checks do núcleo (profundidade, ciclo, investimento, bônus, importação) exibidos na página.

## ⚠️ Limites honestos

- O JSON é o formato **próprio do SkillForge** — não é formato de Godot, Unity ou RPG Maker.
- Os dados vivem só no `localStorage` **daquele navegador**; limpar os dados do navegador apaga as árvores (exporte o JSON para guardar).
- Cada habilidade tem **um único pré-requisito** (cadeias e ramificações, sem nós que exigem duas habilidades).
- A build é uma **simulação simples**: 1 ponto por nível, bônus somados linearmente, sem combate nem balanceamento automático.
- Os ícones são **desenhos em código**, não sprites originais.
- O exemplo “Árvore de Aurel” é genérico, **não é cânone** de Lia Adventure.

## 🛠️ Família Forge

PixelForge (sprites) · PaletteForge (paletas) · TileForge (mapas em tiles) · CharForge (personagens) · AnimForge (animação) · SfxForge/BeatForge (som) · StoryForge (diálogos) · QuestForge (missões) · ItemForge (itens) · MapForge (mundo) · BossForge (inimigos e chefes) · **SkillForge (habilidades)**

Feito com 💙 no Brasil 🇧🇷
