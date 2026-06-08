#ERROR LOG 01 :

To run synthesis I used the command ,
 'python3 -m openlane --flow Classic --to synthesis config.json'
 but after this run I did not found any STA report in my runs.

#FIX APPLIED 01 :
 
Then to fix this I ran my synthesis using following steps,
 
step-1: cd OpenLane
step-2: make mount
step-3: to run synthesis only I opened the interactive OpenRoad shell loading synthesis-gpu design
using this link as command source "https://armleo-openlane.readthedocs.io/en/latest/docs/source/advanced_readme.html"
step-4: ./flow.tcl -interactive -design synthesis-gpu -tag synthesis_tiny_gpu_run
step-5: run_synthesis (inside the shell)
step-6: exit

#CONFIRMATION 01

I have found my STA log inside logs .



#ERROR LOG 02

% run_synthesis
[STEP 1]
[INFO]: Running Synthesis (log: designs/synthesis-gpu/runs/RUN_2026.06.02_13.23.17/logs/synthesis/1-synthesis.log)...
[ERROR]: during executing yosys script /openlane/scripts/yosys/synth.tcl
[ERROR]: Log: designs/synthesis-gpu/runs/RUN_2026.06.02_13.23.17/logs/synthesis/1-synthesis.log
[ERROR]: Last 10 lines:

2. Generating Graphviz representation of design.
Writing dot description to `/openlane/designs/synthesis-gpu/runs/RUN_2026.06.02_13.23.17/tmp/synthesis/hierarchy.dot'.
Dumping module gpu to page 1.

3. Executing HIERARCHY pass (managing design hierarchy).

3.1. Analyzing design hierarchy..
ERROR: Module `\core' referenced in module `\gpu' in cell `\cores[1].core_instance' is not part of the design.
child process exited abnormally

[ERROR]: Creating issue reproducible...
[INFO]: Saving runtime environment...

#ROOT CAUSE 02
# I wrote wrong config file .I did not add all the rtl files to the directory except the top module rtl file.


#FIX APPLIED 02
#Added all the rtl files to the directory in config file



#CONFIRMATION 02

"DESIGN_NAME": "gpu",

"VERILOG_FILES": [
     "/home/ztoishee/work/tinygpu_verilog/alu.v"
     "/home/ztoishee/work/tinygpu_verilog/controller.v",
     "/home/ztoishee/work/tinygpu_verilog/core.v",
	 "/home/ztoishee/work/tinygpu_verilog/dcr.v",
     "/home/ztoishee/work/tinygpu_verilog/decoder.v",
     "/home/ztoishee/work/tinygpu_verilog/fetcher.v",
     "/home/ztoishee/work/tinygpu_verilog/dispatch.v",
     "/home/ztoishee/work/tinygpu_verilog/lsu.v"
     "/home/ztoishee/work/tinygpu_verilog/gpu.v",
     "/home/ztoishee/work/tinygpu_verilog/registers.v",
     "/home/ztoishee/work/tinygpu_verilog/pc.v",
     "/home/ztoishee/work/tinygpu_verilog/scheduler.v"
],
"CLOCK_PORT": "clk",
"CLOCK_PERIOD": 20,
"PDK": "sky130A",
"STD_CELL_LIBRARY": "sky130_fd_sc_hd",
"SYNTH_STRATEGY": "AREA 0",
"MAX_FANOUT_CONSTRAINT": 10






#ERROR LOG 03

While checking if Flip-flops are  present I used the following command :

FFS=$(grep -c 'sky130_fd_sc_hd__dff' "$NETLIST" 2>/dev/null || echo 0)
[ "$FFS" -gt 0 ] \
  && echo "[PASS] Flip-flops mapped: $FFS" \
  || echo '[FAIL] No flip-flops — CLOCK_PORT may be wrong'
I ran the echo flipflip command but i got it failed thopugh in stat i had found ff do i discovered it was was named 
as dff it was named by dfxtp so wrote the command differently also checked on pdk that this ff exixts.


#ROOT CAUSE 03

The flipflop cells  'sky130_fd_sc_hd__dff' were not present in my netlist.In stead of that the flipflip cell that was present in my netlist was 'sky130_fd_sc_hd__dfxtp'



#FIX APPLIED 03

I modified the check command with the flipflip cell that exists in my netlist


#CONFIRMATION 03

Then I passed the check and it showed me there are 2208 flipflops in my design. 




