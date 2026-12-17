<img width="4096" height="1323" alt="image" src="https://github.com/user-attachments/assets/c2a5d4ae-fa3f-410e-9f9e-7619187fb0ed" /># Bouncy Bean

# Proejct journal

## 9th December: Journal 1 - The beginning

Last time I made an alice style keyboard, but this time I decided to something different. 

A normal layout keyboard but it has led lights under every switches. 

I started by making the layout in [KLE](https://www.keyboard-layout-editor.com/#/)

Added color on them to make it look good. 

Added numbers on every key cause the KLE placer plugin of KiCad works based on the legend number of the keycaps. 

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

## 9th December: Journal 4 - The LED

