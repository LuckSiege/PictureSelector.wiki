```sh

getPath(); 原图路径； 指从MediaStore查询返回的路径； Android 10以下版本返回的绝对路径； Android 10及以上版本返回content://类型；

getRealPath(); 绝对路径；包括Android 10版本；

getOriginalPath(); 原图路径；api .isOriginalImageControl();为true时返回；不区分Android版本 都是返回绝对路径；

getCompressPath(); 压缩路径；api .isCompress();为true时返回；

getCutPath(); 裁剪路径；api .isEnableCrop();为true时返回；

getAndroidQToPath(); Android 10及以上版本返回；api .isAndroidQTransform();为true且Android 10及以上版本时返回；

```