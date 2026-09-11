---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:27 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_lr Left-right motions

N is used to indicate an optional count that can be given before the command.

h   N  h  left (also: CTRL-H, <BS>, or <Left> key)
l   N  l  right (also: <Space> or <Right> key)
0      0  to first character in the line (also: <Home> key)
^      ^  to first non-blank character in the line
$   N  $  to the next EOL (end of line) position (also: <End> key)
g0      g0  to first character in screen line (differs from "0" when lines wrap)
g^      g^  to first non-blank character in screen line (differs from "^" when lines wrap)
g$   N  g$  to last character in screen line (differs from "$" when lines wrap)
gm      gm  to middle of the screen line
gM      gM  to middle of the line
bar   N  |  to column N (default: 1)
f   N  f{char} to the Nth occurrence of {char} to the right
F   N  F{char} to the Nth occurrence of {char} to the left
t   N  t{char} till before the Nth occurrence of {char} to the right
T   N  T{char} till before the Nth occurrence of {char} to the left
;   N  ;  repeat the last "f", "F", "t", or "T" N times
,   N  ,  repeat the last "f", "F", "t", or "T" N times in opposite direction
