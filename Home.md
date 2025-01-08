# Table of Contents

- [Integrations](#integrations)

## Integrations

`present.nvim` can make use of [markview.nvim](https://github.com/OXY2DEV/markview.nvim/tree/main) to handle styling the slides, to do this set the following option:
```lua
opts = {
  -- the rest of your plugin opts
  integrations = {
    -- other integrations
    markview = true,
  },
}
```
If you want markview **_only_** for this plugin and no other files/buffers, set this option in your `markview` plugin config:
```lua
{
    "OXY2DEV/markview.nvim",
    -- ...
    opts = {
      initial_state = false, -- Disables markview highlights by default
    },

  }
```
![README table on contents rendered using markview for styling](https://raw.githubusercontent.com/TheseusGrey/present.nvim/refs/heads/master/doc/markview1.png)

![README code examples rendered with markview styling](https://raw.githubusercontent.com/TheseusGrey/present.nvim/refs/heads/master/doc/markview2.png)


