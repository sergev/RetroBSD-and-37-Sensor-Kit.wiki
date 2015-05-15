This is an active buzzer. It produces a sound tone when power is applied.

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/buzzer.jpg)

# Connection

 Pin     | Description
---------|--------------
 "S"     | Ground
 Central | Not connected
 "-"     | +5V or +3.3V

# Shell example
Activate buzzer when the user button is pressed.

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
        # Switch buzzer on
        echo ---------------1 > /dev/porte
        ;;
    ???????1????????)
        # Switch buzzer off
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
            /* Enable buzzer at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_SET, MASK_D0);
        } else {
            /* Disable buzzer at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D0);
        }
    }
    return 0;
}
```

To compile and run this program, use:
```
# cc buzzer.c -o buzzer
# ./buzzer
```
