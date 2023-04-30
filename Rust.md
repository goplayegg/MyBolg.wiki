### Rust桌面
- RustDesk是目前rust开源项目中star较多的一个，支持的平台很全，试用了下windows和安卓还不错的。
- 惊奇的是windows安装包只有10几M大小
- 粗略研究了下，桌面版本使用了小众的Sciter框架，是个“小而精悍”+web前端的界面框架，但看评论说Sciter bug多，但Teamviewer和Todesk等也是还在继续使用Sciter
- 后来RustDesk转为用Flutter做桌面，原因是Sciter不开源。
- 也有人反馈可以用[egui](https://www.egui.rs/#demo)

- 讨论参考
[https://zhuanlan.zhihu.com/p/558237015](https://zhuanlan.zhihu.com/p/558237015)

- 另外Tauri 也是Rust中支持跨平台的桌面端web开源框架，打包后体积也超小，了解了下是依赖于操作系统中的webview环境，windows下是Edge webview runtime
下载了个https://github.com/tw93/Pake 想试试看，结果打包出来没法运行，查了下错误，原因竟然是Tauri在windows下编译必须要vs2019或2022  我的2017又落伍了，编译了老半天结果exe都出来了，运行不支持，汗。

- 另外rust的编译真实慢，尤其是依赖了一堆包的时候，每个包下载下来本地编译，跟cpp总是下载库的使用习惯还是有区别

### Rust 小技巧 备忘
- 给调试的程序加命令参数 用cargo run -- 参数

### 结构体内移动 字段临时无效
```rust
fn update_buffer(&mut self, buf: String) {
    self.current_buffer = self.next_buffer;//这个时候next_buffer被移动到了current_buffer 导致next_buffer无效，而&mut self不允许这样
    self.next_buffer = Buffer { buffer: buf };
}
```
解决方法
```rust
self.current_buffer = std::mem::replace(&mut self.next_buffer, Buffer { buffer: buf });
```

在C++11中，会有三种智能指针

* unique_ptr。独占内存，不共享。在Rust中是：std::boxed::Box
* shared_ptr。以引用计数的方式共享内存。在Rust中是：std::rc::Rc
* weak_ptr。不以引用计数的方式共享内存。在Rust中是：std::rc::Weak

### 打包资源进exe
embed-resource