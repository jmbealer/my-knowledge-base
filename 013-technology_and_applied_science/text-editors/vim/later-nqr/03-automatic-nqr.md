---
author: Justin Bealer
date created: Saturday, September 5th 2026, 8:57:08 am
date modified: Saturday, September 5th 2026, 1:17:03 pm
description:
tags:
  - unsorted
  - technology
  - applied-science
---
## Q_ac Automatic Commands

shada-file   read registers, marks, history at startup, save when exiting.
:rshada   :rsh[ada] [file] read info from ShaDa file [file]
:rshada   :rsh[ada]! [file] idem, overwrite existing info
:wshada   :wsh[ada] [file] add info to ShaDa file [file]
:wshada   :wsh[ada]! [file] write info to ShaDa file [file]
modeline   Automatic option setting when editing a file
modeline   vim:{set-arg}: .. In the first and last lines of the
     file (see 'ml' option), {set-arg} is
     given as an argument to ":set"
autocommand   Automatic execution of commands on certain events.
:autocmd   :au     list all autocommands
:autocmd   :au {event}    list all autocommands for {event}
:autocmd   :au {event} {pat}   list all autocommands for {event}
       with {pat}
:autocmd   :au {event} {pat} {cmd}   enter new autocommands for {event}
       with {pat}
:autocmd   :au!     remove all autocommands
:autocmd   :au! {event}    remove all autocommands for {event}
:autocmd   :au! * {pat}    remove all autocommands for {pat}
:autocmd   :au! {event} {pat}   remove all autocommands for {event}
       with {pat}
:autocmd   :au! {event} {pat} {cmd}  remove all autocommands for {event}
       with {pat} and enter new one

