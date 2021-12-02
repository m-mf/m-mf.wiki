To view m&mf debug output, do the following:

1. install Logger from http://forums.mudlet.org/viewtopic.php?t=1424
1. move Logger scripts above m&mf scripts so they load first
1. build your m&mf:

       On Ubuntu:  `./generate.lua -o -d <your class>`

       In Windows:  `generate.lua -o -d <your class>`

       On OSX:  `lua5.1 generate.lua -o -d <your class>`


1. re-open your profile, reconnect, and you'll see ~/.config/mudlet/profiles/<profile>/log/m-mf.txt appear. It's best to open it with something like [https://www.sublimetext.com/](Sublime Text) which can auto-update the view as the log is written.