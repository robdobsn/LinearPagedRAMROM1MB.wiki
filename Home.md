# The 1MB Linear/Paged RAM/ROM for RC2014

![1MB Linear/Paged RAM/ROM](https://github.com/robdobsn/LinearPagedRAMROM1MB/blob/master/Media/20200329%20LinearPagedRamRomV3.jpg)

> Please remember that this is a [Hobby Project](This-Is-A-Hobby-Project)  
>[The discussion forum](https://discourse.robdobson.com/) is a great place to share problems and ideas and just chat about experiences with the memory board and BusRaider too if you have one.

## Key Features and Facts

### Jumpers
* It is recommended that you install the PAGE jumper on this board - see note below about the PAGE jumper
* The Linear/Paged jumper should be set into Paged position if you are using RomWBW and Linear position if using a Z180 with its extended addressing mode. If you are using BusRaider along with this card then you can set the jumper into Linear position as the BusRaider software can control the linear/paged function based on the machine you are emulating.
* The RAM/ROM jumper should be set into the appropriate position for the chip you are using in socket U1. All three of the RAM/ROM jumpers should be either in the RAM position (when using AS6C4008-55SIN) or ROM position (SST39SF040-70-4C-PHE).

> The PAGE jumper MUST be in place on this board or a similar jumper must be in place on another board in your system. The PAGE line on the RC2014 PRO bus is used to disable this memory board. Since this line is active low and (open-drain or open-collector)[https://www.maximintegrated.com/en/glossary/definitions.mvp/term/Open-drain/gpk/1174] it needs to be pulled-up using a resistor. The PAGE link on this board enables a pull-up resistor (R3 10K) to perform this function. It is advisable to only have one pull-up resistor enabled on a bus line because each resistor forces the circuitry which pulls the line down to work harder. Since I'm using a 10K resistor it would still work fine with two or three such resistors pulling up (probably rather more actually) but it is good practice not to have too many.

### Addresses

To support memory paging (sometimes called banking) the IO mapping is as follows:

| IO Addresses  | Bit(s)      | Function      |
| ------------- | ------------- | ------------- |
| 0x78 .. 0x7b  | 7 .. 0 | 74HCT670 register write access - write into 74HCT670 register-file chips |
| 0x7c .. 0x7d  | 0 | 74HCT670 read enable latch - enables the outputs from 74HCT670 chips |
| 0x7e .. 0x7f  | 0 | Forced page mode (when Paged/Linear jumper set to Linear) |

# Building and Testing the Board

[This build video](https://www.youtube.com/watch?v=PBzkSWQK_ao) takes you through the entire construction of the board.

If you have a BusRaider you can use [the memory test feature](https://github.com/robdobsn/PiBusRaider/wiki/Memory-Test)