- ctr  is the CLI (Command Line Interface) tool that comes with containerd
- [nerdctl](https://github.com/containerd/nerdctl) contaiNERD CTL - Docker-compatible CLI for containerd


---

```sh
ps -ef --forest
```
ps：current process \
-e（--all）：all proceesses \
-f（--full-format）： UID（user ID）、PID（process ID）、PPID（parent process ID）etc \
--forest: tree（similar to pstree）

---

```sh
ctr task attach <namespace>/<container_id>
ctr task attach <container_id> # in default namespace
```
attach currently  running container