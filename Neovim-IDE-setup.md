# NEOVIM IDE setup

deze wiki is een samenvatting van [deze video](https://www.youtube.com/watch?v=zHTeCSVAFNY&t=11s)

- [The init.lua file](#the-initlua-file)
- [Lazy.vim](#lazyvim)
- [Color scheme](#Color-scheme)
- [Telescope](#Telescope)
- [Treesitter](#Treesitter)


## The init.lua file
Als eerst moeten we neovim downloaden:
```
sudo pacman -S neovim
```
om dit te grbuiken kan je in je terminal `nvim` typen + enter, en je bent in neovim

**_`:q + enter` om eruit te gaan_**

in lua kan je je configuration maken voor neovim, daarvoor heb je een `init.lua` file nodig.
dit maken we hier aan:
```
mkdir ~/.config/nvim
```
```
nvim ~/.config/nvim/init.lua
```
de rede voor deze file path is, dat neovim vanzelf hier gaat zoeken voor configuration files

nvim zorgt vanzelf ervoor dat de file gemaakt wordt.

save deze file met `:w + enter` (write)

in `init.lua` schijven we:
```
vim.cmd("set expandtab")
vim.cmd("set tabstop=4")
vim.cmd("set softtabstop=4")
vim.cmd("set shiftwidth=4")
```
_wat tussen de "" staat is een vim command. wat erom heen staat zorgt ervoor dat lua weet hoe het uitgevoerd moet worden._

daarna 
```
:source %
```
source: laadt en voert het huidige bestand uit als een configuratie- of scriptbestand
%: betekent het huidige geopende bestand



## Lazy.vim
nu hebben we de basic setup.
nu hebben we een package manager nodig voor neovim
ik zal [`lazy.nvim`](https://github.com/folke/lazy.nvim) gebruiken.

hiervoor hebben we een code snippet nodig in onze `init.lua` file, die kunnen we hier vinden:
```lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  local lazyrepo = "https://github.com/folke/lazy.nvim.git"
  local out = vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable", lazyrepo, lazypath })
  if vim.v.shell_error ~= 0 then
    vim.api.nvim_echo({
      { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
      { out, "WarningMsg" },
      { "\nPress any key to exit..." },
    }, true, {})
    vim.fn.getchar()
    os.exit(1)
  end
end
vim.opt.rtp:prepend(lazypath)

local plugins = {}
local opts = {}

require("lazy").setup(plugins, opts)
```
als we dit uitvoeren:
```
:source %
```
dan kunnen we nu gebruik maken van de Lazy command:
```
:Lazy
```
nu hebben we de Lazy GUI op scherm.

het maakt nu gebruik van de standaard color scheme, die niet past bij de rest van onze setup.



## Color scheme
voor de kleuren zullen we gebruik maken van [catppuccin voor neovim](https://github.com/catppuccin/nvim)

Bij [instalation](https://github.com/catppuccin/nvim#installation) hebben ze zelfs een section voor lazy.nvim

Hiermee kunnen we terug naar onze `init.lua` file gaan, en deze regel toevoegen aan `local plugins`.
Dit zorgt ervoor dat catppuccin gedownload wordt:
```lua
local plugins = {
    "catppuccin/nvim", name = "catppuccin", priority = 1000
}
```
we moeten nu ervoor zorgen dat neovim de catppuccin kleuren gebruikt:
```
require("catppuccin").setup()
vim.cmd.colorscheme "catppuccin"

```
write `:w` en quit `:q` en open de file opnieuw, nu zou je de catppuccin kleuren moeten zien in neovim



## Telescope
[`Telescope.nvim`](https://github.com/nvim-telescope/telescope.nvim) Telescope is een extendable fuzzy finder voor lists. Gebouwd op de nieuwste geweldige functies van de Neovim-core. Telescope draait om modulariteit, waardoor het makkelijk aan te passen is.














## Treesitter
