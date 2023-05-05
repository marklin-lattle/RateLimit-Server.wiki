## Step 1. 設計測試案例 

```
Given:
   The client did not do anything
When
   The client performes 2 times request
Then 
   Should return 200 http code
   And total counts equal 2 times. 

Given:
   The client had performed max times in a minutes
When
   The client performes 1 times in the minutes
Then
   Should return error http code 429

Given:
   The client had performed max times request at 61 sec ago
When
   The client performes 1 times request
Then
   Should return 200 http code
   And total counts equal 1 times. 
```

## Step 2. API 設計

這個專案事實上應該是做成一個『 middleware 限流的 libary 』，但因為要測試用，所以就將它開出一個 Http API。

### API

```
Get /status 
取得此連線 IP 的狀態。
```

#### 在限制次數內的回應

```
Http Code 200
{ 
   ip<String> : 此連線 ip。
   count<Number>: 此 ip 在 1 分鐘內已發送的次數 
   ttl<Number>: 還有多久的時間會重置次數
} 
```

```
curl 127.0.0.1:3000/status

{ 
   "ip":"192.168.1.1",
   "count": 1,
   "ttl":60
}
```

#### 超過限制次數回應

```
Http Code 429
{
  "error": "To many request ! Please wait {N} sec"
}
```

```
curl 127.0.0.1:3000/status

{"error":"To many request ! Please wait 48 sec"}
```
## Step 3. Stored Format

> Redis

```
Hash : api:ips:{ip} ( Expire 60 sec )

Field :
count<Number> : 此 ip 的計數。
reset_time<Timestamp> : 此次計數的重置時間(ms)
```

## Step 4. 整體計數流程

1. 根據 ip 將 Hash 取出，如果為空或是已經超過 reset_time，則新增 hash key 計數為 1 的資料 (Lua)
2. 如果小於限制，則加 1，而大於則給它一個大於 max 的數字，這樣外面可以直接判斷。(Lua)
3. 最後判斷如果大於限制，則回傳 Error，反之則回傳還有幾次。 

最後為什麼使用 redis 與這個流程如何產生出來的，請參閱『參考資料』章節。

## 參考資料 : 設計重點與問題

### Redis VS MySQL 問題

要完成這個需求，我們一定會需要一個地方來儲放某個 IP 的請求次數。傳統上有兩個方案 : 

* In-Memory Store ( Ex. Redis )
* RDBMS ( Ex. MySQL )

我們這裡就假設是以 Redis 與 MySQL 來進行選擇，而本專案我們選擇『 Redis 』原因如下 : 

* IP 限流這功能屬於『 大量寫入、大量讀取且請求數不一定需要 100 % 準確 』的類型，而 mysql 在處理請求上，都是使用 multi thread 來進行處理，這也代表 mysql 可能在開 multi thread 的情況下就炸掉。
* 而且在預設情況下 MySQL 的隔離級別為 PR，不同事務的讀取是使用版本號來控制，這也代表有可能發生以上的情況，假設同一個 IP 再同一個時間發送 100 個請求，但是因為對每個事務來說，他們 MVCC 版本號都是抓到此 ip 請求數為 0 的版本號，因此這 100 個請求都會給他過。
* 假設你設計成只使用 Update 的處理，那就代表每一個請求都會需要一直等到其它 Update 處理完才能處理。性能影響巨大。
* 需要寫個排程來定時的清理舊資料。

總結來說，不使用 MySQL 的原因在於 : 

> 性能影響巨大，而且炸掉機會有點高，會變成所有功能的貧頸都卡在這裡。

不讓他炸掉，當然可以在前面建立一個類似 queue 之類或 Redis Cache 來限流處理。但這只是不會炸掉，但貧頸一樣會出現在這。

> 所以最後就決定使用 Redis 來處理

### Redis 的 Key 類型選擇問題

在思考時，有三種選擇可選如下 : 

* 一個 IP 一個 String，然後裡面儲文字檔
* 一個 IP 一個 Hash，欄位為計數與時間
* 多個 IP 一個 Hash，欄位為每個 ip 的計數與時間

最後本專案選擇 : 

> 一個 IP 一個 Hash，欄位為計數與時間

首先『 多個 IP 一個 Hash 』的方案有以下幾個問題 : 

* 沒辦法使用設置 exipre 自動清除資料，有可能會導致有很多的髒資料。
* 擴展會有問題，假設我們有多台 redis，但是這個很大的 hash key 還是只會在某一台 redis 中。

所以接下來的選擇為一個 IP 儲一個 String 或 Hash。

而這裡選擇『 Hash 』的理由在於，節省一次的 Json parse，如果使用 String 則在儲入與取出時，都會進行一次的 Json encode 與 Json decode。

### Redis 的 Race Condition 與 Atomic 問題

最開始的時後，原是想說只使用 Hash 的 HINCRBY 與 Expire 來解決計數的問題。流程如下 : 

1. 直接使用 Hash 的 HINCRBY 將此 ip 的計數加一，此操作會回傳計數。
2. 如果次數為 1，則設置 Expire 60 秒。
3. 接下來在根據計數是否大於限制，來決定是否回應錯誤。

首先 1 與 2 操作中間如果被插入一個大量操作，那就代表最壞有可能過了 N 秒，這個 Key 的 Hash 到期時間都還沒被設置。

而這裡我們沒辦法使用 redis transaction，因為我們只有在次數 1 時才能設置。所以這裡的解法為 : 

> 使用 Lua 腳本。

但這裡事實上還有個問題，我們這裡是使用 Expire 來代表 60 秒後會重置，而這裡的問題就在於 :

> 如果設置 Expire 時失敗了，那怎麼辦呢 ?

所以這裡我們的保險機制就是，多加一個 reset_time 欄位，也就是說重置變成以下兩種情況 : 

* 空的 key ( Redis 使用 Expire 過 60 秒 自動清除情況 )
* current time 大於 reset_time ( Redis Expire 失敗的情況 )

所以最後結果變成 : 

1. 將 Hash 取出，如果為空或是已經超過 reset_time，則新增 hash key 計數為 1 的資料 (Lua)
2. 如果小於限制，則加 1，而大於則給它一個大於 max 的數字，這樣外面可以直接判斷。(Lua)
3. 最後判斷如果大於限制，則回傳 Error，反之則回傳還有幾次。 


# Reference

https://medium.com/geekculture/system-design-design-a-rate-limiter-81d200c9d392
