因为`dlib-android-app`是用来测试`dlib-android`，是其不可分割的一部分，而不是一般的客户端程序。
原先二者独立，导致很多大文件（而且是中间文件）必须存在于两个项目，这是不必要的。
我会在原先的[https://github.com/tzutalin/dlib-android-app](https://github.com/tzutalin/dlib-android-app)上稍作改动形成新的`dlib-android-app`。