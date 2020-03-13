# Welcome to the Home Assistant Sunspec Intergation wiki!

Follow the instructions below:

## Install python3

`sudo apt-get install python3-pip python3-dev python3-venv`

`sudo apt-get install autoconf libssl-dev libxml2-dev libxslt1-dev libjpeg-dev libffi-dev libudev-dev zlib1g-dev pkg-config`


## Install Home Assistant

`git clone https://github.com/fcdvr/core.git`

`git remote add upstream https://github.com/fcdvr/core.git`

`python3.7 -m venv homeassistant-venv`

`source homeassistant-venv/bin/activate`

`./script/setup `

## Install pysunspec
Im homeassistant-venv

`pip install wheel`

`pip install git+https://github.com/sunspec/pysunspec.git`


https://pysunspec.readthedocs.io/en/latest/pysunspec.html#interacting-with-a-sunspec-device


# Motivation

https://github.com/erikarenhill/solaredge-modbus-hass
https://stoborblog.wordpress.com/2017/03/11/sunspec-solar-viewer-fronius-modbus/


# References

## My specific inverter support

https://www.solaredge.com/sites/default/files/sunspec-implementation-technical-note.pdf
https://www.solaredge.com/sites/default/files/solaredge-communication_options_application_note_v2_250_and_above.pdf

## Modbus

https://www.instructables.com/id/Read-and-write-from-serial-port-with-Raspberry-Pi/
