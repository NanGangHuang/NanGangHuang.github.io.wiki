## AngularJS+Ionic实现下拉刷新和上拉加载数据

*  在ion-content标签下增加<ion-refresher></ion-refresher>标签组实现下拉刷新  
   on-refresh: 指定下拉刷新执行事件  
   pulling-text: 指定下拉显示文字提示  
   ```

   <ion-content >
	<ion-refresher pulling-text="下拉刷新" on-refresh="doRefresh()"></ion-refresher>
	<ion-list ></ion-list>
	
	<ion-infinite-scroll on-infinite="loadMore()" ng-if="load">
	    <ion-infinite-scroll-content loadingSpinner="bubbles" loadingText="加载中..."></ion-infinite-scroll-content>
	</ion-infinite-scroll>
   </ion-content>
   
   $scope.doRefresh = function(){
     $scope.getInitData();
   }
   $scope.getInitData = function(){
	$scope.searchParams.dataStatus=2;
	var params = $scope.searchParams;
	$http({
			
		method:"GET",
		url: "/bpm/rest/storeinfo/NewStroeList",
		params: params
	}).success(function(data){
		$scope.searchParams.dataStatus=1;
		$scope.dataArray=data;
	}).error(function(){
		util.alert("操作出现错误！");
	}).finally(function() {
		// 停止广播ion-refresher
		$scope.$broadcast('scroll.refreshComplete');//刷新事件执行完毕后发送刷新执行完成通知，否则会无限刷新
	});
   }

   ```
*  在ion-content下增加<ion-infinite-scroll></ion-infinite-scroll>标签组实现上拉加载数据  
   on-infinite: 指定上拉执行事件  
    <ion-infinite-scroll-content loadingSpinner="bubbles" loadingText="加载中..."></ion-infinite-scroll-content>

   ```

   $scope.searchParams={};
   $scope.dataCount = 0;
   $scope.pageIndex = 0;
   $scope.dataArray = new Array();
   $scope.load = true;//继续加载数据
   $scope.loadMore = function(index) {
	if(index === 2){
		$scope.dataCount = 0;
		$scope.pageIndex = 0;
		$scope.dataArray.length = 0;
	}
	$scope.pageIndex ++;
	$scope.searchParams.loginID='<%=loginID%>';
	$scope.searchParams.province = $("#province  option:selected").val();
	$scope.searchParams.city = $("#city  option:selected").val();
	$scope.searchParams.pageIndex = $scope.pageIndex;
	var params = $scope.searchParams;
	     $http({
	         method: 'GET',
	         url: '/bpm/rest/storeinfoshow/listStoreSubscription',
	         params: params
	     }).success(function(data){
	         if(data.length!=0){
	             data.forEach(function(item){
	                $scope.dataArray.push(item)
	             }) 
	          $scope.dataCount += data.length
	          $scope.$broadcast('scroll.infiniteScrollComplete');
	          }else{
	             $scope.load = false;
                     //达到最后一页时需要修改为false，否则会继续加载数据，若最后一页数据无法填满屏幕，将会无限刷新。
                     //为避免无限刷新，ng-if="load"，load为false则表示停止加载数据，下拉加载将不再启用
	             $scope.$broadcast('scroll.infiniteScrollComplete');
	           } 
	               
	      }).error(function(){
	          // 请求失败执行代码
	          $scope.hasmore = false;
	          $scope.$broadcast('scroll.infiniteScrollComplete');
                  //为避免无限刷新，ng-if="load"，load为false则表示停止加载数据，下拉加载将不再启用
	     });
	   }
	
   ```

*  后端使用sqlServer数据库使用OFFSET FETCH子句分页
   
   ```
   SELECT * FROM table ORDER BY 排序条件 OFFSET  ( @pageSize * ( @pageIndex - 1 )) ROWS FETCH NEXT @pageSize ROWS ONLY
  
   ```

   