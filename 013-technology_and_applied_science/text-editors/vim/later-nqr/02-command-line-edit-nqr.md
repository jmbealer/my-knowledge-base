---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:53 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_ce Command-line editing

c_<Esc>   <Esc>     abandon command-line (if 'wildchar' is
          <Esc>, type it twice)
c_CTRL-V   CTRL-V {char}    insert {char} literally
c_CTRL-V   CTRL-V {number}    enter decimal value of character (up to
          three digits)
c_CTRL-K   CTRL-K {char1} {char2}
       enter digraph (See Q_di)
c_CTRL-R   CTRL-R {register}  insert the contents of a register
c_<Left>   <Left>/<Right>    cursor left/right
c_<S-Left>   <S-Left>/<S-Right> cursor one word left/right
c_CTRL-B   CTRL-B/CTRL-E    cursor to beginning/end of command-line
c_<BS>   <BS>     delete the character in front of the cursor
c_<Del>   <Del>     delete the character under the cursor
c_CTRL-W   CTRL-W     delete the word in front of the cursor
c_CTRL-U   CTRL-U     remove all characters between the cursor
          and beginning of command-line
c_<Up>   <Up>/<Down>    recall older/newer command-line that starts
          with current command
c_<S-Up>   <S-Up>/<S-Down>    recall older/newer command-line from history
c_CTRL-G   CTRL-G     next match when 'incsearch' is active
c_CTRL-T   CTRL-T     previous match when 'incsearch' is active
:history   :his[tory]    show older command-lines
Context-sensitive completion on the command-line:
c_wildchar   'wildchar'  (default: <Tab>)
    do completion on the pattern in front of the
       cursor; if there are multiple matches,
       beep and show the first one; further
       'wildchar' will show the next ones
c_CTRL-D   CTRL-D  list all names that match the pattern in
       front of the cursor
c_CTRL-A   CTRL-A  insert all names that match pattern in front
       of cursor
c_CTRL-L   CTRL-L  insert longest common part of names that
       match pattern
c_CTRL-N   CTRL-N  after 'wildchar' with multiple matches: go
       to next match
c_CTRL-P   CTRL-P  after 'wildchar' with multiple matches: go
       to previous match
