---
author: Justin Bealer
date created: Saturday, September 5th 2026, 9:20:33 am
date modified: Saturday, September 5th 2026, 1:16:17 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

# Q_ch Changing text

r     N  r{char} replace N characters with {char}
gr     N  gr{char} replace N characters without affecting layout
R     N  R  enter Replace mode (repeat the entered text N times)
gR     N  gR  enter virtual Replace mode: Like Replace mode but without affecting layout
v_b_r        {visual}r{char}    in Visual block mode: Replace each char of the selected text with {char}

---

(change = delete text and enter Insert mode)
c     N  c{motion} change the text that is moved over with {motion}
v_c        {visual}c change the highlighted text
cc     N  cc  change N lines
S     N  S  change N lines
C     N  C  change to the end of the line (and N-1 more lines)
s     N  s  change N characters
v_b_c        {visual}c in Visual block mode: Change each of the selected lines with the entered text
v_b_C        {visual}C in Visual block mode: Change each of the selected lines until end-of-line with the entered text
~     N  ~  switch case for N characters and advance cursor
v_~        {visual}~ switch case for highlighted text
v_u        {visual}u make highlighted text lowercase
v_U        {visual}U make highlighted text uppercase
g~        g~{motion} switch case for the text that is moved over with {motion}
gu        gu{motion} make the text that is moved over with {motion} lowercase
gU        gU{motion} make the text that is moved over with {motion} uppercase
v_g?        {visual}g? perform rot13 encoding on highlighted text
g?        g?{motion} perform rot13 encoding on the text that is moved over with {motion}
CTRL-A  N  CTRL-A add N to the number at or after the cursor
CTRL-X  N  CTRL-X subtract N from the number at or after the cursor
<     N  <{motion} move the lines that are moved over with {motion} one shiftwidth left
<<     N  <<  move N lines one shiftwidth left
>     N  >{motion} move the lines that are moved over with {motion} one shiftwidth right
>>     N  >>  move N lines one shiftwidth right
gq     N  gq{motion} format the lines that are moved over with {motion} to 'textwidth' length
:ce     :[range]ce[nter] [width] center the lines in [range]
:le     :[range]le[ft] [indent] left-align the lines in [range] (with [indent])
:ri     :[range]ri[ght] [width] right-align the lines in [range]
