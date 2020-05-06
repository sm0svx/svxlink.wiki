## Explanation
SvxReflector is a part of SvxLink. That's why we need to install SvxLink and later configure SvxReflector (client and server version).   

We will compile and install SvxLink from the source.<br>

## Install SvxLink
Install a couple of packages that SvxLink depend on. In a terminal, type the following commands.

### For Raspbian Jessie

`sudo apt-get update &&
sudo apt-get install g++ libsigc++-2.0-dev libgsm1-dev libpopt-dev tcl-dev libgcrypt11-dev libspeex-dev libasound2-dev make alsa-utils git cmake libqt4-dev libopus-dev opus-tools libcurl-dev libjsoncpp-dev`

### For Raspbian Buster Lite

`sudo apt-get update &&
sudo apt-get install g++ libsigc++-2.0-dev libgsm1-dev libpopt-dev tcl-dev libgcrypt20-dev libspeex-dev libasound2-dev make alsa-utils git cmake libqt4-dev libopus-dev opus-tools libcurl4-gnutls-dev libjsoncpp-dev`


Then add **svxlink** user.

`sudo useradd -c "Echolink user" -G audio -d /home/svxlink -m -s /sbin/nologin svxlink`

Then, put this code to the terminal

`git clone https://github.com/sm0svx/svxlink.git`<br>
`cd svxlink` <br>
`mkdir src/build`<br>
`cd src/build`<br>
`cmake -DUSE_QT=OFF -DCMAKE_INSTALL_PREFIX=/usr -DSYSCONF_INSTALL_DIR=/etc -DLOCAL_STATE_DIR=/var -DCMAKE_BUILD_TYPE=Release ..`<br>
`make`<br>
`sudo make install`<br>

At this stage we successfully installed SvxLink. 

## SvxReflector client
Now we need to connect SvxLink (running as SvxReflector client) to SvxLink (running as SvxReflector server).  

### Example of svxlink.conf.

#####Configuration file for the SvxLink server######

[GLOBAL]<br>
#MODULE_PATH=/usr/lib/arm-linux-gnueabihf/svxlink<br>
LOGICS=SimplexLogic,ReflectorLogic<br>
CFG_DIR=svxlink.d<br>
TIMESTAMP_FORMAT="%c"<br>
CARD_SAMPLE_RATE=48000<br>
#CARD_CHANNELS=1<br>
#LOCATION_INFO=LocationInfo<br>
#LINKS=LinkToR4<br>
LINKS=ReflectorLink<br>

[SimplexLogic]<br>
TYPE=Simplex<br>
RX=Rx1<br>
TX=Tx1<br>
MODULES=<br>
CALLSIGN=MYCALL<br>
SHORT_IDENT_INTERVAL=0<br>
LONG_IDENT_INTERVAL=0<br>
#IDENT_ONLY_AFTER_TX=4<br>
#EXEC_CMD_ON_SQL_CLOSE=500<br>
EVENT_HANDLER=/usr/share/svxlink/events.tcl<br>
DEFAULT_LANG=en_US<br>
RGR_SOUND_DELAY=0<br>
#RGR_SOUND_ALWAYS=0<br>
REPORT_CTCSS=136.5<br>
#TX_CTCSS=ALWAYS<br>
MACROS=Macros<br>
FX_GAIN_NORMAL=0<br>
FX_GAIN_LOW=-12<br>
#ACTIVATE_MODULE_ON_LONG_CMD=4:EchoLink<br>
#QSO_RECORDER=8:QsoRecorder<br>
#ONLINE_CMD=998877<br>
#MUTE_RX_ON_TX=1<br>
#MUTE_TX_ON_RX=1<br>
#STATE_PTY=/var/run/svxlink/state<br>
#DTMF_CTRL_PTY=/dev/shm/simplex_dtmf_ctrl<br>

