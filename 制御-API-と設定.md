# 制御 API と設定（443 番）

Tapo アプリが使う制御 API。暗号化した JSON を 1 往復ずつやり取りする。ログインと暗号化の手順が込み入っているので、[pytapo](https://github.com/JurajNyiri/pytapo)（3.4.26）を使った。
認証は Tapo アカウントのパスワードで、ユーザは admin。

## 呼び方

- 名前付きのメソッドを multipleRequest で包む形（`{"method":"multipleRequest","params":{"requests":[{"method":"getAudioConfig","params":{...}}]}}`）だけが通る。
- トップレベルの `method: get / set / do` で送る古い形は、どれも `-40210` になる。pytapo の getAudioSpec・getCommonImage・getModuleSpec・getMotorCapability・getVhttpd・setAlarm・startManualAlarm がこれに当たる。

## エラーコード

| コード | 意味（pytapo の getErrorMessage など） | 見た場面 |
| --- | --- | --- |
| -40210 | METHOD_DO_NOT_EXIST | 存在しないメソッド。古い形の呼び出し |
| -40106 | UNSUPPORTED_METHOD | 名前はあるが、この機種では使えない |
| -40101 | Parameter to set does not exist | 渡した項目が無い |
| -40209 | Invalid login credentials | setFirmwareAutoUpgradeConfig（この経路の認証では書けない） |
| -71101 | USER_ID_FULL | 録画を取り出している間の getUserID（[[microSD の録画]]） |
| -71105 | PLAYBACK_SEARCH_FAILED | 範囲に 1 件も無い searchDetectionList |

8800 番のストリームでは、別の系統のコードを見た：`-52411`（talk を 2 本同時に開いた）、`-52405`（カードより古い時刻の playback）。

## 主な getter の応答

秘匿にあたる値は除いた。

### 音声

`getAudioConfig`：

- speaker：volume "100"、mute "off"、output_device_type "SpeakerOut"
- microphone：sampling_rate "16"、encode_type "G711ulaw"、channels "1"

RTSP の音声は A-law 8kHz だが、SD の録画の音声（µ-law 16kHz）とはこの設定が一致する。

### 映像

- `getVideoCapability.main`：encode_types ["H264","H265"]、bitrates ["256","512","1024","1536","2048","2560"]、bitrate_types ["cbr","vbr"]、frame_rates ["65551","65556","65561","65566"]
- `getVideoQualities.main`：quality "3"、bitrate "2560"、frame_rate "65566"、bitrate_type "vbr"、smart_codec "off"、resolution "2560*1440"、default_bitrate "2560"

frame_rate は 65536 に fps を足した値（15・20・25・30fps）とみられる（推定）。符号化の設定は読むだけで、書いていない。

### 画質と昼夜

- `getDayNightModeConfig.image.common`：luma（明るさ）・contrast・saturation・sharpness・chroma はどれも "50"。ほかに inf_delay "5"、wd_gain "50"、exp_gain "100"、smartir_level "0" など。書くときは `setDayNightModeConfig {"image":{"common":{...}}}`。
- `getNightVisionCapability`：supplement_lamp_type ["infrared_lamp"]、night_vision_mode_range ["inf_night_vision"]（白色ライトは無い）
- `getNightVisionModeConfig`・`getRotationStatus`：schedule_start_time "21600"、schedule_end_time "64800"（6:00〜18:00）、switch_mode "common"、rotate_type "off"、flip_type "center"、ldc "off"、clear_licence_plate_mode "off"
- `getOsd`：logo・date・week の座標と enabled、is_hour12、time_type。書くときは params に `{"method":"set","OSD":{...}}` を入れる。

### 検知と警報

- `getAlertConfig.msg_alarm.chn1_msg_alarm_info`：enabled、light_alarm_enabled、alarm_mode ["light","sound"]、alarm_type "0"、light_type "1"、sound_alarm_enabled、alarm_volume（low / normal / high）、alarm_duration "0"
- `getAlertTypeList`：["Siren","Emergency","Red Alert"]
- `getLinecrossingDetection`：`{"detection":{"enabled":…}}` と arming_schedule（曜日ごとに "0000-2400"）。ライン横断だけ 1 段深い。

### 首振り・録画・本体

- `getAutoTrackTarget`：track_mode "pantilt"、back_time "30"、track_time "0"。`getSmartTrackConfig`：people・pet・vehicle はどれも off
- `getPatrolSchedule`：enabled "off"、patrol_schedule "0000-0000,127"。`getCruise`：patrol.action "idle"
- `getRecordPlan`：曜日ごとに `["0000-2400:1"]`。`getCircularRecordingConfig`：loop "on"
- `getReboot.timing_reboot.reboot`：enabled、day "7"（毎日）、time "03:00:00"、random_range "30"
- `getFirmwareAutoUpgradeConfig`：enabled "on"、time "03:00"、random_range "120"
- `getTimezone`：timing_mode "ntp"、zone_id "Asia/Tokyo"、timezone "UTC+09:00"。`getTime`：seconds_from_1970、local_time
- そのほか：getMediaEncrypt enabled "off"、getCoverConfig off、getCoverRegion []、getHubStorage off

## 検知の感度

検知の種類によって、感度の持ち方が違う。

| 種類 | 感度の項目 |
| --- | --- |
| motion・tamper・baby_cry | `sensitivity` に文字のラベル（low / medium / high）と、`digital_sensitivity` に数値の両方 |
| person・pet・vehicle・bark・meow・glass_break | `sensitivity` に数値の文字列だけ（"60"、"50" など） |
| line_crossing | 感度は無い |

motion にはほかに people_enabled・vehicle_enabled・non_vehicle_enabled がある。

motion で見た組み合わせ：

| 状態 | sensitivity | digital_sensitivity |
| --- | --- | --- |
| 最初に読んだ値 | medium | 60 |
| 50 を書いたあと | medium | 50 |
| "high" を書いたあと | high | 80 |

"normal" という値を書けるかは確かめていない。

## 書き込みを確かめた項目

実機で値を変えて読み直し、元に戻して確かめた：LED、通知、昼夜、画質の 4 項目、歪みの補正、電源周波数、OSD の曜日、スピーカーとマイクの音量、マイクのミュート、検知の 10 種類、自動追尾、上書き録画、警報の音・光・音量、プライバシーモード。

- 録画の予定（pytapo の setRecordPlan）・上下反転（setImageFlipVertical）・定期の再起動（setReboot）は、今と同じ値を書いて拒まれないことだけ確かめた。
- reboot・cruise・calibrate は呼んでいない。SD カードの初期化とファームウェアの更新の開始は、取り返しがつかないので試していない。
- 警報の設定は、pytapo の setAlarm の書き方（`method: set`）が拒まれる。setAlertConfig で書く。

## この機種に無いもの

次の getter は -40210・-40106・-40101 のどれかで返った。

- -40210：Battery の各種、ChargingMode、ChildDevice の各種、ClipsConfig、HubSiren の各種、PairList、SupportAlarmTypeList、WakeUpConfig、PowerMode、PirSensitivity、getAlarmConfig・getAlarmPlan・getSirenTypeList・getLightTypeList・getSirenStatus
- -40106：getAllChnInfo、getChimeCtrlList、getFloodlightStatus、readLinkageTargetSetting
- -40101：getChimeRingPlan、getDualCam の各種、getFloodlightCapability、getFloodlightConfig、getPackageDetection、getPirDet の各種、getRingStatus、getLinkageTargetCapability

まとめると、バッテリー、白色ライト、PIR、チャイム、荷物の検知、デュアルカメラは無い。

## 警報をいますぐ鳴らす API を探した経緯

検知したときの警報は設定できるが、こちらの指示でいますぐ鳴らす方法は、確かなものが見つからなかった。

- pytapo の startManualAlarm（manual_msg_alarm）、新しいファームウェア向けとされる manual_alarm（pytapo の issue #205 の書き方を含む）、setSirenStatus は、どれも -40210。
- 推測した名前を約 50 個試した（doManualMsgAlarm、startAlarm、testSiren など）。どれも -40210。
- `doManualAlarm`・`setManualAlarm`・`getManualAlarmStatus` は、名前としては存在する。params を `{"msg_alarm":{}}` のように空にすると error 0 が返り、中身を入れると -40106 か -40101 になる。
- `doManualAlarm {"action":"start"}` だけは error 0 が返った。ただし、音だけ・音量 low の設定で 2.5 秒鳴らしてカメラのマイクで録ったところ、RMS は [17, 297, 81, 158, 207, 258, 112, 125, 95] で、鳴ったとは判断できなかった。光が点いたかは見ていない。

実機の前で目と耳で確かめれば決着がつく。それまでは、サイレンの音を作って 8800 番のスピーカーの経路で鳴らす方法で代えている（カメラの光は点かない）。

## ファームウェアの自動更新

getFirmwareAutoUpgradeConfig は読めるが、setFirmwareAutoUpgradeConfig は -40209（認証のエラー）で拒まれる。
