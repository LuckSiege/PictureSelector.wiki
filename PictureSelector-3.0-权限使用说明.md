```sh
isCameraForegroundService(true);的时候需要使用此权限，拍照开启一个前台服务用于增强保活部分机型

<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

```sh
ofAudio模式或使用CameraX录视频(用于麦克风收集声音信息)需要使用此权限

<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

```sh
使用仿微信样式时需要使用此权限，用于预览页长按拖拽震动提醒

<uses-permission android:name="android.permission.VIBRATE" />
```

```sh
Android 13版本适配，细化存储权限

<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
```

