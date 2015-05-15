This is a laser emitter diode. The working voltage is 5V, with a wavelength of 650nm.

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/laser-emit.jpg)

# Connection

 Pin     | Description
---------|--------------
 "S"     | +5V or +3.3V
 Central | Not connected
 "-"     | Ground

# Shell example
Activate laser when the user button is pressed.

```
# Set signal RD8 as input, RE0 as output.
echo -------i-------- > /dev/confd
echo ---------------o > /dev/confe
echo ---------------0 > /dev/porte

while :
do
    # Poll button (active low)
    read portd < /dev/portd
    case $portd in
    ???????0????????)
        # Switch laser on
        echo ---------------1 > /dev/porte
        ;;
    ???????1????????)
        # Switch laser off
        echo ---------------0 > /dev/porte
        ;;
    esac
done
```

# C example

```
#include <stdio.h>
#include <sys/ioctl.h>
#include <sys/gpio.h>

/*
 * Pin D0 is connected to signal RE0 on pic32 chip.
 * User button is connected to signal RD8 on pic32 chip.
 */
#define MASK_D0     (1 << 0)    /* signal RE0 */
#define MASK_BUTTON (1 << 8)    /* signal RD8 */

int main()
{
    int fd, portb;
    char *devname = "/dev/porta";

    /* Open GPIO driver. */
    fd = open(devname, 1);
    if (fd < 0) {
        perror(devname);
        return -1;
    }

    /* Configure pins. */
    ioctl(fd, GPIO_PORTD | GPIO_CONFIN, MASK_BUTTON);
    ioctl(fd, GPIO_PORTE | GPIO_CONFOUT, MASK_D0);
    ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D0);

    for (;;) {
        /* Poll button at RD8 every 20 msec (active low). */
        usleep(20000);
        portb = ioctl(fd, GPIO_PORTD | GPIO_POLL, 0);

        if (~portb & MASK_BUTTON) {
            /* Enable laser at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_SET, MASK_D0);
        } else {
            /* Disable laser at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D0);
        }
    }
    return 0;
}
```

To compile and run this program, use:
```
# cc laser.c -o laser
# ./laser
```
