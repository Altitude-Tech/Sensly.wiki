# Sensly HAT Hardware
## MQ2
  * LPG (Liquefied Petroleum Gas), i-butane, propane, methane ,alcohol, Hydrogen, smoke detector
  * [Datasheet](https://raw.githubusercontent.com/SeeedDocument/Grove-Gas_Sensor-MQ2/master/res/MQ-2.pdf)
## MQ7 
  * Carbon monoxide sensor
  * [Datasheet](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf)
## MQ135
  * NH3 (Ammonia), NOx (nitrogen oxides that are most relevant for air pollution), alcohol, Benzene, smoke, CO2 
  * [Datasheet](https://www.olimex.com/Products/Components/Sensors/SNS-MQ135/resources/SNS-MQ135.pdf)
# Dust Sensor  (Versions: Sharp GP2Y10 14 7218|...) 
  * [doc](https://www.sparkfun.com/datasheets/Sensors   
/gp2y1010au_e.pdf)
## BME280
  *  Temperature/Humidity/Athmospheric pressure sensor
  * |What|distant to HAT|On HAT|
|Temp|20.2|31|
|Hum|37.27|20|

## I2C
On I2c interface, 
* 0x05 is the HAT
  * 0x01 is MQ2
  * 0x02 is MQ7
  * 0x03 is MQ135
  * 0x04 is the Dust Sensor
    * For the moment always getting bytes [15,255]...
    * When physically disconnected getting bytes [5, 212],[5, 221],[5, 2??]
  * 0x07 is the LED
* 0x76 is the temperature sensor (BME280|<completeMe>)
# Sensly HAT Sofware
