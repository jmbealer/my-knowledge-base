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
## Q_st Starting Vim

-file      vim [options] {file} .. start editing one or more files
--      vim [options] -  read file from stdin
-tag      vim [options] -t {tag} edit the file associated with {tag}
-qf      vim [options] -q [fname] start editing in QuickFix mode,
        display the first error
 Most useful Vim arguments (for full list see startup-options)
-+   +[num]      put the cursor at line [num] (default: last line)
-+c   +{command}     execute {command} after loading the file
-+/   +/{pat} {file} ..   put the cursor at the first occurrence of {pat}
-e   -e      Ex-mode  
-R   -R      Read-only mode, implies -n
-m   -m      modifications not allowed (resets 'write' option)
-d   -d      diff-mode  
-b   -b      binary mode
-l   -l      lisp mode
-A   -A      Arabic mode ('arabic' is set)
-H   -H      Hebrew mode (Hebrew keymap & 'rightleft' are set)
-V   -V      Verbose, give informative messages
-r   -r      give list of swap files
-r   -r {file} ..     recover aborted edit session
-n   -n      do not create a swap file
-o   -o [num]     open [num] windows (default: one for each file)
-s   -s {scriptin}     first read commands from the file {scriptin}
-w   -w {scriptout}     write typed chars to file {scriptout} (append)
-W   -W {scriptout}     write typed chars to file {scriptout} (overwrite)
-u   -u {vimrc}     read inits from {vimrc} instead of other inits
-i   -i {shada}     read info from {shada} instead of other files
---   --      end of options, other arguments are file names
--help    --help     show list of arguments and exit
--version --version     show version info and exit
--   -      read file from stdin

