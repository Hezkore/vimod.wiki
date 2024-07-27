So, you've installed Vim and VIMod. Congrats!\
Now, let's get you started without pulling your hair out.

# The Basics

## How to Quit Vim
You opened Vim and now you're stuck!\
Don't worry, it happens to everyone.

1. Press <kbd>Esc</kbd> to make sure you're not in any weird _mode_.
2. Press <kbd>:</kbd> to enter <kbd>command mode</kbd>.
3. Type `qa!` and hit <kbd>Enter</kbd>.

Phew! You're out of Vim.\
Now, let's learn how to use it!

> [!TIP]
> `:qa!` stands for _quit all_, and the exclamation mark is to force quit without prompting to save changes.\
> You can also use `:wq` to save changes and quit Vim.

## What are Modes?
Vim has different modes for different tasks.

* Pressing <kbd>Esc</kbd> will take you to <kbd>normal mode</kbd>, where you can navigate and enable the other modes.

> [!IMPORTANT]
> You _must_ be in <kbd>normal mode</kbd> to enable the other modes.

* Pressing <kbd>i</kbd> will take you to <kbd>insert mode</kbd>, where you can start typing.
* Pressing <kbd>:</kbd> will take you to <kbd>command mode</kbd>, where you can execute commands.
* Pressing <kbd>v</kbd> will take you to <kbd>visual mode</kbd>, where you can select text.

There are about a bazillion more key combinations to enter modes in different ways, but these are the basics.

> [!TIP]
> You'll see the current mode at the bottom left of the screen.

## Opening a File, or rather a _Buffer_
1. Press <kbd>:</kbd> to enter <kbd>command mode</kbd>.
2. Type `edit` _(or just `e` for short)_, followed by the file name.
3. Hitting <kbd>Enter</kbd> will open a _buffer_.

One thing to note is that a "Tab" in Vim is not the same as a "Tab" in other text editors.\
A Vim "Tab" is not a file, but instead a "layout" of one or multiple "windows", which in turn displays a buffer/file.\
Multiple windows can display the same buffer.

> [!TIP]
> You can open multiple files by separating them with spaces, e.g., `:e file1.txt file2.txt`.

## Leader Key
Vim has a ton of commands, each mapped to a keyboard key.\
It's very easy to accidentally overwrite an existing key mapping and then spend hours trying to figure out why a command doesn't work.

To avoid this, Vim has a _leader key_, which is not used by default Vim commands.\
This effectively gives us "more keys" for our own commands, without interfering with Vim's default mappings.

By default, the Vim leader key is <kbd>\\</kbd>, but VIMod changes it to <kbd>,</kbd> _(comma)_.\
_Mostly because having \ as the leader works poorly on a Scandinavian keyboard._

For example, pressing <kbd>o</kbd> in <kbd>normal mode</kbd> will let you start writing on a new line.\
But pressing the leader key <kbd>,</kbd> followed by <kbd>o</kbd> in VIMod will **o**pen the file explorer.\
This makes the previous step of opening a buffer much easier!

## How to Save, or rather _Write_
Save is called _write_ in Vim.
1. From <kbd>normal mode</kbd>, press <kbd>:</kbd> to enter <kbd>command mode</kbd>.
2. Type `write` _(or just `w` for short)_ and hit <kbd>Enter</kbd>.

> [!TIP]
> You can also use `write` followed by the file name to save the file as something else.

## Moving Around
Vim is not meant to be used with the mouse or arrow keys.\
Instead, all navigation is done with the keyboard, and specifically only the "home row" keys.

1. Enter <kbd>normal mode</kbd> by pressing <kbd>Esc</kbd>.
2. Use the following keys to move around:
   * <kbd>h</kbd> - Move left.
   * <kbd>j</kbd> - Move down.
   * <kbd>k</kbd> - Move up.
   * <kbd>l</kbd> - Move right.

> [!NOTE]
> [Why HJKL?](https://vintagecomputer.ca/wp-content/uploads/2015/01/LSI-ADM3A-full-keyboard.jpg)

## Undo and Redo
1. **Undo**: Press <kbd>u</kbd> to undo your last change.
2. **Redo**: Press <kbd>Ctrl</kbd>+<kbd>r</kbd> to redo what you just undid.

If you're in <kbd>insert mode</kbd>, you can also use <kbd>Ctrl</kbd>+<kbd>u</kbd> to undo the last line you typed.

# Why Vim?
You might be wondering why anyone would willingly subject themselves to the arcane rituals of Vim.

The basics might seem like a cruel joke at first, and if anything, it'll seem like it's slowing you down.\
But once you unlock the secrets of the _"Vim Grammar"_, you'll wield a power so great, you'll wonder how you ever lived without it.

For example, no self-respecting Vim wizard would ever use <kbd>h</kbd>, <kbd>j</kbd>, <kbd>k</kbd>, and <kbd>l</kbd> to move around.\
Nor would they repeatedly press <kbd>Backspace</kbd> to delete text.

A Vim wizard would use _motions_ and _operators_, proper "Vim Grammar", to navigate and manipulate text with lightning speed, instantly jumping to any part of the file and making complex edits with a few keystrokes.

Imagine this: In a normal text editor, deleting the next 5 words might go something like <kbd>Ctrl</kbd>+<kbd>Shift</kbd> and pressing <kbd>Right</kbd> five times, followed by <kbd>Delete</kbd>.\
In Vim, you simply press <kbd>d</kbd> _(delete)_, <kbd>5</kbd> _(number of words)_, and <kbd>w</kbd> _(word)_.

Or consider changing text inside quotes.\
In Vim, just press <kbd>c</kbd> _(change)_, <kbd>i</kbd> _(inside)_, and <kbd>"</kbd> _(quotes)_.

Change the function name before the parentheses?\
Press <kbd>c</kbd> _(change)_, <kbd>t</kbd> _(till)_, and <kbd>(</kbd> _(parentheses)_.

To change an entire word, just press <kbd>c</kbd> _(change)_ and <kbd>w</kbd> _(word)_.\
To delete an entire paragraph, press <kbd>d</kbd> _(delete)_, <kbd>i</kbd> _(inside)_ and <kbd>p</kbd> _(paragraph)_.

But Vim isn't just about speed or fancy key combinations.\
Vim operates seamlessly within the terminal, meaning any terminal tricks you know can be used in Vim.\
Vim also has its own scripting language, which allows you to automate tasks, create custom commands, and even write entire plugins.\
There's also macros, registers, marks, argslists and so much more.

There's so much to talk about Vim, but this isn't the place—after all, this is just the basics!

I highly recommend [Learn Vim the Smart Way](https://learnvim.irian.to) by Igor Irianto.

If you prefer video tutorials, [ThePrimeagen](https://www.youtube.com/@ThePrimeagen) has a YouTube series on using Vim.\
You can start with [this video](https://www.youtube.com/watch?v=X6AR2RMB5tE&list=PLm323Lc7iSW_wuxqmKx_xxNtJC_hJbQ7R).

And once you're ready, [VIMod](https://github.com/Hezkore/vimod) is a good way to experience Vim in a more modern way.\
Check out the [VIMod Wiki](https://github.com/Hezkore/vimod/wiki) for more information.

Good luck!