---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:22 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_cm Copying and moving text

quote     "{char} use register {char} for the next delete, yank, or put
:reg     :reg  show the contents of all registers
:reg     :reg {arg} show the contents of registers mentioned in {arg}
y     N  y{motion} yank the text moved over with {motion} into a register
v_y        {visual}y yank the highlighted text into a register
yy     N  yy  yank N lines into a register
Y     N  Y  yank N lines into a register Note: Mapped to "y$" by default. default-mappings
p     N  p  put a register after the cursor position (N times)
P     N  P  put a register before the cursor position (N times)
]p     N  ]p  like p, but adjust indent to current line
[p     N  [p  like P, but adjust indent to current line
gp     N  gp  like p, but leave cursor after the new text
gP     N  gP  like P, but leave cursor after the new text
