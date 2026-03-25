# 前言

Polymerium 的哲学不允许有扫盘和未取得用户许可的情况下读写软件数据目录以外的文件和目录，因此对于定位 Java 可执行文件依赖于用户手动设置和“Java runtime Just in Time”。

# 手动设置可执行文件路径

在不同平台，可执行文件有不同的后缀，而且对于不同运行要求，会使用不同的可执行文件（`java`或`javaw`），因此这里只考虑 Java 基础目录这个概念，即 `jre/(bin/java.exe)` 或包含 `java.exe`/`java` 的目录。

以下是常见的目录所在位置

- Linux(ArchLinux): /lib/jvm/jre-openjdk
- Windows: C:\Program Files\Java\java8-jdk

由于Polymerium 的哲学认为用户的决定大于程序的决定，因此软件无条件相信用户在设置时选择的运行时版本是正确的，不会在此基础上加以验证或者提示。

**注意**：软件使用 `java --version` 来 probe 运行时的版本（仅供显示用，不会用于作为运行时版本参考），注意甄别选择的 `java`/`java.exe` 是否包含可执行文件包含有害代码。

# Java runtime Just in Time

如果用户没有设置可用的运行时版本，Polymerium 会在部署实例时额外部署所需要的 Java 运行时。但是不用担心，这份运行时是部署在缓存目录里，可以随时被移出，除了硬盘里多了几个文件外不会有注册表和这个目录外的其他文件被读写。