# CPP

1. Add dependencies into the corresponding `Android.bp` file:

```Bash
...
shared_libs: [
    ...
    "libcutils",
    "libutils",
    "libutilscallstack",
],
...
```

2. Modify your source file

```Cpp

#include <utils/CallStack.h>
...
bool Layer::setTransform(uint32_t transform) {
    android::CallStack stack("Layer::setTransform callstack");
    if (mDrawingState.bufferTransform == transform) return false;
    mDrawingState.bufferTransform = transform;
    mDrawingState.modified = true;
    setTransactionFlags(eTransactionNeeded);
    return true;
}
...
```

----

[1]: https://juejin.cn/post/7052901054580523016/





