# Zephyr WS2812 PWM Driver

This is a custom Zephyr driver for WS2812B LED strips using a PWM peripheral.
It is specifically designed for hardware where SPI, UART, or I2S are not available on the LED pin, but a PWM channel is.

## Structure
- `drivers/led_strip/`: Driver source code.
- `dts/bindings/led_strip/`: Device Tree bindings.
- `zephyr/module.yml`: Zephyr module configuration.
