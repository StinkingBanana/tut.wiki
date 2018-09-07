# TUT, Twitch 退追頻道追蹤器
<p align="center"><img src="https://github.com/StinkingBanana/tut/blob/master/doc/tut.gif" alt="TUT demo"></p>

_注意: 上方的GIF動圖只是展示用不代表成品，裡面特別改成每分鐘更新一次，而且有做快轉處理。正常的預設更新週期為60分鐘。_

# 安裝說明

## 使用go內建指令安裝
```
$ go get -u github.com/stinkingbanana/tut
```

## 使用go內建指令解除安裝
```
$ go clean -i github.com/stinkingbanana/tut
```

## 從Release頁面下載
[https://github.com/StinkingBanana/tut/releases](https://github.com/StinkingBanana/tut/releases)

# 使用說明

1. 雙擊```tut.exe``` 或是 使用指令```tut``` 啟動程式
2. 如果你有自己的ClientID請輸入或直接Enter使用內建的ClientID或已儲存的  
你可以免費從[https://dev.twitch.tv/dashboard](https://dev.twitch.tv/dashboard)申請你自己的ClientID。
3. 如果你有自己的OAuth密碼請輸入或直接Enter使用已儲存的或是不使用    
你可以免費從[https://twitchapps.com/tmi/](https://twitchapps.com/tmi/)獲取你的OAuth密碼。登入網址之後，複製貼上整串```oauth:[tokens]```
4. 輸入你要追蹤的Twitch帳號。帳號通常是直播網址最後面的英文 https://twitch.tv/[stinkingbanana]
5. 輸入你的更新週期```X```分鐘或是直接Enter使用預設或已儲存的更新週期。預設週期為60分鐘。
6. 輸入背景伺服器的Port或是直接Enter使用預設或已儲存的Port。預設背景伺服器的Port為5487。

# 可使用的背景伺服器端點
背景伺服器會開在 ```http://localhost:5487```.
<p align="center"><img src="https://github.com/StinkingBanana/tut/blob/master/doc/getunfollowers.jpg" alt="TUT endpoints demo"></p>

## 查看所有追隨者
```
http://localhost:5487/followers
```

## 查看所有退追者
```
http://localhost:5487/unfollowers
```

## 更多端點?
請查看
```
http://localhost:5487
```

# 備註
* 請務必確保你的電腦時間有更新同步準確的時間
* 這個程式只是我無聊隨便寫寫的原型，不可能是完美的。如果有碰到任何問題，請聯絡我。
* 打開程式會在執行程式的同一個資料夾建立一個```TUT.db```的數據庫，這裡面紀載了所有的資料。  
技術上來說，你可以多開這個程式監控多個Twitch帳號，但你需要在不同的資料夾執行這程式並使用不同的背景伺服器Port。
喔~ 最後別忘了使用不一樣的ClientID或OAuth密碼，不然你爆掉你的API流量限制。
* 如果你有很多很多的追隨者，請有耐心點。
根據官方的API流量限制，使用ClientID的話，每分鐘可以處理3000個追隨者清單或是30個詳細的追隨者資料。
如果你有輸入OAuth密碼的話，每分鐘可以處理12000個追隨者清單或是120個詳細的追隨者資料。