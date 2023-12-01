As mentioned earlier, the Catwan Arduino LoRa Shield supports both LoRa and LoRaWAN technologies. In the following section, we will explore how to utilize each of these technologies for various exercises and applications.

For the following examples, we will need an Arduino UNO board (in this case, we will use an Arduino UNO R4 WiFi) and the CatWAN Arduino LoRa Shield.

<div align="center">
   <table>
        <tr>
           <td><img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/de1dd82b-2a8d-4135-9284-02d74206232d" alt="Imagen 0" height= 350>  
               <div align="center"><sup><sub>Arduino UNO R4 Wi-Fi.</sub></sup></div>
            </td>
            <td><img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/aebf1857-298c-4c4e-907e-5c11dc949c08" alt="Imagen 1" height=350>  
               <div align="center"><sup><sub>CatWAN Arduino LoRa Shield V1.0</sub></sup></div>
            </td>
        </tr>
   </table>
</div>

Remember that to use this module you need to have the "_LoRa library by Sandeep Mistry_" installed. If you have not installed it yet, check the section: [Install the Library](https://github.com/ElectronicCats/CatWANShield/wiki/First-Steps#install-the-library) to install it.

# Using LoRa

The LoRa technology, on its own, is ideal for applications that require long-range communication and low energy consumption. Its main uses include sending and receiving information over considerable distances, as well as remote control.


In the LoRa examples, we will show seamless communication between two boards using LoRa technology. To achieve this we will need two boards that have LoRa technology.

In this case, we will use the Arduino UNO R3 together with the CatWAN Arduino LoRa Shield and another of our boards, the BastWAN, which is compatible with LoRa technology. The BastWAN is available in our store. This combination of hardware illustrates the versatility and compatibility of different products.

## Example Device-to-device communication

For this first example, we will use the basic examples from the repository, you can find this in the [LoRa Examples folder](https://github.com/ElectronicCats/CatWANShield/tree/master/Examples/LoRa_PHY).

If you are using two Arduino UNO boards and two CatWAN Arduino LoRa Shields, you will only have to upload the codes from the examples folder: [LoRa Examples folder](https://github.com/ElectronicCats/CatWANShield/tree/master/Examples/LoRa_PHY).

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/64db546f-d8b2-4ba0-8793-94cda0bf51e7" width="80%">
    <br><strong>Using two CatWAN Arduino LoRa Shield + Arduino UNO R4 WiFi</strong>
</p>

In case you use an **Arduino UNO + CatWAN Arduino LoRa Shield** and another different board with LoRa. The code to upload to your Arduino UNO must be one of those found in the [LoRa Examples folder](https://github.com/ElectronicCats/CatWANShield/tree/master/Examples/LoRa_PHY) according to its role (Sender or Receiver) and the code to upload to your other board will depend on the module and library used.


In this case, **we will use a BastWAN as a sender device and a CatWAN Arduino LoRa Shield + Arduino R4 WiFi as a receiver device**.

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/da1027d3-8274-4042-b6bb-475779cfa40d" width="80%">
    <br><strong>Using a CatWAN Arduino LoRa Shield + Arduino UNO R4 WiFi and a BastWAN</strong>
</p>

So, we will upload the "[LoRaReceiver example code](https://github.com/ElectronicCats/CatWANShield/tree/master/Examples/LoRa_PHY/LoRaReceiver)" to our Arduino R4 WiFi.

As mentioned above, when using a different board, it is necessary to use the example for the board to use, in our case, we will upload the [BastWAN Sender example code](https://github.com/ElectronicCats/BastWAN/tree/master/Examples/LoRa-PHY/LoRaSenderRAK4260) to our BastWAN.

After this, our boards should start communicating and now we will be able to see the values we receive through the serial port:

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/c91f3ef9-fdc6-4fee-9541-f8e56b6f4b3c" width="60%">
    <br><strong>Serial Output</strong>
</p>

# Using LoRaWAN

For the following examples, we will use only a CatWAN Arduino LoRa Shield and an Arduino UNO R4 WiFi
<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/64db546f-d8b2-4ba0-8793-94cda0bf51e7" width="80%">
    <br><strong>Using a CatWAN Arduino LoRa Shield + Arduino UNO R4 WiFi</strong>
</p>

## LoRaWAN with ABP Class C using the Beelan LoRaWAN library

Before continuing, in order to carry it out you need to have an end device configured. In our case we use TTN for this application and configure an ABP Class C device.

![image](https://github.com/ElectronicCats/CatWANShield/assets/44976441/43ccf27d-7390-48cb-b5da-adc72286611c)


Once configured your end device, you should look for:
* DevAddr
* NwkSKey
* AppSKey


Which are essential data to configure our board, and replace the values in the example code

<p align="center">
    <img src="https://github.com/ElectronicCats/CatWANShield/assets/44976441/2922c626-0f6a-4d63-a5d7-1a8d5332a0b7" width="60%">
    <br><strong>Using a CatWAN Arduino LoRa Shield + Arduino UNO R4 WiFi</strong>
</p>



For this example, we will use the [Send Class A ABP example](https://github.com/ElectronicCats/Beelan-LoRaWAN/tree/master/examples/send-class-A-ABP) from the repository, you can find this in the [Beelan LoRaWAN examples](https://github.com/ElectronicCats/Beelan-LoRaWAN/tree/master/examples).
