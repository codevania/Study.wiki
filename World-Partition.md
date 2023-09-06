AddUniqueStreamingLevel
```cpp
 	UnrealEditor-Engine.dll!UWorld::AddUniqueStreamingLevel(ULevelStreaming * StreamingLevelToAdd) Line 3993	C++
 	[Inline Frame] UnrealEditor-Engine.dll!TCheckedPointerIterator<UWorldPartitionRuntimeCell const * const,int>::operator++() Line 215	C++
 	UnrealEditor-Engine.dll!UWorldPartitionStreamingPolicy::SetCellsStateToActivated(const TArray<UWorldPartitionRuntimeCell const *,TSizedDefaultAllocator<32>> & ToActivateCells) Line 902	C++
>	UnrealEditor-Engine.dll!UWorldPartitionStreamingPolicy::UpdateStreamingState() Line 689	C++
 	UnrealEditor-Engine.dll!UWorldPartition::UpdateStreamingState() Line 1434	C++
 	UnrealEditor-Engine.dll!UWorldPartitionSubsystem::UpdateStreamingState() Line 347	C++
 	UnrealEditor-Engine.dll!UWorld::InternalUpdateStreamingState() Line 3839	C++
 	UnrealEditor-Engine.dll!UWorld::Tick(ELevelTick TickType, float DeltaSeconds) Line 1616	C++

```

UpdateLevelStreaming
```cpp
 	UnrealEditor-Engine.dll!FWorldPartitionLevelHelper::CreateEmptyLevelForRuntimeCell(const UWorldPartitionRuntimeCell * Cell, const UWorld * InWorld, const FString & InWorldAssetName, UPackage * InPackage) Line 245	C++
 	UnrealEditor-Engine.dll!UWorldPartitionLevelStreamingDynamic::CreateRuntimeLevel() Line 148	C++
 	UnrealEditor-Engine.dll!UWorldPartitionLevelStreamingDynamic::RequestLevel(UWorld * InPersistentWorld, bool bInAllowLevelLoadRequests, ULevelStreaming::EReqLevelBlock InBlockPolicy) Line 256	C++
 	UnrealEditor-Engine.dll!ULevelStreaming::UpdateStreamingState::__l2::<lambda>() Line 872	C++
 	UnrealEditor-Engine.dll!ULevelStreaming::UpdateStreamingState(bool & bOutUpdateAgain, bool & bOutRedetermineTarget) Line 1097	C++
 	[Inline Frame] UnrealEditor-Engine.dll!FStreamingLevelPrivateAccessor::UpdateStreamingState(ULevelStreaming *) Line 749	C++
>	UnrealEditor-Engine.dll!UWorld::UpdateLevelStreaming() Line 3897	C++
```

OnCellShown
```cpp
 	UnrealEditor-Engine.dll!UWorldPartition::OnCellShown(const UWorldPartitionRuntimeCell * InCell) Line 1479	C++
 	UnrealEditor-CoreUObject.dll!UFunction::Invoke(UObject * Obj, FFrame & Stack, void * const Z_Param__Result) Line 6411	C++
 	UnrealEditor-CoreUObject.dll!UObject::ProcessEvent(UFunction * Function, void * Parms) Line 2131	C++
 	...
 	UnrealEditor-Engine.dll!ULevelStreaming::BroadcastLevelVisibleStatus(UWorld * PersistentWorld, FName LevelPackageName, bool bVisible) Line 1881	C++
 	UnrealEditor-Engine.dll!UWorld::AddToWorld(ULevel * Level, const UE::Math::TTransform<double> & LevelTransform, bool bConsiderTimeLimit, FNetLevelVisibilityTransactionId TransactionId, ULevelStreaming * OwningLevelStreaming) Line 3094	C++
>	UnrealEditor-Engine.dll!ULevelStreaming::UpdateStreamingState(bool & bOutUpdateAgain, bool & bOutRedetermineTarget) Line 923	C++
 	[Inline Frame] UnrealEditor-Engine.dll!FStreamingLevelPrivateAccessor::UpdateStreamingState(ULevelStreaming *) Line 749	C++
 	UnrealEditor-Engine.dll!UWorld::UpdateLevelStreaming() Line 3897	C++
```


