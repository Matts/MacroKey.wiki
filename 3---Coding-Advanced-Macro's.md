### Since 1.1.5 - We now support programming!

Since 1.1.5 you are able to do basic programming to customize your macro's more. There are 2 keywords at this moment "exec" and "sleep".

Examples: 
`exec "/gamemode 1"; sleep 2; exec "I am now able to fly in gamemode 1 :)"; sleep 2; exec "/gamemode 1"; sleep 2; exec "Now not anymore!"`

### Technical stuff
>The compiler does not listen to spaces, you are required to place a semicolon after every operation and follow the basic principles of literals

### Known Bugs:
As far as I know the only bug is that the exec is appended upon the sleep, this makes it that it's not possible to put in a double sleep.