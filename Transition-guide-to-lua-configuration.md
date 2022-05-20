All global options have been removed (e.g. `g:scnvim_postwin_direction`) these are instead set using the `scnvim.setup` function. The configuration object used is a lua table (i.e. Dictionary) with keys matching the same naming convention as the global variables used before.

If you had `let g:scnvim_postwin_direction = 'left'` in your `init.vim` before, you can use `postwin.direction = 'left'` instead

```lua
lua << EOF
local scnvim = require 'scnvim'
scnvim.config({
  postwin = {
    direction = 'left',
  },
})
EOF
```

The `lua << EOF` line above is to tell `nvim` that we will evaluate a block of lua code inside a vim script file (`init.vim` in this case).

See the [default configuration](https://github.com/davidgranstrom/scnvim/blob/topic/lua-config/lua/scnvim/config.lua) for all available options.

## Configuration example

This configuration sets up mappings, configures the eval "flash" color to be the same highlight group as `hl-IncSearch` and displays the post window as a floating window.

```lua
lua << EOF
local scnvim = require 'scnvim'
scnvim.setup {
  mapping = {
    ['<M-e>'] = scnvim.map.send_line({'i', 'n'}),
    ['<C-e>'] = {
      scnvim.map.send_block({'i', 'n'}),
      scnvim.map.send_selection('x'),
    },
    ['<CR>'] = scnvim.map.postwin_toggle('n'),
    ['<M-CR>'] = scnvim.map.postwin_toggle('i'),
    ['<M-L>'] = scnvim.map.postwin_clear({'n', 'i'}),
    ['<C-k>'] = scnvim.map.show_signature({'n', 'i'}),
    ['<F12>'] = scnvim.map.hard_stop({'n', 'x', 'i'}),
  },
  editor = {
    highlight = {
      color = 'IncSearch',
    },
  },
  postwin = {
    float = {
      enabled = true,
    },
  },
}
EOF
```