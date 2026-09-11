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
## Q_km Key mapping

:map       :ma[p] {lhs} {rhs}   map {lhs} to {rhs} in Normal and Visual mode
:map!      :ma[p]! {lhs} {rhs}  map {lhs} to {rhs} in Insert and Command-line
         mode
:noremap   :no[remap][!] {lhs} {rhs}
      same as ":map", no remapping for this {rhs}
:unmap     :unm[ap] {lhs}   remove the mapping of {lhs} for Normal and
         Visual mode
:unmap!    :unm[ap]! {lhs}   remove the mapping of {lhs} for Insert and
         Command-line mode
:map_l     :ma[p] [lhs]   list mappings (starting with [lhs]) for
         Normal and Visual mode
:map_l!    :ma[p]! [lhs]   list mappings (starting with [lhs]) for
         Insert and Command-line mode
:cmap      :cmap/:cunmap/:cnoremap
      like ":map!"/":unmap!"/":noremap!" but for
         Command-line mode only
:imap      :imap/:iunmap/:inoremap
      like ":map!"/":unmap!"/":noremap!" but for
         Insert mode only
:nmap      :nmap/:nunmap/:nnoremap
      like ":map"/":unmap"/":noremap" but for
         Normal mode only
:vmap      :vmap/:vunmap/:vnoremap
      like ":map"/":unmap"/":noremap" but for
         Visual mode only
:omap      :omap/:ounmap/:onoremap
      like ":map"/":unmap"/":noremap" but only for
         when an operator is pending
:mapc      :mapc[lear]   remove mappings for Normal and Visual mode
:mapc      :mapc[lear]!   remove mappings for Insert and Cmdline mode
:imapc     :imapc[lear]   remove mappings for Insert mode
:vmapc     :vmapc[lear]   remove mappings for Visual mode
:omapc     :omapc[lear]   remove mappings for Operator-pending mode
:nmapc     :nmapc[lear]   remove mappings for Normal mode
:cmapc     :cmapc[lear]   remove mappings for Cmdline mode
:mkexrc    :mk[exrc][!] [file]  write current mappings, abbreviations, and
         settings to [file] (default: ".exrc";
         use ! to overwrite)
:mkvimrc   :mkv[imrc][!] [file]
      same as :mkexrc, but with default ".nvimrc"
:mksession :mks[ession][!] [file]
      like ":mkvimrc", but store current files,
         windows, etc. too, to be able to continue
         this session later
