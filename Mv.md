The `mv` command is used to move files or folders around.

For example if your directory structure is:
```
.
├── css
├── index.html
└── js
    ├── scripts.js
    └── style.css
```

And you can see that the `style.css` needs to be moved to the `css` folder.

From the top directory you can type:
```
mv js/style.css css
```

which moves the file `style.css` inside the `js` folder into the `css` folder, resulting in:
```
.
├── css
│   └── style.css
├── index.html
└── js
    └── scripts.js
```

You can also move directories too.  
For example 
```
mv js css
``` 

will result in:

```
.
├── css
│   ├── js
│   │   └── scripts.js
│   └── style.css
└── index.html
```

To move the `js` folder out of the `css` directory and into the current one, type:
```
mv css/js .
```
Here you can see the `.` directory being used.

You can press the `tab` key to do an auto-complete if you can't remember the directory name