SetLoadedLevel
```cpp
>	UnrealEditor-Engine.dll!ULevelStreaming::SetLoadedLevel(ULevel * Level) Line 1229	C++
 	UnrealEditor-Engine.dll!UWorldPartitionLevelStreamingDynamic::FinalizeRuntimeLevel() Line 466	C++
 	UnrealEditor-Engine.dll!FWorldPartitionLevelHelper::LoadActors::__l23::<lambda>(const FName & LoadedPackageName, UPackage * LoadedPackage, EAsyncLoadingResult::Type Result) Line 475	C++
 	[Inline Frame] UnrealEditor-Engine.dll!Invoke(FWorldPartitionLevelHelper::LoadActors::__l23::void <lambda>(const FName &, UPackage *, EAsyncLoadingResult::Type) &) Line 47	C++
 	UnrealEditor-CoreUObject.dll!FAsyncPackage::CallCompletionCallbacks(bool bInternal, EAsyncLoadingResult::Type LoadingResult) Line 7289	C++
 	UnrealEditor-CoreUObject.dll!FAsyncLoadingThread::ProcessLoadedPackages(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit, bool & bDidSomething, const FFlushRequest & FlushRequest) Line 4843	C++
 	UnrealEditor-CoreUObject.dll!FAsyncLoadingThread::TickAsyncLoading(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit, FFlushRequest FlushRequest) Line 4993	C++
 	UnrealEditor-CoreUObject.dll!FAsyncLoadingThread::ProcessLoading(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit) Line 7561	C++
 	UnrealEditor-CoreUObject.dll!ProcessAsyncLoading(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit) Line 299	C++
 	UnrealEditor-CoreUObject.dll!StaticTick(float DeltaTime, bool bUseFullTimeLimit, float AsyncLoadingTime) Line 809	C++
 	UnrealEditor-UnrealEd.dll!UEditorEngine::Tick(float DeltaSeconds, bool bIdleMode) Line 1532	C++

```


OnLevelFinishedAsyncLoading
```cpp
>	UnrealEditor-Engine.dll!ULevelStreamingProfilingSubsystem::OnLevelFinishedAsyncLoading(UWorld * World, const ULevelStreaming * StreamingLevel, ULevel * LoadedLevel) Line 454	C++
 	UnrealEditor-Engine.dll!ULevelStreamingProfilingSubsystem::OnLevelStreamingStateChanged(UWorld * World, const ULevelStreaming * StreamingLevel, ULevel * LevelIfLoaded, ELevelStreamingState PrevState, ELevelStreamingState NewState) Line 368	C++
 	UnrealEditor-Engine.dll!ULevelStreaming::SetCurrentState(ELevelStreamingState NewState) Line 517	C++
 	UnrealEditor-Engine.dll!ULevelStreaming::SetLoadedLevel(ULevel * Level) Line 1268	C++
 	UnrealEditor-Engine.dll!UWorldPartitionLevelStreamingDynamic::FinalizeRuntimeLevel() Line 466	C++
 	[Inline Frame] UnrealEditor-Engine.dll!UE::Core::Private::Function::TFunctionRefBase<UE::Core::Private::Function::TFunctionStorage<0>,void __cdecl(bool)>::operator()(bool <Params_0>) Line 600	C++
 	UnrealEditor-Engine.dll!FWorldPartitionLevelHelper::LoadActors::__l23::<lambda>(const FName & LoadedPackageName, UPackage * LoadedPackage, EAsyncLoadingResult::Type Result) Line 475	C++
 	UnrealEditor-CoreUObject.dll!FAsyncPackage::CallCompletionCallbacks(bool bInternal, EAsyncLoadingResult::Type LoadingResult) Line 7289	C++
 	UnrealEditor-CoreUObject.dll!FAsyncLoadingThread::ProcessLoadedPackages(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit, bool & bDidSomething, const FFlushRequest & FlushRequest) Line 4843	C++
 	UnrealEditor-CoreUObject.dll!FAsyncLoadingThread::TickAsyncLoading(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit, FFlushRequest FlushRequest) Line 4993	C++
 	UnrealEditor-CoreUObject.dll!FAsyncLoadingThread::ProcessLoading(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit) Line 7561	C++
 	UnrealEditor-CoreUObject.dll!ProcessAsyncLoading(bool bUseTimeLimit, bool bUseFullTimeLimit, double TimeLimit) Line 299	C++
 	UnrealEditor-Engine.dll!FFrameEndSync::Sync(bool bAllowOneFrameThreadLag) Line 12470	C++
 	UnrealEditor-Win64-DebugGame.exe!FEngineLoop::Tick() Line 6035	C++

```