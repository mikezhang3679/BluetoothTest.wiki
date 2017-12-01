## Description：
  After your band connects to our App  , it will automatically send the Battery status(91) and Version Information (92).

### Notice : Do not send any instructions to the band when the band is sending the Version Information to the app, The Instructions may not be valid. 

## Battery status(ID=91)
### parse data：

```
if (datas.get(0) == 0xAB && datas.get(4) == 0x91) {
    int batteryPercent = datas.get(7);
}
```

## Version Information(ID=92) 
### parse data：
```
if (datas.get(0) == 0xAB && datas.get(4) == 0x92) { 
    float firmwareVersion = datas.get(6) + (float) datas.get(7) / 100;
    int bandType = datas.get(8);
}
```

## Synchronised time(ID=93)

Once the app is connected to your band, you need to synchronize the correct timing from your phone to the band. (please send this command after the bracelet finish sending battery status and version information to your app, the command may not be valid if two commands are given at the same time. )

```
Calendar calendar = Calendar.getInstance();
calendar.setTimeInMillis(System.currentTimeMillis());
int year = calendar.get(Calendar.YEAR);
int month = calendar.get(Calendar.MONTH) + 1;
int day = calendar.get(Calendar.DAY_OF_MONTH);
int hour = calendar.get(Calendar.HOUR_OF_DAY);
int minute = calendar.get(Calendar.MINUTE);
int second = calendar.get(Calendar.SECOND);
byte[] data = new byte[14];
data[0] = (byte) 0xAB;
data[1] = (byte) 0;
data[2] = (byte) 11;
data[3] = (byte) 0xff;
data[4] = (byte) 0x93;
data[5] = (byte) 0x80;
//        data[6] = (byte)0;
data[7] = (byte) ((year & 0xff00) >> 8);
data[8] = (byte) (year & 0xff);
data[9] = (byte) (month & 0xff);
data[10] = (byte) (day & 0xff);
data[11] = (byte) (hour & 0xff);
data[12] = (byte) (minute & 0xff);
data[13] = (byte) (second & 0xff);						
```
These are the data that you need to send to the bracelet when you sync it, and if it is successful you will find that the time on your bracelet is consistent with the time on your phone.


## Synchronised time(ID=51)

Now the time has been synchronized. It's time to get the data from the bracelet.

### Data type 

**1.Current pedometer, calories, sleep data**

 Current pedometer, calories, sleep data

**2.Bracelet single heart rate measurement, blood oxygen, blood pressure data**

Click the bracelet button to enter into the heart rate measurement interface, now the bracelet will begin to measure the heart rate. The bracelet vibrates when the measurement is complete and the data is stored in the bracelet

**3.The hourly  measurement data (pedometers, calories, heart rate, blood oxygen, blood pressure, sleep time)**

If you want the bracelet to record data on each integral point (Pedometer, calorie, heart rate, blood oxygen, blood pressure, sleep), For example, recond the data at exactly 3pm, 4pm and 5pm, and automatically record for every hour. You need to turn on the hourly measurement of the wristband first

### Turn on the hourly measurement as follows ：

    Send the following data to the bracelet

```

 byte[] bytes = new byte[7];
 bytes[0] = (byte) 0xAB;
 bytes[1] = (byte) 0;
 bytes[2] = (byte) 4;
 bytes[3] = (byte) 0xFF;
 bytes[4] = (byte) 0x78;
 bytes[5] = (byte) 0x80;
 bytes[6] = (byte) control;  // control=0 Turn off hourly measurement | control=1 Turn on hourly measurement

```

If the bracelet has turned on the hourly measurement. When the user wear the bracelet, the bracelet will automatically measure and record the set of data at each intergral time (example: 12:00pm, 1pm)

### Send command：

Synchronous data: While synchronizing data, you need to send a time to the wristband. This means you tell the wristband you need to data after this time. This is the most important thing to do while synchronize your data. If you do not send the time to the bracelet, every time you give synchronous command to the bracelet, it will send you all the data within the bracelet. 

The commands that you need to send for Synchronizing data:

