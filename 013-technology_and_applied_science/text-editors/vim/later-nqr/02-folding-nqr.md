---
author: Justin Bealer
date created: Saturday, September 5th 2026, 8:57:08 am
date modified: Saturday, September 5th 2026, 1:16:56 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---

## Q_fo Folding

'foldmethod' set foldmethod=manual manual folding
  set foldmethod=indent folding by indent
  set foldmethod=expr folding by 'foldexpr'
  set foldmethod=syntax folding by syntax regions
  set foldmethod=marker folding by 'foldmarker'
zf    zf{motion}  operator: Define a fold manually
:fold    :{range}fold  define a fold for {range} lines
zd    zd   delete one fold under the cursor
zD    zD   delete all folds under the cursor
zo    zo   open one fold under the cursor
zO    zO   open all folds under the cursor
zc    zc   close one fold under the cursor
zC    zC   close all folds under the cursor
zm    zm   fold more: decrease 'foldlevel'
zM    zM   close all folds: make 'foldlevel' zero
zr    zr   reduce folding: increase 'foldlevel'
zR    zR   open all folds: make 'foldlevel' max.
zn    zn   fold none: reset 'foldenable'
zN    zN   fold normal set 'foldenable'
zi    zi   invert 'foldenable'
