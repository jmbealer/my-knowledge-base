---
author: Justin Bealer
date created: Saturday, September 5th 2026, 8:57:08 am
date modified: Saturday, September 5th 2026, 1:16:52 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_bu Buffer list commands

:buffers   :buffers  or  :files list all known buffer and file names
:ball    :ball   or  :sball edit all args/buffers
:unhide   :unhide   or  :sunhide edit all loaded buffers
:badd    :badd {fname}  add file name {fname} to the list
:bunload   :bunload[!] [N]  unload buffer [N] from memory
:bdelete   :bdelete[!] [N]  unload buffer [N] and delete it from the buffer list in current window  in new window
:buffer   :[N]buffer [N]     :[N]sbuffer [N]     to arg/buf N
:bnext   :[N]bnext [N]      :[N]sbnext [N]      to Nth next arg/buf
:bNext   :[N]bNext [N]      :[N]sbNext [N]      to Nth previous arg/buf
:bprevious   :[N]bprevious [N]  :[N]sbprevious [N]  to Nth previous arg/buf
:bfirst   :bfirst            :sbfirst            to first arg/buf
:blast   :blast            :sblast             to last arg/buf
:bmodified   :[N]bmod [N]       :[N]sbmod [N]       to Nth modified buf

