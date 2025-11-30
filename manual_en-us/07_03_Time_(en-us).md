# Time

日付と時刻取得関係です。

## Time.GetNowHour()
現在時を24時間単位で取得します。
```
local hour = Time.GetNowHour(); // 現在時
```

## Time.GetGetNowMinute()
現在分を取得します。
```
local minute = Time.GetNowMinute(); // 現在分
```

## Time.GetNowYear()
現在年を取得します。
```
local year = Time.GetNowYear(); // 現在年
```

## Time.GetNowMonth()
現在月を取得します。
```
local month = Time.GetNowMonth(); // 現在月
```

## Time.GetNowDate()
現在日を取得します。
```
local date = Time.GetNowDate(); // 現在日
```

## Time.GetNowDayOfWeek()
現在の曜日を示す数値を取得します。  
0が日曜日、6が土曜日とした順番の整数です。

## Time.GetNowUnixEpoch()
Unixエポックというルールで時刻を示す数値を取得します。