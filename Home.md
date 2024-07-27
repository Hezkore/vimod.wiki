# VIMod
The core idea is to keep the complexity buried in the configuration and out of the user's initial setup, while also providing a modern workflow right out of the box.

## Philosophy
* Design each component to be self-contained, with both setup and configuration in its own .vim file.
* Ensure individual components can be removed without breaking the rest of the setup.
* Keep default Vim behavior unchanged, rely mostly on the leader key.
* Each programming or scripting language must have its own self-contained configuration file to adjust Vim's behavior to match the language's rules.
* Local user settings should not be mixed with the base VIMod settings but instead written in the user's regular vimrc file.
* Initial installation should require nothing more than the inclusion of the VIMod runtime in the user's existing vimrc file, with no additional commands needed for installation.

# Usage

## Customizing VIMod
To customize VIMod, add your adjustments to your vimrc file, not directly to the VIMod base.

Access and edit your vimrc file  by using `:Settings`. This command shows your vimrc alongside VIMod's default settings.\
Changes are auto-applied upon saving the vimrc file, and can also be manually applied with `:ApplySettings`.

Restarting Vim is advised to ensure all settings are applied.

All settings can be set after the VIMod runtime is loaded, however, to be efficient, the following settings should be set before the runtime is loaded.
* `mapleader`
* `colorscheme` _(note that `set termguicolors` is also not set if a colorscheme is set before the runtime)_
* `let g:enabled_<plugin> = 0`

## Leader Key
VIMod uses <kbd>,</kbd> as the leader key.\
You can change the key with, for example, `let mapleader = "§"` in your vimrc file.

