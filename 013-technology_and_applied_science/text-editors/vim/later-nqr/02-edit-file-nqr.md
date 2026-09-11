---
author: Justin Bealer
date created: Saturday, September 5th 2026, 8:57:08 am
date modified: Saturday, September 5th 2026, 1:16:54 pm
description:
tags: [unsorted, technology, applied-science, N]
---
## Q_ed Editing a file

    Without !: Fail if changes have been made to the current buffer.
       With !: Discard any changes to the current buffer.
:edit_f  :e[dit][!] {file} edit {file}
:edit    :e[dit][!]  reload the current file
:enew    :ene[w][!]  edit a new, unnamed buffer
:find    :fin[d][!] {file} find {file} in 'path' and edit it
CTRL-^   N  CTRL-^  edit alternate file N (equivalent to ":e")
gf          gf  or ]f  edit the file whose name is under the cursor
:pwd     :pwd   print the current directory name
:cd      :cd [path]  change the current directory to [path]
:cd-     :cd -  back to previous current directory
:file    :f[ile]  print the current file name and the cursor
       position
:file    :f[ile] {name} set the current file name to {name}
:files   :files  show alternate file names

