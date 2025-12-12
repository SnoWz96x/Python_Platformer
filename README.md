# Python Platformer (Pygame)

Um **platformer 2D** simples feito em **Python + Pygame**, com movimentação lateral, **pulo duplo**, colisão por **mask/pixel-perfect**, câmera com **scroll horizontal** e um obstáculo animado (fogo).

> Arquivo principal: `tutorial.py`

---

## 🎮 Como jogar

**Controles**
- **← / →**: mover
- **Espaço**: pular (até **2 pulos** / pulo duplo)
- **Fechar a janela**: sair

**Objetivo (demo)**
- Explore o cenário e **evite encostar no fogo** (o personagem entra no estado “hit”).

---

## ✅ Requisitos

- **Python 3.9+** (recomendado 3.10+)
- **Pygame**

---

## 🚀 Rodando o jogo

### 1) Clonar/baixar o projeto

Coloque a pasta `Python_Platformer/` no seu computador (mantendo a pasta `assets/` no mesmo nível do `tutorial.py`).

### 2) Instalar dependências

```bash
pip install pygame
```

### 3) Executar

```bash
python tutorial.py
```

Se der erro de assets não encontrados, confira se você está executando o comando **dentro da pasta** `Python_Platformer/`.

---

## 🧩 O que tem no código

O jogo está todo no `tutorial.py` e inclui:

- **Loader de spritesheets** (`load_sprite_sheets`) com suporte a direção (left/right)
- **Player**
  - Gravidade e física simples
  - Animações: `idle`, `run`, `jump`, `double_jump`, `fall`, `hit`
  - Colisão por **mask** (`pygame.mask.from_surface`) para precisão
- **Objetos do mundo**
  - `Block`: terreno sólido (tile recortado de `assets/Terrain/Terrain.png`)
  - `Fire`: armadilha animada (`assets/Traps/Fire/`)
- **Câmera / Scroll**
  - A tela “anda” quando o player chega perto das bordas (`scroll_area_width`)

---

## 🗂️ Estrutura de pastas

```text
Python_Platformer/
├─ tutorial.py
├─ README.md
└─ assets/
   ├─ Background/
   ├─ Terrain/
   ├─ MainCharacters/
   │  ├─ MaskDude/
   │  ├─ NinjaFrog/
   │  ├─ PinkMan/
   │  └─ VirtualGuy/
   └─ Traps/
      └─ Fire/
```

> Observação: existem outras pastas/arquivos em `assets/` (itens, menu, etc.). Eles estão no projeto, mas **a demo atual** usa principalmente `Background`, `Terrain`, `MainCharacters/MaskDude` e `Traps/Fire`.

---

## 🔧 Customizações rápidas

### Trocar o personagem
No topo da classe `Player`, troque o caminho do sprite:

```py
SPRITES = load_sprite_sheets("MainCharacters", "MaskDude", 32, 32, True)
```

Por exemplo, para o NinjaFrog:

```py
SPRITES = load_sprite_sheets("MainCharacters", "NinjaFrog", 32, 32, True)
```

### Trocar o fundo
No `main()`:

```py
background, bg_image = get_background("Blue.png")
```

Use qualquer arquivo disponível em `assets/Background/`.

### Ajustar velocidade e FPS
No início do arquivo:

```py
FPS = 60
PLAYER_VEL = 5
```

---

## 🐛 Troubleshooting

- **`FileNotFoundError: ... assets ...`**
  - Rode o comando `python tutorial.py` **na mesma pasta** onde estão `tutorial.py` e `assets/`.

- **Tela preta / nada aparece**
  - Verifique se o Pygame instalou corretamente e se os assets estão presentes.

- **Performance baixa**
  - Reduza `WIDTH/HEIGHT`, diminua `FPS`, ou rode em modo fullscreen/sem outras janelas pesadas.

---

## 📜 Licença / Créditos

- Código: este repositório (adicione aqui sua licença, se quiser — ex.: MIT).
- Assets: sprites e tiles estão na pasta `assets/` (mantenha os créditos/licenças originais de onde os assets foram obtidos, se aplicável).

---

## 📌 Próximos passos (ideias)

- Sistema de **fases (level loading)**
- Coletáveis (frutas), checkpoints e HUD
- Inimigos e dano/vida real
- Sons e música
- Menu inicial e tela de game over