It is <u>not</u> recommended to use <kbd>Space</kbd>, as the [quick menu](#quick-menu) uses it.

## Quick Menu
The quick menu, accessible by pressing <kbd>Space</kbd>, appears as a menu bar at the top of the Vim window.\
It functions similarly to a leader key, but provides a visual guide to the available commands.

Each menu item displays a highlighted letter, the key to press to activate that command.\
Importantly, these activations are not case-sensitive. And you should always press the lower-case letter.

## Keymaps
<kbd>Space</kbd> opens the quick menu.

To go to the previous buffer, use <kbd>Leader</kbd> followed by either <kbd>h</kbd> or <kbd>j</kbd> or <kbd>g</kbd>+<kbd>b</kbd>\
To go to the next buffer, use <kbd>Leader</kbd> followed by either <kbd>l</kbd> or <kbd>k</kbd> or <kbd>g</kbd>+<kbd>B</kbd>\
<kbd>#nr</kbd>+<kbd>Leader</kbd>+<kbd>g</kbd>+<kbd>b</kbd> jumps to the buffer with the corresponding number.\
<kbd>Leader</kbd>+<kbd>g</kbd>+<kbd>b</kbd> jumps to the next buffer.\
<kbd>Leader</kbd>+<kbd>g</kbd>+<kbd>B</kbd> jumps to the previous buffer.\
<kbd>Leader</kbd>+<kbd>b</kbd> opens the fuzzy buffer finder.\
<kbd>Leader</kbd>+<kbd>n</kbd> creates a new buffer.\
<kbd>Leader</kbd>+<kbd>q</kbd> closes the current buffer.\
<kbd>Leader</kbd>+<kbd>t</kbd> opens the last closed buffer.

<kbd>Leader</kbd>+<kbd>p</kbd> opens the fuzzy file finder.

<kbd>Leader</kbd>+<kbd>o</kbd> opens or focuses the file explorer.\
<kbd>Leader</kbd>+<kbd>c</kbd>+<kbd>d</kbd> changes the directory to the current buffer's directory.

<kbd>Leader</kbd>+<kbd>c</kbd>+<kbd>p</kbd> opens the GitHub Copilot suggestions panel.

### Extended keymaps
> [!IMPORTANT]  
> Because VIMod is designed to be as unobtrusive as possible, the extended keymaps are disabled by default.
> To enable them, add `VIModKeys` to your vimrc file, or enable them temporarily with `:VIModKeys`.

<kbd>Ctrl</kbd>+<kbd>h</kbd> moves to the previous buffer.\
<kbd>Ctrl</kbd>+<kbd>l</kbd> moves to the next buffer.\
If your terminal supports it, <kbd>Ctrl</kbd>+<kbd>Tab</kbd> and <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd> can also be used.

<kbd>Ctrl</kbd>+<kbd>p</kbd> opens fuzzy file finder.

<kbd>insert mode</kbd> | <kbd>Ctrl</kbd>+<kbd>Space</kbd> shows auto-complete and signature help.\
<kbd>insert mode</kbd> | <kbd>Enter</kbd> no longer accepts the auto-complete suggestion.\
<kbd>insert mode</kbd> | <kbd>Tab</kbd> accepts the auto-complete suggestion.\
<kbd>K</kbd> is replaced with the [LSP](#lsp) context menu.

# Plugins
While VIMod strives to keep plugin use to a minimum, some features are best handled by well-maintained and regularly updated plugins.

All plugins can be found in the [plugins folder](https://github.com/Hezkore/vimod/tree/main/plugins).

## LSP
VIMod has a built-in Language Server Protocol _(LSP)_ client.\
It will provide auto-completion, signature help, go-to-definition, and much more.

This is all managed automatically, as long as a LSP server is installed for the current filetype.\
LSP servers can be automatically installed, and you will be prompted when a server is available for download for the current filetype.

LSP options can be found in the quick menu under the `LSP` section.\
You can also install and manage LSP servers using the quick menu.

With the extended keys, use <kbd>K</kbd> to open the LSP context menu on a symbol.

Most LSP related commands can be found in the quick menu, but you can also call them directly:
* `:LspInstallServer` - Install an LSP server for the current filetype.
* `:LspManageServers` - Manage all LSP servers.
* `:LspUninstallServer <lsp name>` - Uninstall the specified LSP server.

Can be completely disabled with `let g:enabled_lsp = 0` in your vimrc file.

## Auto-complete
Auto-completion is included and integrated with the LSP.\
With the extended keys, use <kbd>Ctrl</kbd>+<kbd>Space</kbd> to manually trigger auto-complete, and <kbd>Tab</kbd> to accept the suggestion.

Will be disabled with the LSP.

## Snippets
Snippets are provided for various languages and will be displayed in the auto-complete suggestions.\
With the extended keys, use <kbd>Tab</kbd> to accept the snippet, and then <kbd>Tab</kbd> again to jump to the next snippet placeholder.

To learn more about snippets, or request more snippets, visit [github.com/rafamadriz/friendly-snippets](https://github.com/rafamadriz/friendly-snippets)

Can be completely disabled with `let g:enabled_snippets = 0` in your vimrc file.

## GitHub Copilot
Copilot is a GitHub AI-powered code completion tool.\
It runs independently from the LSP, but can still be used in conjunction with the LSP.

Copilot requires an active [GitHub Copilot subscription](https://github.com/features/copilot/plans) to work.

Copilot will give you suggestions while typing in <kbd>insert mode</kbd>, press <kbd>Tab</kbd> to accept the suggestion.
Open the Copilot suggestions panel with <kbd>Leader</kbd>+<kbd>c</kbd>+<kbd>p</kbd> for more suggestions.

Can be completely disabled with `let g:enabled_copilot = 0` in your vimrc file.

# Updating

## VIMod

If Git was used to clone the VIMod repository, you can update VIMod by running the following command in the VIMod directory:
```shell
git pull
```
Otherwise you can download the latest source code and extract it to the VIMod directory.

Remember to always run `:PlugInstall` after an update as plugins may have been changed.

## Plugins
To update all plugins, run the following command in Vim:
```vim
:PlugUpdate
```

# Uninstall
To uninstall VIMod, remove the runtime from your vimrc file and delete the VIMod directory.