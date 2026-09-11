---
author: Justin Bealer
date created: Saturday, September 5th 2026, 8:57:08 am
date modified: Saturday, September 5th 2026, 1:16:40 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_wq Writing and quitting

:w     :[range]w[rite][!]  write to the current file
:w_f     :[range]w[rite] {file} write to {file}, unless it already exists
:w_f     :[range]w[rite]! {file} write to {file}.  Overwrite an existing file
:w_a     :[range]w[rite][!] >>  append to the current file
:w_a     :[range]w[rite][!] >> {file} append to {file}
:w_c     :[range]w[rite] !{cmd} execute {cmd} with [range] lines as standard input
:up     :[range]up[date][!]  write to current file if modified
:wall     :wa[ll][!]   write all changed buffers
:q     :q[uit]  quit current buffer, unless changes have been made; Exit Vim when there are no other non-help buffers
:q     :q[uit]!  quit current buffer always, discard any changes.  Exit Vim when there are no other non-help buffers
:qa     :qa[ll]  exit Vim, unless changes have been made
:qa     :qa[ll]!  exit Vim always, discard any changes
:cq     :cq   quit without writing and return error code
:wq     :wq[!]  write the current file and exit
:wq     :wq[!] {file}  write to {file} and exit
:xit     :x[it][!] [file] like ":wq" but write only when changes have been made
ZZ        ZZ   same as ":x"
ZQ        ZQ   same as ":q!"
:xall     :xa[ll][!]  or :wqall[!] write all changed buffers and exit
:stop     :st[op][!]  suspend Vim or start new shell; if 'aw' option is set and [!] not given write the buffer
CTRL-Z     CTRL-Z  same as ":stop"
