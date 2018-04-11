## quick start
```
<dependency>
  <groupId>com.alipay.sofa</groupId>
  <artifactId>bolt</artifactId>
  <version>${version}</version>
</dependency>
```
> check [release note](https://github.com/alipay/sofa-bolt/releases) for version

# 1. 基础功能
## 1.1 实现用户请求处理器
我们提供了两种用户请求处理器，SyncUserProcessor 与 AsyncUserProcessor。
二者的区别在于，前者需要在当前处理线程以return返回值的形式返回处理结果；而后者，有一个 AsyncContext 存根，可以在当前线程，也可以在异步线程，调用 `sendResponse` 方法返回处理结果。示例可参考如下两个类：
   * [同步请求处理器](https://github.com/alipay/sofa-bolt/blob/master/src/test/java/com/alipay/remoting/rpc/common/SimpleServerUserProcessor.java)
   * [异步请求处理器](https://github.com/alipay/sofa-bolt/blob/master/src/test/java/com/alipay/remoting/rpc/common/AsyncServerUserProcessor.java)
2. 实现连接事件处理器
  * [处理连接建立事件](https://github.com/alipay/sofa-bolt/blob/master/src/test/java/com/alipay/remoting/rpc/common/CONNECTEventProcessor.java)
  * [处理连接断开事件](https://github.com/alipay/sofa-bolt/blob/master/src/test/java/com/alipay/remoting/rpc/common/DISCONNECTEventProcessor.java)
3. 客户端与服务端初始化
4. 基础通信模型
   * Oneway调用
   * 同步调用
   * Future调用
   * Callback异步调用
4. 日志打印

### 进阶功能
1. 双工通信
2. 建立多连接与连接预热
3. 自动断连与重连
4. 自定义序列化与反序列化器

### 高级功能
1. 开启IO线程处理机制
2. 启用用户处理器多线程池机制
3. 默认线程池修改
3. 自定义协议