[RepeaterLogic]<br>
TYPE=Repeater<br>
RX=Rx1<br>
TX=Tx1<br>
MODULES=ModuleHelp,ModuleParrot,ModuleEchoLink,ModuleTclVoiceMail<br>
CALLSIGN=MYCALL<br>
SHORT_IDENT_INTERVAL=10<br>
LONG_IDENT_INTERVAL=60<br>
#IDENT_ONLY_AFTER_TX=4<br>
#EXEC_CMD_ON_SQL_CLOSE=500<br>
EVENT_HANDLER=/usr/share/svxlink/events.tcl<br>
DEFAULT_LANG=en_US<br>
RGR_SOUND_DELAY=0<br>
REPORT_CTCSS=136.5<br>
#TX_CTCSS=SQL_OPEN<br>
MACROS=Macros<br>
#SEL5_MACRO_RANGE=03400,03499<br>
FX_GAIN_NORMAL=0<br>
FX_GAIN_LOW=-12<br>
#QSO_RECORDER=8:QsoRecorder<br>
#NO_REPEAT=1<br>
IDLE_TIMEOUT=30<br>
OPEN_ON_1750=1000<br>
#OPEN_ON_CTCSS=136:2000<br>
#OPEN_ON_DTMF=*<br>
#OPEN_ON_SQL=5000<br>
#OPEN_ON_SEL5=01234<br>
#OPEN_SQL_FLANK=OPEN<br>
#OPEN_ON_SQL_AFTER_RPT_CLOSE=10<br>
IDLE_SOUND_INTERVAL=3000<br>
#SQL_FLAP_SUP_MIN_TIME=1000<br>
#SQL_FLAP_SUP_MAX_COUNT=10<br>
#ACTIVATE_MODULE_ON_LONG_CMD=4:EchoLink<br>
#IDENT_NAG_TIMEOUT=15<br>
#IDENT_NAG_MIN_TIME=2000<br>
#ONLINE_CMD=998877<br>
#STATE_PTY=/var/run/svxlink/state<br>
#DTMF_CTRL_PTY=/dev/shm/repeater_dtmf_ctrl<br>

[ReflectorLogic]<br>
TYPE=Reflector<br>
HOST=IP_ADDRESS<br>
PORT=5300<br>
CALLSIGN="username"<br>
AUTH_KEY="password"<br>
#JITTER_BUFFER_DELAY=0<br>

[ReflectorLink]<br>
NAME=UR3QJW-L<br>
CONNECT_LOGICS=SimplexLogic:55:US3QZ-R,ReflectorLogic:56<br>
DEFAULT_ACTIVE=1<br>

[LinkToR4]<br>
CONNECT_LOGICS=RepeaterLogic:94:SK3AB,SimplexLogic:92:SK3CD<br>
#DEFAULT_ACTIVE=1<br>
TIMEOUT=300<br>
#AUTOACTIVATE_ON_SQL=RepeaterLogic<br>

[Macros]<br>
1=EchoLink:9999#<br>
9=Parrot:0123456789#<br>
03400=EchoLink:9999#<br>

[QsoRecorder]<br>
REC_DIR=/var/spool/svxlink/qso_recorder<br>
#MIN_TIME=1000<br>
MAX_TIME=3600<br>
SOFT_TIME=300<br>
MAX_DIRSIZE=1024<br>
#DEFAULT_ACTIVE=1<br>
#TIMEOUT=300<br>
#QSO_TIMEOUT=300<br>
#ENCODER_CMD=/usr/bin/oggenc -Q \"%f\" && rm \"%f\"<br>

[Voter]<br>
TYPE=Voter<br>
RECEIVERS=Rx1,Rx2,Rx3<br>
VOTING_DELAY=200<br>
BUFFER_LENGTH=0<br>
#REVOTE_INTERVAL=1000<br>
#HYSTERESIS=50<br>
#SQL_CLOSE_REVOTE_DELAY=500<br>
#RX_SWITCH_DELAY=500<br>
#COMMAND_PTY=/dev/shm/voter_ctrl<br>

[MultiTx]<br>
TYPE=Multi<br>
TRANSMITTERS=Tx1,Tx2,Tx3<br>

[NetRx]<br>
TYPE=Net<br>
HOST=remote.rx.host<br>
TCP_PORT=5210<br>
#LOG_DISCONNECTS_ONCE=0<br>
AUTH_KEY="Change this key now!"<br>
CODEC=S16<br>
#SPEEX_ENC_FRAMES_PER_PACKET=4<br>
#SPEEX_ENC_QUALITY=4<br>
#SPEEX_ENC_BITRATE=15000<br>
#SPEEX_ENC_COMPLEXITY=2<br>
#SPEEX_ENC_VBR=0<br>
#SPEEX_ENC_VBR_QUALITY=4<br>
#SPEEX_ENC_ABR=15000<br>
#SPEEX_DEC_ENHANCER=1<br>
#OPUS_ENC_FRAME_SIZE=20<br>
#OPUS_ENC_COMPLEXITY=10<br>
#OPUS_ENC_BITRATE=20000<br>
#OPUS_ENC_VBR=1<br>

