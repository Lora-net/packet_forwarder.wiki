## Install dependencies
### FTDI Development Library
    sudo apt-get install libftdi-dev
### libmpsse
    cd ~
    wget http://libmpsse.googlecode.com/files/libmpsse-1.3.tar.gz
    tar zxvf libmpsse-1.3.tar.gz
    cd libmpsse-1.3/src
    ./configure --prefix=/usr --disable-python
    make
    sudo make install

## Get source 
    mkdir ~/lora && cd ~/lora
    mkdir exec
    git clone https://github.com/Lora-net/lora_gateway.git
    git clone https://github.com/Lora-net/packet_forwarder.git
## Choose right board
Edit lora_gateway/libloragw/library.cfg to choose right chip and right board.
For 433MHz concentrator example, `CFG_CHIP= sx1301` `CFG_RADIO= sx1255` `CFG_BAND= eu433` `CFG_BRD= ref_1301_433`
## Compile
    # compile low level lib
    cd ~/lora/lora_gateway/libloragw
    make clean all
    # compile gps_pkt_fwd
    cd ~/lora/packet_forwarder/gps_pkt_fwd/
    make clean all
    cp ~/lora/packet_forwarder/gps_pkt_fwd/gps_pkt_fwd ~/lora/exec/

## Configure
    cd ~/lora/exec/
    cp ~/lora/packet_forwarder/gps_pkt_fwd/*.json ~/lora/exec/
Edit `global_conf.json` and `local_conf.json` to the right setting.

## Run
    cd ~/lora/exec/
    sudo ./gps_pkt_fwd   // Run gps_pkt_fwd as superuser is needed

## Non-root Access
    sudo cp ~/lora/lora_gateway/libloragw/99-libftdi.rules /etc/udev/rules.d
    sudo adduser "username" plugdev  // usernmae is pi(Raspberry Pi) or ubuntu (pcduino)
