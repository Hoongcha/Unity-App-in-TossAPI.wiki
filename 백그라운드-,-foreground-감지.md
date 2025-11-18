UPM으로 다운 받으면 Sample탭에 코드가 포함되어있습니다. 참고 부탁드립니다.<br>
해당 기능은 유니티에서만 구현하면 됩니다.<br>
아래의 코드를 사용합니다.
```C#
using System;
using Hoongcha_TossAPI;
using TMPro;
using Unity.VisualScripting;
using UnityEngine;

public class JSAppStateChangeExample : MonoBehaviour
{
    [SerializeField] private TMP_Text debug_Text;
    private AppStateJSBridge appStateJsBridge;

    void Start()
    {
        appStateJsBridge = transform.AddComponent<AppStateJSBridge>();
        // 콜백 구독
        appStateJsBridge.RegisterAppState(OnAppState);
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
                break;
            case AppState.FOREGROUND:
                // 포그라운드
                break;
        }
    }
    
}
```