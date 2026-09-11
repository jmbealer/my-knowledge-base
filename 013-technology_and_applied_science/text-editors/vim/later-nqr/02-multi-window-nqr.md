---
author: Justin Bealer
date created: Saturday, September 5th 2026, 8:57:08 am
date modified: Saturday, September 5th 2026, 1:16:57 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_wi Multi-window commands

CTRL-W_s   CTRL-W s  or  :split split window into two parts
:split_f   :split {file}  split window and edit {file} in one of them
:vsplit   :vsplit {file}  same, but split vertically
:vertical   :vertical {cmd}  make {cmd} split vertically
:sfind   :sf[ind] {file}  split window, find {file} in 'path' and edit it
:terminal   :terminal {cmd}  open a terminal window
CTRL-W_]   CTRL-W ]  split window and jump to tag under cursor
CTRL-W_f   CTRL-W f  split window and edit file name under the cursor
CTRL-W_^   CTRL-W ^  split window and edit alternate file
CTRL-W_n   CTRL-W n  or  :new create new empty window
CTRL-W_q   CTRL-W q  or  :q[uit] quit editing and close window
CTRL-W_c   CTRL-W c  or  :clo[se] make buffer hidden and close window
CTRL-W_o   CTRL-W o  or  :on[ly] make current window only one on the screen
CTRL-W_j   CTRL-W j  move cursor to window below
CTRL-W_k   CTRL-W k  move cursor to window above
CTRL-W_CTRL-W   CTRL-W CTRL-W  move cursor to window below (wrap)
CTRL-W_W   CTRL-W W  move cursor to window above (wrap)
CTRL-W_t   CTRL-W t  move cursor to top window
CTRL-W_b   CTRL-W b  move cursor to bottom window
CTRL-W_p   CTRL-W p  move cursor to previous active window
CTRL-W_r   CTRL-W r  rotate windows downwards
CTRL-W_R   CTRL-W R  rotate windows upwards
CTRL-W_x   CTRL-W x  exchange current window with next one
CTRL-W_=   CTRL-W =  make all windows equal height & width
CTRL-W_-   CTRL-W -  decrease current window height
CTRL-W_+   CTRL-W +  increase current window height
CTRL-W__   CTRL-W_  set current window height (default: very high)
CTRL-W_<   CTRL-W <  decrease current window width
CTRL-W_>   CTRL-W >  increase current window width
CTRL-W_bar   CTRL-W |  set current window width (default: widest possible)
