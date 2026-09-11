---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:26 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_in Inserting text

a   N  a append text after the cursor (N times)
A   N  A append text at the end of the line (N times)
i   N  i insert text before the cursor (N times) (also: <Insert>)
I   N  I insert text before the first non-blank in the line (N times)
gI   N  gI insert text in column 1 (N times)
o   N  o open a new line below the current line, append text (N times)
O   N  O open a new line above the current line, append text (N times)
:startinsert  :star[tinsert][!]  start Insert mode, append when [!] used
:startreplace :startr[eplace][!]  start Replace mode, at EOL when [!] used

in Visual block mode:
v_b_I      I insert the same text in front of all the selected lines
v_b_A      A append the same text after all the selected lines