```
 Calendar calendar = Calendar.getInstance();
//This is the time you tell the bracelet you need the data after this time, 
//and you don't need any data before this time, because maybe you have already
//stored in your database the data before this time 												
 calendar.setTimeInMillis(timeInMillis);
 int year = calendar.get(Calendar.YEAR);
 int month = calendar.get(Calendar.MONTH) + 1;
 int day = calendar.get(Calendar.DAY_OF_MONTH);
 int hour = calendar.get(Calendar.HOUR_OF_DAY);
 int minute = calendar.get(Calendar.MINUTE);
 int second = calendar.get(Calendar.SECOND);
 byte[] data = new byte[12];
 data[0] = (byte) 0xAB;
 data[1] = (byte) 0;
 data[2] = (byte) 9;
 data[3] = (byte) 0xff;
 data[4] = (byte) 0x51;  //ID
 data[5] = (byte) 0x80;
 //        data[6] = (byte)0;
 data[7] = (byte) ((year - 2000));
 data[8] = (byte) month;
 data[9] = (byte) day;
 data[10] = (byte) hour;
 data[11] = (byte) minute;

```
Once you give this command, the bracelet will send you back the data. The next thing to do is analysis the data returned by the bracelet.

### Parse data::

Directly on the code

```
final byte[] txValue = intent.getByteArrayExtra(BluetoothLeService.EXTRA_DATA);
Log.i(TAG, "Received command" + DataHandlerUtils.bytesToHexStr(txValue));
List<Integer> datas = DataHandlerUtils.bytesToArrayList(txValue);
Log.i(TAG, datas.toString());
//1.Current pedometer, calories, sleep data
if (datas.get(0) == 0xAB && datas.get(4) == 0x51 && datas.get(5) == 0x08) {
    Log.d(TAG,"steps calories and sleep data current");
    //Current pedometer
    int steps = (datas.get(6) << 16) + (datas.get(7) << 8) + datas.get(8);
    float distance = (steps * 0.7f)/1000;//If the user does not tell you his stride, by default he walked 0.7m every step
    //Current  calories
    int calories =(datas.get(9) << 16) + (datas.get(10) << 8) + datas.get(11);
    //Current  sleep data
    long shallowSleep = (datas.get(12) * 60 + datas.get(13)) * 60 * 1000L;
    long deepSleep = (datas.get(14) * 60 + datas.get(15)) * 60 * 1000L;
    long sleepTime = shallowSleep+deepSleep;
    int wake_times = datas.get(16)
}
//2.Bracelet single heart rate measurement, blood oxygen, blood pressure data
if ((datas.get(0) == 0xAB && datas.get(4) == 0x51)){
    int year = datas.get(6) + 2000;
    int month = datas.get(7);
    int day = datas.get(8);
    int hour = datas.get(9);
    int min = datas.get(10);
    String time= year+"-"+month+"-"+day+" "+hour+":"+min;
    Log.i(TAG,"hourly_time  "+time);
    SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd HH:mm");
    long timeInMillis=0;
    try {
        Date date = sdf.parse(time);
        timeInMillis=date.getTime();
    } catch (ParseException e) {
        e.printStackTrace();
    }
    if (datas.get(5) == 0x11){
        Log.d(TAG,"the Heart rate data from band measure");
        //Heart rate
        int hrValue = datas.get(11);
    }else if (datas.get(5) == 0x12){
        Log.d(TAG,"the Blood oxygen data from band measure");
        //Blood oxygen
        int bloodOxygen = datas.get(11);
    }else if (datas.get(5) == 0x14){
        Log.d(TAG,"the Blood pressure data from band measure");
        //Blood pressure
        int bloodPressureHigh= datas.get(11);
        int bloodPressureLow = datas.get(12);
    }
}
//3.The hourly  measurement data (pedometers, calories, heart rate, blood oxygen, blood pressure, sleep time)
if (datas.get(0) == 0xAB && datas.get(4) == 0x51 && datas.get(5) == 0x20){//Hourly
    Log.d(TAG,"the steps, calories, heart rate, blood oxygen,blood pressure data from hourly measure");
    int year = datas.get(6) + 2000;
    int month = datas.get(7);
    int day = datas.get(8);
    //Note: When you receive the whole point data, we need to add one hour
    int hour = datas.get(9)+1;
    String time= year+"-"+month+"-"+day+" "+hour;
    Log.i(TAG,"hourly_time  "+time);
    SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd HH");
    long timeInMillis=0;
    try {
        Date date = sdf.parse(time);
        timeInMillis=date.getTime();
    } catch (ParseException e) {
        e.printStackTrace();
    }
    SPUtils.putLong(mContext, SPUtils.HOURLY_MEASURETIME, timeInMillis);
    //pedometers
    int steps = (datas.get(10) << 16) + (datas.get(11) << 8) + datas.get(12);
    //calories
    int calories = (datas.get(13) << 16) + (datas.get(14) << 8) + datas.get(15);
    float distance = (steps * 0.7f)/1000;//If the user does not tell you his stride, by default he walked 0.7m every step
    BigDecimal bd = new BigDecimal((double) distance);
    BigDecimal bigDecimal = bd.setScale(2, RoundingMode.HALF_UP);
    float distance2 = bigDecimal.floatValue();
    //heart rate
    int heartRate = datas.get(16);
    //blood oxygen
    int bloodOxygen = datas.get(17);
    //blood pressure
    int bloodPressure_high = datas.get(18);
    int bloodPressure_low = datas.get(19);
}
if (datas.get(0) == 0){
    Log.d(TAG,"second packet data from hourly measure");
    long timeInMillis=SPUtils.getLong(mContext,SPUtils.HOURLY_MEASURETIME,0);
    Log.i(TAG,"second packet---"+MyUtils.formatTime(timeInMillis,"yyyy-MM-dd HH:mm:ss"));
    //sleep time
    long  shwllow_time = datas.get(1) * 60 * 60 * 1000L + datas.get(2) * 60 * 1000L;
    long deep_time = datas.get(3) * 60 * 60 * 1000L + datas.get(4) * 60 * 1000L;
    long total_time = shwllow_time + deep_time;
    int wake_times = datas.get(5);
}


```


