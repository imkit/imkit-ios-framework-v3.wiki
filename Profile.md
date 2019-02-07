### Tasks

* IMFetchMyProfileTask
```swift
IMFetchMyProfileTask().perform()
.done { user in
                
}
```

* IMUpdateMyProfileTask
```swift
IMUpdateMyProfileTask().perform(nickname: String?, avatarURL: URL?, description: String?)
.done { user in
                
}
```
| Parameter   |   Type  | Required/Optional | Default Value | Description |
|-------------|:-------:|:-----------------:|:-------------:|-------------|
| nickname    | String? |      Optional     |      nil      |             |
| avatarURL   |   URL?  |      Optional     |      nil      |             |
| description | String? |      Optional     |      nil      |             |