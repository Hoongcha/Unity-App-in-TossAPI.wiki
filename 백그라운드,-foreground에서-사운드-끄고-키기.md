[백그라운드 , foreground 감지](https://github.com/Hoongcha/Unity-App-in-TossAPI/wiki/백그라운드-,-foreground-감지) 기능을 사용하면 구현이 가능합니다.

---

UPM 설치 시 **Samples/AppStateExample** 에  
- 예제 코드
- 프리팹  

가 포함되어 있습니다.<br>
```
제공되는 프리펩을 게임의 씬 맨 앞단에 넣어 자동으로 백그라운드/Foreground 전환시 사운드를 끄고 키게 할 수 있습니다.
```

---

- 제공되는`AppStateJSBridge`를 AddListener / RemoveListener 방식으로 구독하여 사용하십시요.<br>`*JS 브릿지를 여러개 사용해선 안됩니다.`
- `DontDestroyOnLoad`를 사용해 게임 앞단에서 계속 살아있게 하여 안정하게 운영해야합니다.

---


## JsAppStateReceiver

```csharp
using System;
using Hoongcha_TossAPI;
using UnityEngine;

public class JsAppStateReceiver : AppStateJSBridge
{
    /// <summary> JS 브릿지 </summary>
    private AppStateJSBridge appStateJsBridge;
    /// <summary> JS에서 전달한 앱 상태를 알려주는 Action</summary>
    private Action<AppState> onAppStateChanged;

    void Start()
    {
        DontDestroyOnLoad(gameObject);

        // 콜백 설정
        appStateJsBridge = this;
        appStateJsBridge.RegisterAppState(OnAppState);
    }

    /// <summary> 앱 상태 변경 시 호출될 콜백을 등록합니다.</summary>
    /// <param name="listener">등록할 콜백 메서드</param>
    public void AddListener(Action<AppState> listener)
    {
        onAppStateChanged += listener;
    }

    /// <summary> 등록된 콜백을 제거합니다.</summary>
    /// <param name="listener">제거할 콜백 메서드</param>
    public void RemoveListener(Action<AppState> listener)
    {
        onAppStateChanged -= listener;
    }

    /// <summary>
    /// 앱 상태가 변경되면 호출됩니다.
    /// </summary>
    /// <param name="appState">앱 상태</param>
    private void OnAppState(AppState appState)
    {
        switch (appState)
        {
            case AppState.BACKGROUND:
                // 백그라운드
                onAppStateChanged?.Invoke(appState);
                break;
            case AppState.FOREGROUND:
                // 포그라운드
                onAppStateChanged?.Invoke(appState);
                break;
        }
    }
}
```

---

## 상태를 받아 사운드를 제어하는 SetSoundState

```csharp
using System;
using UnityEngine;

public class SetSoundState : MonoBehaviour
{
    /// <summary> JS 브릿지 </summary>
    [SerializeField]
    private JsAppStateReceiver jsAppStateReceiver;

    void Start()
    {
        jsAppStateReceiver.AddListener(OnChangeJsState);
    }

    private void OnDestroy()
    {
        jsAppStateReceiver.RemoveListener(OnChangeJsState);
    }

    private void OnChangeJsState(AppState appState)
    {
        switch (appState)
        {
            case AppState.BACKGROUND:
                AudioListener.pause = true;
                break;
            case AppState.FOREGROUND:
                AudioListener.pause = false;
                break;
        }
    }
}
```

---

## 전체 흐름

1. JS에서 **Background / Foreground 변경 상태를 Unity로 전달**  
2. `JsAppStateReceiver`가 이를 받고 이벤트(Action)를 호출  
3. `SetSoundState`가 이벤트에 따라 사운드를 끄고 킴
4. `DontDestroyOnLoad`로 앞단에서 부터 계속 유지되어 작동

