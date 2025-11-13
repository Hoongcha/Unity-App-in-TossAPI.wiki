[백그라운드 , foreground 감지](https://github.com/Hoongcha/Unity-App-in-TossAPI/wiki/백그라운드-,-foreground-감지) 기능을 사용하면 구현이 가능합니다.<br>

## 구현
⚠️ UPM으로 다운 받으면 Sample탭에 코드,Prefab 포함되어있습니다. 참고 부탁드립니다.<br>
아래의 코드를 확인해주십시요.
```
using UnityEngine;

public class SetSoundState : MonoBehaviour
{
    [SerializeField]
    private AppStateJSBridge appStateSBridge;
    void Awake()
    {
        // 씬 전환 시 오브젝트 유지
        DontDestroyOnLoad(gameObject);
    }
    void Start()
    {
        appStateSBridge.RegisterAppState(appState => 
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
        });
    }
}
```
안정성을 위해 게임의 앞단에 `DontDestroyOnLoad`로 구현하여 계속 머금고 있게합니다.<br>
`AudioListener.pause = true; / AudioListener.pause = false;`로 뮤트, 디뮤트를 구현하면됩니다.<br>
Sample의 프리펩을 게임 앞단에 넣으면 손쉽게 사용 할 수 있습니다.



