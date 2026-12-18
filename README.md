# Simple-Shortcut-Button
First project under my portfolio, a shortcut button that connects to my mac mini.
I started this project to be the first product on my portfolio.
I entered somewhat of a rut, with multiple designs and ideas coming into my head, complex or simple, and I would end up ignoring all of them and remaining in that rut. Until I decided that I will no longer worry whether the idea is good or bad, the experience and knowledge that I will gain just from inventing - regardless of the products usefulness, meaningfulness and/or purpose - as the best way to get better at something is through experience. 

Thus the first step in the journey began, the **Shortcut Button**
The shortcut button is a nifty little attachment that slides into place on your keyboard, able to be moved and placed on any edge of the keyboard. Designed through **onshape**, printed on my **Bambu A1 printer**. Coupled with the custom PCB designed with **EasyEDA** and manufactured by **JLCPCB** the *Shortcut Button* had all the missing pieces to be created

## CAD DESIGN
<img align="left" width="350" alt="Screenshot 2026-12-18 at 5 49 10 pm" src="https://github.com/user-attachments/assets/6cb92b65-6154-4238-8dd1-5a44823be44b" />


The Cad design process was relatively easy, I was able to create a pocket within the model for a battery to sit, and a cutout that lets the pcb sit ontop. The dimensions were simply collected through my own efforts, and the design took only maybe 15 minutes. My goal was to make something simple, it gets the job done, while at the same time having a clean, no wires, simple look - where it covers all electronics

I am yet to make the cap, as I'm waiting for PCB to arrive, so I can take accurate measurements, and get the print correct the first time , so I don't waste time... and filament 

<br clear="left"/>


## PCB DESIGN
<table>
  <tr>
    <td width="300">
      <img alt="Screenshot 2026-12-18 at 5 58 07 pm" src="https://github.com/user-attachments/assets/bdf5e7b0-9288-4b66-b3bd-33519b9a4213" />
    </td>
    <td>
      <h3>1. Trace Routing & Component Placement</h3>
     The shape of the PCB was already pre planned in my head, circular just made most sense to me. The component selection and placement too was quite simple. The board consists of a rotary encoder, the  main input control, a switch, a battery controller connector/regulator and lastly header pins. The header pins are there as I will be using a XIAO microcontroller, its powerful enough to have bluetooth, while being compact and simple enough to fit onto a small board. As it comes with pre soldered pins, for ease of use and assembly affordability, just connecting through header pins was the move. As the parts are limited trace routing was simple and easy
    </td>
  </tr>
  <tr>
    <td width="300">
      <img alt="Screenshot 2026-12-18 at 5 59 33 pm" src="https://github.com/user-attachments/assets/cc0ed39b-3934-4acc-8b36-d050c63d7502" />
    </td>
    <td>
      <h3>2. Top Layer & Silkscreen</h3>
The top side of the PCB consists of the rotary encoder, sitting in the middle of the board, surround by the battery regulator as well as the on and off switch. The top of the board is empty by design, as having all connections being on the bottom of the board allows for easy assembly and can easily manage to hide all electrical wires. Lastly to finish the top of the PCB, I attached my logo/signature and a caption of what the PCB is.
    </td>
  </tr>
  <tr>
    <td width="300">
      <img alt="Screenshot 2026-12-18 at 5 59 52 pm" src="https://github.com/user-attachments/assets/a286431a-aca2-4d0a-b705-d95588dab55c" />
    </td>
    <td>
      <h3>3. Bottom Layer & Connections</h3>
      The bottom layer consists of the header pins and battery connector. For the header pins I had to figure out the distance they need to be so that the XIAO can actually connect to them, as well as how far down they should be, so that the XIAO has enough room for the entire microcontroller, without interfering with anything, and having enough room to connect a usb - c data cable, so I can flash my script onto the XIAO.
    </td>
  </tr>
</table>
