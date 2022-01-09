 
	
##### 如果设置主题？

1、通过.setSelectorUIStyle();  详情参阅[文档](https://github.com/LuckSiege/PictureSelector/wiki/PictureSelector-3.0-%E4%B8%BB%E9%A2%98api%E8%AF%B4%E6%98%8E)

2、通过重载Layout布局文件修改主题
	
	.setInjectLayoutResourceListener(new OnInjectLayoutResourceListener() {
	     @Override
	     public int getLayoutResourceId(Context context, int resourceSource) {
	          switch (resourceSource) {
	                case InjectResourceSource.MAIN_SELECTOR_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_fragment_selector;
	                case InjectResourceSource.PREVIEW_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_fragment_preview;
	                case InjectResourceSource.MAIN_ITEM_IMAGE_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_item_grid_image;
	                case InjectResourceSource.MAIN_ITEM_VIDEO_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_item_grid_video;
	                case InjectResourceSource.MAIN_ITEM_AUDIO_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_item_grid_audio;
	                case InjectResourceSource.ALBUM_ITEM_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_album_folder_item;
	                case InjectResourceSource.PREVIEW_ITEM_IMAGE_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_preview_image;
	                case InjectResourceSource.PREVIEW_ITEM_VIDEO_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_preview_video;
	                case InjectResourceSource.PREVIEW_GALLERY_ITEM_LAYOUT_RESOURCE:
	                    return R.layout.ps_custom_preview_gallery_item;
	                default:
	                    return 0;
	            }
	     }
	 });
 


##### 沙盒环境下如何获取外部资源的File文件 ？
	SDK_INT >=29时无法直接获取到可用的外部资源的File文件，
	可以通过.setSandboxFileEngine接口，实现拷贝至沙盒内的方式
示例代码：

	.setSandboxFileEngine(new SandboxFileEngine() {
        @Override
        public void onStartSandboxFileTransform(Context context, boolean isOriginalImage, int index, LocalMedia media, OnCallbackIndexListener<LocalMedia> call) {
        	// 以下只是示例代码，用户也可以自由实现拷贝逻辑；前提是遵守相应处理规则
        	
			// 复制文件至应用沙盒内
            if (PictureMimeType.isContent(media.getAvailablePath())) {
                String sandboxPath = SandboxTransformUtils.copyPathToSandbox(context, media.getPath(),
                        media.getMimeType());
                media.setSandboxPath(sandboxPath);
            }
            
			// 如果勾选了原图，再复制原图文件至应用沙盒内
            if (isOriginalImage) {
                String originalPath = SandboxTransformUtils.copyPathToSandbox(context, media.getPath(),
                        media.getMimeType());
                media.setOriginalPath(originalPath);
                media.setOriginal(!TextUtils.isEmpty(originalPath));
            }
            
            // 把结果再返回给PictureSelector
            listener.onCall(media, index);                     
          }
      });


##### 如何使用压缩 ？
以Luban压缩为例：

	.setCompressEngine(new CompressEngine() {
	     @Override
	     public void onStartCompress(Context context, ArrayList<LocalMedia> list, OnCallbackListener<ArrayList<LocalMedia>> call) {
	     	// 1、构造可用的压缩数据源
            List<Uri> compress = new ArrayList<>();
            for (int i = 0; i < list.size(); i++) {
                LocalMedia media = list.get(i);
                String availablePath = media.getAvailablePath();
                Uri uri = PictureMimeType.isContent(availablePath) || PictureMimeType.isHasHttp(availablePath)
                        ? Uri.parse(availablePath)
                        : Uri.fromFile(new File(availablePath));
                compress.add(uri);
            }
            if (compress.size() == 0) {
                listener.onCall(list);
                return;
            }
            
            // 2、调用Luban压缩
            Luban.with(context)
                    .load(compress)
                    .ignoreBy(100)
                    .filter(new CompressionPredicate() {
                        @Override
                        public boolean apply(String path) {
                            return PictureMimeType.isUrlHasImage(path) && !PictureMimeType.isHasHttp(path);
                        }
                    })
                    .setRenameListener(new OnRenameListener() {
                        @Override
                        public String rename(String filePath) {
                            int indexOf = filePath.lastIndexOf(".");
                            String postfix = indexOf != -1 ? filePath.substring(indexOf) : ".jpg";
                            return DateUtils.getCreateFileName("CMP_") + postfix;
                        }
                    })
                    .setCompressListener(new OnCompressListener() {
                        @Override
                        public void onStart() {
                        }

                        @Override
                        public void onSuccess(int index, File compressFile) {
                     		// 压缩完构造LocalMedia对象
                            LocalMedia media = list.get(index);
                            if (compressFile.exists() && !TextUtils.isEmpty(compressFile.getAbsolutePath())) {
                                media.setCompressed(true);
                                media.setCompressPath(compressFile.getAbsolutePath());
                                media.setSandboxPath(SdkVersionUtils.isQ() ? media.getCompressPath() : null);
                            }
                            // 因为是多图压缩，所以判断压缩到最后一张时返回结果
                            if (index == list.size() - 1) {
                                listener.onCall(list);
                            }
                        }

                        @Override
                        public void onError(int index,Throwable e) {
                        	// 压缩失败
                            if (index != -1) {
                                LocalMedia media = list.get(index);
                                media.setCompressed(false);
                                media.setCompressPath(null);
                                media.setSandboxPath(null);
                                if (index == list.size() - 1) {
                                    listener.onCall(list);
                                }
                            }
                        }
                    }).launch();
	        }
	    });

##### 如何使用裁剪 ？
以UCrop裁剪为例：

	.setCropEngine(new CropEngine() {
	        @Override
	        public void onStartCrop(Fragment fragment, LocalMedia currentLocalMedia, ArrayList<LocalMedia> dataSource, int requestCode) {
	        // 注意* 如果你实现自己的裁剪库，需要在Activity的.setResult(); 
	        // Intent中需要给MediaStore.EXTRA_OUTPUT，塞入裁剪后的路径；如果有额外数据也可以通过CustomField.EXTRA_CUSTOM_EXTRA_DATA字段存入；
	        
	        // 1、构造可用的裁剪数据源
	        String currentCropPath = currentLocalMedia.getAvailablePath();
            Uri inputUri;
            if (PictureMimeType.isContent(currentCropPath) || PictureMimeType.isHasHttp(currentCropPath)) {
                inputUri = Uri.parse(currentCropPath);
            } else {
                inputUri = Uri.fromFile(new File(currentCropPath));
            }
            String fileName = DateUtils.getCreateFileName("CROP_") + ".jpg";
            Uri destinationUri = Uri.fromFile(new File(getSandboxPath(), fileName));
            ArrayList<String> dataCropSource = new ArrayList<>();
            for (int i = 0; i < dataSource.size(); i++) {
                LocalMedia media = dataSource.get(i);
                dataCropSource.add(media.getAvailablePath());
            }
            UCrop uCrop = UCrop.of(inputUri, destinationUri, dataCropSource);
            uCrop.setImageEngine(new UCropImageEngine() {
                @Override
                public void loadImage(Context context, String url, ImageView imageView) {
                    Glide.with(context).load(url).into(imageView);
                }
            });
            uCrop.withOptions(buildOptions());
            uCrop.start(fragment.getActivity(), fragment, requestCode);                      
	        }
		});

##### 如何编辑图片 ？
以UCrop裁剪为例：

	.setEditMediaInterceptListener(new OnMediaEditInterceptListener() {
	       @Override
	       public void onStartMediaEdit(Fragment fragment, LocalMedia currentLocalMedia, int requestCode) {
	       // 注意* 如果你实现自己的编辑库，需要在Activity的.setResult(); Intent中需要给MediaStore.EXTRA_OUTPUT保存编辑后的路径；
	       // 如果有额外数据也可以通过CustomField.EXTRA_CUSTOM_EXTRA_DATA字段存入；
	       
	       // 1、构造编辑的数据源
	        String currentEditPath = currentLocalMedia.getAvailablePath();
            Uri inputUri = PictureMimeType.isContent(currentEditPath)
                    ? Uri.parse(currentEditPath) : Uri.fromFile(new File(currentEditPath));
            Uri destinationUri = Uri.fromFile(
                    new File(getSandboxPath(), DateUtils.getCreateFileName("CROP_") + ".jpeg"));
            UCrop uCrop = UCrop.of(inputUri, destinationUri);
            UCrop.Options options = buildOptions();
            options.setHideBottomControls(false);
            uCrop.withOptions(options);
            uCrop.startEdit(fragment.getActivity(), fragment, requestCode);                       
	       }
	   });
	   
		   

##### 如何使用自定义相机 ？
	.setCameraInterceptListener(new OnCameraInterceptListener() {
	      @Override
	      public void openCamera(Fragment fragment, PictureSelectionConfig config, int cameraMode, int requestCode) {
	       // 注意* 如果你实现自己的拍照库，需要在Activity的.setResult(); 给Intent MediaStore.EXTRA_OUTPUT 保存拍照后的路径；
	       
	       if (cameraMode == SelectMimeType.ofAudio()) {
                Toast.makeText(getContext(), "自定义录音功能，请自行扩展", Toast.LENGTH_LONG).show();
            } else {
                SimpleCameraX camera = SimpleCameraX.of();
                camera.setCameraMode(cameraMode);
                camera.setOutputPathDir(config.outPutCameraDir);
                camera.setImageEngine(new CameraImageEngine() {
                    @Override
                    public void loadImage(Context context, String url, ImageView imageView) {
                        Glide.with(context).load(url).into(imageView);
                    }
                });
                camera.start(fragment.getActivity(), fragment, requestCode);
            }
	      }
	  });


##### 如何自定义权限申请 ？
	.setPermissionsInterceptListener(new OnPermissionsInterceptListener() {
	     @Override
	     public void requestPermission(Fragment fragment, String[] permissionArray, OnCallbackListener<Boolean> call) {
	     	// 1、发起权限申请
	     	// 2、call.onCall();返回申请状态	                                    
	     }
	
	     @Override
	     public boolean hasPermissions(Fragment fragment) {
	     	// 验证权限是否申请成功
	        return false;
	     }
	  });

##### 如何自定义数据源加载 ？
	.setExtendLoaderEngine(new ExtendLoaderEngine() {
         @Override
         public void loadAllAlbumData(Context context, OnQueryAllAlbumListener<LocalMediaFolder> query) {
             	// 1、加载专辑列表数据
             	// 2、通过query.onComplete(); 返回结果                 
         }

         @Override
         public void loadOnlyInAppDirAllMediaData(Context context, OnQueryAlbumListener<LocalMediaFolder> query) {
		// 1、只加载指定目录下的资源
             	// 2、通过query.onComplete(); 返回结果  
         }

         @Override
         public void loadFirstPageMediaData(Context context, long bucketId, int page, int pageSize, OnQueryDataResultListener<LocalMedia> query) {
		// 1、如果是分页模式，加载第一页数据
		// 2、通过query.onComplete(); 返回结果  
         }

         @Override
         public void loadMoreMediaData(Context context, long bucketId, int page, int limit, int pageSize, OnQueryDataResultListener<LocalMedia> query) {
         	// 1、如果是分页模式，加载第page页数据
		// 2、通过query.onComplete(); 返回结果 
         }
       });
