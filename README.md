# haos-cn-update-core
Home Assistant OS (haos) upgrade Home Assistant Core for Chinese mainland user

As deepseek advised, user need to upgrade core in root shell console of VirutalBox virtual machine when fails to download in Home Assistant Web UI.<br />
根据 Deepseek 建议，如果在 Home Assistant 网页点"更新" core 但总是失败，需要进入虚拟机的终端命令行，手工从国内镜像站拉取指定版本的 core 镜像。

After docker image is pulled and tagged, user can click "Upgrade" again in Home Assistant Web UI, haos will install the downloaded image from local.<br />
之后，可以在 Home Assistant 网页再次点"更新"，haos 会使用已经下载的镜像完成更新。

Such like when version is 2026.12.12, docker commands should look like below. (docker mirro site uses ghcr.nju.edu.cn as sample)<br />
例如当版本是 2026.12.12，docker 命令行如下所示 （示例镜像站采用南京大学 ghcr.nju.edu.cn）

```
docker pull ghcr.nju.edu.cn/home-assistant/qemux86-64-homeassistant:2026.12.2
docker tag ghcr.nju.edu.cn/home-assistant/qemux86-64-homeassistant:2026.12.2 ghcr.io/home-assistant/qemux86-64-homeassistant:2026.12.2
```

Script "update-core" will check latest version from mirror site, then ask user whether to download (pull and tag).<br />
脚本 "update-core" 会从镜像站检查最新版本，然后询问是否下载。

Script should be placed under /mnt/data/supervisor/homeassistant/ , as other folders are read-only.<br />
脚本应该放置在 /mnt/data/supervisor/homeassistant/ ，因为其他目录都是只读。

Remember to make it executable.<br />
记得运行 "chmod +x update-core".

JUST FOR REFERENCE<br />
脚本不是用 AI 写的，于是存在很多问题。仅作参考。
