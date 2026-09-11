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
## Q_co Complex changes

!      N  !{motion}{command}<CR>
   filter the lines that are moved over through {command}
!!      N  !!{command}<CR>
   filter N lines through {command}
v_!         {visual}!{command}<CR>
   filter the highlighted lines through {command}
:range!  :[range]! {command}<CR>
   filter [range] lines through {command}
=      N  ={motion}
   filter the lines that are moved over through 'equalprg'
==      N  == filter N lines through 'equalprg'
v_=         {visual}=
   filter the highlighted lines through 'equalprg'
:s      :[range]s[ubstitute]/{pattern}/{string}/[g][c]
   substitute {pattern} by {string} in [range] lines;
      with [g], replace all occurrences of {pattern};
      with [c], confirm each replacement
:s      :[range]s[ubstitute] [g][c]
   repeat previous ":s" with new range and options
&         &  Repeat previous ":s" on current line without options
:ret      :[range]ret[ab][!] [tabstop]
   set 'tabstop' to new value and adjust white space
      accordingly
