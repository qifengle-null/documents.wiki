1、docker ps | grep orch

容器所挂宿主机目录：/var/lib/docker/containers/30146fafd6e79c1d00684b0ce646f370849dc93afecdef138c06b2082730fd25/



2、ll /dev/disk/by-path



describe看容器所挂pv



修复磁盘：

fsck  -y /dev/disk/by-path/ip>>>-1



github地址:

https://github.com/SecurityNeo/ReadingNotes/blob/master/Linux/%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F/EXT%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9F%E5%8E%9F%E7%90%86.md

