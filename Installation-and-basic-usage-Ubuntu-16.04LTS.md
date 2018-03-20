* Dependencies

for python3

```bash
pip3 install uavcan crcmod
```
for python2.7

```bash
pip2 install uavcan crcmod
```

* Download arm-none-eabi-gcc 6.3.1 and add it to the PATH and restart the system

* Clone gihub repo and update the submodules recursively

* To compile exmpales/driver_invensens for board com.hex.flow_1.0

```bash
cd examples/driver_invensens
BOARD_DIR=boards/com.hex.flow_1.0/ make
```