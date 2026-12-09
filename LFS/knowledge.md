`/proc/mounts` describe all the mount point.
Here document. for example,
```bash
sudo fdisk "LFS_DISK" << EOF
#The interactive command is written here.
o       #new partition table
n       #new partition
p       #primary partition
+100M   #size of partition
EOF
```


`mkdir -pv` -p automatically create multi-level directories.-v just shown new directories.
`chown -vR` chown command:change the owner and group of files/directories.-v verbose,deital output mode.-R recursive.Recursively handle all files and subdirectories in a directory.

$LFS/sources is used to linux for scratch, download Tarbolt into sources directionary.
the preliminary cross compiler set $LFS/tools.
boot...bin...var.this stuff is Linux stuff ,or FSH stuff. 
FSH is a file system heirarchy, which is a standard on Unix system.

case syntax
```bash
case variable in
	pattern1) command ;;
	pattern2) command ;;
esac
```

Bash script conditional statement
The `[` is the POSIX `test` command, not the bracket symbol, and **must have spaces before and after**
for example
```bash
if [ ! -d "$LFS" ]; then
    #execute code inside when $LFS is not directory(does not exist or a file)
fi
```

| expression | meaning |
| ---- | ---- |
| `-e FILE` | file / directory / link exist(any type) |
| `-f FILE` | exist and is a normal file|
| `-d FILE` | exist and is a directory |
| `-r FILE` | object readable |
| `-w FILE` | object writable |
| `-x FILE` | object executable |
| `-z VAR` | the variable is an empty string |
| `-n VAR` | the variable is not empty |



