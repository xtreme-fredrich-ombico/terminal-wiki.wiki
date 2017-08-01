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

In addition, each user has a home directory on the mac. (For windows, this would be `C:/Users/fred`) For macs, it looks like: `/Users/fred`. Inside, you'll have folders like:
```
Applications
Desktop
Documents
Downloads
Library
... etc ...
```

You can refer to things from your home directory using the `~` sign. E.g.
```
cd ~/Library
```

This is a shortcut for
```
cd /Users/fred/Library
```