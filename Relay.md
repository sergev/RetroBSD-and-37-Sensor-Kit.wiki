This is a relay module with one normally open and one normally closed contacts. It can be used to controls home appliances up to 220V AC or DC, 10A.

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/relay.jpg)

# Connection

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/relay-signals.jpg)

Seems like the relay works fine from +3.3V power source.

# Shell example
Activate relay when the user button is pressed.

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
        # Switch relay on
        echo ---------------1 > /dev/porte
        ;;
    ???????1????????)
        # Switch relay off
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
            /* Enable relay at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_SET, MASK_D0);
        } else {
            /* Disable relay at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D0);
        }
    }
    return 0;
}
```

To compile and run this program, use:
```
# cc relay.c -o relay
# ./relay
```
