# Neovim Cheatsheet

- `:w ++p` to save a file and create all necessary directories
- `:f ./newfile` copy currently opened file and give it a new name
- `:e %:h/file` edit a file relative to the currently opened buffer parent
  directory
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
- `o` jump between the start and the end of a visual selection

## Marks (via yehuohan/marks.nvim)

- `mx` toggle mark 'x' and display it in the leftmost column
- `dmx` remove mark 'x' where x is a-zA-Z
- `'x` go to mark 'x'
- `m,` place the next available mark
- `m.` if no mark on line, place the next available mark. Otherwise, remove
  (first) existing mark.
- `m-` delete all marks from the current line
- `m<Space>` delete all marks from the current buffer
- `` ]` `` jump to next mark
- `` [` `` jump to prev mark
- `]'` jump to start of next line containing a mark
- `['` jump to start of prev line containing a mark
- `` `] `` jump by alphabetical order to next mark
- `` `[ `` jump by alphabetical order to prev mark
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

- `ys{motion}{char}` surronds a _{motion}_ with a _{char}_

### Examples

| Old text                 | Command   | New text              |
| ------------------------ | --------- | --------------------- |
| surr*ound_words          | ysiw)     | (surround_words)      |
| *make strings            | ys$"      | "make strings"        |
| [delete ar*ound me!]     | ds]       | delete around me!     |
| remove <b>HTML t*ags</b> | dst       | remove HTML tags      |
| 'change quot*es'         | cs'"      | "change quotes"       |
| <b>or tag* types</b>     | csth1<CR> | <h1>or tag types</h1> |
| delete(functi*on calls)  | dsf       | function calls        |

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
- `[]/<>` - a []/<> block
- `()/b` - a () block
- `{}/B` - a {} block

### Modifiers

- `i` - inner
- `a` - "a" (around)

[All text objects](https://neovim.io/doc/user/vimindex.html#_2.1-text-objects)

### Additional text objects (via nvim-various-textobjs)

| textobject             | description                                                                                | inner / outer                                                                             | forward-seeking |     default keymaps      | filetypes (for default keymaps) |
| :--------------------- | :----------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------- | :-------------- | :----------------------: | :------------------------------ |
| indentation            | surrounding lines with same or higher indentation                                          | [see overview from vim-indent-object](https://github.com/michaeljsmith/vim-indent-object) | \-              | `ii`, `ai`, `aI`, (`iI`) | all                             |
| restOfIndentation      | lines down with same or higher indentation                                                 | \-                                                                                        | \-              |           `R`            | all                             |
| greedyOuterIndentation | outer indentation, expanded to blank lines; useful to get functions with annotations       | outer includes a blank, like `ap`/`ip`                                                    | \-              |        `ag`/`ig`         | all                             |
| subword                | like `iw`, but treating `-` and `_` as word delimiters _and_ only part of camelCase        | outer includes trailing `_`,`-`, or space                                                 | \-              |        `iS`/`aS`         | all                             |
| toNextClosingBracket   | from cursor to next closing `]`, `)`, or `}`                                               | \-                                                                                        | small           |           `C`            | all                             |
| toNextQuotationMark    | from cursor to next unescaped[^1] `"`, `'`, or `` ` ``                                     | \-                                                                                        | small           |           `Q`            | all                             |
| anyQuote               | between any unescaped[^1] `"`, `'`, or `` ` `` _in a line_                                 | outer includes the quotation marks                                                        | small           |        `iq`/`aq`         | all                             |
| anyBracket             | between any `()`, `[]`, or `{}` _in a line_                                                | outer includes the brackets                                                               | small           |        `io`/`ao`         | all                             |
| restOfParagraph        | like `}`, but linewise                                                                     | \-                                                                                        | \-              |           `r`            | all                             |
| entireBuffer           | entire buffer as one text object                                                           | \-                                                                                        | \-              |           `gG`           | all                             |
| nearEoL                | from cursor position to end of line, minus one character                                   | \-                                                                                        | \-              |           `n`            | all                             |
| lineCharacterwise      | current line, but characterwise                                                            | outer includes indentation and trailing spaces                                            | \-              |        `i_`/`a_`         | all                             |
| column                 | column down until indent or shorter line. Accepts `{count}` for multiple columns.          | \-                                                                                        | \-              |           `\|`           | all                             |
| value                  | value of key-value pair, or right side of a assignment, excl. trailing comment (in a line) | outer includes trailing commas or semicolons                                              | small           |        `iv`/`av`         | all                             |
| key                    | key of key-value pair, or left side of a assignment                                        | outer includes the `=` or `:`                                                             | small           |        `ik`/`ak`         | all                             |
| url                    | works with `http[s]` or any other protocol                                                 | \-                                                                                        | big             |           `L`            | all                             |
| number                 | numbers, similar to `<C-a>`                                                                | inner: only pure digits, outer: number including minus sign and decimal point             | small           |        `in`/`an`         | all                             |
| diagnostic             | LSP diagnostic (requires built-in LSP)                                                     | \-                                                                                        | ∞               |           `!`            | all                             |
| closedFold             | closed fold                                                                                | outer includes one line after the last folded line                                        | big             |        `iz`/`az`         | all                             |
| chainMember            | field with optional call, like `.foo(param)` or `.bar`                                     | outer includes the leading `.` (or `:`)                                                   | small           |        `im`/`am`         | all                             |
| visibleInWindow        | all lines visible in the current window                                                    | \-                                                                                        | \-              |           `gw`           | all                             |
| restOfWindow           | from the cursorline to the last line in the window                                         | \-                                                                                        | \-              |           `gW`           | all                             |
| lastChange             | Last non-deletion-change, yank, or paste.[^2]                                              | \-                                                                                        | \-              |           `g;`           | all                             |
| mdlink                 | markdown link like `[title](url)`                                                          | inner is only the link title (between the `[]`)                                           | small           |        `il`/`al`         | markdown, toml                  |
| mdEmphasis             | markdown text enclosed by `*`, `**`, `_`, `__`, `~~`, or `==`                              | inner is only the emphasis content                                                        | small           |        `ie`/`ae`         | markdown                        |
| mdFencedCodeBlock      | markdown fenced code (enclosed by three backticks)                                         | outer includes the enclosing backticks                                                    | big             |        `iC`/`aC`         | markdown                        |
| cssSelector            | class in CSS like `.my-class`                                                              | outer includes trailing comma and space                                                   | small           |        `ic`/`ac`         | css, scss                       |
| cssColor               | color in CSS (hex, rgb, or hsl)                                                            | inner includes only the color value                                                       | small           |        `i#`/`a#`         | css, scss                       |
| htmlAttribute          | attribute in html/xml like `href="foobar.com"`                                             | inner is only the value inside the quotes                                                 | small           |        `ix`/`ax`         | html, xml, css, scss, vue       |
| doubleSquareBrackets   | text enclosed by `[[]]`                                                                    | outer includes the four square brackets                                                   | small           |        `iD`/`aD`         | lua, shell, neorg, markdown     |
| shellPipe              | segment until/after a pipe character (`\|`)                                                | outer includes the pipe                                                                   | small           |        `iP`/`aP`         | bash, zsh, fish, sh             |
| pyTripleQuotes         | python strings surrounded by three quotes (regular or f-string)                            | inner excludes the `"""` or `'''`                                                         | \-              |        `iy`/`ay`         | python                          |
| notebookCell           | cell delimited by [double percent comment][jupytext], such as `# %%`                       | outer includes the bottom cell border                                                     | \-              |        `iN`/`aN`         | all                             |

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

## Tips

- `v<text-object><Esc>` to go to the text object
