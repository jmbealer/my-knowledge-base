---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:37 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_ud Up-down motions

k   N  k  up N lines (also: CTRL-P and <Up>)
j   N  j  down N lines (also: CTRL-J, CTRL-N, <NL>, and <Down>)

- N  -  up N lines, on the first non-blank character
- N  +  down N lines, on the first non-blank character (also: CTRL-M and <CR>)
_N_  down N-1 lines, on the first non-blank character
G   N  G  goto line N (default: last line), on the first non-blank character
gg   N  gg  goto line N (default: first line), on the first non-blank character
N%   N  %  goto line N percentage down in the file; N must be given, otherwise it is the % command
gk   N  gk  up N screen lines (differs from "k" when line wraps)
gj   N  gj  down N screen lines (differs from "j" when line wraps)
