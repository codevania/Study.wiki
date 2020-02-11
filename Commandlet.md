
# 커맨들릿

언리얼 엔진 환경 내부에서 실행되는 명령줄 프로그램.  
주로 많은 콘텐츠를 한꺼번에 변경할 때, 콘텐츠 정보의 검색을 위해 콘텐츠를 반복처리할 때 주로 사용. 

## 사용법

커맨들릿 코드가 다음과 같을때
```cpp
int32 UMyTestCommandlet::Main( const FString& CmdLineParams )
{
	return 0;
}
```

명령줄은 다음과 같다. 
```
"{ProjectHome}\{ProjectName}.uproject" -skipcompile -run={CommandletName} DIRS=AA/B,AA/C
```
여기서,
* CommandletName : MyTest

DIRS 파라미터는 아래처럼 구할 수 있다
```cpp
int32 dirIdx = CmdLineParams.Find( TEXT( "DIRS=" ) );
if ( dirIdx == INDEX_NONE ) return 0;

const FString& cmdParams = CmdLineParams.Mid( dirIdx + FCString::Strlen(TEXT( "DIRS=" )) );
TArray< FString > outArray;
cmdParams.ParseIntoArray( outArray, TEXT( "," ) );
```