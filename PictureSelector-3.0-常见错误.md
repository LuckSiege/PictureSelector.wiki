一、针对部分华为Android 10以上机型出现图片加载不出来或者一直loading黑屏问题，经验证是系统兼容性问题；

   1.当频繁调用context.getContentResolver().openInputStream();方法时可能会造成io线程阻塞问题；

   2.现提供的解决方案；

   （1）设置 targetSdkVersion=28; 

   （2）设置 targetSdkVersion=29且在AndroidManifest.xml application标签下requestLegacyExternalStorage=true,这个属性的作
用是跳过沙盒机制

二、PictureSelector兼容了Android最新版本特性，所以用的一些Android系统库版本比较高有些用户本地使用的环境比较老可能会有相应报错，可根据错误提示在网络上搜索相关解决方案

三、 ImageEngine java.lang.NullPointerException 异常

	java.lang.NullPointerException: imageEngine is null,Please implement ImageEngine
解决方案 需要给PictureSelector .setImageEngine图片引擎，具体参考demo [GlideEngine](https://github.com/LuckSiege/PictureSelector/blob/version_component/app/src/main/java/com/luck/pictureselector/GlideEngine.java)
	

四、集成lStar not found.异常，原因是androidx.core:core引入版本时内部使用了.+号；默认会下载最新版本库导致不兼容；
	
	res/values/values.xml:105:5-114:25: AAPT: error: resource android:attr/lStar not found.

解决方案在app/build.gradle添加如下代码：

    configurations.all {
        resolutionStrategy {
            force 'androidx.core:core-ktx:1.6.0'
            force 'androidx.core:core:1.6.0'

            force 'androidx.appcompat:appcompat:1.3.1'
            force "androidx.activity:activity:1.3.1"
            force "androidx.fragment:fragment:1.3.1"
        }
    }

Android 11手机拍照或录像没反应问题；再AndroidManifest.xml下添加如下代码:

    <queries package="${applicationId}">
        <intent>
            <action android:name="android.media.action.IMAGE_CAPTURE">

            </action>
        </intent>
        <intent>
            <action android:name="android.media.action.ACTION_VIDEO_CAPTURE">

            </action>
        </intent>
    </queries>


五、Invoke-customs are only supported starting with Android O (--min-api 26) 错误

解决方案在app/build.gradle添加如下代码：

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }



六、裁剪 java.lang.IllegalStateException: This Activity already has an action bar supplied by the window decor. Do not request 
Window.FEATURE_SUPPORT_ACTION_BAR and set windowActionBar to false in your theme to use a Toolbar instead.

1.在主应用的styles文件中添加去掉ActionBar的theme

    <style name="AppTheme.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
    </style>
    
2.修改UCropActivity AndroidManifest.xml中的theme

	<activity
	    android:name="com.yalantis.ucrop.UCropActivity"
	    android:theme="@style/AppTheme.NoActionBar" />

六、预览网络视频提示权限错误问题？

   AndroidManifest.xml
```sh
android:usesCleartextTraffic="true"
```

七、获取资源图片宽高或为0的情况？

1.有部分图片从MediaStore查询出来宽高就为0，可能是本地图库里并没有存储到宽高信息；可以再使用时根据如下方法重新获取:

```sh
MediaUtils.getImageSize
MediaUtils.getVideoSize
```

 