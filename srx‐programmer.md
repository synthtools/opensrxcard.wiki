# Firmware programming

The description below primarily focuses on Windows systems. For Linux and Mac, the steps will be slightly different.

## Using the right USB port

The Arduino Due has two USB ports. The srx-programmer firmware uses the so called "native usb" port. This is the USB port right next to the reset button of the Arduino due. You can only use this port for using the software.

<img src="https://github.com/synthtools/opensrxcard/assets/161233431/39d2e131-20fa-4a84-b330-1d176ba3e9a4" width=800px>

## Arudino IDE 2 Installation and Setup

To update the srx-programmer firmware, you install the Arduino IDE 2. You can get this from from [here](https://www.arduino.cc/en/software/). Download and install the latest version of it.

## Connecting the Due to the computer

When the Arduino Due is first connected to the computer, it should be automatically detected by the operating system. A driver installation should not be necessary. However, the Arduino IDE will install a bunch of drivers in the next step anyway.

<img src="https://github.com/synthtools/opensrxcard/assets/161233431/4c45a24e-1551-4e86-be80-8bdcff46d6c5" width=600px><br>
<img src="https://github.com/synthtools/opensrxcard/assets/161233431/23f8e988-d96b-4ba2-81e9-59e49a732211" width=250px>

These popups will probably also display already what (serial) COM ports the device has been assigned to. Take note of this COM port if it is shown. If this isn't displayed, it's not a problem.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/3452de41-902b-47a1-a379-3931d1d77443)

![image](https://github.com/synthtools/opensrxcard/assets/161233431/3d273524-c920-4307-b785-33b015b565a7)

## Arduino IDE 2 setup

Launch the Arduino 2 IDE. The first thing you'll notice is the the Arduino IDE loads content from the Internet and that it wants to install a driver. This is all normal and you should confirm everything (click "install").

![image](https://github.com/synthtools/opensrxcard/assets/161233431/952ce404-bd24-48fe-826f-dc5211bcb08b)

![image](https://github.com/synthtools/opensrxcard/assets/161233431/85e5b775-a210-4b92-a075-674a563c2eef)

You'll notice when the downloads are done, when the output window doesn't do anything anymore.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/892214c6-ca66-452d-86ee-e765678963e3)

Now, you'll need to select the Arduino Due as the development board. For that, click "Select Board" in the main toolbar.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/cd04e48e-b5ad-40e6-a98e-49cdc8142e14)

![image](https://github.com/synthtools/opensrxcard/assets/161233431/c6edf05a-e58a-4cb4-a298-f3977c329ba1)

Search for "Due" in the "Search board" field. This will be greyed out which means that the board packages haven't been installed yet for the Arduino IDE. Just click the entry "Arduino Due", don't worry about the ports and confirm with "ok".

![image](https://github.com/synthtools/opensrxcard/assets/161233431/6574828a-55de-4755-9fb6-ae3114201d2a)

Once you have done that, the Arduino IDE will promp you to install the "Arduiono SAm Board" core. Click "Yes".

![image](https://github.com/synthtools/opensrxcard/assets/161233431/63d715b1-e223-4ef8-8be0-4180c533a43f)

Once you have done that, the Arduino IDE will once again download and install packages.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/66ea63a0-edf6-43ed-8b2f-96f053afce33)

When it is done, the Arduino IDE will prompt you to reselect the board. Click "Yes".

![image](https://github.com/synthtools/opensrxcard/assets/161233431/577bbb84-f389-4efe-a38a-a16b10b14b02)

The board selector now reopens with slightly different settings. You can now choose between "Arduino Due (Native USB Port)" and "Arduino Due (Programming Port)". Select the "Arduino Due (Native USB Port)" with the corresponding COM port shown when it was first detected. Click "OK".

![image](https://github.com/synthtools/opensrxcard/assets/161233431/6673aee5-62b1-4699-8c73-2989c21976f4)

The Arduino IDE is now ready to program the firmware.

## Programming the firmware

Grab the [srx-programmer.ino](https://github.com/synthtools/opensrxcard/blob/main/src/srx-programmer/srx-programmer.ino) file from the github repository. Either download it or clone the git repository if you know how to do that.

Open this file in the Arduino IDE.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/2de1876f-7cf9-4aa6-92b6-e6e5a9988cbf)

The Arduino IDE will prompt you that it wants to move the sketch. You can confirm this with "OK".

![image](https://github.com/synthtools/opensrxcard/assets/161233431/4085285e-244f-48c1-a569-1588941a069f)

A new window opens with the programmer firmware. If you like, you can inspect the code to make sure it won't harm you. Once ready, you can start the programming by clicking the right-arrow button:

![image](https://github.com/synthtools/opensrxcard/assets/161233431/c88579e0-a0d0-4224-96be-e19ba5056d7e)

The sketch will then compile and upload.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/bc4c07a2-6e3b-4140-8164-e6b9732d822f)

If everything went smoothly, you are done with loading the firmware.





