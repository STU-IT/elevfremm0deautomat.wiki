## Build

Vi har været nød til selv at compilere og builde hele opencv Vi har fulgt følgende vejledninger (de bedste øverst):

* <https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/>
* <https://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/>
* <http://pklab.net/?id=392&lang=EN>

## Eksporter pakke

Vi vil gerne flytte hele molevitten til andre Raspi'er men det er noget uoverskueligt at få alle filer med, til de rigtige mapper.  
Derfor er det nærliggende at forsøge med en pakke-løsning. 

Med værktøjet `cpack` pak man få __CMAKE__ til at lave pakken, desværre kan den ikke umiddelbart lave en debian/raspbian pakke det skulle ellers være muligt med `cpack -G deb`.

```
cpack
``` 
alene, laver en `.sh`, en `.pgz` og en `.Z` fil. Desværre pakker shell scriptet ikke ud helt de rigtige steder, og mangler stadig lib til jpeg mv.
