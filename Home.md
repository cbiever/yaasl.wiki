# Installation

There are two setups, one for development or evaluation, and one that is more suitable for production environments.

## Setup for development/evaluation

Precondition: install and run the server part of Yaasl ([Yaasl backend](https://github.com/cbiever/yaasl-server)) with the **-Pdemo** flag.

*  setup a reverse proxy
*  clone the project: git clone https://github.com/cbiever/yaasl
*  run: npm install
*  run: ember serve

## Setup for production

*  setup a database (e.g. Postgresql or MySQL) that is supported by Hibernate