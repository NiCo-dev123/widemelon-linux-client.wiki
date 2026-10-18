> [!NOTE] This app is _not_ a DS emulator.
> To play DS games, you will need to use a PC running [WideMelon](https://github.com/pruefsumme/widemelon)
> The app will then connect over local WiFi and act as a controller.

## Connecting to WideMelon server

> Pre-requisites :
> Make sure that both **WideMelon** and **WideMelon Client** are connected to the same local WiFi network.
> 5GHz is faster and should give you a better connection.

### Start the server

1. Open WideMelon
2. Up top, select **Config** > **Phone Screen Controller**
3. A small window appears. Click on "Start server"
4. Take note of the following information : Phone URL and Manual code
   - Phone URL contains the server local **address** (192.168.xxx.xx) and the **port** used (:248xx)
   - Manual code contains the session code used to secure the connection.

<img src="./imgs/screenshot-server-connect.png" alt="Server configuration window" height="720">

> In this example : the server URL is `192.168.31.176`, the port is `24800` and the session code is `280703`

### Prepare the app

5. Open the app on your device. You will see the connection interface

<img src="./imgs/screenshot-connect.png" alt="Widemelon Client connection page" height="360">

<img src="./imgs/screenshot-host.png" alt="numpad interface" height="360">

6. Carefully input the URL, port and session code on your device and select "Connect". If all information is correct, the app will then show you the gameplay screen, you will be able to play.

> If the connection fails : check your Wifi settings.
> Then, check the context window for context.
> The app can also record logs and display more context if needed.
