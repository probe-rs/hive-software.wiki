In case you have manufactured a [Hive testrack](https://github.com/probe-rs/hive/wiki), the following guide shows you how to install the software on the raspberry pi to run the Hive software.

# Installing the OS
The Hive testserver is built for use on a headless Raspberry Pi OS. It is recommended to use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to automatically download and flash the OS to your SD-Card.

In the imager, select the 64-Bit Raspberry Pi OS Lite version without desktop environment and flash it to your SD-Card. Using the imager's settings you can already enable ssh and set a strong password / use a certificate for later configuration of the Hive testserver.

Once the SD-Card is inserted boot the Raspberry Pi and login via SSH.

# Installing the Hive testserver

## Prerequisites
There's some tools you need to have installed before being able to run the Hive testserver. First install python and pip to be able to execute the Hive install script:
```sh
sudo apt install python3 python3-pip
```

## Running the Hive installer
The Hive installer is a small CLI program that modifies the basic settings of the Raspberry Pi to make it work with the Hive testserver.

Download the cli script to your Raspberry Pi:
```sh
TODO
```

Setup a Python venv:
```sh
python3 -m venv hive-setup-venv && source hive-setup-venv/bin/activate
```

Install its dependencies:
```sh
pip3 install -r requirements.txt
```

Then run the script as superuser in your venv:
```sh
sudo ./hive-setup-venv/bin/python3 hive_rpi_setup.py install
```

The installer contains a wizard which will guide you through the setup process.
