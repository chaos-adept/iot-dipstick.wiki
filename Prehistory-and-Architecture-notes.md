## Prehistory
Let's imagine you need monitoring of a hot water meter then how could you do develop it?

In order to do it need:
* IoT devices with sensors to collect data
* a Warehouse for the data
* Dashboard with alerts in front of the warehouse

You really don't want to make it over-engineered moreover it should really easy to support.
At the same time, I would like to make it as cheap as you might.

## Requirements
a IoT-Dipstick project is a sample of the development of an approach to monitor and control IoT based on the following ideas in mind.

1. Serverless - because dont want to maintain server infrastructure
1. Frontendless - because dont want to write and maintain a user interface
1. Fieldless - actually it means IoT devices should push data without hub device (except wi-fi router).

## Solution
so How to reach it:
1. Serverless - a cloud in general and cloud functions in particular
1. Frontendless - already presented interfaces around a user like installed software on the phone like Alice from Yandex
1. Fieldless - ESP8266 as a Wi-Fi enabled Arduino friendly board

