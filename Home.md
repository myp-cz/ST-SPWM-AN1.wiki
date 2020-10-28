# Fórum

http://forum.mypower.cz/viewtopic.php?f=44

# Zadání

* LF měnič - výkonová deska
* * kodl69

* LF měnič - řídící deska
* * zde na gitu

## Požadavky:

Realizace SPWM budiče, 4 výstupní kanály.

## Zvolené komponenty

* MCU pro řízení měniče (s vhodnými vnitřními perifériemi) 
* * STM32G474CE

protože

five fast 12-bit ADCs (5 Msps), seven comparators, six operational amplifiers, seven DAC channels (3 external and 4 internal), an internal voltage reference buffer, a low-power RTC, two general-purpose 32-bit timers, three 16-bit PWM timers dedicated to motor control, seven general-purpose 16-bit timers, and one 16-bit low-power timer, and high resolution timer with 184 ps resolution.

* další komponenty řídící desky
* * lokální zdroj 3V3 pro MCU a IR
* * reference ADC pro MCU
* * budiče IR pro FET H-můstek
* * LED 
* * rozhraní pro teplotní čidla (např. KTY81) 
* * PWM posílený výstup (FET) pro řízení FAN

* komunikace (řídící deska dovnitř/ven)
* * sériová linka, volitelné osazení modulu SDS-STSW který udělá web frontend, MQTT, SNMP atd.
* * http://wiki.merenienergie.cz/index.php/SDSMODUL_STSW
* * http://wiki.merenienergie.cz/index.php/SDSMODUL_STSW_rev3

# Výrobní podklady

* Řídící deska
* * bude k dispozici ve formátu zdrojových souborů Eagle 5.60 tady na repozitáři 
* * firmware pro Eclipse CDT / gcc launchpad 9.3.1, také tady na repozitáři

# licence

Creative Commons.

* * Výroba za úplatu nebo za účelem zisku je ZAKÁZÁNA 
* * _(s vyjímkou původních autorů)_.

Tento projekt je OPEN SOURCE - proto je logické že NEDÁVÁME souhlas s komerčním využitím toho co komunitě zdarma poskytujeme.

# Kontakt

Projekt uvedl do života svým nápadem KODL69.

