# Project title:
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

# Folder : Codec2_Encoder_2400_Verilog
Description: This folder contains all the .v and other related files to implement this project.
Link: https://github.com/santhiyaskumar/FPGA_Codec2Encoder/tree/master/Codec2_Encoder_2400_Verilog

## To run the project :
 1. Download all the files under the folder "Codec2_Encoder_2400_Verilog".
 2. Create a new project in Quartus Prime Lite Edition.
 3. Choose the device. 
 4. Add all files to the new project.
 5. Set "codec2_encoder_mode2400.v" as the "Top Level Entity".
 6. Compile and Program the FPGA.








