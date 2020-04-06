# Servo mod for parachute

[Youtube video](https://youtu.be/wShiJ0_iGWg)

here is the new update for esp32
[video](https://github.com/dailyknowmore/disco4g_parachute/blob/v1.3_parachute_esp32/image/VID_20200406_113737_0_COMPRESSED.mp4)
![esp32](https://github.com/dailyknowmore/disco4g_parachute/blob/v1.3_parachute_esp32/image/IMG_20200406_114310.jpg)


This softmod is base on the Disco4g softmod thank Marc for his work which make this possible!
Actually,I hope people to do more interesting things with the extra servo on Disco and Bebop2, not only the parachute.

**Warning : Don't use parachute in the very windy weather. And do the linear landing before you launch the parachute. Do the test on the soft ground, since you may probably have a head landing cause by the wrong string length, even the parachute launch correctly**

### Feature and how to use:
The Whole system is about 140g. **The servo would trigger automatically after Disco/CHUCK shut down**, or control by the SKC2(setting + L1), or control on web http://192.168.42.1  (you can also Access via Zerotier in 4g mode, but you have to use the Zerotier IP address).

![key to trigger](https://github.com/dailyknowmore/disco4g_parachute/blob/v1.2_parachute/image/QQ%E5%9B%BE%E7%89%8720190420225337.png)

![web interface on 192.168.42.1](https://github.com/dailyknowmore/disco4g_parachute/blob/v1.2_parachute/image/web_nodemcu.png)

### The hardware you need are:
*  a Nodemcu(and you need Arduino to flash the Nodemcu), 

*  a servo, 

*  a small Li-Po batter(200mah-400mah for 1-2 hour duration, this make the parachute an independent system from disco),

*  a parachute and the launcher

### How to connect the Nodemcu, servo and batter:
 Battery connect to pin Vin and GND. Servo connect to pin D4 V3.3 and GND. So easy!!
![Nodemcu pin](https://github.com/dailyknowmore/disco4g_parachute/blob/v1.2_parachute/image/nodemcu_pin.png)

### How to install the software:
 1. Flash the Nodemcu with Arduino, don't forget to change the STASSID to your Disco's ssid in the file 
    wifi_web_udp_servo.ino!
 2. Turn on Disco and Nodemcu, check if nodemcu connect to the Disco's hotspot. mark the Nodemcu's IP address(use an 
    android phone to connect to Disco's hotspot, scan the IP address with APP like "network utilities". Alternative you 
    can do this on PC with similar software)
 3. Fill the Nodemcu's IP to files /disco/uavpal/conf/nodemcu_ip and /skycontroller2/uavpal/conf/nodemcu_ip
 4. Install the mod like the common Disco4g mod

At last, forgive my poor English :D


