Vivado Anleitungen:
-https://docs.xilinx.com/v/u/2015.1-English/ug901-vivado-synthesis
-http://islab.soe.uoguelph.ca/sareibi/TEACHING_dr/XILINX_VIVADO_dr/HLS_dr/ug871-vivado-high-level-synthesis-tutorial-2016.pdf

Free RTOS Befehlsübersicht:
-https://docs.aws.amazon.com/de_de/freertos/latest/userguide/dev-guide-freertos-kernel.html

Overleaf: 
-https://de.overleaf.com/project/656c4b650b38f6fa8f4d3502

CAE_Login
-https://elearning.oth-regensburg.de/pluginfile.php/322301/mod_resource/content/1/Linux_CAE_Login.pdf

Anleitung FreeRTOS:
https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842141/FreeRTOS


[DRC UCIO-1] Unconstrained Logical Port: 3 out of 3 logical ports have no user assigned specific location constraint (LOC). This may cause I/O contention or incompatibility with the board power or connectivity affecting performance, signal integrity or in extreme cases cause damage to the device or the components to which it is connected. To correct this violation, specify all pin locations. This design will fail to generate a bitstream unless all logical ports have a user specified site LOC constraint defined.  To allow bitstream creation with unspecified pin locations (not recommended), use this command: set_property SEVERITY {Warning} [get_drc_checks UCIO-1].  NOTE: When using the Vivado Runs infrastructure (e.g. launch_runs Tcl command), add this command to a .tcl file and add that file as a pre-hook for write_bitstream step for the implementation run.  Problem ports: diff_clock_rtl_clk_n, diff_clock_rtl_clk_p, and reset_rtl.

- https://github.com/Xilinx/embeddedsw/blob/master/ThirdParty/bsp/freertos10_xilinx/examples/freertos_intr_example.c

CPU-CPU Kommunikation
-https://medium.com/@caglayandokme/a-shared-bram-example-with-microblaze-and-zynq-soc-949495b5f540








FUER Nächste WOCHE: CPU-CPU Kommunikation entweder ueber IP-Core mutex&mailbox oder so https://www.freertos.org/2020/02/simple-multicore-core-to-core-communication-using-freertos-message-buffers.html