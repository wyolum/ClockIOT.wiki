ClockIOT has a serial interface.  Here are the parameters:

Connection:
  * Baudrate -- 115200
  * Linux -- /dev/
  * Mac -- /dev/cu.SLAB_USBtoUART*
  * PC -- 

Messages:
  The message format is based on MQTT with the topic and payload separated by to forward slashes
topic//payload.
  * clockiot/timezone_offset -- No longer used (use buttons/ or ip lookup)
  * clockiot/add_to_timezone -- No longer used (use buttons/ or ip lookup)
  * clockiot/display_idx -- payload ~ 0 to N_displays - 1, set displayed animation
  * clockiot/next_display -- payload ~ NA, switch to next display, wrap around to beginning
  * clockiot/brighter -- payload ~ NA, double brightness of display
  * clockiot/dimmer -- payload ~ NA, half brightness of display
  * clockiot/flip_display -- payload ~ NA, flip display top-to-bottom for assembly flexibility
  * clockiot/mqtt_ip -- payload ~ string formatted IP address of mqtt server: example "192.168.1.159"
  * clockiot/settime -- payload ~ string, unix time seconds since 1 January 1970
  * clockiot/request_ip -- payload ~ NA, ip address of ClockIOT esp32 if connected or 255.255.255.255 if not set
 