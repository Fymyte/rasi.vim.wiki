# Colors
Integrate with [vim-css-color](https://github.com/ap/vim-css-color) for color highlighting

## Installation
### vim-plug
```vim
Plug 'ap/vim-css-color'
Plug 'Fymyte/rasi.vim'
```

### [Packer](https://github.com/wbthomason/packer.nvim)
```vim
use {
  'Fymyte/rasi.vim',
  ft = { 'rasi' },
  requires = { 'ap/vim-css-color' },
}
```

# Treesitter
Integrates with [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) for better error checking and faster highlighting

## Installation
### vim-plug
```vim
Plug 'nvim-treesitter/nvim-treesitter'
Plug 'Fymyte/rasi.vim'
```

and install rasi parser by running
```vim
:TSInstall rasi
```

### [Packer](https://github.com/wbthomason/packer.nvim)
```vim
use {
  'Fymyte/rasi.vim',
  ft = { 'rasi' },
  run = ':TSInstall rasi',
  requires = { 'nvim-treesitter/nvim-treesitter' },
}
```