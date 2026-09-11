---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:24 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_ai Insert mode keys

insert-index   alphabetical index of Insert mode commands

leaving Insert mode:
i_<Esc>   <Esc>    end Insert mode, back to Normal mode
i_CTRL-C   CTRL-C    like <Esc>, but do not use an abbreviation
i_CTRL-O   CTRL-O {command}  execute {command} and return to Insert mode

moving around:
i_<Up>   cursor keys   move cursor left/right/up/down
i_<S-Left>   shift-left/right  one word left/right
i_<S-Up>   shift-up/down   one screenful backward/forward
i_<End>   <End>    cursor after last character in the line
i_<Home>   <Home>    cursor to first character in the line
