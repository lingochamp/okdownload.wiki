## The URL response instance-length is dynamic but valid for each block

![](https://user-images.githubusercontent.com/6176417/39394485-229c8c84-4b05-11e8-9d10-1d8c6f728f8e.png)

On this case, you have to discard split block to download this URL, so you need to use `DownloadTask.Builder#setConnectionCount(1)` to ensure the task with the URL is downloading only with one connection. refs [#31](https://github.com/lingochamp/okdownload/issues/31)