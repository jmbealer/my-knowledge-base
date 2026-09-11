---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:19 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_de Deleting text

x   N  x  delete N characters under and after the cursor
<Del>   N  <Del> delete N characters under and after the cursor
X   N  X  delete N characters before the cursor
d   N  d{motion} delete the text that is moved over with {motion}
v_d      {visual}d delete the highlighted text
dd   N  dd  delete N lines
D   N  D  delete to the end of the line (and N-1 more lines)
J   N  J  join N-1 lines (delete <EOL>s)
v_J      {visual}J join the highlighted lines
gJ   N  gJ  like "J", but without inserting spaces
v_gJ      {visual}gJ like "{visual}J", but without inserting spaces
:d   :[range]d [x] delete [range] lines [into register x]
