#### If you only use `com.liulishuo.okdownload:okdownload`

There aren't any proguard rules required.

#### If you are using `com.liulishuo.okdownload:okhttp` and `okhttp3`

First of all, please don't forget to add [okhttp proguard rules](https://github.com/square/okhttp#proguard) first, and then add following proguard rules:

```
-keepnames class com.liulishuo.okdownload.core.connection.DownloadOkHttp3Connection
```

#### If you are using `com.liulishuo.okdownload:sqlite`

Please add following proguard rules:

```
-keep class com.liulishuo.okdownload.core.breakpoint.BreakpointStoreOnSQLite {
        public com.liulishuo.okdownload.core.breakpoint.DownloadStore createRemitSelf();
        public com.liulishuo.okdownload.core.breakpoint.BreakpointStoreOnSQLite(android.content.Context);
}
```

---

So if you are using all okdownload provided components and okhttp3 on your project like [sample project](https://github.com/lingochamp/okdownload/tree/master/sample), just added following rules:

```
# ------- because of we using okhttp on sample ----
# https://github.com/square/okhttp/#proguard
-dontwarn okhttp3.**
-dontwarn okio.**
-dontwarn javax.annotation.**
-dontwarn org.conscrypt.**
# A resource is loaded with a relative path so the package of this class must be preserved.
-keepnames class okhttp3.internal.publicsuffix.PublicSuffixDatabase
# ------- end okhttp proguard rules ----

# ------- because of we using com.liulishuo.okdownload:okhttp on sample ----
-keepnames class com.liulishuo.okdownload.core.connection.DownloadOkHttp3Connection
# ------- end com.liulishuo.okdownload:okhttp proguard rules ----

# ------- because of we using com.liulishuo.okdownload:sqlite on sample ----
-keep class com.liulishuo.okdownload.core.breakpoint.BreakpointStoreOnSQLite {
        public com.liulishuo.okdownload.core.breakpoint.DownloadStore createRemitSelf();
        public com.liulishuo.okdownload.core.breakpoint.BreakpointStoreOnSQLite(android.content.Context);
}
# ------- end com.liulishuo.okdownload:sqlite proguard rules ----
```

---