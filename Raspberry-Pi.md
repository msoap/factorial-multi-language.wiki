## Hardware:

[Raspberry Pi 700MHz](http://www.raspberrypi.org)

    Processor	: ARMv6-compatible processor rev 7 (v6l)
    BogoMIPS	: 697.95
    Features	: swp half thumb fastmult vfp edsp java tls
    CPU implementer	: 0x41
    CPU architecture: 7
    CPU variant	: 0x0
    CPU part	: 0xb76
    CPU revision	: 7

    Hardware	: BCM2708
    Revision	: 000f

## Report:

### versions:

  * C: gcc (Debian 4.6.3-14+rpi1) 4.6.3
  * CoffeeScript: 1.6.3
  * Go: 1.0.2
  * awk: 4.0.1
  * lua: 5.1.5
  * luajit: 2.0.0-beta11
  * node.js: 0.10.16
  * perl: 5.14.2
  * php: 5.4.4-14+deb7u4
  * python: 2.7.3
  * python3: 3.2.3
  * ruby: 1.9.3p194


### raw data:

    C: 58.706 sec for 50000000 = 851704.558 rps
    C gcc -O1: 28.385 sec for 50000000 = 1761467.807 rps
    C gcc -O2: 14.736 sec for 50000000 = 3393019.487 rps
    CoffeeScript: 11.867 sec for 1000000 = 84268.929 rps
    Go: 190.438 sec for 150000000 = 787659.787 rps
    awk: 8.278 sec for 100000 = 12080.264 rps
    gawk: 10.455 sec for 100000 = 9565.122 rps
    lua: 15.232 sec for 1000000 = 65653.217 rps
    luajit: 1.923 sec for 1000000 = 520060.556 rps
    node.js: 9.958 sec for 1000000 = 100420.541 rps
    perl: 198.230 sec for 1000000 = 5044.657 rps
    php: 81.784 sec for 1000000 = 12227.340 rps
    python: 145.636 sec for 2000000 = 13732.882 rps
    python3: 234.588 sec for 2000000 = 8525.575 rps
    ruby: 63.771 sec for 1000000 = 15681.145 rps


### report all:

![Chart for all](https://chart.googleapis.com/chart?cht=bhs&chs=700x305&chd=t%3A1761467%2C851704%2C787659%2C520060%2C100420%2C84268%2C65653%2C15681%2C13732%2C12227%2C12080%2C9565%2C8525%2C5044&chco=4d89f9&chbh=15&chds=0,1761467.80716775&chxt=x,y,r&chxl=1%3A%7Cperl%7Cpython3%7Cgawk%7Cawk%7Cphp%7Cpython%7Cruby%7Clua%7CCoffeeScript%7Cnode.js%7Cluajit%7CGo%7CC%7CC%20gcc%20-O1%7C2%3A%7C5044%20rps%7C8525%20rps%7C9565%20rps%7C12080%20rps%7C12227%20rps%7C13732%20rps%7C15681%20rps%7C65653%20rps%7C84268%20rps%7C100420%20rps%7C520060%20rps%7C787659%20rps%7C851704%20rps%7C1761467%20rps%7C0%3A%7C0%20%25%7C10%20%25%7C20%20%25%7C30%20%25%7C40%20%25%7C50%20%25%7C60%20%25%7C70%20%25%7C80%20%25%7C90%20%25%7C100%20%25)

### report fast:

![Chart for fast](https://chart.googleapis.com/chart?cht=bhs&chs=700x145&chd=t%3A1761467%2C851704%2C787659%2C520060%2C100420%2C84268&chco=4d89f9&chbh=15&chds=0,1761467.80716775&chxt=x,y,r&chxl=1%3A%7CCoffeeScript%7Cnode.js%7Cluajit%7CGo%7CC%7CC%20gcc%20-O1%7C2%3A%7C84268%20rps%7C100420%20rps%7C520060%20rps%7C787659%20rps%7C851704%20rps%7C1761467%20rps%7C0%3A%7C0%20%25%7C10%20%25%7C20%20%25%7C30%20%25%7C40%20%25%7C50%20%25%7C60%20%25%7C70%20%25%7C80%20%25%7C90%20%25%7C100%20%25)

### report other:

![Chart for other](https://chart.googleapis.com/chart?cht=bhs&chs=700x185&chd=t%3A65653%2C15681%2C13732%2C12227%2C12080%2C9565%2C8525%2C5044&chco=4d89f9&chbh=15&chds=0,65653.2173424812&chxt=x,y,r&chxl=1%3A%7Cperl%7Cpython3%7Cgawk%7Cawk%7Cphp%7Cpython%7Cruby%7Clua%7C2%3A%7C5044%20rps%7C8525%20rps%7C9565%20rps%7C12080%20rps%7C12227%20rps%7C13732%20rps%7C15681%20rps%7C65653%20rps%7C0%3A%7C0%20%25%7C10%20%25%7C20%20%25%7C30%20%25%7C40%20%25%7C50%20%25%7C60%20%25%7C70%20%25%7C80%20%25%7C90%20%25%7C100%20%25)
