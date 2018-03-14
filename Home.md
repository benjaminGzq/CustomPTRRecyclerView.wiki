Welcome to the CustomPTRRecyclerView wiki!
# 给RecyclerView设置下拉刷新和上拉加载
有哪些思路呢？说说看；
哪些思路是死胡同呢？
## 方式一： 单独的一个RecyclerView， 把HeaderView和FooterView作为一个普通条目添加到RecyclerView中
这个方案行不通，  按照这个方案实现的是module: onerv
HeaderView还是不能用RecyclerView中的Item来做， 还得是把整个RecyclerView给拉下来，设置MarginTop。
因为 处理不好 RecyclerView自身的滚动和 HeaderView的MarginTop处理。 
参考支付宝和美团，， 都是采用的 组合控件来处理的。 

## 方式二： 用组合控件来实现
实现思路是在一个FrameLayout容器中， 添加HeaderView和RecyclerView， 
````
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <include
        android:id="@+id/ptr_header_view"
        layout="@layout/item_header_layout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"></include>

    <android.support.v7.widget.RecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"></android.support.v7.widget.RecyclerView>

</FrameLayout>

````

FooterView作为RecyclerView的一个简单的item. 

FooterView默认显示， 也可以默认不显示的， 

可以在组合控件中的 
onInterceptTouchEvent和onTouchEvent中结合对 下拉刷新的触摸事件处理， 

也可以为 RecyclerView设置setOnTouchListener在listener的onTouch方法中 对下拉刷新的触摸事件 进行处理， 
按照这个实现的是 combinationptrrv. 

最后实现的比较好的也是这个 combinationptrrv. 


# 触摸事件监听
关于触摸事件分发流程， view.setOnTouchListener.onTouch的理解； 
如果 onTouch返回true, 就把触摸事件消费了， 事件传递直接就finish掉了， 
只有当onTouch返回false, RecyclerView的onTouchEvent方法才能接收到触摸事件， 才能实现 条目滚动等；
![view.setOnTouchListener.onTouch.jpg](https://raw.githubusercontent.com/wiki/benjaminGzq/CustomPTRRecyclerView/onTouch.jpg)

