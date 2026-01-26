该函数仅在`登录界面按钮`被触发、`界面按钮的回调`事件、`发现按钮`函数、`图片链接click键`即用户主动点击操作时有效。  
`java.showBrowser(url: String, html: String? = null, preloadJs: String? = null, config: String? = null)`  

### 第一个参数为必填参数，在html参数为空时会加载该界面，但是网络请求需要时间，影响用户体验，不建议仅填该参数  

### 第二个参数是加载的本地html字符串，会将第一个参数作为基础URL，解决本地网页跨越问题  

### 第三个参数是预注入js字符串，同订阅源的预注入js规则，例如  
```js
java.showBrowser("https://qidian.com",`
<html>
<body>
<script>
java.toast("hello");
</script>
<body>
<html>
`,`window.java=java;`);
```

### 第四个参数是json字符串配置浏览界面  

下面是可选参数  
```kotlin
data class Config(
        // 底部弹窗状态相关配置
        var state: Int? = null, // 设置弹窗的初始状态： STATE_DRAGGING(1), STATE_SETTLING(2), STATE_EXPANDED(3), STATE_COLLAPSED(4), STATE_HIDDEN(5), STATE_HALF_EXPANDED(6)
        var peekHeight: Int? = null, // 设置折叠状态下的高度（像素）
        var isHideable: Boolean? = null, // 设置弹窗是否可以通过向下拖拽隐藏
        var skipCollapsed: Boolean? = null, // 设置是否跳过折叠状态，从隐藏直接到展开或半展开
        var setHalfExpandedRatio: Float? = null, // 设置半展开状态的比例（0.0-1.0），相对于父容器的高度
        var setExpandedOffset: Int? = null, // 设置完全展开状态时顶部距离父容器顶部的偏移量（像素）
        var setFitToContents: Boolean? = null, // 设置弹窗是否自适应内容高度（true）或使用固定比例（false）

        // 交互行为相关配置
        var isDraggable: Boolean? = null, // 设置弹窗是否可以通过拖拽交互
        var isDraggableOnNestedScroll: Boolean? = null, // 设置嵌套滚动时是否可拖拽（当WebView内容滚动到底部时）
        var significantVelocityThreshold: Int? = null, // 设置判定为快速滑动的速度阈值（像素/秒）
        var hideFriction: Float? = null, // 设置隐藏时的摩擦系数，影响拖拽回弹效果（0.0-1.0）

        // 视觉和布局相关配置
        var maxWidth: Int? = null, // 设置弹窗的最大宽度（像素）
        var maxHeight: Int? = null, // 设置弹窗的最大高度（像素）
        var isGestureInsetBottomIgnored: Boolean? = null, // 是否忽略系统手势区域（如下方的导航条）
        var expandedCornersRadius: Float? = null, // 展开状态的圆角半径

        // 无障碍功能相关配置
        var setUpdateImportantForAccessibilityOnSiblings: Boolean? = null, // 设置是否在弹窗展开时更新兄弟视图的无障碍重要性

        // 背景相关配置
        var backgroundDimAmount: Float? = null, // 背景遮罩透明度（0.0-1.0）
        var shouldDimBackground: Boolean? = null, // 是否显示背景遮罩

        // WebView特定配置
        var webViewInitialScale: Int? = null, // WebView初始缩放比例 默认100
        var webViewCacheMode: Int? = null, // WebView缓存模式： -1 LOAD_DEFAULT 、 1 LOAD_NO_CACHE 、 2 LOAD_CACHE_ONLY 、 3 LOAD_CACHE_ELSE_NETWORK

        // 生命周期配置
        var dismissOnTouchOutside: Boolean? = null, // 点击外部是否关闭弹窗

        // 性能优化配置
        var hardwareAccelerated: Boolean? = null, // 是否启用硬件加速
        var isNestedScrollingEnabled: Boolean? = null, // 是否启用嵌套滚动

        // 响应式设计相关配置
        var widthPercentage: Float? = null, // 弹窗宽度占屏幕宽度的百分比（0.0-1.0）
        var heightPercentage: Float? = null, // 弹窗高度占屏幕高度的百分比（0.0-1.0）
        var responsiveBreakpoint: Int? = null, // 响应式断点（像素），小于此宽度时使用移动端布局
    )
```

实际样例  
```js
//设定圆角、禁止点击空白区域关闭弹窗
java.showBrowser("https://qidian.com",null,null,`
{
"expandedCornersRadius": 20,
"dismissOnTouchOutside": false
}
`);
```
