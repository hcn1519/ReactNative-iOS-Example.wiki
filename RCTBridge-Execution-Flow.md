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

6. `_initializeModules()` 메소드 호출 - Native Module들에 대한 인스턴스를 생성한다.

```objectivec

- (NSArray<RCTModuleData *> *)_initializeModules:(NSArray<id<RCTBridgeModule>> *)modules
                               withDispatchGroup:(dispatch_group_t)dispatchGroup
                                lazilyDiscovered:(BOOL)lazilyDiscovered
{
    for (RCTModuleData *moduleData in _moduleDataByID) {
      if (moduleData.hasInstance && (!moduleData.requiresMainQueueSetup || RCTIsMainQueue())) {
        (void)[moduleData instance];
      }
    }
}
```

7. JSCExecutorFactory 생성 - JS를 실행할 수 있도록 Javascript Context를 만드는 작업 수행

```objectivec
 executorFactory.reset(new JSCExecutorFactory(folly::dynamic::object
        ("OwnerIdentity", "ReactNative")
        ("AppIdentity", [(appName ?: @"unknown") UTF8String])
        ("DeviceIdentity", [(deviceName ?: @"unknown") UTF8String])
        ("UseCustomJSC", (bool)useCustomJSC)
  #if RCT_PROFILE
        ("StartSamplingProfilerOnInit", (bool)self.devSettings.startSamplingProfilerOnLaunch)
  #endif
      ));
```

8. JS 소스코드 로딩 - 네이티브 모듈 인스턴스 생성 과정과 비동기로 진행되고, 둘 모두 끝나야 소스코드가 실행된다.

```objectivec
[self loadSource:^(NSError *error, RCTSource *source) {
    if (error) {
      [weakSelf handleError:error];
    }

    sourceCode = source.data;
    dispatch_group_leave(prepareBridge);
  } onProgress:^(RCTLoadingProgress *progressData) {
    ...
  }];

  // Wait for both the modules and source code to have finished loading
  dispatch_group_notify(prepareBridge, dispatch_get_global_queue(QOS_CLASS_USER_INTERACTIVE, 0), ^{
    RCTCxxBridge *strongSelf = weakSelf;
    if (sourceCode && strongSelf.loading) {
      [strongSelf executeSourceCode:sourceCode sync:NO];
    }
  });
```

9. `executeSourceCode`의 실행

```objectivec
- (void)executeSourceCode:(NSData *)sourceCode sync:(BOOL)sync
{
    ...
    // JS Thread에 CADisplayLink 등록
    [self ensureOnJavaScriptThread:^{
        // Register the display link to start sending js calls after everything is setup
        [self->_displayLink addToRunLoop:[NSRunLoop currentRunLoop]];
      }];

    ...

    if (sync) {
      [self executeApplicationScriptSync:sourceCode url:self.bundleURL];
      completion();
    } else {
      [self enqueueApplicationScript:sourceCode url:self.bundleURL onComplete:completion];
    }
}
```

```objectivec
```