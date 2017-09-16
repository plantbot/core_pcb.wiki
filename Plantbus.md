This page explains the Plantbot expansion header that can be used to develop shields (also called Plantbus). This is only meant as a rough outline (for now) and will be expanded with more information as time moves on.

The header has 18 pins, arranged in two rows using standard connectors with 100 mil (2.45mm) between two pins. They carry everything required to develop shields for the Plantbot core (which is required to get full functionality :sweat_smile: )

![](https://i.imgur.com/yRihN39.png)

1. GPIO from the ESP chip
2. 3V3 line which is slept
3. GPIO from the ESP chip
4. 3V3 line which is slept
5. GPIO from the ESP chip
6. Permanent 3V3 line. Avoid drawing too much power from this
7. GPIO from the ESP chip
8. Permanent 3V3 line. Avoid drawing too much power from this
9. GPIO from the ESP chip
10. 5V line only carrying power when external PSU is connected (USB in most cases)
11. GPIO from the ESP chip 
12. R/W sleep state
13. GPIO from the ESP chip
14. Ground pin
15. Core PCB microcontroller reset pin
16. I²C data line
17. Ground pin
19. I²C clock linet pin
1. I²C data line
1. Ground pin
1. I²C clock line