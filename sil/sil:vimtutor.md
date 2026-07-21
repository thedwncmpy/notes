[TOC]

---

# navigation

**j** - up

**k** - down

**h** - left

**l** - right

**:q!** - quit and discard changes

**:wq** - write and quit file

**<ctrl>g** - location in file and file status

**G** - move to the EOF

***number*G** - move to line *number*

**gg** - move to the BOF

**/** - search for a specific phrase or word

**?** - search for a specific phrase or word (reverse order)

> while in search mode use n(ext) and N(prev) to look at other instances of the matched expression

**<ctrl>o** - move cursor back to where you were

**<ctrl>i** - move cursor foward to where you were

**%** - matches {, [, (

**:!** - run an external command

**v** - visual selection mode

> select lines in visual mode and write them to a file using : w *filename*

**:r** *filename* - will retrieve the contents of a file and place them where the cursor is

**:help** - for docs

**:*part of command* <ctrl>d** or **tab** - ctrl d will list out all of the possible commands and tab allows you to navigate through them

**<ctrl>w <ctrl>w** - jump to other windows

f - will searches for the next occurrence of a character (capital f will go in the opposite direction)

> [!NOTE] if you want to repeat the command you can press ; and to go in the opposite direction you can hit ,

# editing

```
 - iw/aw - inner/around word
 - i[/a[ - inner/around bracket
 - i"/a" - inner/around quotes
 - it/at - inner/around tag
 - ip/ap - inner/around paragraph
  q- is/as - inner/around sentence
```

**x** - delete character under cursor

**i** - go into insert mode (typing mode, insert at cursor)

**A** - append to the end of the line

**a** - enter insert mode (starts inserting after cursor)

**dw** - delete the current word you cursor is in (delete to start of next word)

**de** - delete to the end of current word (inclusive)

**d$** - delete from current position to end of line

> can type a number before a motion like 2e or 2w to move two words

> if you combine an operator with a number and motion ex. d2e or d2w it will delete the next two words.

**dd** - delete the current line

**u** - undo last command

**U** - reset line to the original state

**<ctrl>r** - redo

**y** - yank command (copy)

**yy** - yanks the current line you are on

**p** - put command (essentially paste)

**r*char*** - replace the current character at cursor with *char *(replace operator)

**R** - replace more than one character

**ce** - change to the end of word (change operator)

**cc** - change the whole line (put in insert mode)

**c$** - change from cursor to the end of the line

**:s/old/new/flags** - substitute old with new

> flag options: g(globally in file) c (confirmation)

> :set ic (ignore case) is (incsearch) hls (highlight)

> to deactivate these flags do the same command just add ‘no’ in front of the flag.

**o** - open a line below the cursor and place in insert mode

**O** - open line above

**(d c y gq)(i/a)w** - operating on a text block i deletes inner word and a deletes a word with the trailing whitespace. d(delete) c(change) y(yank) gq(format)

**(d c y)(i/a)(” ‘ ( [ { <)** - this will allow you to delete anything within brackets (i) and including brackets(a)

**d(i/a)p** - delete inner paragraph

**v(i/a)p** - visually select inner paragraph

**das** - delete a sentence

# registers

**“a(yiw | dd | …)** - into register (”) named (a) yank(y) inner(i) word(w)

**ciw<ctrl>ra** - change inner word with contents of a

> you can also use the ciw<ctrl>r followed by an equals sign to evaluate an expression like =60*60 or get the date =system(’date’)

**:reg** - view what is currently in each register

**“+** - will yank to the system clipboard

**“+p** - will paste from the system clipboard

**“_** - is the blackhole register

# marks

**m*char*** - ex. ma this will mark the line so that you may refer to it similar to registers but this time instead of using “ use ‘.
