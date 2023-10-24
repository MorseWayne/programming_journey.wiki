## 数据解析
### [tokio_util::codec](https://docs.rs/tokio-util/latest/tokio_util/codec/index.html)
1. **简要介绍**：主体功能就是将字节流转换为特定的数据结构，这里称之为`Frame`，原文介绍如下
> This module contains adapters to go from streams of bytes, [AsyncRead](https://docs.rs/tokio/1.32.0/x86_64-unknown-linux-gnu/tokio/io/async_read/trait.AsyncRead.html) and [AsyncWrite](https://docs.rs/tokio/1.32.0/x86_64-unknown-linux-gnu/tokio/io/async_write/trait.AsyncWrite.html), to framed streams implementing [Sink](https://docs.rs/futures-sink/0.3.28/x86_64-unknown-linux-gnu/futures_sink/trait.Sink.html) and [Stream](https://docs.rs/futures-core/0.3.28/x86_64-unknown-linux-gnu/futures_core/stream/trait.Stream.html). Framed streams are also known as transports. 

### Cursor
1. **简要介绍**: 用于辅助从一段已有缓冲区读取吗，或者写入数据到一段已有的Buffer, 可以理解为是一个内存缓冲区的读写辅助工具

  