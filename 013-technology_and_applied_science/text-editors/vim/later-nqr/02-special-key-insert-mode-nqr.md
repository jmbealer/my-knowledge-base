---
author: Justin Bealer
date created: "{{date}}"
date modified:
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_ss Special keys in Insert mode

i_CTRL-V   CTRL-V {char}..   insert character literally, or enter decimal
         byte value
i_<NL>   <NL> or <CR> or CTRL-M or CTRL-J
      begin new line
i_CTRL-E   CTRL-E    insert the character from below the cursor
i_CTRL-Y   CTRL-Y    insert the character from above the cursor
i_CTRL-A   CTRL-A    insert previously inserted text
i_CTRL-@   CTRL-@    insert previously inserted text and stop
         Insert mode
i_CTRL-R   CTRL-R {register} insert the contents of a register
i_CTRL-N   CTRL-N    insert next match of identifier before the
         cursor
i_CTRL-P   CTRL-P    insert previous match of identifier before
         the cursor
i_CTRL-X   CTRL-X ...   complete the word before the cursor in
         various ways
i_<BS>   <BS> or CTRL-H   delete the character before the cursor
i_<Del>   <Del>    delete the character under the cursor
i_CTRL-W   CTRL-W    delete word before the cursor
i_CTRL-U   CTRL-U    delete all entered characters in the current
         line
i_CTRL-T   CTRL-T    insert one shiftwidth of indent in front of
           the current line
i_CTRL-D   CTRL-D    delete one shiftwidth of indent in front of
         the current line
i_0_CTRL-D   0 CTRL-D   delete all indent in the current line
i_^_CTRL-D   ^ CTRL-D   delete all indent in the current line,
         restore indent in next line
