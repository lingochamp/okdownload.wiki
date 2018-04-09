> - Please enable logs on console print by OkDownload through `Util.enableConsoleLog()`
> - You also can set your own `Logger` through `Util.setLogger(Logger)`

You can use [okcat](https://github.com/Jacksgong/okcat) to read the detail on the sample(`-c` is just for clear old adb log before running):

![][okcat_img]

```
okcat -y=okcat-okdownload -c
```

It's also very recommended debug sample project first:

![][sample_home_img]

![][single_download_img]![][each_block_progress_img]
![][bunch_download_img]![][queue_download_img]

[sample_home_img]: https://github.com/lingochamp/okdownload/raw/master/art/sample-home.jpeg
[single_download_img]: https://github.com/lingochamp/okdownload/raw/master/art/single-download.gif
[each_block_progress_img]: https://github.com/lingochamp/okdownload/raw/master/art/each-block-progress.gif
[bunch_download_img]: https://github.com/lingochamp/okdownload/raw/master/art/bunch-download.gif
[queue_download_img]: https://github.com/lingochamp/okdownload/raw/master/art/queue-download.gif
[okcat_img]: https://github.com/lingochamp/okdownload/raw/master/art/okcat.png