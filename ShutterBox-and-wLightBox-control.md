#**Blebox's wLightbox and ShutterBox control, using OpenHab 2.0 on RaspberryPi 3**
## File .rules
Here you need to write IP addresses of your devices (change IP variables)
```xtext
import org.joda.time.*
import org.openhab.core.library.types.*
import java.text.SimpleDateFormat
import java.util.ArrayList

var string IP_SHUTTER = "192.168.9.65"
var string IP_LIGHT = "192.168.9.73"

var HSBType hsbValue
var string  redValue = "00"
var string  greenValue = "00"
var string  blueValue = "00"
var string  whiteValue = "00"
var int     fade = 255
var Timer timer = null
```
Rule's sending different get request every time when Shutter received command
```xtext
rule "Set RollerShutter value"
    when
            Item DemoShutter received command
	then
			if 		(receivedCommand==UP)	sendHttpGetRequest("http://"+IP_SHUTTER+"/s/u")
			else if	(receivedCommand==DOWN)	sendHttpGetRequest("http://"+IP_SHUTTER+"/s/d")
			else if (receivedCommand==STOP)	sendHttpGetRequest("http://"+IP_SHUTTER+"/s/s")
			postUpdate("DemoShutter","50")
end
```
This rule is changing color of RGB diode (set on colorpicker wheel) or fading speed (Arrow UP/DOWN buttons), depending of received command
```xtext
rule "Set RGBLight value"
    when
            Item RGBLight received command
    then
			if (receivedCommand==INCREASE){
				if(fade<255)	fade=fade+5
				else		fade=255
				sendHttpPostRequest("http://"+IP_LIGHT+"/api/rgbw/set","text/plain","{\"rgbw\":{\"fadeSpeed\":"+fade+"}}")
				logInfo("posty", "inc:" + fade)
				postUpdate("Speed",Integer::toString(fade))
			}
			else if(receivedCommand==DECREASE){
				if(fade>0)	fade=fade-5
				else		fade=0
				sendHttpPostRequest("http://"+IP_LIGHT+"/api/rgbw/set","text/plain","{\"rgbw\":{\"fadeSpeed\":"+fade+"}}")
				logInfo("posty", "dis:" + fade)
				postUpdate("Speed",Integer::toString(fade))
			}
			else{
				hsbValue = RGBLight.state as HSBType
			
				if((hsbValue.red*2.55).intValue > 15){
					redValue = Integer::toHexString((hsbValue.red*2.55).intValue)
				}
				else{
					redValue = "0" + Integer::toHexString((hsbValue.red*2.55).intValue)
				}
			
				if((hsbValue.green*2.55).intValue > 15){
					greenValue = Integer::toHexString((hsbValue.green*2.55).intValue)
				}
				else{
					greenValue = "0" + Integer::toHexString((hsbValue.green*2.55).intValue)
				}
			
				if((hsbValue.blue*2.55).intValue > 15){
					blueValue = Integer::toHexString((hsbValue.blue*2.55).intValue)
				}
				else{
					blueValue = "0" + Integer::toHexString((hsbValue.blue*2.55).intValue)
				}

				logInfo("RGB", "R:" + redValue + " G:" + greenValue + " B:" + blueValue + " W:" + whiteValue)
			
				sendHttpGetRequest("http://"+IP_LIGHT+"/s/"+redValue+greenValue+blueValue+whiteValue)
			}
    end
```