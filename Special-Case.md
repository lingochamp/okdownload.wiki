## Once the URL response instance-length is dynamic but valid for each block

On this case, you have to discard split block to download this URL, so you need to use `DownloadTask.Builder#setConnectionCount(1)` to ensure the task with the URL is downloading only with one connection. refs [#31](https://github.com/lingochamp/okdownload/issues/31)