# VERA20K-MO · 同步镜像

**[浏览引擎源码（mo 分支）](https://github.com/aaokok/vera20k-MO/tree/mo)** · [同步记录](https://github.com/aaokok/vera20k-MO/actions/workflows/sync.yml) · [双引擎启动工具和补丁](https://github.com/aaokok/mo-dual-launcher)

`mo` 分支镜像 [928274/vera20k-MO 的 mo 分支](https://github.com/928274/vera20k-MO/tree/mo)。获取源码请明确选择该分支。

```sh
git clone --branch mo --single-branch https://github.com/aaokok/vera20k-MO.git
```

默认分支 `automation` 只运行同步任务，每周一北京时间 03:17（周日 UTC 19:17）检查一次，也可在 Actions 手动运行 Sync MO。同步使用 GitHub 的 merge-upstream 接口，检测到本地分叉会停止。请将个人改动保存在其他分支。

编译和打包由 [mo-dual-launcher](https://github.com/aaokok/mo-dual-launcher/actions/workflows/build.yml) 在单独的只读任务中完成。三个补丁仅应用于临时构建目录。
