This is a module with 5mm three-color LED that can produce any color you want by combing different intensities of Red, Blue and Green.

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/rgb-led.jpg)

Module with SMD LED:

![](https://raw.githubusercontent.com/wiki/sergev/RetroBSD-and-37-Sensor-Kit/binaries/smd-rgb.jpg)

RGB LED example for RetroBSD on Olimex Duinomite board.
LED module is connected to pins D7, D6 and D5 of Duinomite board
(signals RE5, RE6 and RE7 of pic32 chip).

### Shell example using portio
Blink every RGB component in series.

```
# Set signals RE5, RE6 and RE7 as output.
portio -o e5-7
portio -c e5-7

while :
do
    portio -c e5 -s e7
    portio -c e7 -s e6
    portio -c e6 -s e5
done
```

### Shell example using /dev/porte device
Blink every RGB component in series for one second.

```
# Set signals RE5, RE6 and RE7 as output.
echo --------ooo----- > /dev/confe
echo --------000----- > /dev/porte

while :
do
    echo --------100----- > /dev/porte
    sleep 1
    echo --------010----- > /dev/porte
    sleep 1
    echo --------001----- > /dev/porte
    sleep 1
done
```

### C example
Blink every RGB component in series for 100 milliseconds.
```
#include <stdio.h>
#include <sys/ioctl.h>
#include <sys/gpio.h>

#define MASK_D5     (1 << 5)    /* signal RE5 */
#define MASK_D6     (1 << 6)    /* signal RE6 */
#define MASK_D7     (1 << 7)    /* signal RE7 */

int main()
{
    int fd;
    char *devname = "/dev/porta";

    /* Open GPIO driver. */
    fd = open(devname, 1);
    if (fd < 0) {
        perror(devname);
        return -1;
    }

    /* Configure pins as output. */
    ioctl(fd, GPIO_PORTE | GPIO_CONFOUT, MASK_D5 | MASK_D6 | MASK_D7);
    ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D5 | MASK_D6 | MASK_D7);

    for (;;) {
        /* Clear D5, set D7. */
        ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D5);
        ioctl(fd, GPIO_PORTE | GPIO_SET, MASK_D7);
        usleep(100000);

        /* Clear D7, set D6. */
        ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D7);
        ioctl(fd, GPIO_PORTE | GPIO_SET, MASK_D6);
        usleep(100000);

        /* Clear D6, set D5. */
        ioctl(fd, GPIO_PORTE | GPIO_CLEAR, MASK_D6);
        ioctl(fd, GPIO_PORTE | GPIO_SET, MASK_D5);
        usleep(100000);
    }
    return 0;
}
```

To compile and run this program, use:
```
# cc led3.c -o led3
# ./led3
```
