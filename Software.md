# Setup

The first thing you see when you deploy the program is shown bellow:

![](https://3.bp.blogspot.com/-dvYioqdQJVc/WDovDuiT7gI/AAAAAAAAALQ/cjZLytnt4AEehY-Awe6nmn0v6n-Kt-uIwCLcB/s1600/Screenshot%2B2016-11-26%2B23.10.14.png)

You have the option to configure the device or reset the device.

# Device Setup

## 1. Device selection

In the first page, the user is prompted with a list of all the available COM devices. After selecting one the program will check if the device is a someONe device and if that's the case the setup will continue.

![](https://4.bp.blogspot.com/-dVInr8K7c-g/WDowhVOK0OI/AAAAAAAAALg/XsJucE929e4DjmHVhvHL1V9FXzADAA4EACLcB/s1600/Screenshot%2B2016-11-26%2B23.11.09.png)

## 2. Wifi network selection

After selecting the correct device, the program will ask the device for a list of all available wifi networks so that the user can select the desired network to which the device will connect to. After selecting one the user must insert the password and the device will try to authenticate with those credentials.

![](https://1.bp.blogspot.com/-AB_Kydf9nVc/WDowljd1LoI/AAAAAAAAALw/Vbz0JEY2OG0V2kC87_EXza1Nv1l1xq0awCLcB/s1600/Screenshot%2B2016-11-26%2B23.14.47.png)

![](https://4.bp.blogspot.com/-aNwPOevnz0k/WDowjmtV9nI/AAAAAAAAALo/kKhJsuDwFOMX73AXffYKd-lr8efFfwbKQCLcB/s1600/Screenshot%2B2016-11-26%2B23.14.39.png)

![](https://4.bp.blogspot.com/-V4tfl65NzTw/WDowmyttRxI/AAAAAAAAAL0/EJnoTfcWFAgyiVWMcXwoRcolKJ5VmDNAgCLcB/s1600/Screenshot%2B2016-11-26%2B23.15.04.png)

## 3. Authentication

Now it's time to select a name for the device and pin password (Note: The device name can only contain letters and spaces; The device password can only contain numbers).

If the device has already been configured at least one time, it will be required the current device password to continue with the setup. **If for some reason you forget the password the user will have to reset the device thus losing the authentication key to the server.**

![](https://3.bp.blogspot.com/-jcKUZ-oTy6w/WDowozuo_AI/AAAAAAAAAL4/GTYXjHk-tX8o_AD1DHweB329HkmmQetdQCLcB/s1600/Screenshot%2B2016-11-26%2B23.17.30.png)

![](https://4.bp.blogspot.com/-tCUbvZYz8jY/WDowuhbg_2I/AAAAAAAAAMM/aU_2bQqx2xIzx_bLR0_PICiw3eaoANajgCLcB/s1600/Screenshot%2B2016-11-26%2B23.27.07.png

## 4. Server connection

The device must send the data somewhere and for that we need to specify:

A **server host** in the form of an IP or a URL, for example, (111.134.53.111) or (http://www.mywebsite.com). **Important note: You must write only the host address otherwise the device will no be able to connect to it**.

The **server page**, the page that will process the request made by the device. The device will send data to the server using the following query:

"/[server_page]?deviceName=[deviceName]&deviceKey=[serverAuthKey]&deviceState=[deviceStatus]"

where deviceName is the name of the device; deviceKey is the server auth token, and the deviceState is the state (1 or 0) for if someone is in the room or not.

The page should be configured to only accept data if the deviceKey matches the defined server auth token.

The **server auth token** is a token that should be used by the server to recognize a request coming from the device and not from other sources. The token must be at least 16 characters. (Note: The program comes with the option to automatically generate tokens)

![](https://3.bp.blogspot.com/-DRPJgbPg5-E/WDowpsFwh9I/AAAAAAAAAL8/P6RUOpFy1McKpBqZ-uMXgO3tZ0y2nJRgQCLcB/s1600/Screenshot%2B2016-11-26%2B23.25.10.png)

## 5. Save setup

After defining all the necessary information a summary of the information is shown before saving it to the device.

![](https://2.bp.blogspot.com/-RvffRHcy9Gg/WDowwAHC2PI/AAAAAAAAAMQ/Zfb6Odsq1KMI2XBMz23zEzKPxRwLrEHNwCLcB/s1600/Screenshot%2B2016-11-26%2B23.28.00.png)
