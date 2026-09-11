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

## Q_ma Marks and motions

m        m{a-zA-Z} mark current position with mark {a-zA-Z}
`a{a-z} go to mark {a-z} within current file
`A{A-Z} go to mark {A-Z} in any file
`0{0-9} go to the position where Vim was previously exited
``       ``  go to the position before the last jump
`quote"  go to the position when last editing this file
`[[  go to the start of the previously operated or put text
`]]  go to the end of the previously operated or put text
`<<  go to the start of the (previous) Visual area
`>>  go to the end of the (previous) Visual area
`..  go to the position of the last change in this file
'        '{a-zA-Z0-9[]'"<>.}
   same as, but on the first non-blank in the line
:marks  :marks print the active marks
CTRL-O  N  CTRL-O go to Nth older position in jump list
CTRL-I  N  CTRL-I go to Nth newer position in jump list
:ju     :ju[mps] print the jump list


