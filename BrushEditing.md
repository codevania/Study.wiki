EndModify
```cpp
>	UnrealEditor-GeometryMode.dll!FGeomObject::SendToSource() Line 416	C++
 	UnrealEditor-GeometryMode.dll!FEdModeGeometry::SendToSource() Line 976	C++
 	UnrealEditor-GeometryMode.dll!FModeTool_GeometryModify::EndModify() Line 1218	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!FEditorModeTools::EndTracking::__l2::<lambda_7d6dc63f40d846bad7a2d1b70c53f393>::operator()(ILegacyEdModeViewportInterface *) Line 1074	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!Invoke(FEditorModeTools::EndTracking::__l2::<lambda_7d6dc63f40d846bad7a2d1b70c53f393> &) Line 47	C++
 	UnrealEditor-UnrealEd.dll!UE::Core::Private::Function::TFunctionRefCaller<<lambda_7d6dc63f40d846bad7a2d1b70c53f393>,bool __cdecl(ILegacyEdModeViewportInterface *)>::Call(void * Obj, ILegacyEdModeViewportInterface * & <Params_0>) Line 465	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!UE::Core::Private::Function::TFunctionRefBase<UE::Core::Private::Function::FFunctionRefStoragePolicy,bool __cdecl(ILegacyEdModeViewportInterface *)>::operator()(ILegacyEdModeViewportInterface * <Params_0>) Line 600	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!FEditorModeTools::ForEachEdMode::__l2::<lambda_26a4ed9d0532b410e8a141ca95a30f0e>::operator()(UEdMode *) Line 555	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!Invoke(FEditorModeTools::ForEachEdMode::__l2::<lambda_26a4ed9d0532b410e8a141ca95a30f0e> &) Line 47	C++
 	UnrealEditor-UnrealEd.dll!UE::Core::Private::Function::TFunctionRefCaller<<lambda_26a4ed9d0532b410e8a141ca95a30f0e>,bool __cdecl(UEdMode *)>::Call(void * Obj, UEdMode * & <Params_0>) Line 466	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!UE::Core::Private::Function::TFunctionRefBase<UE::Core::Private::Function::FFunctionRefStoragePolicy,bool __cdecl(UEdMode *)>::operator()(UEdMode * <Params_0>) Line 600	C++
 	UnrealEditor-UnrealEd.dll!FEditorModeTools::ForEachEdMode(TFunctionRef<bool __cdecl(UEdMode *)> InCalllback) Line 615	C++
 	UnrealEditor-UnrealEd.dll!FEditorModeTools::ForEachEdMode<ILegacyEdModeViewportInterface>(TFunctionRef<bool __cdecl(ILegacyEdModeViewportInterface *)> InCallback) Line 551	C++
 	UnrealEditor-UnrealEd.dll!FEditorModeTools::EndTracking(FEditorViewportClient * InViewportClient, FViewport * InViewport) Line 1078	C++
 	UnrealEditor-UnrealEd.dll!FLevelEditorViewportClient::TrackingStopped() Line 3239	C++
 	UnrealEditor-UnrealEd.dll!FMouseDeltaTracker::EndTracking(FEditorViewportClient * InViewportClient) Line 307	C++
 	UnrealEditor-UnrealEd.dll!FEditorViewportClient::StopTracking() Line 3075	C++
 	UnrealEditor-UnrealEd.dll!FEditorViewportClient::Internal_InputKey(const FInputKeyEventArgs & EventArgs) Line 3010	C++
 	UnrealEditor-UnrealEd.dll!FLevelEditorViewportClient::InputKey(const FInputKeyEventArgs & InEventArgs) Line 3047	C++
 	UnrealEditor-Engine.dll!FSceneViewport::OnMouseButtonUp(const FGeometry & InGeometry, const FPointerEvent & InMouseEvent) Line 651	C++
 	UnrealEditor-Slate.dll!SViewport::OnMouseButtonUp(const FGeometry & MyGeometry, const FPointerEvent & MouseEvent) Line 247	C++
 	[Inline Frame] UnrealEditor-Slate.dll!FSlateApplication::RoutePointerUpEvent::__l8::<lambda_ab9b801be11e37935beb223f270e3e74>::operator()(const FArrangedWidget &) Line 5179	C++
 	UnrealEditor-Slate.dll!FEventRouter::Route<FReply,FEventRouter::FToLeafmostPolicy,FPointerEvent,<lambda_ab9b801be11e37935beb223f270e3e74>>(FSlateApplication * ThisApplication, FEventRouter::FToLeafmostPolicy RoutingPolicy, FPointerEvent EventCopy, const FSlateApplication::RoutePointerUpEvent::__l8::<lambda_ab9b801be11e37935beb223f270e3e74> & Lambda, ESlateDebuggingInputEvent DebuggingInputEvent) Line 420	C++
 	UnrealEditor-Slate.dll!FSlateApplication::RoutePointerUpEvent(const FWidgetPath & WidgetsUnderPointer, const FPointerEvent & PointerEvent) Line 5165	C++
 	UnrealEditor-Slate.dll!FSlateApplication::ProcessMouseButtonUpEvent(const FPointerEvent & MouseEvent) Line 5736	C++
 	UnrealEditor-Slate.dll!FSlateApplication::OnMouseUp(const EMouseButtons::Type Button, const UE::Math::TVector2<double> CursorPos) Line 5701	C++

```