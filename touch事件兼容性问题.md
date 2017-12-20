#### 问题
1.在部分安卓手机中单手指滑动页面可能不会连续触发touchmove事件。
  1. 意味着touchmove事件仅触发一次，且只在第一次触发
  2. 意味着多手指滑动可以连续触发touchmove事件

2.在老版本ios中e.target是动态的
  1. 意味着你可能在touchstart保存了e.target然后在move过程中去对比某些值，但是发现两者一直相同。

#### 解决方案
1.touchmove不连续触发  
在touchmove中执行e.preventDefault()就可以连续触发了，但这可能意味着你得自己写一个move方法了  
2.低版本ios target自动更新问题  
使用闭包或直接存你需要的数据如clientX clientY  