# Contents





# References
* UG1198: Revision Control Systems v2016.3
  * https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_3/ug1198-vivado-revision-control-tutorial.pdf
* [`Digilent/digilent-vivado-scripts`: README of `https://github.com/Digilent/digilent-vivado-scripts`](https://github.com/Digilent/digilent-vivado-scripts/tree/fd7ce6be4a1b3883c819d3c633d95b8ed5d0c210)
* [`FPGA Developer`: Version control for Vivado projects](https://www.fpgadeveloper.com/2014/08/version-control-for-vivado-projects.html/)
* [Xilinx SDK: Working with Git](https://www.xilinx.com/html_docs/xilinx2018_2/SDK_Doc/SDK_tasks/sdk_working_with_git.html?hl=git)

# Overview
* Vivado에서 너무나 여러가지 파일들을 사용하고 자동생성되는 Contents가 많기 때문에 어렵다.
* 기본적으로 TCL을 사용하여 자동 생성할 수 있는 것들은 Version Control을 하지 않는다.
* Vivado에서 현재 프로젝트의 상태를 TCL script로 생성해주는 메뉴가 있다.
  * `File -> Project -> Write Tcl`
  * `File -> Export -> Export Block Design`
  * 하지만 이 마저도 제대로 동작하지 않거나 수정이 필요하다.
* Digilent가 만든 Script Set이 존재한다.
* Xilinx SDK와 HLS의 관리에 대해서는 적절한 레퍼런스가 없다. digilent사의 예제에서도 제대로된 것이 없다.
# TCL
* Enter Tcl Console from terminal: 
  * `/home/jylee/work2/Xilinx/Vivado/2018.2/bin/vivado -mode tcl`
* Cmdline Tcl Run
  * `/home/jylee/work2/Xilinx/Vivado/2018.2/bin/vivado -mode batch  -source build.tcl`
## TCL Q&A
* Vivado - Can I source a Tcl script and also pass command line arguments to the script?
  * https://www.xilinx.com/support/answers/62015.html
* Vivado - How do you pass the argv/argc to TCL in the Vivado command line mode?
  * https://www.xilinx.com/support/answers/56501.html

# Version Control using Digilent Scripts
## Creating a New Project
* https://github.com/Digilent/digilent-vivado-scripts/tree/master#2-creating-a-new-project
## Creating a Repo from a Local Project
* https://github.com/Digilent/digilent-vivado-scripts/tree/master#3-creating-a-repo-from-a-local-project

## Version Control for Xilinx SDK (2018.2)