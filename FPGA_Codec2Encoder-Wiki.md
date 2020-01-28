Welcome to the FPGA_Codec2Encoder wiki!

# Project Title:
Hardware Implementation of low-bit rate Codec, Codec2 in Verilog RTL on Cyclone IV FPGA.

# Project Description:
Codec2 is an open-source and patent-free audio codec that operates at a compressed lowest bit rate at the publication date of this work. The current implementation is in C and can be run on microprocessors. In this project, we implemented a Codec2 encoder operating at 2400 bits/s in Verilog RTL and mapped to Terasic's DE2-115 prototyping board with Cyclone IV FPGA. 

# Aim : 
1. Develop the Codec2 encoder in Verilog RTL using the Quartus tool and program it to Cyclone IV FPGA.
2. Test the FPGA_Codec2Encoder with speech input data from the male and female samples, hts1a.raw and hts2a.raw respectively.
3. Record the encoded bits and verify against the encoded bits from the software version to report the bit error rate per frame.
4. Compare the speed of the FPGA_Codec2Encoder running on FPGA to the Codec2 encoder software implementation on RaspberryPi.

# Project Specification :
**Hardware Description Language**: Verilog \
**Number representation**:         32-bit fixed-point, 80-bit fixed-point\
**Development Tool**:              Quartus Prime Lite Edition 16.1\
**FPGA Board**:                    Altera De2-115\
**FPGA**:                          Cyclone IV FPGA\
**Device**:                        EP4CE115F29C7\
**Top-level Entity**:              codec2_encoder_mode2400.v 

# Top Module : codec2_encoder_mode2400.v \
**Description **: This module encodes 3 seconds of speech data (150 frames) into 7200 bits. \
**Inputs **: hts1a.raw / hts2a.raw (https://svn.code.sf.net/p/freetel/code/codec2/branches/0.8/raw/) \
The .raw file has a 3 second of speech data. Speech data are processed in terms of FRAMEs, and the time interval of each FRAME is 20ms with 160 samples in 16-bit signed short data format. So, the .raw file has 150 FRAMEs. The data from each frame are written to .mif files in 32-bit fixed-point representation. So,150 on-chip RAMs are created using Quartus's IP Catalog tool and initialized using the corresponding frames. 

The .mif files for hts1a.raw can be downloaded from https://github.com/santhiyaskumar/FPGA_Codec2Encoder/tree/master/RAM_hts1a

The .mif files for hts2a.raw can be downloaded from 
https://github.com/santhiyaskumar/FPGA_Codec2Encoder/tree/master/RAM_hts2a

**Outputs**: The output from the Verilog encoder module should be 7200 bits, however, the I/O pins are limited to 529, we record the outputs in terms of 10 frames at a time. 

Signal Tap Logic Analyser to test the encoded-bits output and the outputs are exported and stored in a text file.
Later, using the prepareWriteBitsContent() and writeBitsToFile() from https://github.com/santhiyaskumar/FPGA_Codec2Encoder/blob/master/Utilities.cpp, we create a .bit file.

This .bit file will be decoded using a software version of the Codec2 decoder on RaspberryPi to hear the final spoken data (raw file). The .raw files are converted to .wav files using "Switch Sound File Converter".
https://github.com/santhiyaskumar/FPGA_Codec2Encoder/tree/master/Speech_files has all the .raw and .wav output files. (Refer the description of the folder "Speech Files" below.)

Linux Command : ./src/c2dec 2400 hts1a_c2_verilog.bit hts1a_c2_Verilog.raw 
(Check out the Codec2 Github project https://svn.code.sf.net/p/freetel/code/codec2/branches/0.8/  \
Follow the steps in this README to install and run the Codec2 software in Windows/ Linux system.)

# Folder : Codec2_Encoder_2400_Verilog
**Description**: This folder contains all the .v and other related files to implement this project.
Link: https://github.com/santhiyaskumar/FPGA_Codec2Encoder/tree/master/Codec2_Encoder_2400_Verilog

## To run the project :
 1. Download all the files under the folder "Codec2_Encoder_2400_Verilog".
 2. Create a new project in Quartus Prime Lite software.
 3. Choose the device. 
 4. Add all files to the new project.
 5. Set "codec2_encoder_mode2400.v" as the "Top Level Entity".
 6. Compile and Program the FPGA.

# Folder: Speech Files
hts1a_c2_2400.raw and hts2a_c2_2400.raw are the Codec2 speech outputs from the software version of Codec2 executed on ARM processor in RaspberryPi 2.

hts1a_c2_verilog.raw and hts1a_c2_verilog.raw are the Codec2 speech outputs from the software version where the encoded bits are from the hardware implementation of Codec2 Encoder in Verilog synthesized on Cyclone IV FPGA.

hts1a_c2_2400.wav,hts2a_c2_2400.wav, hts1a_c2_verilog.wav, and hts1a_c2_verilog.wav are the corresponding .wav files for the .raw mentioned above. \
**Link**: https://github.com/santhiyaskumar/FPGA_Codec2Encoder/tree/master/Speech_files

# File : Utilities.cpp
**Description**: Has all the CPP helper functions written while implementing this project. Example - Decimal to 32-bit fixed point, creating .mif files, functions of the mathematical and trigonometric operations, etc. \
**Link**: https://github.com/santhiyaskumar/FPGA_Codec2Encoder/blob/master/Utilities.cpp
















