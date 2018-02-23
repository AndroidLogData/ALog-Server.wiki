# Android Log Data Server

# 제작 이유
![Logcat](https://github.com/AndroidLogData/Logdata-Server-Spring/blob/develop/image/android-logcat.gif)

여기서 내가 만든 로그를 쉽게 찾을 수 있을까요? ```ctrl + f```를 사용하거나 필터를 사용하여 로그 데이터를 찾을 수 있지만 조그만 글씨와 많은 정보를 전달할 수 없다는 단점이 있습니다.

그래서 내가 만든 로그 데이터를 쉽고 빠르게 그리고 실시간으로 볼 수 있는 페이지를 만들었습니다.

[Android Library](https://github.com/AndroidLogData/Logdata-Android)

위의 레파지토리에서 안드로이드 라이브러리를 추가한 뒤 직접 서버를 올려서 나만의 로그 데이터를 관리할 수 있습니다.

# 라이브러리 추가 방법
* build.gradle에 추가
```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

* dependencies 추가
```gradle
dependencies {
    compile 'com.github.AndroidLogData:Logdata-Android:0.2.1'
}
```

## 사용법
* AndroidManifest.xml에 ```meta-data```추가
```xml
<uses-permission android:name="android.permission.INTERNET" />
...
<meta-data android:name="com.logcat.apiKey"
	android:value="<InsertYourKey>"/>
```
* Application 진입점에 코드 추가
```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        /**
        * setting
        * Logcat을 사용하기 전에 해야할 설정
        *
        * @param Android Context
        * @param Logcat에서 로그를 보기위한 설정
        * @param 서버로 로그 데이터를 보내기 위한 설정
        */
        Logcat.logSetting(getApplicationContext(), true, true);
        // 서버로 메모리 데이터도 같이 전송
        Logcat.setDebug(true);
    }
}
```
이와 같이 쉽게 사용할 수 있습니다.

[Example](https://github.com/AndroidLogData/Logdata-Android/tree/develop/example)