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
## Q_ta Using tags

:ta      :ta[g][!] {tag} jump to tag {tag}
:ta      :[count]ta[g][!] jump to [count]'th newer tag in tag list
CTRL-]      CTRL-]  jump to the tag under cursor, unless changes
       have been made
:ts      :ts[elect][!] [tag] list matching tags and select one to jump to
:tjump   :tj[ump][!] [tag] jump to tag [tag] or select from list when
       there are multiple matches
:ltag    :lt[ag][!] [tag] jump to tag [tag] and add matching tags to the
       location list
:tags    :tags  print tag list
CTRL-T   N  CTRL-T  jump back from Nth older tag in tag list
:po      :[count]po[p][!] jump back from [count]'th older tag in tag list
:tnext   :[count]tn[ext][!] jump to [count]'th next matching tag
:tp      :[count]tp[revious][!] jump to [count]'th previous matching tag
:tr      :[count]tr[ewind][!] jump to [count]'th matching tag
:tl      :tl[ast][!]  jump to last matching tag
:ptag    :pt[ag] {tag} open a preview window to show tag {tag}
CTRL-W_}    CTRL-W }  like CTRL-] but show tag in preview window
:pts     :pts[elect]  like ":tselect" but show tag in preview window
:ptjump  :ptj[ump]  like ":tjump" but show tag in preview window
:pclose  :pc[lose]  close tag preview window
CTRL-W_z    CTRL-W z  close tag preview window
