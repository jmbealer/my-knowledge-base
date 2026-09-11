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
## Q_sy Syntax Highlighting

:syn-on   :syntax on  start using syntax highlighting
:syn-off   :syntax off  stop using syntax highlighting
:syn-keyword   :syntax keyword {group-name} {keyword} .. add a syntax keyword item
:syn-match   :syntax match {group-name} {pattern} ... add syntax match item
:syn-region   :syntax region {group-name} {pattern} ... add syntax region item
:syn-sync   :syntax sync [ccomment | lines {N} | ...] tell syntax how to sync
:syntax   :syntax [list]  list current syntax items
:syn-clear   :syntax clear  clear all syntax info
:highlight   :highlight clear clear all highlight info
:highlight   :highlight {group-name} {key}={arg} .. set highlighting for {group-name}
:filetype   :filetype on  switch on file type detection, without syntax highlighting
:filetype   :filetype plugin indent on switch on file type detection, with automatic indenting and settings

