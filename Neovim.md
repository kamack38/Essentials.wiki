# Neovim Cheatsheet

- `:w ++p` to save a file and create all necessary directories
- `:f ./newfile` copy currently opened file and give it a new name
- `:e %:h/file` edit a file relative to the currently opened buffer parent directory 
- `:reg` show contents of the registers
- `:%!` filter the entire buffer through an external command
- `gp` selects the pasted text (custom)
- `ga` information about a character under cursor
- `gU{motion}` convert to uppercase
- `gu{motion}` convert to lowercase
- `<C-u>` (insert mode) undo treated like an operation (u) reverses it
- `<C-a>` increment number
- `<C-x>` decrement number
- `<C-g>` print full file path
- `:verbose set <value>?` get which file changes a variable

## Marks (via yehuohan/marks.nvim)

- `mx` toggle mark 'x' and display it in the leftmost column
- `dmx` remove mark 'x' where x is a-zA-Z
- `'x` go to mark 'x'
- `m,` place the next available mark
- `m.` if no mark on line, place the next available mark. Otherwise, remove (first) existing mark.
- `m-` delete all marks from the current line
- `m<Space>` delete all marks from the current buffer
- ``]` `` jump to next mark
- ``[` `` jump to prev mark
- `]'` jump to start of next line containing a mark
- `['` jump to start of prev line containing a mark
- `` `]`` jump by alphabetical order to next mark
- `` `[`` jump by alphabetical order to prev mark
- `']` jump by alphabetical order to start of next line having a mark
- `'[` jump by alphabetical order to start of prev line having a mark
- `m/` open location list and display marks from current buffer
- `m[0-9]` toggle the corresponding marker !@#$%^&*()
- `m<S-[0-9]>` remove all markers of the same type
- `]-` jump to next line having a marker of the same type
- `[-` jump to prev line having a marker of the same type
- `]=` jump to next line having a marker of any type
- `[=` jump to prev line having a marker of any type
- `m?` open location list and display markers from current buffer
- `m<BS>` remove all markers

## Surrond (via nvim-surround)

- `ys{motion}{char}` surronds a *{motion}* with a _{char}_

### Examples

    Old text                    Command         New text
--------------------------------------------------------------------------------
    surr*ound_words             ysiw)           (surround_words)
    *make strings               ys$"            "make strings"
    [delete ar*ound me!]        ds]             delete around me!
    remove <b>HTML t*ags</b>    dst             remove HTML tags
    'change quot*es'            cs'"            "change quotes"
    <b>or tag* types</b>        csth1<CR>       <h1>or tag types</h1>
    delete(functi*on calls)     dsf             function calls

## Motions

- `gj` go one visual line down
- `gk` go one visual line up
- `gm` go to the middle of the screen

### Line motions

- `D` delete till the end of line
- `C` change till the end of line
- `Y` yank till the end of line
- `S` replace the whole line

## Objects

- `w` - a word
- `W` - a WORD
- `s` - a sentence
- `p` - a paragraph
- `t` - a \<tag>
- `[]/<>` - a []/<>  block
- `()/b` - a ()  block
- `{}/B` - a {}  block

### Modifiers

- `i` - inner
- `a` - "a" (around)

[All text objects](https://neovim.io/doc/user/vimindex.html#_2.1-text-objects)

## Jumping

- `(` and `)` moves between senteces
- `{` and `}` moves between paragraphs
- `[` and `]` jumps between objects
- `%` jumps between matching braces
- `<C-]>` or `K` jump to a tag
- `<C-o>` move backwards through the jump list
- `<C-i>` move forward through the jump list

## Splits

- `<C-hjkl>` move between splits
- `<C-W> =` make all splits equally high and wide
- `<C-W>[count]_` set window height
- `<C-W>[count]+` increase window height
- `<C-W>[count]-` decrease window height
- `<C-W>[count]|` set window width
- `<C-W>[count]>` increase window width
- `<C-W>[count]<` decrease window width

[See more](https://neovim.io/doc/user/windows.html#_3.-opening-and-closing-a-window)
[All window commands](https://neovim.io/doc/user/vimindex.html#_2.2-window-commands)

## Sessions

- `:mksession <path>` creates a session file
- `:source <path>` reads a session file
- `-S <path>` lods a session (cmdline option)
- `:wshada! <path>` writes to shada file
- `:rshada! <path>` reads from shada file
- `:mkview <name>` creates a view
- `:mkview <name>` loads a view

## Regex

- `:g/pattern/d` remove lines matching pattern
- `:g!/pattern/d` remove lines that do NOT match
- `.\{-}` not greedy version of `.*`
- `&` inserts the matched text in a replacement pattern