## 单次测量、实时测量(ID=0x31)

 
### 单次测量：

APP向手环发送一条开始测量的指令，手环开始测量（心率或血氧或血压）,45秒之后APP再发送关闭测量的指令，手环就会把测量结果返回给APP。（记得要发送关闭的指令，手环才会返回结果）

### 实时测量：

APP向手环发送一条开始测量的指令，手环开始测量（心率或血氧或血压），5s之后返回数据。之后每隔5秒返回一个数据，直到发送指令关闭测量。

### 发送指令:

```
 byte[] bytes = new byte[7];
 bytes[0] = (byte) 0xAB;
 bytes[1] = (byte) 0;
 bytes[2] = (byte) 4;
 bytes[3] = (byte) 0xFF;
 bytes[4] = (byte) 0x31;//ID
 bytes[5] = (byte) status;//心率：0X09(单次) 0X0A(实时)|  血氧：0X11(单次) 0X12(实时)|  血压：0X21(单次) 0X22(实时)
 bytes[6] = (byte) control;//0 关 1 开
```


### 解析数据：

```
if (datas.get(0) == 0xAB && datas.get(4) == 0x31) {
     switch (datas.get(5)) {
         case 0x09:
             //心率（单次）
             int heartRate = datas.get(6);
             break;
         case 0x11:
             //血氧（单次）
             int bloodOxygen = datas.get(6);
             break;
         case 0x21:
             //血压（单次）
             int bloodPressureHigh = datas.get(6);
             int bloodPressureLow = datas.get(7);
             break;
         case 0X0A:
             //心率（实时）
             int heartRate = datas.get(6);
             break;
         case 0x12:
             //血氧（实时）
             int bloodOxygen = datas.get(6);
             break;
         case 0x22:
             //血压（实时）
             int bloodPressureHigh = datas.get(6);
             int bloodPressureLow = datas.get(7);
             break;
     }
 }

```

## 一键测量(ID=0x32)

### 一键测量：

如果想在你的APP里面集成一键测量的功能，你发一键测量的指令给手环，手环收到指令之后就会开始测量心率、血压、血氧数据。并且在测量完成之后返回测量结果。（请在开启一分钟之后发送关闭测量的指令）

