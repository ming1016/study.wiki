# 风险
block会存在导致retain cycles的风险，如果发送者需要 retain block 但又不能确保引用在什么时候被赋值为 nil， 那么所有在 block 内对 self 的引用就会发生潜在的 retain 环。NSOperation 是使用 block 的一个好范例。因为它在一定的地方打破了 retain 环，解决了上述的问题。
```objective-c
self.queue = [[NSOperationQueue alloc] init];
MyOperation *operation = [[MyOperation alloc] init];
operation.completionBlock = ^{
     [self finishedOperation];
};
[self.queue addOperation:operation];
```
另一个解决方法
```objective-c
@interface Encoder ()
@property (nonatomic, copy) void (^completionHandler)();
@end

@implementation Encoder

- (void)encodeWithCompletionHandler:(void (^)())handler
{
     self.completionHandler = handler;
     // 进行异步处理...
}

// 这个方法会在完成后被调用一次
- (void)finishedEncoding
{
     self.completionHandler();
     self.completionHandler = nil; //一旦任务完成就设置为nil
}

@end
```