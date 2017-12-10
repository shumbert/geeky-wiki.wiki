# gdb
## disassemble
```
set disassembly-flavor intel
disassemble main
```

## set up break points
```
break *main
break *0x0000000000400607
```
## run the program
```
run
run arg1 arg2 ...
```

## dump registers
```
info registers
```

## set registers
```
set $eax=0
```

## step
```
si # go into functions
ni # do not go into functions
```

## print address
```
x/s <address> # print as string
```

## Misc
```
<ENTER> # repeat previous intruction
```
