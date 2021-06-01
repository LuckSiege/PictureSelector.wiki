##### LocalMedia对象中包含6种路径，具体说明如下；

```sh

getPath(); 原始路径；指从MediaStore查询返回的路径；Android 10以下版本返回的是绝对路径；10及以上版本返回content://类型；

getRealPath(); 绝对路径；但在Android 10及以上版本且开启了沙盒机制下，则不能直接使用(无权限访问)；

getOriginalPath(); 原图路径；isOriginalImageControl(true);且勾选了原图选项时返回；不区分Android版本 都是返回可用的绝对路径；

getCompressPath(); 压缩路径；isCompress(true);时返回；*注意 如果小于 minimumCompressSize();值时可能为空

getCutPath(); 裁剪路径；isEnableCrop(true);时返回；

getAndroidQToPath(); Android 10及以上版本特有路径；isAndroidQTransform(true);时返回；

......

以上为6种路径的详细说明；具体使用哪一种根据用户的PictureSelector配制和业务场景来~

```