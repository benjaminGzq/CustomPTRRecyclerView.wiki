Welcome to the CustomPTRRecyclerView wiki!
# 给RecyclerView设置下拉刷新和上拉加载
有哪些思路呢？说说看；
哪些思路是死胡同呢？
关于触摸事件分发流程， view.setOnTouchListener.onTouch的理解； 
如果 onTouch返回true, 就把触摸事件消费了， 事件传递直接就finish掉了， 
只有当onTouch返回false, RecyclerView的onTouchEvent方法才能接收到触摸事件， 才能实现 条目滚动等；
![view.setOnTouchListener.onTouch.jpg](https://raw.githubusercontent.com/wiki/benjaminGzq/CustomPTRRecyclerView/onTouch.jpg)

