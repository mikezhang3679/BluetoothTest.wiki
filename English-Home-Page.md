## Find bracelet(ID=0X71)
Send this command to the bracelet, the bracelet will vibrate

### Send command:

```
 byte[] bytes = new byte[6];
 bytes[0] = (byte) 0xAB;
 bytes[1] = (byte) 0;
 bytes[2] = (byte) 3;
 bytes[3] = (byte) 0xFF;
 bytes[4] = (byte) 0x71;
 bytes[5] = (byte) 0x80;
```

## Battery status(ID=0X91)

### Description：
  After your band connects to our App  , it will automatically send the Battery status(91) and Version Information (92).

### Notice : Do not send any command to the band when the band is sending the Version Information to the app, The Instructions may not be valid. 

### parse data：

```
if (datas.get(0) == 0xAB && datas.get(4) == 0x91) {
    int batteryPercent = datas.get(7);
}
```

## Version Information(ID=0X92) 
### parse data：
```
if (datas.get(0) == 0xAB && datas.get(4) == 0x92) { 
    float firmwareVersion = datas.get(6) + (float) datas.get(7) / 100;
    int bandType = datas.get(8);
}
```

## Synchronised time(ID=0X93)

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


## Synchronised time(ID=0X51)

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
Once you give this command, the bracelet will send you back the data. The next thing to do is parse the data returned by the bracelet.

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


## Single measurement,Real-time measurement(ID=0X31)

 
### Single measurement：

After APP sends a measurement command to the bracelet. The bracelet begins to measure (heart rate or blood oxygen or blood pressure). After 45 seconds, APP sends the command of closing the measurement , bracelet will return measurement result to APP. (remember to send the closed instructions, the bracelet will return to the result)）

### Real-time measurement：

After APP sends a command to bracelet to start measuring, and bracelet begins to measure (heart rate or blood oxygen or blood pressure), and then returns to the data after 5 seconds. Then the data will be returned every 5 seconds until the sending command closes the measurement.

### Send commands:

```
 byte[] bytes = new byte[7];
 bytes[0] = (byte) 0xAB;
 bytes[1] = (byte) 0;
 bytes[2] = (byte) 4;
 bytes[3] = (byte) 0xFF;
 //ID
 bytes[4] = (byte) 0x31;
 //Heart Rate：0X09(Single) 0X0A(Real-time)|  Blood Oxygen：0X11(Single) 0X12(Real-time)|  Blood Pressure：0X21(Single) 
 //0X22(Real-time)
 bytes[5] = (byte) status;
 //0 close   1 Open
 bytes[6] = (byte) control;
```


### parse data：

```
if (datas.get(0) == 0xAB && datas.get(4) == 0x31) {
     switch (datas.get(5)) {
         case 0x09:
             //Heart Rate（Single）
             int heartRate = datas.get(6);
             break;
         case 0x11:
             //Blood Oxygen（Single）
             int bloodOxygen = datas.get(6);
             break;
         case 0x21:
             //Blood Pressure（Single）
             int bloodPressureHigh = datas.get(6);
             int bloodPressureLow = datas.get(7);
             break;
         case 0X0A:
             //Heart Rate（Real-time）
             int heartRate = datas.get(6);
             break;
         case 0x12:
             //Blood Oxygen（Real-time）
             int bloodOxygen = datas.get(6);
             break;
         case 0x22:
             //Blood Pressure（Real-time）
             int bloodPressureHigh = datas.get(6);
             int bloodPressureLow = datas.get(7);
             break;
     }
 }

```

## One-key measurement(HR-BP-BO measurement at a time)(ID=0X32)

### One-key measurement：

If you want to integrate the function of One-key measurement in APP, please send commad of One-key measurement to bracelet, when the bracelet receives command, the heart rate, blood pressure and blood oxygen data will be measured. And the measurement results will be returned after measurement is completed. (please send close command after a minute of starting open command)
### Send commands:
```
byte[] bytes = new byte[7];
bytes[0] = (byte) 0xAB;
bytes[1] = (byte) 0;
bytes[2] = (byte) 4;
bytes[3] = (byte) 0xFF;
bytes[4] = (byte) 0x32;
bytes[5] = (byte) 0x80;
////0 --> close  1--> open
bytes[6] = (byte)control; 
```
### parse data:
```
if (datas.get(0) == 0xAB && datas.get(4) == 0x32) {
    int heartRate = datas.get(6);
    int bloodOxygen = datas.get(7);
    int bloodPressureHigh = datas.get(8);
    int bloodPressureLow = datas.get(9);
}

```

## Recording sleep time(ID=0X52)


### Recording sleep time:

Globelink-trans by hand over the data, calculate each time the sleep state is in a deep sleep, light sleep, or wake up. To get the sleep data of each section, we need to send instructions for the synchronized sleeping data to the bracelet, as well as to synchronize other data, and also to give the bracelet at a time. The ring will send the data after the time point.
### Send commands:
```
Calendar calendar = Calendar.getInstance();
//Send a time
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
### parse data:

```
if (datas.get(0) == 0xAB && datas.get(4) == 0X52) {
    int year = datas.get(6) + 2000;
    int month = datas.get(7);
    int day = datas.get(8);
    int hour = datas.get(9);
    int minute = datas.get(10);
    int sleepId = datas.get(11);//sleepId = 1 -->a period sleep    sleepId = 2 --> deep sleep
    int time = datas.get(12) * 16 * 16 + datas.get(13);
}
```

### Instructions：

```
According to the year, month, day, hour, minute the brecelet sending, you can determine the start time of a sleep record. Then you can determine the end time of the sleep records according the time.

sleepId tells you the recording type of sleep.
sleepId = 1 --> a period sleep    sleepId = 2 --> deep sleep

So you can get a such kind of sleep record.
sleepId=1 startTime=22:00 endTime=23:30 time=90 。

When the data is synchronized, you will get a lot of such sleep records.
sleepId = 2 sleep recording is deep sleep.You still need to know what time is a light sleep and which period of time you wake up.

We define the time of waking up in chronological order. If two adjacent sleepId=1's sleep records are not connected, then the time when there is no connection is waking up.
For example:
//These two records of the first record of the endTime and the second records of the startTime are all 23:30,so they are connected.
sleepId=1 startTime=22:00 endTime=23:30 time=90 ;
sleepId=1 startTime=23:30 endTime=23:50 time=20 ;

//The two records are not connected, the first record endTime is 23:30 and the second records startTime is 23:35.
sleepId=1 startTime=22:00 endTime=23:30 time=90 ;
sleepId=1 startTime=23:35 endTime=23:50 time=15 ;

//So it generates wake up time 
sleepId=0 startTime=23:30 endTime=23:35 time=5 ;（If we define the wake up sleepId=0）

Now you can calculate the time of waking up and know the time of deep sleep. Then the total sleep time subtracted from the waking up time and the deep sleep time is the time of light sleep.
```









 









 