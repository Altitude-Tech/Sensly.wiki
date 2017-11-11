# Sensly HAT Hardware
## I2C
On I2c interface, 
* 0x05 is the HAT
  * 0x07 is the LED
  * 0x04 is the Dust Sensor (Versions: Sharp GP2Y10 14 7218|...) [doc](https://www.sparkfun.com/datasheets|366                         result = bus.write_i2c_block_data(address, 1, block)     /Sensors/gp2y1010au_e.pdf)
    * Command is 
* 0x76 is the temperature sensor (BME280|<completeMe>)
# Sensly HAT Sofware
