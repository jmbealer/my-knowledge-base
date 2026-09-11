---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:17:05 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_ra Ex ranges

:range   ,  separates two line numbers
:range   ;  idem, set cursor to the first line number
    before interpreting the second one
:range   {number} an absolute line number
:range   .  the current line
:range   $  the last line in the file
:range   %  equal to 1,$ (the entire file)
:range   *  equal to '<,'> (visual area)
:range   't  position of mark t
:range   /{pattern}[/] the next line where {pattern} matches
:range   ?{pattern}[?] the previous line where {pattern} matches
:range   +[num]  add [num] to the preceding line number
       (default: 1)
:range   -[num]  subtract [num] from the preceding line
       number (default: 1)
