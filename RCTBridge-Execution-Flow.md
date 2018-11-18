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

3. `batchedBridge` 생성시 다음의 property들이 함께 생성된다.

```objectivec
- (instancetype)initWithParentBridge:(RCTBridge *)bridge
{
    ...
    _pendingCalls = [NSMutableArray new];
    _displayLink = [RCTDisplayLink new];

    _moduleDataByName = [NSMutableDictionary new];
    _moduleClassesByID = [NSMutableArray new];
    _moduleDataByID = [NSMutableArray new];
    ...
}
```

4. `batchedBridge`를 통한 `start()`호출

```objectivec
- (void)start
{
  // Set up the JS thread early
  _jsThread = [[NSThread alloc] initWithTarget:[self class]
                                      selector:@selector(runRunLoop)
                                        object:nil];

  [self registerExtraModules];
}
```

5. `registerExtraModules()`에서 미리 생성된 인스턴스를 모듈 데이터로 등록

```objectivec
- (void)registerExtraModules
{
    // Set up moduleData for pre-initialized module instances
  for (id<RCTBridgeModule> module in extraModules) {
    Class moduleClass = [module class];
    NSString *moduleName = RCTBridgeModuleNameForClass(moduleClass);
    
    ...

    // Instantiate moduleData container
    RCTModuleData *moduleData = [[RCTModuleData alloc] initWithModuleInstance:module bridge:self];
    _moduleDataByName[moduleName] = moduleData;
    [_moduleClassesByID addObject:moduleClass];
    [_moduleDataByID addObject:moduleData];
  }
}
```

```objectivec
```

```objectivec
```
