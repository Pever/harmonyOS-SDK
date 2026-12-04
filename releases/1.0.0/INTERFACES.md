# LuckRing SDK 1.0.0 完整接口清单

- [鸿蒙原生包的根导出](#鸿蒙原生包的根导出)
- [原生签名引用的辅助类型](#原生签名引用的辅助类型)
- [Flutter 宿主插件](#flutter-宿主插件)
- [Flutter 通道调用](#flutter-通道调用)
- [全部回调事件](#全部回调事件)

本清单同时覆盖原生客户包和 Flutter 客户包。Flutter 宿主还需要桥接 HAR。
接入步骤见客户包的 `README.md`，用途、常用参数名称和调用限制见相应的 `API.md`。
ArkTS 签名从交付的 HAR 声明提取。遇到 `x52` 之类的参数名称时，按参数位置和类型传值。

## 鸿蒙原生包的根导出

下列 51 个符号可从 `@coolwear/luckring_sdk` 直接导入。业务接入通常使用 `LuckRingSdk` 和 `K6*Commands`。
`BleManager`、`BleManagerSender`、`CallReminder`、通知管理器、传输会话的 ACK/状态钩子及直接发送函数供宿主原生桥等场景使用。
协议枚举值不代表设备具备同名功能，实际可用项取决于硬件、固件和系统授权。

### `LuckRingOptions`

```typescript
export interface LuckRingOptions {
    timeFormat?: number;
    dateFormat?: number;
}
```

### `LuckRingSdk`

```typescript
export declare class LuckRingSdk {
    static initialize(x52: common.UIAbilityContext, y52?: LuckRingOptions): void;
    static onForeground(): void;
    static dispose(): void;
    static addEventListener(w52: BleEventListener): void;
    static removeEventListener(v52: BleEventListener): void;
    static openBluetooth(): Promise<void>;
    static isBluetoothEnabled(): boolean;
    static startScan(u52?: number): void;
    static stopScan(): void;
    static connect(t52: string): boolean;
    static reconnect(q52: string, r52: string, s52?: string): boolean;
    static connectionState(): ConnectionState;
    static disconnect(): void;
    static unbind(): Promise<void>;
    static createBond(): Promise<void>;
    static bondState(): connection.BondState;
    static openBluetoothSettings(): Promise<void>;

    static classicAudioState(p52: string): ClassicAudioState;
    static connectedClassicAudioDevices(): ClassicAudioDevices;

    static connectAllowedClassicProfiles(o52: string): Promise<void>;

    static openSmsComposer(m52: string, n52?: string): Promise<void>;
    static findDevice(l52?: boolean): void;
    static setHistorySync(k52: boolean): void;
    static measureHeartRate(j52: boolean): void;
    static measureOxygen(i52: boolean): void;
    static measureBloodPressure(h52: boolean): void;
    static isCallReminderSupported(): boolean;
    static setCallReminderEnabled(f52: boolean, g52?: string): void;
    static forwardAppNotification(b52: string, c52: string, d52?: number): Promise<boolean>;
    static openNotificationSettings(): Promise<void>;
    static systemNotificationStatus(): Promise<SubscriptionStatus>;
    static setSystemNotificationForwardingEnabled(z51: boolean): Promise<void>;
    static startOta(w51: string): Promise<void>;
}
```

### `ClassicAudioDevices`

```typescript
export interface ClassicAudioDevices {
    a2dp: string[] | null;
    hfp: string[] | null;
}
```

### `ClassicAudioState`

```typescript
export interface ClassicAudioState {
    a2dp: constant.ProfileConnectionState | null;
    hfp: constant.ProfileConnectionState | null;
}
```

### `ConnectionState`

```typescript
export declare enum ConnectionState {
    STATE_NONE = 0,
    STATE_SCANNING = 1,
    STATE_SCANNED = 2,
    STATE_CONNECTING = 3,
    STATE_CONNECTED = 4,
    STATE_DISCONNECTING = 5,
    STATE_DISCONNECTED = 6
}
```

### `DeviceInfo`

```typescript
export declare class DeviceInfo {
    deviceId: string;
    deviceName: string;
    deviceMac: string;
    deviceRssi: number;
    deviceType: number;
    customerId?: string;
    connectionState: ConnectionState;
    constructor();
}
```

### `K6RingCommands`

```typescript
export declare class K6RingCommands {
    static setProfile(y8: K6UserProfile): void;
    static measureHrv(x8: boolean): void;
    static measureTemperature(w8: boolean): void;
    static setAutoMonitor(s8: boolean, t8: boolean, u8: number): void;
    static shutDown(): void;
    static setGestureControl(r8: number): void;
    static setPhotoSwitch(q8: boolean): void;
    static sendSport(m8: number, n8: number, o8: number, p8: number): void;
    static requestAlarms(): void;
    static setAlarm(h8: K6Alarm): void;
    static setAlarmOptions(d8: boolean, e8: number, f8: boolean, g8: boolean): void;
    static sendAlarmAction(b8: number, c8: number): void;
    static setSedentaryReminder(u7: boolean, v7: number, w7: number, x7: number, y7: number, z7: number, a8?: boolean): void;
    static setDrinkReminder(o7: boolean, p7: number, q7: number, r7: number, s7: number, t7: number): void;
    static setMedicationReminder(h7: boolean, i7: number, j7: number, k7: K6ReminderClock[]): void;
}
```

### `K6Alarm`

```typescript
export interface K6Alarm {
    index: number;
    type: number;
    onOff: number;
    repeat: number;
    hour: number;
    minute: number;
    count: number;
    interval: number;
    duration: number;
    label: string;
}
```

### `K6ReminderClock`

```typescript
export interface K6ReminderClock {
    hour: number;
    minute: number;
}
```

### `K6UserProfile`

```typescript
export interface K6UserProfile {
    userId?: number;
    sex: number;
    age: number;
    heightCm: number;
    weightKg: number;
}
```

### `K6CycleReminder`

```typescript
export interface K6CycleReminder {
    type: number;
    startTime: number;
    durationDays: number;
    cycleDays: number;
    enabled: boolean;
    hour: number;
    minute: number;
    menstruation: boolean;
    ovulationStarts: boolean;
    ovulationPeak: boolean;
    ovulationEnds: boolean;
}
```

### `K6DailyGoals`

```typescript
export interface K6DailyGoals {
    steps: number;
    distance: number;
    calories: number;
    sleep: number;
    duration: number;
}
```

### `K6DeviceCommands`

```typescript
export declare class K6DeviceCommands {
    static requestDeviceInfo(): Promise<boolean>;
    static requestDeviceSync(): Promise<boolean>;
    static requestDataSync(): Promise<boolean>;
    static requestSportData(): Promise<boolean>;
    static requestSleepData(): Promise<boolean>;
    static requestCounter(): Promise<boolean>;
    static requestCallBluetoothAddress(): Promise<boolean>;
    static requestDeviceExerciseState(): Promise<boolean>;
    static requestSedentaryReminder(): Promise<boolean>;
    static requestDrinkReminder(): Promise<boolean>;
    static requestMedicationReminder(): Promise<boolean>;
    static requestLegacyAlarms(): Promise<boolean>;
    static setDeviceTime(h6: number, i6: number): Promise<boolean>;
    static setDeviceDateTime(b6: number, c6: number, d6: number, e6: number): Promise<boolean>;
    static setLanguage(a6: number): Promise<boolean>;
    static setLocaleLanguage(x5: string): Promise<boolean>;
    static setUnits(t5: number, u5: number, v5: number): Promise<boolean>;
    static setDailyGoals(q5: K6DailyGoals): Promise<boolean>;
    static setDoNotDisturb(j5: boolean, k5: K6TimeRange[]): Promise<boolean>;
    static setWristRaise(h5: boolean, i5: K6TimeRange): Promise<boolean>;
    static setNightMode(f5: boolean, g5: K6TimeRange): Promise<boolean>;
    static setTargetReminderEnabled(e5: boolean): Promise<boolean>;
    static setWearingHand(d5: number): Promise<boolean>;
    static setDisplayEnabled(c5: boolean): Promise<boolean>;
    static setScreenBrightness(b5: number): Promise<boolean>;
    static setTouchControl(a5: number): Promise<boolean>;
    static setMotionGameEnabled(z4: boolean): Promise<boolean>;
    static sendDeviceExercise(x4: number, y4: number): Promise<boolean>;
    static measureBloodPressure(w4: boolean): Promise<boolean>;
    static measureEcg(u4: boolean): Promise<boolean>;
    static sendCallControl(t4: number): Promise<boolean>;
    static sendIncomingCall(q4: string, r4: string): Promise<boolean>;
    static setCycleReminder(n4: K6CycleReminder): Promise<boolean>;
    static restartDevice(): Promise<boolean>;
    static wakeDevice(): Promise<boolean>;
    static vibrate(): Promise<boolean>;
    static clearCounter(): Promise<boolean>;
    static clearDeviceData(): Promise<boolean>;
    static setLegacyAlarms(h4: K6LegacyAlarm[]): Promise<boolean>;
}
```

### `K6LegacyAlarm`

```typescript
export interface K6LegacyAlarm {
    repeat: number;
    hour: number;
    minute: number;
    enabled: boolean;
}
```

### `K6TimeRange`

```typescript
export interface K6TimeRange {
    startHour: number;
    startMinute: number;
    endHour: number;
    endMinute: number;
}
```

### `K6AccessoryCommands`

```typescript
export declare class K6AccessoryCommands {
    static sendWeatherForecast(w2: number, x2: K6WeatherDay[], y2: boolean): Promise<boolean>;
    static sendRealtimeWeather(t2: K6RealtimeWeather): Promise<boolean>;
    static addContact(o2: string, p2: string, q2?: K6ContactFormat): Promise<boolean>;
    static requestContact(n2: number): Promise<boolean>;
    static deleteContact(m2: number): Promise<boolean>;
    static clearContacts(): Promise<boolean>;
    static requestWatchFaceInfo(): Promise<boolean>;
    static prepareWatchFace(): Promise<boolean>;
    static selectWatchFace(l2: number): Promise<boolean>;
    static deletePhotoWatchFace(k2: number): Promise<boolean>;
    static deletePowerLogo(j2: number): Promise<boolean>;
    static deleteQrCode(i2: number): Promise<boolean>;
    static clearQrCodes(): Promise<boolean>;
    static sendQrCode(z1: number, a2: number, b2: string, c2: string): Promise<boolean>;
}
```

### `K6ContactFormat`

```typescript
export declare enum K6ContactFormat {
    Standard = 20,
    LongName = 50
}
```

### `K6RealtimeWeather`

```typescript
export interface K6RealtimeWeather {
    weatherCode: number;
    temperature: number;
    windScale: number;
    humidity: number;
}
```

### `K6WeatherDay`

```typescript
export interface K6WeatherDay {
    weatherCode: number;
    lowTemperature: number;
    highTemperature: number;
    particulates?: number;
}
```

### `K6BatteryStatus`

```typescript
export interface K6BatteryStatus {
    readonly percent: number;
    readonly charging: boolean;
}
```

### `K6DeviceStatus`

```typescript
export declare class K6DeviceStatus {
    static getBattery(): K6BatteryStatus | undefined;
    static recordBattery(l6: number, m6: boolean): void;
    static clear(): void;
}
```

### `K6WatchFaceTransfer`

```typescript
export declare class K6WatchFaceTransfer {
    static instance(): K6WatchFaceTransfer;
    recordHardwareInfo(w47: number, x47: number, y47: number, z47: number, a48: number): void;
    start(p47: string, q47: WatchFaceFileKind, r47?: ProgressHandler, s47?: boolean): Promise<void>;
    setCustomFace(i47: K6CustomWatchFace, j47?: K6WatchFaceBitmap, k47?: ProgressHandler, l47?: boolean): Promise<void>;
    cancel(h47: string): void;
    handleAck(f47: DataView, g47: PacketInfo): void;
    handleStart(e47: Promise<boolean>): void;
    handleStatus(a47: DataView): ACK_TYPE;
}
```

### `K6CustomWatchFace`

```typescript
export interface K6CustomWatchFace {
    timePosition: number;
    timeAbove: number;
    timeBelow: number;
    textColor: number;
    background: WatchFaceBackground;
}
```

### `K6WatchFaceBitmap`

```typescript
export interface K6WatchFaceBitmap {
    width: number;
    height: number;
    format: WatchFacePixelFormat;
    pixelsRgba: Uint8Array;
}
```

### `WatchFaceBackground`

```typescript
export declare enum WatchFaceBackground {
    Default = 0,
    BuiltIn = 1,
    Custom = 2
}
```

### `WatchFaceFileKind`

```typescript
export declare enum WatchFaceFileKind {
    Custom = 2,
    Downloaded = 3
}
```

### `WatchFacePixelFormat`

```typescript
export declare enum WatchFacePixelFormat {
    Rgb565 = 0,
    Rgb888 = 1
}
```

### `LuckRingSystemNotice`

```typescript
export interface LuckRingSystemNotice {
    hashCode: string;
    bundleName: string;
    appIndex: number;
    title: string;
    body: string;
    deliveryTime?: number;
}
```

### `SystemNotificationRelay`

```typescript
export declare class SystemNotificationRelay {
    receive(p23: common.Context, q23: LuckRingSystemNotice): void;
    cancel(m23: string[]): void;
    dispose(): void;
}
```

### `BleEventListener`

```typescript
export type BleEventListener = (method: string, payload: BleEventPayload) => void;
```

### `BleEventPayload`

```typescript
export type BleEventPayload = Map<string, string | number | boolean | object>;
```

### `addBleEventListener`

```typescript
export declare function addBleEventListener(t18: BleEventListener): void;
```

### `removeBleEventListener`

```typescript
export declare function removeBleEventListener(s18: BleEventListener): void;
```

### `sendBleEvent`

```typescript
export declare function sendBleEvent(o18: string, p18: BleEventPayload): void;
```

### `BleManager`

```typescript
export declare class BleManager {
    static instance(): BleManager;
    getConnectionState(): ConnectionState;
    setContext(l12: common.UIAbilityContext): void;
    getSelectedDeviceId(): string | undefined;
    setSyncTimeFormat(j12: number, k12: number): void;
    createBond(): Promise<void>;
    getBondState(): connection.BondState;
    openBluetoothSettings(): Promise<void>;
    openBle(): Promise<void>;
    scanBle(u11: Callback<DeviceInfo>, v11?: number): void;
    stopScanBle(): void;
    connectBleByMac(k11: string): boolean;
    reconnectBleByMac(e11: string, f11: string, g11?: string): boolean;
    connectBle(w10: DeviceInfo, x10?: boolean): boolean;
    requestWatchFaceMtu(): Promise<number>;
    writeBleCharacteristic(x9: ArrayBuffer): Promise<void>;
    unbindBle(): Promise<void>;
    closeBle(): void;
    dispose(): void;
    isBluetoothEnabled(): boolean;
}
```

### `BleManagerSender`

```typescript
export declare class BleManagerSender {
    static instance(): BleManagerSender;
    setProductId(e15: number): void;
    send(b15: number, c15: number, d15: ArrayBuffer): void;
    createCommandPacket(x14: number, y14: number, z14: ArrayBuffer): PacketInfo;
    sendAndWait(u14: number, v14: number, w14: ArrayBuffer): Promise<boolean>;
    ack(p14: number, q14: number, r14: ArrayBuffer, s14?: number): Promise<boolean>;
    sendPacket(l14: PacketInfo, m14?: () => boolean, n14?: number): Promise<boolean>;
    clean(): void;
}
```

### `CMD_TYPE`

```typescript
export declare enum CMD_TYPE {
    CMD_TYPE_NULL = 0,
    CMD_TYPE_SEND = 1,
    CMD_TYPE_SEND_NO_ACK = 2,
    CMD_TYPE_REQUEST = 3,
    CMD_TYPE_ACK = 4
}
```

### `DATA_TYPE`

```typescript
export declare enum DATA_TYPE {
    DATA_TYPE_NULL = 0,
    DEV_TO_APP_START_TYPE = 1,
    DATA_TYPE_DEVINFO = 2,
    DATA_TYPE_BATTERY_INFO = 3,
    DATA_TYPE_REAL_SPORT = 4,
    DATA_TYPE_HISTORY_SPORT = 5,
    DATA_TYPE_SLEEP = 6,
    DATA_TYPE_REAL_HEART = 7,
    DATA_TYPE_HISTORY_HEART = 8,
    DATA_TYPE_DEV_SYNC = 9,
    DATA_TYPE_MIX_SPORT = 10,
    DATA_TYPE_FIND_PHONE_OR_DEVICE = 11,
    DATA_TYPE_BLE_PAIR_STATUS = 12,
    DATA_TYPE_USER_CHANGE = 13,
    DATA_TYPE_MUSIC_CONTROL = 14,
    DATA_TYPE_CALL_CONTROL_TO_APP = 15,
    DATA_TYPE_GSENSOR_TEST = 16,
    DATA_TYPE_EXERCISE_HEART = 17,
    DATA_TYPE_REAL_BP = 18,
    DATA_TYPE_REAL_ECG = 19,
    DATA_TYPE_REAL_O2 = 20,
    DATA_TYPE_HR_CONTROL = 21,
    DATA_TYPE_FUNCTION_CONTROL = 22,
    DATA_TYPE_HARDWARE_INFO = 23,
    DATA_TYPE_REAL_HR = 24,
    DATA_TYPE_BTEDR_ADDR = 25,
    DATA_TYPE_QR_CODE_INFO = 26,
    DATA_TYPE_QR_CODE_DEL = 27,
    DATA_TYPE_QR_CODE_CLEAR = 28,
    DATA_TYPE_PHNONE_RESOLUTION = 29,
    DATA_TYPE_SMS_REPLY = 30,
    DATA_TYPE_ALIPAY_RAW_DATA = 31,
    DATA_TYPE_ALIPAY_BIND_FLAG = 32,
    DATA_TYPE_WEEK_STEPS = 33,
    DATA_TYPE_WEEK_CALORIES = 34,
    DATA_TYPE_WEEK_DISTANCE = 35,
    DATA_TYPE_WEEK_EXERCISE_DURATION = 36,
    DATA_TYPE_WEEK_SLEEP = 37,
    DATA_TYPE_MAP_NAVIGATION_QUIT = 38,
    DATA_TYPE_ANDROID_BTEDR_ADDR = 39,
    DATA_TYPE_HISTORY_O2 = 40,
    DATA_TYPE_HISTORY_BP = 41,
    DATA_TYPE_HISTORY_HRV = 42,
    DATA_TYPE_SLEEP_MONITOR_BAK = 43,
    DATA_TYPE_GESTURE_CONFIG = 44,
    DATA_TYPE_REAL_HRV = 45,
    DATA_TYPE_REAL_TEMP = 46,
    DATA_TYPE_HISTORY_TEMP = 47,
    DATA_TYPE_WEARING_HAND_STATE = 48,
    DATA_TYPE_SPORT_NEW_DATA_REAL = 50,
    DATA_TYPE_SPORT_NEW_DATA_RECORD = 51,
    DATA_TYPE_BODY_RECOVERY_DATA = 52,
    DATA_TYPE_BODY_RECOVERY_DATA_RECORD = 53,
    DATA_TYPE_BLE_NAME = 54,
    DATA_TYPE_TOUCH_CONTROL = 59,
    DATA_TYPE_EXERCISE_STATUS = 64,
    DEV_TO_APP_END_TYPE = 100,
    APP_TO_DEV_START_TYPE = 101,
    DATA_TYPE_USERINFO = 102,
    DATA_TYPE_LANGUAGE_SETTING = 103,
    DATA_TYPE_TIME = 104,
    DATA_TYPE_WEATHER = 105,
    DATA_TYPE_ALARM = 106,
    DATA_TYPE_MESSAGE_NOTICE = 107,
    DATA_TYPE_APP_CLOSE = 108,
    DATA_TYPE_SET_DATA_SWITCH = 109,
    DATA_TYPE_APP_SYNC = 110,
    DATA_TYPE_SET_TARGET = 111,
    DATA_TYPE_OPEN_BLE_PAIR = 112,
    DATA_TYPE_MUSIC_CONTENT = 113,
    DATA_TYPE_SITTING_REMIND = 114,
    DATA_TYPE_FORGET_DISTURB = 115,
    DATA_TYPE_PHOTOGRAPH_ONOFF = 116,
    DATA_TYPE_CALL_CONTROL_TO_DEV = 117,
    DATA_TYPE_RESET = 118,
    DATA_TYPE_SHUTDOWN = 119,
    DATA_TYPE_PAIR_FINISH = 120,
    DATA_TYPE_UNIT_SETTING = 121,
    DATA_TYPE_CALL_ALARM = 122,
    DATA_TYPE_MESSAGE_ALARM = 123,
    DATA_TYPE_MESSAGE_SWITCH = 124,
    DATA_TYPE_TARGET_ALARM = 125,
    DATA_TYPE_DRINK_ALARM = 126,
    DATA_TYPE_HAND_RISE_SWITCH = 127,
    DATA_TYPE_HEART_AUTO_SWITCH = 128,
    DATA_TYPE_WATCH_SETTING = 129,
    DATA_TYPE_APP_SPORT = 130,
    DATA_TYPE_WATCHFACE_SYNC = 131,
    DATA_TYPE_WATCHFACE_INFO = 132,
    DATA_TYPE_WOMAN_STAGE_INFO = 133,
    DATA_TYPE_WATCHFACE_START = 134,
    DATA_TYPE_CONTACT_ADD = 135,
    DATA_TYPE_CONTACT_DELETE = 136,
    DATA_TYPE_CONTACT_CLEAN = 137,
    DATA_TYPE_CONTACT_SYNC = 138,
    DATA_TYPE_REAL_TIME_WEATHER = 139,
    DATA_TYPE_WATCHFACE_PHOTO_DEL = 140,
    DATA_TYPE_POWER_LOGO_DEL = 141,
    DATA_TYPE_TEST_TOOL = 142,
    DATA_TYPE_MOTION_GAME = 143,
    DATA_TYPE_MOTION_DATA = 144,
    DATA_TYPE_SET_LEFT_RIGHT_HAND = 157,
    DATA_TYPE_SET_LIGHTEN = 158,
    DATA_TYPE_UNBIND = 159,
    DATA_TYPE_NIGHT_MODE = 160,
    DATA_TYPE_SCREEN_BRIGHTNESS = 161,
    DATA_TYPE_COUNTER = 163,
    DATA_TYPE_DRUG_USE_ALARM = 164,
    DATA_TYPE_NEW_ALARM_DATA = 166,
    DATA_TYPE_NEW_ALARM_REMINDER = 167,
    DATA_TYPE_NEW_ALARM_COMMAND = 168,
    DATA_TYPE_NEW_ALARM_SETTING = 169,
    APP_TO_DEV_END_TYPE = 200,
    DATA_TYPE_OTA_STATUS = 201,
    DATA_TYPE_OTA_DATA = 202,
    DATA_TYPE_TEST_DEBUG = 203,
    DATA_TYPE_APP_TEST = 204
}
```

### `CallReminder`

```typescript
export declare class CallReminder {
    static instance(): CallReminder;
    static isSupported(): boolean;
    setBackgroundContext(e1: common.UIAbilityContext): void;
    onForeground(): void;
    setEnabled(w: boolean, x?: string): void;
    onRingReady(): void;
    onRingDisconnected(): void;
    dispose(): void;
}
```

### `SystemNotificationHost`

```typescript
export declare class SystemNotificationHost {
    static instance(): SystemNotificationHost;
    start(n22: common.Context): Promise<void>;
    stop(): void;
}
```

### `NotificationSubscriptionError`

```typescript
export declare class NotificationSubscriptionError extends Error {
    readonly code: string;
    constructor(e25: string, f25: string);
}
```

### `SubscriptionStatus`

```typescript
export interface SubscriptionStatus {
    supported: boolean;
    userGranted: boolean;
    subscribed: boolean;
    enabledBundleCount: number;
}
```

### `SystemNotificationSubscription`

```typescript
export declare class SystemNotificationSubscription {
    static instance(): SystemNotificationSubscription;
    setContext(d25: common.UIAbilityContext): void;
    clearContext(): void;
    openSettings(): Promise<void>;
    isUserGranted(): Promise<boolean>;
    status(): Promise<SubscriptionStatus>;
    enable(): Promise<void>;
    disable(): Promise<void>;
}
```

### `encodeMessageNotice`

```typescript
export declare function encodeMessageNotice(m19: number, n19: MessageNoticeType, o19: string, p19: string): ArrayBuffer;
```

### `MessageNoticeType`

```typescript
export declare enum MessageNoticeType {
    Call = 1,
    Qq = 3,
    WeChat = 4,
    Other = 16
}
```

### `OtaTransfer`

```typescript
export declare class OtaTransfer {
    static instance(): OtaTransfer;
    start(n27: string, o27: ProgressHandler): Promise<void>;
    cancel(m27: string): void;
    handleAck(k27: PacketInfo, l27: DataView): void;
    handleStatus(j27: DataView): ACK_TYPE;
}
```

### `sendBpOpen`

```typescript
export declare function sendBpOpen(r41: number): void;
```

### `sendFindPhoneOrDevice`

```typescript
export declare function sendFindPhoneOrDevice(i42: boolean): void;
```

### `sendHeartRateOpen`

```typescript
export declare function sendHeartRateOpen(b44: number): void;
```

### `sendO2Open`

```typescript
export declare function sendO2Open(j44: number): void;
```

### `sendSetDataSwitch`

```typescript
export declare function sendSetDataSwitch(b45: number): void;
```

## 原生签名引用的辅助类型

这些随 HAR 内部声明提供的辅助类型用于阅读原生签名。可直接从包根导入的符号见上一节。`common.Context`、`common.UIAbilityContext`、`connection.BondState`、`constant.ProfileConnectionState` 和 `Callback<DeviceInfo>` 中的平台类型由鸿蒙 SDK 提供。

### `ProgressHandler`

```typescript
type ProgressHandler = (progress: number) => void;
```

### `PacketInfo`

```typescript
export declare class PacketInfo {
    static COUNT: number;
    index: number;
    pid: number;
    all_index: number;
    N: number;
    cmd_type: number;
    data_type: number;
    crc16: number;
    len: number;
    data: ArrayBuffer;
}
```

### `ACK_TYPE`

```typescript
export declare enum ACK_TYPE {
    ACK_TYPE_NULL = 0,
    ACK_TYPE_SUCCESS = 1,
    ACK_TYPE_WRONG = 2,
    ACK_TYPE_CRC16_WRONG = 3,
    ACK_TYPE_OVER = 4,
    ACK_TYPE_OTA_IMG_CRC16_ERROR = 5,
    ACK_TYPE_OTA_IMG_SIZE_ERROR = 6,
    ACK_TYPE_OTA_IMG_POS_ERROR = 7,
    ACK_TYPE_OTA_IMG_DATA_ERROR = 8
}
```

## Flutter 宿主插件

从 `@coolwear/luckring_flutter` 导入。构造时注入宿主的 `UIAbilityContext`，注册方式见 Flutter 接入指南。

### `LuckRingFlutterPlugin`

```typescript
export declare class LuckRingFlutterPlugin implements FlutterPlugin {
    constructor(w4: common.UIAbilityContext);
    getUniqueClassName(): string;
    onAttachedToEngine(o4: FlutterPluginBinding): void;
    onForeground(): void;
    onDetachedFromEngine(n4: FlutterPluginBinding): void;
}
```

## Flutter 通道调用

### 通道与结果

请求和事件均使用 `MethodChannel('com.coolwear.coolfit/ble')`。调用名区分大小写。请求参数用 `Map<String, Object?>`，无需参数时可省略。原生事件通过同一通道反向调用，由 `setMethodCallHandler` 接收。一个通道只登记一个 Dart 处理器。

- 表内「空」表示成功值为 `null`，用 `invokeMethod<void>`。`'success'` 是命令已受理的字符串，用 `invokeMethod<String>`。查询按表中的类型收取结果。
- 设备写入命令受理后继续等待回报。尤其是连接和重连成功受理时，要等 `s2f_ConnectBle` 才可让页面发送设备命令。
- 列表或字典回包可用 `invokeListMethod` 或 `invokeMapMethod`（目前查询接口中的字典回包为通知状态）。事件中的 `arguments` 先检查 `is Map` 再读取。
- 捕获 `PlatformException` 的 `code` 和 `message`。若基础状态查询也报 `MissingPluginException`，先检查桥接注册和 HAP 安装；若基础查询能用，核对当前请求名大小写。

```dart
import 'package:flutter/services.dart';

const ring = MethodChannel('com.coolwear.coolfit/ble');

Future<int?> readRingState() => ring.invokeMethod<int>('f2s_ConnectState');

Future<void> requestOxygen() =>
    ring.invokeMethod<void>('f2s_OpenO2', {'open': 1});
```

### 1. 扫描、连接和系统配对

| 请求名 | 参数 | 成功值与后续事件 |
| --- | --- | --- |
| `f2s_OpenBle` | 无 | 空。由 SDK 处理蓝牙运行时权限请求，同时检查蓝牙开关。 |
| `f2s_ScanBle` | 无 | 空。默认约 12 秒，报告 `s2f_ScanBle`，结束报告 `s2f_ScanEnd`。 |
| `f2s_StopScanBle` | 无 | 空。正在扫描时触发 `s2f_ScanEnd`，保留当前扫描结果供连接。 |
| `f2s_ConnectBle` | `mac: String`，来自扫描的 `deviceMac` | 空。等待 `s2f_ConnectState` 和 `s2f_ConnectBle`。 |
| `f2s_ReconnectBle` | `mac: String`；可选 `name: String`（兼容旧键 `devName`）、`deviceId: String` | 空。使用上次连接事件的名称、MAC、鸿蒙设备标识；保留原有大小写和格式。等待同一组连接事件。 |
| `f2s_ConnectState` | 无 | `int`，连接状态枚举见下表。 |
| `f2s_DisConnectBle` | 无 | 空。释放当前蓝牙会话，等待断开状态。 |
| `f2s_CloseBle` | 无 | 空。与 `f2s_DisConnectBle` 使用同一个实现。 |
| `f2s_UnbindBle` | 无 | `true`。请求 SDK 解绑；应用同时清理自己保存的设备记录。 |
| `f2s_CreateBond` | 无，先完成 BLE 连接 | 空。发起或等待系统配对，最终状态用 `f2s_GetBondState` 或 `s2f_BondState` 核对。 |
| `f2s_GetBondState` | 无 | `int`。`0` 未配对、`1` 配对中、`2` 已配对。 |
| `f2s_OpenBluetoothSettings` | 无 | 空。打开鸿蒙系统蓝牙设置。 |

`f2s_ConnectState` 和 `s2f_ConnectState.state` 共用以下状态值。界面可按 `4` 启用设备操作。扫描相关页面主要通过扫描事件更新列表和停止状态。

| 值 | 含义 |
| --- | --- |
| `0` | 空闲或未初始化 |
| `1` | 扫描中 |
| `2` | 扫描完成 |
| `3` | 连接中 |
| `4` | 连接就绪 |
| `5` | 断开中 |
| `6` | 已断开 |

### 2. 查找、历史记录和测量

先等待设备就绪。下列 `open` 要传整数 `1` 或 `0`，不要传 Dart 布尔值。`1` 开启或开始，`0` 关闭或停止。

| 请求名 | 参数 | 成功值与可能的设备回报 |
| --- | --- | --- |
| `f2s_FindDevice` | `open: int` | 空。根据戒指能力开始或结束查找提示。 |
| `f2s_SetDataSwitch` | `open: int` | 空。开启或关闭历史数据同步，回报类型由设备已有数据和固件决定。 |
| `f2s_OpenHeartRate` | `open: int` | 空。`s2f_HeartRateItem`、`s2f_HeartRateData` 等。 |
| `f2s_OpenO2` | `open: int` | 空。`s2f_O2Item`、`s2f_O2Data` 等。 |
| `f2s_OpenBp` | `open: int` | 空。支持血压测量的设备可报告 `s2f_BloodPressureData`。 |
| `f2s_OpenHRV` | `open: int` | `'success'`，关注 `s2f_HrvStressData`。 |
| `f2s_OpenStress` | `open: int` | `'success'`。与 `f2s_OpenHRV` 使用同一个实现。 |
| `f2s_OpenTemperature` | `open: int` | `'success'`，关注 `s2f_TemperatureData`。 |
| `f2s_mbi` | `sex: int`（`0/1`）、`age: int`（`0–255`）、`height: int`（`1–255`，cm）、`weight: int`（`1–255`，kg），可选 `userId: int`（无符号 32 位，默认 `0`） | `'success'`。提交设备用户资料。 |
| `f2s_AutoMonitor` | `autoHrOpen: bool`、`autoSpo2Open: bool`、`timeInterval: int`（分钟，`0–255`，具体档位按固件） | `'success'`。设置自动测量。 |

### 3. 运动、拍照、闹钟与提醒

以下均需设备就绪，成功值为 `'success'`，实际功能以戒指能力和固件为准。通道传参的数字字段均为 `int`；未另列范围的单字节字段范围为 `0–255`，枚举和位掩码仍按目标固件支持的值填写。

| 请求名 | 参数及用途 |
| --- | --- |
| `f2s_app_sport_cmd` | `sportType`、`sportStatus`（`0–5`）、`time`（秒）、`distance`（米）。时间和距离为无符号 32 位整数。 |
| `f2s_GestureControl` | `controlType`，选择设备支持的手势设置。 |
| `f2s_take_photo` | `isOpen: bool`，开启或关闭设备的拍照开关。收到触发事件后由宿主决定是否调用相机。 |
| `f2s_shut_down` | 无，设备关机会中断当前连接。 |
| `f2s_req_alarm_data` | 无，请求闹钟记录和设置。关注 `s2f_AlarmData`、`s2f_AlarmReminderData` 和 `s2f_AlarmSettingData`。 |
| `f2s_add_alarm` | `idx`（`0–15`）、`type`、`onOff`（`2` 开、`1` 关）、`repeat`、`hour`（`0–23`）、`min`（`0–59`）、`count`、`interval`、`dur`、`label: String`（最多 31 个 UTF-8 字节）。 |
| `f2s_alarm_setting` | `gestureSwitch: bool`、`action`、`callFlag: bool`、`alarmFlag: bool`。 |
| `f2s_alarm_command` | `idx`、`action`，索引与操作含义按设备所用闹钟协议。 |
| `f2s_Set_Sedentary_Reminder` | `switchFlag`（`0/1`）、`startHour`、`startMin`、`endHour`、`endMin`、`repeat`。小时为 `0–23`，分钟为 `0–59`。 |
| `f2s_Set_Drink_Remind` | `switchFlag`（`0/1`）、`startHour`、`startMin`、`endHour`、`endMin`、`interval`。小时为 `0–23`，分钟为 `0–59`。 |
| `f2s_Set_Drug_Alarm` | `switchFlag`（`0/1`）、`startDate`（无符号 32 位，日期按固件约定）、`numDays`、`clocks: List<Map<String, int>>`。每个时间项包含 `hour`（`0–23`）和 `min`（`0–59`）。 |

### 4. 来电、主动通知和系统通知订阅

参阅 `NOTIFICATIONS.md` 完成签名和扩展配置。调用值、系统用户授权、当前连接配对状态要分别检查。

| 请求名 | 参数 | 成功值 |
| --- | --- | --- |
| `f2s_check_call_permissions` | 无 | `bool`，表示手机系统支持来电提醒监听。 |
| `f2s_call_notification` | `isOpen: bool`、可选 `label: String` | `'success'`，设置来电提醒及显示文案。 |
| `f2s_onOff_msg_switch` | `isOpen: bool` | `bool`，设置并返回主动发送通知的开关。 |
| `f2s_notificationForwardingEnabled` | 无 | `bool`，查询主动发送通知的开关。 |
| `f2s_forwardNotification` | `title: String`、`body: String`（两者至少一项有文本）、可选 `timestamp: int`（Unix 秒，范围 `0–4294967295`，省略则使用当前时间） | 写入成功返回 `true`。需启用主动发送开关并连接戒指。标题按 UTF-8 最多保留 52 字节，整条通知编码最多 230 字节，正文使用剩余文本容量。 |
| `f2s_isNotificationListenerEnabled` | 无 | `bool`，查询系统通知访问的用户授权。 |
| `f2s_openNotificationListenerSettings` | 无 | 空。打开系统通知授权设置，回到应用后重新查询状态。 |
| `f2s_systemNotificationStatus` | 无 | `Map`。字段 `supported`、`userGranted`、`subscribed` 为布尔值，`enabledBundleCount` 为已启用来源数。 |
| `f2s_setSystemNotificationForwarding` | `isOpen: bool` | `bool`，成功时返回请求的开关值。开启前应已有系统配对、通知 ACL 及用户授权。再次查状态确认 `subscribed`。 |

### 5. 固件升级

| 请求名 | 参数 | 成功值和事件 |
| --- | --- | --- |
| `f2s_startOta` | `filePath: String`，指向 App 可以访问的本地固件文件 | SDK 文件传输完成返回空。进度通过 `s2f_OtaProgress` 的 `otaProgress`（`0–100`）上报。传输失败会结束调用并报错。 |

将 SDK 提供方确认适配当前戒指型号和硬件版本的固件保存到应用可读的本地路径。回调中的 `100` 表示文件传输进度到达末尾，升级结果以设备重启、重新连接和读取到的版本为准。在真机升级期间保持连接，等本次调用完成或失败后再发起下一次升级。固件、二维码、表盘等传输任务应顺序执行。

### 公开错误码

| 场景 | `PlatformException.code` |
| --- | --- |
| 参数及 BLE | `INVALID_ARGUMENT`、`BLE_ERROR`、`BLE_CONNECT_FAILED`、`DEVICE_NOT_CONNECTED`、`BLE_WRITE_FAILED` |
| 系统蓝牙配对 | `CREATE_BOND_FAILED`、`GET_BOND_STATE_FAILED`、`OPEN_BLUETOOTH_SETTINGS_FAILED` |
| 手机来电 | `CALL_OBSERVER_UNAVAILABLE` |
| App 主动消息 | `FORWARDING_DISABLED`、`FORWARDING_CANCELLED` |
| 系统通知转发 | `NOT_SUPPORTED`、`DEVICE_NOT_BONDED`、`NOTIFICATION_CONSENT_REQUIRED`、`NOTIFICATION_SUBSCRIPTION_CANCELLED`、`NOTIFICATION_TARGET_WRITE_FAILED`、`NOTIFICATION_CONTEXT_UNAVAILABLE`、`NOTIFICATION_PERMISSION_DENIED`、`NOTIFICATION_SERVICE_ERROR` |
| 固件升级 | `OTA_FILE_ERROR`、`OTA_ERROR` |

通用异常也可能以本次方法名作为错误码。记录 `message` 与 `details`，系统通知失败时 `details` 可能包含鸿蒙错误码。调用名未注册时 Flutter 抛出 `MissingPluginException`。

## 全部回调事件

原生 `LuckRingSdk.addEventListener` 的回调接收事件名 `method` 与 `BleEventPayload`。Flutter 使用同一个 `MethodChannel('com.coolwear.coolfit/ble')` 的 `setMethodCallHandler`，在 `call.method` 读取事件名，在 `call.arguments` 接收同样的字段。下表的 `int` 表示整数，ArkTS 使用 `number` 接收。`?` 表示该字段可能省略。区分字段大小写，例如 `O2`、`isOPen` 和 `onoff`。

以下是 SDK 自身发出的 **48 种固定事件**。设备型号、固件和会话状态决定哪些事件可以收到。对表中标注 `resultData` 的事件，外层只有该列表字段，内层每一项都是一条记录。批次为空时 SDK 不发出该事件。部分心率和血氧记录会同时走单项和批量两个回调。宿主任选其一进行持久化，或按设备、时间与测量类型去重。

如果宿主自行调用 `sendBleEvent(method, payload)`，自定义事件名和字段由宿主约定。Flutter 桥接同样会分发这类事件。

### 连接、配对与能力

| 事件 | 顶层字段 | 说明 |
| --- | --- | --- |
| `s2f_ScanBle` | `deviceId: string`、`deviceName: string`、`deviceMac: string`、`deviceRssi: int`、`deviceType: int`、`customerId?: string`、`connectionState: int` | 每次发现设备的上报，用来填充扫描列表。保留系统 `deviceId` 的原始值。 |
| `s2f_ScanEnd` | `state: true` | 本次扫描结束。 |
| `s2f_ConnectBle` | `deviceId: string`、`deviceName: string`、`deviceMac: string`、`deviceRssi: int`、`deviceType: int`、`customerId?: string`、`connectionState: int` | BLE 连接就绪，可发设备命令。 |
| `s2f_ConnectState` | `state: int` | `ConnectionState`，对应 `0` 空闲、`1` 扫描中、`2` 已扫描、`3` 连接中、`4` 已连接、`5` 断开中、`6` 已断开。 |
| `s2f_BondState` | `deviceId: string`、`deviceMac: string`、`state: int`、`cause?: int` | 系统配对状态，`0` 未配对、`1` 配对中、`2` 已配对。可选 `cause` 来自系统。 |
| `s2f_DeviceInfo` | `version: string` | 戒指回报的版本字符串。 |
| `s2f_BatteryInfo` | `battery: int`、`chargerStatus: boolean` | 电量百分比及是否充电。 |
| `s2f_FunctionControlItems` | `gestureItemFlag`、`hrvItemFlag`、`temperatureItemFlag`、`notifyItemFlag`、`touchScreenItemFlag`、`incomingCallItemFlag`、`leftRightHandItemFlag` 均为 `boolean` | 设备能力位。 |
| `s2f_DeviceSettingReport` | `dataType: int` 与该项设置的字段 | 按本文末尾设置类型表解析。 |

### 活动、睡眠与测量

| 事件 | 数据字段 | 说明 |
| --- | --- | --- |
| `s2f_StepInfo` | 顶层 `startTime`、`step`、`distance`、`calories`、`duration` 均为 `int` | 单条活动记录，`startTime` 为 Unix 秒，`duration` 为秒。 |
| `s2f_WorkoutData` | `resultData` | 运动记录列表，按下方三种字段组合处理。 |
| `s2f_AppSportState` | 顶层 `sportType`、`sportStatus`、`time`、`distance` 均为 `int` | App 运动状态回报，`time` 为运动秒数。 |
| `s2f_DeviceExerciseState` | 顶层 `sportType`、`sportStatus`、`startTime`、`totalTime` 均为 `int` | 设备运动状态回报。 |
| `s2f_SleepData` | `resultData[]`：`startTime: int`、`endTime: int`、`totalTime: int`、`deepTime: int`、`lightTime: int`、`remTime: int`、`wakeupTime: int`、`sleepDetail: string` | 起止时间为 Unix 秒，时长为分钟。`sleepDetail` 是 JSON 字符串，其数组项为阶段编号与分钟数，如 `[{"3":30},{"2":15}]`，`2` 深睡、`3` 浅睡、`5` REM。 |
| `s2f_HeartRateData` | `resultData[]`：`startTime: int`、`value: int`、`type: int` | 心率 bpm，`type` 为 `1` 实时、`2` 历史、`3` 运动。 |
| `s2f_HeartRateItem` | 顶层 `time: int`、`heart_nums: int` | 心率单项兼容事件，时间为 Unix 秒。 |
| `s2f_O2Data` | `resultData[]`：`startTime: int`、`value: int`、`type: int` | 血氧百分比，`type` 为 `1` 实时或 `2` 历史。 |
| `s2f_O2Item` | 顶层 `time: int`、`O2: int` | 血氧单项兼容事件，时间为 Unix 秒。 |
| `s2f_HrvStressData` | `resultData[]`：`startTime: int`、`value: int`、`type: int` | HRV 或压力的固件回报值，`type` 为 `1` 实时或 `2` 历史。 |
| `s2f_TemperatureData` | `resultData[]`：`startTime: int`、`value: number`、`type: int` | SDK 已将设备整数除以 `10`，当前版本 `type=2`。 |
| `s2f_BloodPressureData` | `resultData[]`：`startTime: int`、`systolic: int`、`diastolic: int`、`type: int` | 收缩压、舒张压，`type` 为 `1` 实时或 `2` 历史。 |
| `s2f_EcgData` | `resultData[]`：`startTime: int`、`heartRate: int`、`systolic: int`、`diastolic: int`、`oxygenSaturation: int` | ECG 相关摘要字段。 |
| `s2f_BodyRecoveryData` | `resultData[]`：`recordType: int`、`activeMinutes: int`、`hourlyActiveCount: int`、`lastActiveHour: int`、`trainingMinutes: int`、`recordTime: int` | 身体恢复数据，`recordType` 为 `1` 实时或 `2` 历史。 |
| `s2f_DetectionStatus` | 顶层 `controlType: int`、`controlState: int` | 测量控制类型及状态，值的含义由固件决定。 |
| `s2f_AutoMonitorState` | 顶层 `autoHrOpen: boolean`、`autoSpo2Open: boolean`、`timeInterval: int` | 自动监测开关及间隔分钟数。 |

`s2f_WorkoutData` 每条记录包含以下整数。`startTime` 和 `endTime` 为 Unix 秒。距离、热量、速度与运动记录里的温度字段按相应固件定义解释。

| 记录格式 | 字段 |
| --- | --- |
| 新版实时 `recordType=1` | `recordType`、`sportType`、`deviceFlags`、`bodyTemperature`、`heartRate`、`step`、`distance`、`calories`、`startTime`、`endTime` |
| 旧版汇总 `recordType=1` | `recordType`、`sportType`、`startTime`、`endTime`、`distance`、`averageHeartRate`、`maxHeartRate`、`step`、`calories`、`averageSpeed`、`maxSpeed` |
| 逐分钟历史 `recordType=2` | `recordType`、`sequence`、`deviceFlags`、`sportType`、`startTime`、`maxBodyTemperature`、`averageBodyTemperature`、`maxHeartRate`、`averageHeartRate`、`step`、`distance`、`calories` |

### 闹钟和提醒

| 事件 | 顶层字段 | 说明 |
| --- | --- | --- |
| `s2f_AlarmData` | `idx`、`type`、`onoff`、`repeat`、`hour`、`min`、`count`、`interval`、`dur` 为 `int`，`tag: string` | 闹钟记录回读。 |
| `s2f_AlarmReminderData` | `idx`、`type`、`onoff`、`repeat`、`hour`、`min`、`count`、`interval`、`dur` 为 `int`，`tag: string` | 闹钟提醒上报。 |
| `s2f_AlarmSettingData` | `gestureSwitch`、`action`、`callFlag`、`alarmFlag` 均为 `int` | 闹钟处理配置回读。 |
| `s2f_SedentaryReminder` | `switchFlag`、`repeat`、`startHour`、`startMin`、`endHour`、`endMin` 均为 `int` | 久坐配置回读。 |
| `s2f_DrinkReminder` | `switchFlag`、`startHour`、`startMin`、`endHour`、`endMin`、`interval` 均为 `int` | 饮水配置回读。 |
| `s2f_DrugReminder` | `switchFlag: int`、`startDate: int`、`numDays: int`、`clocks: List`（每项含 `hour: int`、`min: int`） | 用药配置回读。`startDate` 为固件日期值。 |

### 控制、配件和升级

| 事件 | 顶层字段 | 说明 |
| --- | --- | --- |
| `s2f_GestureControl` | `controlType: int` | 手势控制值。 |
| `s2f_TakePhoto` | `isOPen: int` | 设备拍照上报。宿主按自身相机权限和交互处理。 |
| `s2f_MotionData` | `throwSpeed: int`、`xDistance: int`、`yDistance: int` | 有符号体感值。 |
| `s2f_WearingHandState` | `hand: int` | 佩戴设置回读。 |
| `s2f_TouchControlState` | `controlType: int` | 触控设置回读。 |
| `s2f_ScreenBrightnessState` | `level: int` | 亮度档位回读。 |
| `s2f_BleNameState` | `name: string` | BLE 名称回读。 |
| `s2f_NightModeState` | `enabled: boolean`、`startHour: int`、`startMin: int`、`endHour: int`、`endMin: int` | 夜间模式回读。 |
| `s2f_CounterState` | `clearFlag: int`、`count: int` | 计数器回读。 |
| `s2f_FindPhone` | `enabled: boolean` | 设备请求开始或停止查找手机。 |
| `s2f_PhoneControl` | `command: int` | 设备请求通话控制。宿主遵循系统能力、权限和用户意愿处理。 |
| `s2f_MusicControl` | `command: int` | 设备请求媒体控制。宿主遵循系统能力和权限。 |
| `s2f_SmsReply` | `index: int` | 设备选定的快捷回复索引。 |
| `s2f_CallBluetoothAddress` | `address: string`、`name: string` | 设备回报的经典蓝牙地址和名称。 |
| `s2f_ContactInfo` | `position: int`、`name: string`、`number: string` | 戒指联系人位置、姓名和号码。 |
| `s2f_WatchFaceInfo` | `index`、`timePosition`、`timeAbove`、`timeBelow`、`textColorBgr565`、`background`、`downloadedId`、`totalBytes`、`transferredBytes` 均为 `int` | 表盘状态及累计传输字节数。 |
| `s2f_OtaProgress` | `otaProgress: int` | 固件传输进度 `0–100`。设备是否完成升级需重连核对固件版本。 |

### 设备设置回读的字段组合

下列 11 种设置都使用 `s2f_DeviceSettingReport`。每条都有 `dataType: int`，再按该值读取同一 Map 中的其他字段。保留扩展字段和未知类型的兼容处理。

| `dataType` | 设置 | 附加字段 |
| --- | --- | --- |
| `23` | `DATA_TYPE_HARDWARE_INFO` | `screenWidth: int`、`screenHeight: int`、`pixelFormat: int`、`watchFaceCapacityBytes: int`、`platformType: int`、`otaPacketSize?: int` |
| `103` | `DATA_TYPE_LANGUAGE_SETTING` | `languageCode: int` |
| `104` | `DATA_TYPE_TIME` | `timestamp: int`（Unix 秒）、`timeZoneOffsetSeconds: int`（有符号偏移秒）、`timeFormat: int`、`dateFormat: int` |
| `106` | `DATA_TYPE_ALARM` | `alarms: List`，每项为 `type: int`、`repeat: int`、`hour: int`、`minute: int`、`enabled: boolean` |
| `115` | `DATA_TYPE_FORGET_DISTURB` | `enabled: boolean` 和 `periods: List`，每项含 `startHour: int`、`startMinute: int`、`endHour: int`、`endMinute: int` |
| `121` | `DATA_TYPE_UNIT_SETTING` | `weightUnit: int`、`distanceUnit: int`、`temperatureUnit: int` |
| `122` | `DATA_TYPE_CALL_ALARM` | `enabled: boolean` |
| `123` | `DATA_TYPE_MESSAGE_ALARM` | `enabled: boolean` |
| `124` | `DATA_TYPE_MESSAGE_SWITCH` | `enabled: boolean`、`sourcesMask: int`（设备侧来源位掩码） |
| `125` | `DATA_TYPE_TARGET_ALARM` | `enabled: boolean` |
| `127` | `DATA_TYPE_HAND_RISE_SWITCH` | `enabled: boolean`、`startHour: int`、`startMinute: int`、`endHour: int`、`endMinute: int` |
