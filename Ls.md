The `ls` command is used to show the contents of a directory.

For example, if your directory structure is:
```
.
├── css
│   └── style.css
├── index.html
└── js
    └── scripts.js
```

then typing `ls` will return:
```
css        index.html js
```

You can display the output as a list with the `-l` flag. e.g. `ls -l`:
```
drwxr-xr-x  3 fred  staff  102 Aug  1 10:05 css
-rw-r--r--  1 fred  staff    0 Aug  1 10:05 index.html
drwxr-xr-x  3 fred  staff  102 Aug  1 10:05 js
```

This shows extra info, such as the permissions, the owner, group, size, timestamp, etc.

You can list hidden files with the `-a` flag. e.g. `ls -a`  
This returns:
```
.          ..         css        index.html js
```

You can chain flags together. E.g. `ls -al` returns
```
drwxr-xr-x   5 fred  staff  170 Aug  1 10:05 .
drwx------+ 12 fred  staff  408 Aug  1 10:05 ..
drwxr-xr-x   3 fred  staff  102 Aug  1 10:05 css
-rw-r--r--   1 fred  staff    0 Aug  1 10:05 index.html
drwxr-xr-x   3 fred  staff  102 Aug  1 10:05 js
```