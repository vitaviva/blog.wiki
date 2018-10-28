# ListView
1. RecyclerBen，两级缓存，ActivViews & ScrapViews
1. onMeasure: 如果当前mode是UNSPECIFIED，只measure第一个child，如果当前是AT_MOST，会measure所有child，如果当前是EXACTLY，则measure第一屏的child
1. onMeasure时候子item还没有创建展开，第一屏的item的创建是在首次onLayout中进行的
1. onMove时，调用trackMotionEvent，如果移除屏幕上下，会obtainView获取新View（从缓存取或者makeAndAdd），同事缓存移除屏幕的View，创建新View的时候会在setupChildView中依次调用measure和layout
1. 滑动时ListView之后走Scroll逻辑（只调用invalidate，draw，不会重新measure和layout）？
1. 当数据变换时（onChanged）,所有子View都要重新onBind


# RecyclerView
1. Recycler，三级缓存(准确的说是四级缓存)，mAttachedScrap，mCachedViews（不需要重新bind）, mRecyclerPool
1. measure,layout.draw逻辑在layoutManager中完成
1. itemDecoration, onDraw,onDrawOver,getItemOffsets
1. 滑动时应该也是scroller逻辑（走draw，不走measure和layout）
1. 数据变化时，只有变化的子View重新走onBind
1. Support24会后，DiffUtil会提高性能（及时调用notifyDataSetChanged也只针对diff的item局部刷新）


# Scroller
1. computeScroll中基本上只是更新Scroller的mScrollX，和mScrollY，然后invalidate，下次draw时，根据scroll的偏移对canvas做translate，传递给子View进行绘制 ？ 
1. 子View超出父View大小的情况（ScrollView这种），传给子View的Canvas是多大？ View是否可以基于父View大小的Canvas上绘制自己？