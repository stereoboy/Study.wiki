## Contents

## Lectures
* "FPGA 강의"
  * https://blog.naver.com/PostView.nhn?blogId=ansdbtls4067&logNo=221238865180&parentCategoryNo=&categoryNo=&viewDate=&isShowPopularPosts=false&from=postView

* https://blog.naver.com/chacagea/221745783425

* Verilog and ModelSim
  * https://youtube.com/playlist?list=PLieE0qnqO2kSZPQPMk8Vf1Rn_dAfRBs2-
## HW
### Xilinx

### Digilent Nexys A7
* https://reference.digilentinc.com/reference/programmable-logic/nexys-a7/start
* Comments
  > The only difference between the Nexys A7 and Nexys 4 DDR is the addition of the Nexys A7-50T variant of the Nexys A7, which has a smaller gate array. The Nexys A7-100T variant is functionally identical to the Nexys 4 DDR.


### Digilent Zybo Z7-20: Zynq-7000 ARM/FPGA SoC Development Board
* https://reference.digilentinc.com/reference/programmable-logic/zybo-z7/start
* Buy
  * https://www.devicemart.co.kr/goods/view?no=1377333
  * https://www.devicemart.co.kr/goods/view?no=1383612
#### Blogs
* https://blog.naver.com/no1_devicemart/221895210415
* https://blog.naver.com/chacagea/221745783425

### Memos
* Clock 관련
  * 보드의 CLK 주파수는 고정된 값이다. 각 보드 업체의 Reference Guide의 Spec을 확인하자.
  * CLK 쪼개기 같은 함수를 Xilinx IP에서 제공한다. 이것은 C언어의 라이브러리 같은 기능인듯하다. <- 공부를 더 하자
    * Clocking Wizard v6.0 LogiCORE IP Product Guide
      * https://www.xilinx.com/support/documentation/ip_documentation/clk_wiz/v6_0/pg065-clk-wiz.pdf