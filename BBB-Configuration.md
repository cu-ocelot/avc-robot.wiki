## Network configuration

### Ethernet

By default, the BBB Ethernet port may not be enabled.

To enable it, edit `/etc/network/interfaces` and uncomment three lines so it looks like the following:

    ...
    # The primary network interface
    auto eth0
    iface eth0 inet dhcp
    # Example to keep MAC address between reboots
    hwaddress ether DE:AD:BE:EF:CA:xx
    ...

Make sure that the last byte of the MAC address (`:xx`) is dissimilar from any other BBBs in use. MAC address conflicts are _bad_.


### Dynamic DNS

Accessing the BBB over SSH directly via IP address is annoying, because the DHCP-assigned IP address may change during reboots. However, static IPs are inadvisable on the network. The solution is to use a dynamic DNS service to provide a hostname that resolves to the local IP of the BBB.

We use [DuckDNS](https://www.duckdns.org/) to do this. However, the default DuckDNS script will default to the gateway IP of the HTTP request, which will _not_ be the local address of the BBB due to the university network architecture. Therefore, the script is modified to explicitly set the IP:

    LOCALIP=$(hostname -I | awk '{print $1}')
    echo url="https://www.duckdns.org/update?domains=<DOMAIN>&token=<TOKEN>&ip=$LOCALIP" | curl -k -o ~/duckdns/duck.log -K -

where DOMAIN is the subdomain aliased to the BBB, and TOKEN is the DuckDNS token. This retrieves the local IP with `hostname` and sets the IP explicitly in the DuckDNS update query. Additionally, an extra cron job is added, to ensure that the DuckDNS update runs at startup, and the update time is shortened to one minute, so the crontab looks like this:
    
    ...
    */1 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
    @reboot ~/duckdns/duck.sh >/dev/null 2>&1


## Enabling UARTs

#### Using UARTs from the command line

To send a byte literal via the command line, use `stty` to configure the port, and `printf` to send raw data. For example:

    stty -F /dev/ttyO4 raw speed 9600
    printf '%b' '\x254' > /dev/ttyO4

This configures the serial port on `/dev/ttyO4` to a baud rate of 9600, and then sends a byte value of 254. This is helpful when debugging or interfacing with strange peripherals.

To read from a serial port (for instance, to check if a GPS is working), use `screen` or `minicom`. With screen:

    screen /dev/ttyO1 57600

or with minicom

    minicom -b 57600 -o -D /dev/ttyO1

The escape sequence in screen is `Ctrl-a \` and `Ctrl-a z` in minicom.
    
    

