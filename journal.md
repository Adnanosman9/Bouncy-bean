# Bouncy Bean

# Proejct journal

## 9th December: Journal 1 - The beginning

Last time I made an alice style keyboard, but this time I decided to something different. 

A normal layout keyboard but it has led lights under every switches. 

I started by making the layout in [KLE](https://www.keyboard-layout-editor.com/#/)

Added color on them to make it look good. 

Added numbers on every key cause the KLE placer plugin of KiCad works based on the legend number of the keycaps. 

<img width="4096" height="1323" alt="image" src="https://github.com/user-attachments/assets/c2a5d4ae-fa3f-410e-9f9e-7619187fb0ed" />

My layout had 44 keys so I added 44 keys in the KiCad schematic. 

FOr MCU I used raspberry pi pico cause it has enough pins to connect my switches and leds. 

Wired them in row to col connection. 

I used a 1N4148 Diode connected to the 2nd pin. 

After connecting the wires I added net labels after every connection wire. 

<img width="1021" height="466" alt="image" src="https://github.com/user-attachments/assets/3c3f922e-68b8-4b76-9260-0448d9066218" />

After connecting all the wires to the labels, I connected all the switches to the MCU using those labels. 

<img width="850" height="847" alt="image" src="https://github.com/user-attachments/assets/8443dbca-3450-4686-898e-9d882f0c1d39" />


**Total time spent: 1h 7m**

---


## 9th December: Journal 2 - The LED

As I had planned to use LED under every switch, so I decided to use sk6812 mini-e led light. 

This is a reverse-mount LED and its footprint comes with a built-in hole. 

I placed 44 switches as my Keboard has 44 switches. 

At first I connected All the VDD pins to the VBUS pin of the MCU

Then connected all the VSS pin to the GND

I added capacitors after every 2 LEDs to stabilize the power supply. 

Then I used a level shifter between VBUS pin and LED VDD pins. 

I connected all the LEDs in DOUT-DIN methode. 

<img width="1221" height="366" alt="image" src="https://github.com/user-attachments/assets/e53bea70-c921-49fa-a7bb-045729a6ad4e" />

At last connected the first LED Din to the level shifter and kept the last DOUT unconnected. 

The level shifter is connected to the MCU GPIO pin. 

<img width="416" height="431" alt="image" src="https://github.com/user-attachments/assets/f584734e-161e-42d2-8f9b-a03fd30aa352" />

Assigned footprints to all of them. 

Connected all pico GND pins to the GND to get less errors in ERC. 

after assigning footprint, I ran ERC but still I got a massive amount of errors. 

Then I used PWR_FLAG on both VBUS and GND then I got all the ERC clear. 

Made boxes around them and also added anme to keep it easy to understand and to not feel messy. 

I also made 2 columns to keep a record of the connection. 

### The schematic is done!!!!


**Total time spent: 1h** 


## 9th December: Journal 3 - The PCB

As the schematic was done, now it was tiem to move to the actual nightmare. The PCB. 

I updated the PCB from the schematic. 

Everything was so messy so I moved parts aside and sorted them a little bit. 

Then I used the KB Placer plugin to arrange the switches, diodes, and LEDs according to my layout from KLE. 

I used Kb placer cause it actually worked here as it does not have any messy layout like Alice style one. So I did not need the KLE pluggin. 

The plugin sorted and arranged them a bit but there was an issue. The issue was that, the plugin sorts all the leds along the switches but not well placced.

So, I had to place these LEDs, Diodes and Decoupling capacitors to make the circuit wiring easy. 

This was easy to work on cause the components were already sorted, it was not too messy stuff. 

Then wired all the things and all the stuffs according to the schematic. 

I just said I wired all here but the real wiring was an absolute cinema. 

Enjoy the cinema here [Lapse](https://lapse.hackclub.com/timelapse/bzeWxG2ZmxQW)

<img width="1281" height="561" alt="image" src="https://github.com/user-attachments/assets/7f8655d5-b513-42ef-825b-2340b6838b98" />

I placed the MCU on top facing right side and I found it was the right and safest position electrically and visuallyy. 

Wired all LEDS, switches, and Diodes.

Placed copper layer after wiring was done. Dropped some holes for GND layers. 

I ran DRC and there was some errors and all the error was in GND pads. 

After dropping some GND vias it was solved and we got 0 errors

<img width="659" height="484" alt="image" src="https://github.com/user-attachments/assets/748c27d1-22e6-4503-954b-862ba11949ae" />

Ignore the warnings; these are some decoration silkscreen stuff.

With 0 error the PCB is all done 


<img width="896" height="418" alt="image" src="https://github.com/user-attachments/assets/efb0d95e-755d-457f-bb9e-9c54d8018ba6" />


**Total time spent: 3h 18m**


---

## 15th December: Journal 4 - The LED

As the PCB was done, it was time to move to the CAD. 

But for CAD for I needed a proper 3d model of the PCB. 

So I started adding 3d models on the switches. 

I added 3d MX style switch on every footprint. 

### Note: In the #d model I have used a normal MX switch with built in LED light on it. I just used it for visualization as it is not a part of 3d printing. Make sure that, U are using a transparent MX switch without any LED on it cause the Light whole is under the switch. 

As I reversed the LED footprint the lights were also reversed so I corrected them too. 

<img width="977" height="455" alt="image" src="https://github.com/user-attachments/assets/810c145d-4025-4832-9c04-db743f8c32f1" />

After correcting the 3d model in KiCad, I exported the 3D model from KiCad. 

In CAD I needed a 3d mdoel of the switch layer and a top layer 

So, I got the sketch of the switch layer from [swillkb](http://builder.swillkb.com/)

Switch layer sketch was done but for the border, I took measurement from the KiCAD PCB. 

After getting all the measurements, I startyed making it in the CAD. 

**Total time spent: 44m**

## 15th December: Journal 5 - The LED

I was making the Enclosure in the CAD and I decided to make sandwitch mount case. 

I made the case sketch and gave it total 5mm wall thickness and 2 inner edge and 3 mm outter edge. 

Then I made the switch layer that will hold the PCB hanging. 

I gave the switch laer 1.5mm thickness. 

<img width="773" height="348" alt="image" src="https://github.com/user-attachments/assets/a55a5ff1-2ec6-4be6-99e3-dbf1e0fb9c5f" />

After completing the switch layer, I completed the case with holes for screws. 

<img width="500" height="354" alt="image" src="https://github.com/user-attachments/assets/a842e254-d265-41b6-a323-614bde554105" />

After Completing the Case, I made the top layyer. The top layer was the easiest part cause as the keyboard has no gap among the keycaps so the top layer was just a border arounf the switches. 

So, I made top layer and made the same holes on it like the Case. 

For now the base part of the 3d modeling was done. 

<img width="787" height="437" alt="image" src="https://github.com/user-attachments/assets/be9dd41f-6468-418f-9f85-6b291d23b7c0" />


**Total time spent: 46m**


## 15th December: Journal 6 - The Demo

As the building was done so I was focusing on the demo for now. 

To build the visual demo, I started adding keycaps on top of every switch. 

I placed keycaps of different sizes on the keycaps, whichever fit.

<img width="831" height="416" alt="image" src="https://github.com/user-attachments/assets/497e76bd-fd34-4ac2-922c-0bee25d8fa07" />


Also tried to add some color to make it look cool. I also asked google for color suggestion but those were some shits. 

After many changes, I made a kinda good looking visual of the keyboard. 

<img width="941" height="508" alt="image" src="https://github.com/user-attachments/assets/ea2934b3-a476-4629-8024-43de24d2ff56" />

I also made a hole on the case and the top layer to connect the wire to the pico usb port. 

**Total time spent: 1h**


## 15th December: Journal 7 - The naming

The top empty section on the Top layer was looking a bit off and it was destroying the whole look of the case. 

So, I decided to add something on top, and I added the name on top.

I added the keyboard name and the maker name (I mean myyself) on top section. 

<img width="851" height="399" alt="image" src="https://github.com/user-attachments/assets/3ce8db39-99f5-4630-8f45-e40179fc9ccc" />

Also, I tried to give a little bit touch on the PCB. 

I added somethings as silkscreen for decoration. (It looks cool on black color PCBs)

<img width="962" height="448" alt="image" src="https://github.com/user-attachments/assets/c0d44ca0-148b-4b52-ba08-f6421368aa5b" />


So finally, it was time for exporting. 

Before exporting I made some minor changes in the case and then exported all the 3d printable models in f3d and step format. 

Also exported all the files needed for the PCB. 

**Total time spent: 1h 8m**


## 17th December: Journal 8 - The End

As the Cad and PCB part was done. It was time to make it's neuron I meant the software. 

I use QMK MSYS for firmware generation. 

I generated the firmware in .uf2 file from QMK MSYS based in my layout. 

I had made a confusion during generation that took a bit long time to generate the firmware. 

<img width="703" height="542" alt="image" src="https://github.com/user-attachments/assets/2bd545a9-9e5c-482d-9dfe-2d25831b771d" />

**Total time spent: 35m**



