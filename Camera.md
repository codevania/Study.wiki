카메라 이동

```cpp
>	[Inline Frame] UnrealEditor-UnrealEd.dll!FViewportCameraTransform::SetLocation(const UE::Math::TVector<double> &) Line 248	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!FEditorViewportClient::SetViewLocation(const UE::Math::TVector<double> &) Line 460	C++
 	UnrealEditor-UnrealEd.dll!FEditorViewportClient::MoveViewportPerspectiveCamera(const UE::Math::TVector<double> & InDrag, const UE::Math::TRotator<double> & InRot, bool bDollyCamera) Line 5368	C++
 	UnrealEditor-UnrealEd.dll!FEditorViewportClient::UpdateCameraMovement(float DeltaTime) Line 1966	C++
 	UnrealEditor-UnrealEd.dll!FEditorViewportClient::Tick(float DeltaTime) Line 1395	C++

```

Camera Focus
```cpp
>	UnrealEditor-UnrealEd.dll!FViewportCameraTransform::TransitionToLocation(const UE::Math::TVector<double> & InDesiredLocation, TWeakPtr<SWidget,1> EditorViewportWidget, bool bInstant) Line 261	C++
 	UnrealEditor-UnrealEd.dll!FEditorViewportClient::FocusViewportOnBox(const UE::Math::TBox<double> & BoundingBox, bool bInstant) Line 825	C++
 	UnrealEditor-UnrealEd.dll!UEditorEngine::MoveViewportCamerasToBox(const UE::Math::TBox<double> & BoundingBox, bool bActiveViewportOnly, float DrawDebugBoxTimeInSeconds) Line 5047	C++
 	UnrealEditor-UnrealEd.dll!UEditorEngine::MoveViewportCamerasToElement(const UTypedElementSelectionSet * SelectionSet, bool bActiveViewportOnly) Line 5032	C++
 	UnrealEditor-UnrealEd.dll!UEditorEngine::Exec_Camera(const wchar_t * Str, FOutputDevice & Ar) Line 5364	C++
 	UnrealEditor-UnrealEd.dll!UEditorEngine::Exec_Editor(UWorld * InWorld, const wchar_t * Stream, FOutputDevice & Ar) Line 5832	C++
 	UnrealEditor-Core.dll!FExec::Exec(UWorld * InWorld, const wchar_t * Cmd, FOutputDevice & Ar) Line 15	C++
 	UnrealEditor-Engine.dll!UEngine::Exec(UWorld * InWorld, const wchar_t * Cmd, FOutputDevice & Ar) Line 4628	C++
 	UnrealEditor-UnrealEd.dll!UUnrealEdEngine::Exec(UWorld * InWorld, const wchar_t * Stream, FOutputDevice & Ar) Line 661	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!Invoke(void(SEditorViewport::*)()) Line 66	C++
 	[Inline Frame] UnrealEditor-UnrealEd.dll!UE::Core::Private::Tuple::TTupleBase<TIntegerSequence<unsigned int>>::ApplyAfter(void(SEditorViewport::*)() &) Line 321	C++
 	UnrealEditor-UnrealEd.dll!TBaseSPMethodDelegateInstance<0,SEditorViewport,1,void __cdecl(void),FDefaultDelegateUserPolicy>::ExecuteIfSafe() Line 292	C++
 	UnrealEditor-Slate.dll!FUICommandList::ConditionalProcessCommandBindings(const FKey Key, bool bCtrl, bool bAlt, bool bShift, bool bCmd, bool bRepeat) Line 229	C++
 	UnrealEditor-Slate.dll!FUICommandList::ProcessCommandBindings(const FKeyEvent & InKeyEvent) Line 173	C++
 	UnrealEditor-UnrealEd.dll!SEditorViewport::OnKeyDown(const FGeometry & MyGeometry, const FKeyEvent & InKeyEvent) Line 136	C++
 	UnrealEditor-LevelEditor.dll!SLevelViewport::OnKeyDown(const FGeometry & MyGeometry, const FKeyEvent & InKeyEvent) Line 642	C++
 	[Inline Frame] UnrealEditor-Slate.dll!FSlateApplication::ProcessKeyDownEvent::__l22::<lambda_9dc931af886a2950ba18f18a6edc755e>::operator()(const FArrangedWidget &) Line 4672	C++

```