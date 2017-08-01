On macs, and also linux machines, the current and top level directory have special references.
They are `.`, and `..`

For example, if you are in a directory `~/Documents/web/css`

and you want to navigate up a directory, to `~/Documents/web/`, you can type the change directory command:

```
cd ..
```

The `.` doesn't really seem useful when changing directories. Typing 
```
cd .
```
will just keep you on the same directory. However it has more use when try to run a script or program that lives in the same directory:

```
./hello.sh
```