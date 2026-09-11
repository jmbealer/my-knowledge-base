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
## Q_re Repeating commands

.      N  .  repeat last change (with count replaced with N)
q         q{a-z} record typed characters into register {a-z}
q         q{A-Z} record typed characters, appended to register {a-z}
q         q  stop recording
Q         Q  replay last recorded macro
@      N  @{a-z} execute the contents of register {a-z} (N times)
@@      N  @@    repeat previous @{a-z} (N times)
:@      :@{a-z} execute the contents of register {a-z} as an Ex
      command
:@@      :@@  repeat previous :@{a-z}
:g      :[range]g[lobal]/{pattern}/[cmd]
   execute Ex command [cmd] (default: ":p") on the lines
      within [range] where {pattern} matches
:g      :[range]g[lobal]!/{pattern}/[cmd]
   execute Ex command [cmd] (default: ":p") on the lines
      within [range] where {pattern} does NOT match
:so      :so[urce] {file}
   read Ex commands from {file}
:so      :so[urce]! {file}
   read Vim commands from {file}
:sl      :sl[eep] [sec]
   don't do anything for [sec] seconds
gs      N  gs goto Sleep for N seconds
