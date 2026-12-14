# Changelog — SkillForge

## Não lançado

### Acessibilidade

- O campo de busca de habilidades ganhou
  `aria-label="Buscar habilidade pelo nome"`; antes só tinha `placeholder`.

## 1.0.0

Versão atual descrita no README: editor de árvore de habilidades para jogos em
pt-BR, em arquivo único (`index.html`), sem dependências.

### Adicionado

- Editor de habilidades com nome, descrição, ramo, tipo, ícone, custo em
  pontos por rank, rank máximo, nível mínimo, pré-requisito, efeito
  (ATQ/DEF/VEL/HP/MP/Crítico) com valor por rank, mana e recarga.
- 4 ramos (Combate, Magia, Suporte e Furtivo), 3 tipos (ativa, passiva e
  ultimate) e 8 ícones pixel art 16×16 desenhados por código.
- Árvore visual organizada por profundidade do pré-requisito, com linhas
  ligando quem desbloqueia quem e clique num nó para editar.
- Proteção contra ciclos: o seletor de pré-requisito não oferece a própria
  habilidade nem seus descendentes, e a importação recusa árvores com ciclo.
- "Testar build": nível do personagem (1 ponto por nível), investimento de
  ranks com validação de pré-requisito, nível mínimo, rank máximo e pontos,
  bônus somados, registro de cada passo e devolução de rank pelo botão direito.
- Estatísticas: total de habilidades, custo para maximizar a árvore inteira e
  cadeia mais longa.
- Biblioteca com autosave no navegador e export/import em JSON próprio
  validado; exemplo genérico "Árvore de Aurel" (8 habilidades); busca e
  filtros por ramo/tipo, habilidade aleatória, duplicar e excluir.
- Verificação embutida em `index.html?selftest`, com 21 checks do núcleo,
  conforme o README.