[NetTx]<br>
TYPE=Net<br>
HOST=remote.tx.host<br>
TCP_PORT=5210<br>
#LOG_DISCONNECTS_ONCE=0<br>
AUTH_KEY="Change this key now!"<br>
CODEC=S16<br>
#SPEEX_ENC_FRAMES_PER_PACKET=4<br>
#SPEEX_ENC_QUALITY=4<br>
#SPEEX_ENC_BITRATE=15000<br>
#SPEEX_ENC_COMPLEXITY=2<br>
#SPEEX_ENC_VBR=0<br>
#SPEEX_ENC_VBR_QUALITY=4<br>
#SPEEX_ENC_ABR=15000<br>
#SPEEX_DEC_ENHANCER=1<br>
#OPUS_ENC_FRAME_SIZE=20<br>
#OPUS_ENC_COMPLEXITY=10<br>
#OPUS_ENC_BITRATE=20000<br>
#OPUS_ENC_VBR=1<br>

[Rx1]<br>
TYPE=Local<br>
#RX_ID=?<br>
AUDIO_DEV=alsa:plughw:0<br>
AUDIO_CHANNEL=0<br>
SQL_DET=VOX<br>
SQL_START_DELAY=0<br>
SQL_DELAY=0<br>
SQL_HANGTIME=2000<br>
#SQL_EXTENDED_HANGTIME=1000<br>
#SQL_EXTENDED_HANGTIME_THRESH=15<br>
#SQL_TIMEOUT=600<br>
VOX_FILTER_DEPTH=20<br>
VOX_THRESH=1000<br>
#CTCSS_MODE=2<br>
CTCSS_FQ=136.5<br>
#CTCSS_SNR_OFFSET=0<br>
#CTCSS_OPEN_THRESH=15<br>
#CTCSS_CLOSE_THRESH=9<br>
#CTCSS_BPF_LOW=60<br>
#CTCSS_BPF_HIGH=270<br>
SERIAL_PORT=/dev/ttyS0<br>
SERIAL_PIN=CTS<br>
#SERIAL_SET_PINS=DTR!RTS<br>
#EVDEV_DEVNAME=/dev/input/by-id/usb-SYNIC_SYNIC_Wireless_Audio-event-if03<br>
#EVDEV_OPEN=1,163,1<br>
#EVDEV_CLOSE=1,163,0<br>
#GPIO_PATH=/sys/class/gpio<br>
#GPIO_SQL_PIN=gpio30<br>
#PTY_PATH=/tmp/rx1_sql<br>
#HID_DEVICE=/dev/hidraw3<br>
#HID_SQL_PIN=VOL_UP<br>
#SIGLEV_DET=TONE<br>
SIGLEV_SLOPE=1<br>
SIGLEV_OFFSET=0<br>
#SIGLEV_BOGUS_THRESH=120<br>
#TONE_SIGLEV_MAP=100,84,60,50,37,32,28,23,19,8<br>
SIGLEV_OPEN_THRESH=30<br>
SIGLEV_CLOSE_THRESH=10<br>
DEEMPHASIS=0<br>
#SQL_TAIL_ELIM=300<br>
#PREAMP=6<br>
PEAK_METER=1<br>
DTMF_DEC_TYPE=INTERNAL<br>
DTMF_MUTING=1<br>
DTMF_HANGTIME=40<br>
DTMF_SERIAL=/dev/ttyS0<br>
#DTMF_PTY=/tmp/rx1_dtmf<br>
#DTMF_MAX_FWD_TWIST=8<br>
#DTMF_MAX_REV_TWIST=4<br>
#1750_MUTING=1<br>
#SEL5_DEC_TYPE=INTERNAL<br>
#SEL5_TYPE=ZVEI1<br>
#FQ=433475000<br>
#MODULATION=FM<br>
#WBRX=WbRx1<br>
#OB_AFSK_ENABLE=0<br>
#OB_AFSK_VOICE_GAIN=6<br>
#IB_AFSK_ENABLE=0<br>

