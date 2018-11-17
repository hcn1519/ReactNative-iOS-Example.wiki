1. init 호출 - `setup()` 호출

```objectivec
- (instancetype)initWithDelegate:(id<RCTBridgeDelegate>)delegate
                       bundleURL:(NSURL *)bundleURL
                  moduleProvider:(RCTBridgeModuleListProvider)block
                   launchOptions:(NSDictionary *)launchOptions {

    [self setup];
}
```

2. `batchedBridge` 생성

```objectivec
- (void)setUp {
    ...
    self.batchedBridge = [[bridgeClass alloc] initWithParentBridge:self];
    [self.batchedBridge start];
    ...
}
```