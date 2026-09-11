---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:17:00 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_vc Various commands

CTRL-L      CTRL-L clear and redraw the screen
CTRL-G      CTRL-G show current file name (with path) and cursor
       position
ga       ga  show ascii value of character under cursor in
       decimal, hex, and octal
g8       g8  for utf-8 encoding: show byte sequence for
       character under cursor in hex
g_CTRL-G      g CTRL-G show cursor column, line, and character
       position
CTRL-C      CTRL-C during searches: Interrupt the search
<Del>       <Del> while entering a count: delete last character
:version   :ve[rsion] show version information
:normal   :norm[al][!] {commands}
    execute Normal mode commands
:exmode   1q:  switch to Ex-mode
:redir   :redir >{file}  redirect messages to {file}
:silent   :silent[!] {command} execute {command} silently
:confirm   :confirm {command} quit, write, etc., asking about
     unsaved changes or read-only files
:browse   :browse {command} open/read/write file, using a
     file selection dialog