[WbRx1]<br>
#TYPE=RtlUsb<br>
#DEV_MATCH=0<br>
#HOST=localhost<br>
#PORT=1234<br>
#CENTER_FQ=435075000<br>
#FQ_CORR=0<br>
#GAIN=0<br>
#PEAK_METER=1<br>
#SAMPLE_RATE=960000<br>

[Tx1]<br>
TYPE=Local<br>
AUDIO_DEV=alsa:plughw:0<br>
AUDIO_CHANNEL=0<br>
PTT_TYPE=NONE<br>
PTT_PORT=/dev/ttyS0<br>
PTT_PIN=DTRRTS<br>
#HID_DEVICE=/dev/hidraw3<br>
#HID_PTT_PIN=GPIO3<br>
#SERIAL_SET_PINS=DTR!RTS<br>
#GPIO_PATH=/sys/class/gpio<br>
#PTT_HANGTIME=1000<br>
TIMEOUT=300<br>
TX_DELAY=500<br>
#CTCSS_FQ=136.5<br>
#CTCSS_LEVEL=9<br>
PREEMPHASIS=0<br>
DTMF_TONE_LENGTH=100<br>
DTMF_TONE_SPACING=50<br>
DTMF_DIGIT_PWR=-15<br>
#MASTER_GAIN=0.0<br>
#OB_AFSK_ENABLE=0<br>
#OB_AFSK_VOICE_GAIN=-6<br>
#OB_AFSK_LEVEL=-12<br>
#OB_AFSK_TX_DELAY=100<br>
#IB_AFSK_ENABLE=0<br>
#IB_AFSK_LEVEL=-6<br>
#IB_AFSK_TX_DELAY=100<br>

[LocationInfo]<br>
APRS_SERVER_LIST=euro.aprs2.net:14580<br>
#STATUS_SERVER_LIST=aprs.echolink.org:5199<br>
#LON_POSITION=12.10.00E<br>
#LAT_POSITION=51.10.00N<br>
#CALLSIGN=EL-DL0ABC<br>
#FREQUENCY=438.875<br>
#TX_POWER=8<br>
#ANTENNA_GAIN=6<br>
#ANTENNA_HEIGHT=20m<br>
#ANTENNA_DIR=-1<br>
PATH=WIDE1-1<br>
BEACON_INTERVAL=10<br>
#TONE=136<br>
COMMENT=SvxLink by SM0SVX (www.svxlink.org)<br>

#####End of the configuration file for the SvxLink server######

### Installing Screen (OPTIONAL but recommended)
The program, Screen, or GUI Screen, is a program that allows multiple command line desktops. 
- Screen allows you to view the activity of your SVXLink when you login via SSH.
- Without screen, you can only view SVXLink's activity via viewing the log files.

Download and install Screen
`sudo apt-get install screen`<br>

Modify the rc.local file to start SVXLink in a 'screen' named 'svxlink'. <br>
`sudo nano /etc/rc.local`<br>

Add following string 

`sudo screen -dmS "svxlink" svxlink`<br>
`exit 0 `<br>
Save and exit

Create a shortcut to go to the svxlink screen by simply typing 'el' from any folder.<br>

`sudo nano /usr/local/bin/el`

`#!/bin/bash` <br>
`sudo screen -x svxlink` <br> <br>
`sudo chmod +x /usr/local/bin/el`

Start SvxLink (running as SvxReflector client) by typing `sudo svxlink` at the terminal. 

## SvxReflector server
If you want to start SvxReflector as a server you need to do the following. 

Start SvxLink (running as SvxReflector server) by typing `sudo svxreflector` at the terminal. 

## Based on documents and manuals
http://www.svxlink.org/doc/man/man5/svxreflector.conf.5.html <br>
http://www.svxlink.org/doc/man/man5/svxlink.conf.5.html <br>
http://www.wa8kim.com/files/(RPi)%20Install%20-%20SVXLink.txt<br>
https://github.com/sm0svx/svxlink/wiki/InstallSrcHwRpi<br>