### 发送指令:
```
byte[] bytes = new byte[7];
bytes[0] = (byte) 0xAB;
bytes[1] = (byte) 0;
bytes[2] = (byte) 4;
bytes[3] = (byte) 0xFF;
bytes[4] = (byte) 0x32;
bytes[5] = (byte) 0x80;
bytes[6] = (byte)control; //0关闭测量 1开启测量
```
### 解析数据:
```
if (datas.get(0) == 0xAB && datas.get(4) == 0x32) {
    int heartRate = datas.get(6);
    int bloodOxygen = datas.get(7);
    int bloodPressureHigh = datas.get(8);
    int bloodPressureLow = datas.get(9);
}

```

## 入睡时间记录(ID=0x52)


### 入睡时间记录:

通过手环发过来的数据，计算出每一个时间段的睡眠状态是处于深睡、浅睡、或者醒来。要获取每一段的睡眠数据，需要向手环发送同步睡眠数据的指令，和同步其他数据一样，同样要一个时间点给手环。手环会把这个时间点之后的数据发送过来。

### 发送指令:
```
Calendar calendar = Calendar.getInstance();
//发送一个时间过去
calendar.setTimeInMillis(timeInMillis);
int year = calendar.get(Calendar.YEAR);
int month = calendar.get(Calendar.MONTH) + 1;
int day = calendar.get(Calendar.DAY_OF_MONTH);
int hour = calendar.get(Calendar.HOUR_OF_DAY);
int minute = calendar.get(Calendar.MINUTE);
byte[] data = new byte[12];
data[0] = (byte) 0xAB;
data[1] = (byte) 0;
data[2] = (byte) 9;
data[3] = (byte) 0xff;
data[4] = (byte) 0x52;
data[5] = (byte) 0x80;
//        data[6] = (byte)0;
data[7] = (byte) ((year - 2000));
data[8] = (byte) month;
data[9] = (byte) day;
data[10] = (byte) hour;
data[11] = (byte) minute;
```
### 解析数据:

```
if (datas.get(0) == 0xAB && datas.get(4) == 0X52) {
    int year = datas.get(6) + 2000;
    int month = datas.get(7);
    int day = datas.get(8);
    int hour = datas.get(9);
    int minute = datas.get(10);
    int sleepId = datas.get(11);//sleepId = 1 --> 一段睡眠    sleepId = 2 --> 深睡
    int time = datas.get(12) * 16 * 16 + datas.get(13);
}
```

### 说明：

```
你可以根据手环发过来的year,month,day,hour,minute，来确定这一条睡眠记录的开始时间，然后你可以根据time来确定这条睡眠记录的结束时间。

sleepId 告诉你了记录的类型。
sleepId = 1 --> 一段睡眠    sleepId = 2 --> 深睡。

所以你可以得到类似这样的一条睡眠记录
sleepId=1 startTime=22:00 endTime=23:30 time=90 。

当数据同步完成时，你会得到很多条这样的睡眠记录。
sleepId = 2 的睡眠记录是深睡，你现在还需要知道有哪些时间段是浅睡和哪些时间段是醒来。

我们这样定义醒来的时间段，按照时间先后顺序如果两条相邻的sleepId=1的睡眠记录没有连接起来，那么没有连接的起来的那段时间就是醒来。
例如：
//这两条记录第一条记录的endTime 和 第二条记录的startTime 都是23:30 所以它们是连接起来的
sleepId=1 startTime=22:00 endTime=23:30 time=90 ;
sleepId=1 startTime=23:30 endTime=23:50 time=20 ;

//这两条记录没有连接起来，第一条记录的endTime23:30 而第二条记录的startTime 都是23:35 
sleepId=1 startTime=22:00 endTime=23:30 time=90 ;
sleepId=1 startTime=23:35 endTime=23:50 time=15 ;

//所以产生了醒来时间 
sleepId=0 startTime=23:30 endTime=23:35 time=5 ;（假如我们定义醒来的sleepId=0）

现在你可以计算出醒来的时间段了，也已经知道深睡的时间段了。那么总的睡眠时间段减去醒来时间段和深睡时间段就是浅睡的时间段。
```









 









 