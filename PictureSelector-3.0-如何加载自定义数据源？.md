	.setExtendLoaderEngine(new ExtendLoaderEngine() {
         @Override
         public void loadAllAlbumData(Context context, OnQueryAllAlbumListener<LocalMediaFolder> query) {
               // 获取专辑列表数据源          
         }

         @Override
         public void loadOnlyInAppDirAllMediaData(Context context, OnQueryAlbumListener<LocalMediaFolder> query) {
               // 获取指定app目录下的数据源	     	 
         }

         @Override
         public void loadFirstPageMediaData(Context context, long bucketId, int page, int pageSize, OnQueryDataResultListener<LocalMedia> query) {
               // 分页模式下获取首个目录下第一页数据	 
         }

         @Override
         public void loadMoreMediaData(Context context, long bucketId, int page, int limit, int pageSize, OnQueryDataResultListener<LocalMedia> query) {
               // 分页模式下获取更多数据          
         }
       });
