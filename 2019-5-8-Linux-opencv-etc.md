
### opencv2.4.13.6
```
 dependencies:cmake qt4
 * how to install opencv : https://gist.github.com/sedovolosiy/6711123a9e5a73a6ce519e80338d0067
 * how to install cmake : https://www.cnblogs.com/freeweb/p/5788729.html
```

### using proxy in virtual box
```
 run as root user:export http_proxy=http:// xxx
```

### some questions
```
1. Why does bash say No such file or directory when the file is on the path
A: You need to type hash -r to rebuild the shell's command hash table.  It still "remembers" having found cmake in
/usr/bin, so it just goes there, rather than searching through the search path again.

Or you could start a new shell.  Or logout and login again, or reboot

```