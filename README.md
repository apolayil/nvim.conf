# nvim.conf

My Neovim config, built on [kickstart-modular.nvim](https://github.com/dam9000/kickstart-modular.nvim).

![Editor](images/editor.png)

![Telescope](images/telescope.png)

![Light theme](images/light.png)

## Features

- [Rosé Pine](https://github.com/rose-pine/neovim) theme that follows the system's light/dark mode
- Plugins managed with the built-in `vim.pack`
- LSP for C/C++, Python and Lua, installed through Mason
- Fuzzy finding with Telescope
- Motion hints with precognition.nvim

## Install

Requires Neovim 0.12+, `git`, `make`, a C compiler, `ripgrep`, the `tree-sitter` CLI and a [Nerd Font](https://www.nerdfonts.com/).

Back up any existing config, then:

```sh
git clone https://github.com/apolayil/nvim.conf.git ~/.config/nvim
nvim
```

Accept the prompts on first launch to install the plugins.

## Keys

Leader is `Space`.

| Key | Action |
| --- | --- |
| `<leader>sf` | Find files |
| `<leader>sg` | Search by grep |
| `<leader><leader>` | Switch buffer |
| `<leader>sk` | Search all keymaps |
| `<leader>f` | Format buffer |
| `grd` / `grr` | Go to definition / references |
| `zR` / `zM` | Open / close all folds |

My own plugins live in `lua/custom/plugins/`.
