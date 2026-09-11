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
## Q_qf Quickfix commands

:cc    :cc [nr] display error [nr] (default is the same again)
:cnext   :cn  display the next error
:cprevious   :cp  display the previous error
:clist   :cl  list all errors
:cfile   :cf  read errors from the file 'errorfile'
:cgetbuffer   :cgetb  like :cbuffer but don't jump to the first error
:cgetfile   :cg  like :cfile but don't jump to the first error
:cgetexpr   :cgete  like :cexpr but don't jump to the first error
:caddfile   :caddf  add errors from the error file to the current
       quickfix list
:caddexpr   :cad  add errors from an expression to the current
       quickfix list
:cbuffer   :cb  read errors from text in a buffer
:cexpr   :cex  read errors from an expression
:cquit   :cq  quit without writing and return error code (to
       the compiler)
:make    :make [args] start make, read errors, and jump to first
       error
:grep    :gr[ep] [args] execute 'grepprg' to find matches and jump to
       the first one
