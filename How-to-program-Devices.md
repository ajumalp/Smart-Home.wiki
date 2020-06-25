**There are different types of ESP8266 modules. Here we are mainly using the ESP01S with the relay relay modules**     
       
> If you don't know how to install ESP8266 into Arduino IDE, please refer this link    
[**_How to install ESP8266 in Arduino_**](https://github.com/ajumalp/Smart-Home/wiki/How-to-Install-esp8266-on-Arduino)     

> If you don't know how to program ESP01S, please refer this link    
[**_How to program ESP01S_**](https://github.com/ajumalp/Smart-Home/wiki/How-to-program-ESP01S)

<table cellspacing="0" cellpadding="0">
    <tr>
        <th>
            <a href="https://github.com/ajumalp/Smart-Home/wiki/How-to-program-ESP01S"><img src="https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp01-progrm.png"/></a>
        </th>
        <th>
            <img src="https://raw.githubusercontent.com/Erratums/ESP8266/master/images/esp01-program-using-arduino-uno.png" width="50%"/>
        </th>
    </tr>
</table>      
You need a USB to TTL Converter to program ESP01S or you can buy any ESP01S programmer or you can also program ESP01S using [TTL converter in] Arduino Uno as shown.     

**_Please note: In the above image, the Tx or Arduino is directly connected to Rx of ESP01S which not recomended for long time use. You should use a 5v to 3v3 logic converter_**     
       
Once you have the programmer or TTL to USB converter you can start programming ESP01S     

1. Go to [Hardware](https://github.com/ajumalp/Smart-Home/tree/master/Smart-Access/Hardware) folder
1. Open the **SS-ESP01S.ino** in Arduino IDE
1. Select the Board Type as **ESP8266 Generic**
1. Select the port 
1. Upload the code 
