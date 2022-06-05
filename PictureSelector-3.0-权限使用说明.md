```sh
isCameraForegroundService(true);的时候需要使用此权限，拍照开启一个前台服务用于增强保活部分机型

<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

```sh
ofAudio模式或使用CameraX录视频(用于麦克风收集声音信息)需要使用此权限

<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

```sh
isOpenClickSound(true);或者使用仿微信样式时需要使用些权限

<uses-permission android:name="android.permission.VIBRATE" />
```

```sh
Android 12上如果未开启读写权限时，需要用到此权限跳转至系统设置界面

<uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />
```

