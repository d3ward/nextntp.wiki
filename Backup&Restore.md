# Backup & Restore

## NTP Data

* Reset
* Export
* Import

## Theme Manager
As there are many options of customization , we can consider all that as a true theme manager !  <br>
You can export your theme and share with other users , or try other cool themes for the ntp
* Export
* Import

## Code Inject Tool
This is a inject tool used to help users fix their problems about ntp or explore new customizations tricks<br>
Sometime bugs are around the corner, and solutions must be founf, with that tool will be easier to help users until new update of ntp .<br>
In this box can be pasted only javascript code that need to be executed after<br>
Here are a few nice script to execute :

#### Add tiles
Create an array of elements as following<br>
`var tiles=[ { url:"https://www.amazon.it" , title:"Amazon", imgSrc:"https://logos.kiwibrowser.com/amazon.it"}];`

Then execute the f_attg() to each element<br>
`tiles.forEach(el => { f_attg(el); });`

The final script to execute will be <br>
`var tiles=[ { url:"https://www.amazon.it" , title:"Amazon", imgSrc:"https://logos.kiwibrowser.com/amazon.it"} ]; tiles.forEach(el => {f_attg(el);});`