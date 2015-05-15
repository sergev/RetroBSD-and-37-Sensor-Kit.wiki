This is a passive buzzer. The microcontroller mush supply a signal of desired frequency to produce a sound.

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/passive-buzzer.jpg)

# Connection

 Pin     | Description
---------|--------------
 "S"     | Signal
 Central | Not connected
 "-"     | Ground

# C example
Activate buzzer when the user button is pressed.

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
        /* Poll button at RD8 (active low). */
        portb = ioctl(fd, GPIO_PORTD | GPIO_POLL, 0);

        if (~portb & MASK_BUTTON) {
            /* Toggle buzzer at D0. */
            ioctl(fd, GPIO_PORTE | GPIO_INVERT, MASK_D0);
            usleep(5000);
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
# cc pbuzz.c -o pbuzz
# ./pbuzz
```
