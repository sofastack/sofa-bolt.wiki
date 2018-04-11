## quick start
```
<dependency>
  <groupId>com.alipay.sofa</groupId>
  <artifactId>bolt</artifactId>
  <version>${version}</version>
</dependency>
```
> check [release note](https://github.com/alipay/sofa-bolt/releases) for version

### 基础功能 - [示例demo](https://github.com/alipay/sofa-bolt/tree/master/src/test/java/com/alipay/remoting/demo)
1. 客户端与服务端初始化
2. 实现用户处理器
2. 实现连接事件处理器
3. 基础通信模型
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