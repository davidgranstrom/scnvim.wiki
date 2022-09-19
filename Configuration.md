`scnvim` can be configured by passing a table to the `setup` function.

```lua
local scnvim = require 'scnvim'
scnvim.setup {}
```

If you don't specify any values in the call to setup the values below will be used. See [scnvim reference](https://davidgranstrom.github.io/scnvim/modules/scnvim.config.html) for more detailed documentation about these options.

```lua
local scnvim = require 'scnvim'
scnvim.setup {
  ensure_installed = true,
  sclang = {
    cmd = nil,
    args = {},
  },
  keymaps = {},
  documentation = {
    cmd = nil,
    horizontal = true,
    direction = 'top',
    keymaps = true,
  },
  postwin = {
    highlight = true,
    auto_toggle_error = true,
    scrollback = 5000,
    horizontal = false,
    direction = 'right',
    size = nil,
    fixed_size = nil,
    keymaps = nil,
    float = {
      enabled = false,
      row = 0,
      col = function()
        return vim.o.columns
      end,
      width = 64,
      height = 14,
      config = {
        border = 'single',
      },
      callback = function(id)
        vim.api.nvim_win_set_option(id, 'winblend', 10)
      end,
    },
  },
  editor = {
    force_ft_supercollider = true,
    highlight = {
      color = 'TermCursor',
      type = 'flash',
      flash = {
        duration = 100,
        repeats = 2,
      },
      fade = {
        duration = 375,
      },
    },
    signature = {
      float = true,
      auto = true,
    },
  },
  snippet = {
    engine = {
      name = 'luasnip',
      options = {
        descriptions = true,
      },
    },
  },
  statusline = {
    poll_interval = 1,
  },
  extensions = {},
}
```
