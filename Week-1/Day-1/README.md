# Day 1


## Install toolchain

``` bash

sudo apt-get update
sudo apt install gcc clang make valgrind gdb

``` 

## Neovim setup

``` bash

sudo apt install clangd
cd ~/.config/
mkdir -p nvim
touch nvim/init.lua
``` 

init.lua
``` bash

-- 1. Bootstrap lazy.nvim (downloads it automatically if missing)
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.uv.fs_stat(lazypath) then
  vim.fn.system({
    "git", "clone", "--filter=blob:none",
    "https://github.com",
    "--branch=stable", lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

-- Basic leader key (Spacebar)
vim.g.mapleader = " "

-- 2. Install and configure plugins
require("lazy").setup({
  {
    "neovim/nvim-lspconfig",
    config = function()
      vim.lsp.config("clangd", {
        cmd = { "clangd", "--background-index", "--clang-tidy" },
      })
      vim.lsp.enable("clangd")

      -- Keybindings active when clangd attaches to a C/C++ file
      vim.api.nvim_create_autocmd("LspAttach", {
        callback = function(args)
          local opts = { buffer = args.buf }
          vim.keymap.set("n", "gd", vim.lsp.buf.definition, opts)
          vim.keymap.set("n", "K", vim.lsp.buf.hover, opts)
          vim.keymap.set("n", "<leader>ca", vim.lsp.buf.code_action, opts)
          vim.keymap.set("n", "<leader>rn", vim.lsp.buf.rename, opts)
        end,
      })
    end,
  },
})

```

``` bash

sudo snap install nvim --classic

``` 

