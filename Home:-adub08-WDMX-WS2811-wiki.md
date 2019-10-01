This is the project home for the WDMX WS2811 controller. 
It's primarily designed for use as a wearable controller. My current software for it is ardunio IDE based, and makes use of the lib_dmx and FastLED libraries . It could in theory be used to support non standard DMX protocols such as DMX1000K and other non-standard, high channel count protocols. 
Photos of use: [Here](https://www.light-innovations.com.au/bring-it-on)

![Hardware Pinout](https://images.squarespace-cdn.com/content/v1/5a9a6dfcaa49a12b3dd00800/1569919422420-IYLSCGV8N4R1DT2QRMK2/ke17ZwdGBToddI8pDm48kDHPSfPanjkWqhH6pl6g5ph7gQa3H78H3Y0txjaiv_0fDoOvxcdMmMKkDsyUqMSsMWxHk725yiiHCCLfrh8O1z4YTzHvnKhyp6Da-NYroOW3ZGjoBKy3azqku80C789l0kT3PXaDTw6fk-7hFv8qtuO9cQCsc0TvODI6VkiZtuEfknLoiRIu-kWfCHsqWGB43w/pinout.png)
![Board Dimensions](https://images.squarespace-cdn.com/content/v1/5a9a6dfcaa49a12b3dd00800/1569919423487-GVTK4FSYKAHIGXTZVSQX/ke17ZwdGBToddI8pDm48kEqxvDBI2Yw4lPihWN-tM4VZw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZamWLI2zvYWH8K3-s_4yszcp2ryTI0HqTOaaUohrI8PIhyeSuS3fjmbo9s0NEzeCOJDmDtFbS8Lg6dWvN7_A8P0/board.png)
Hardware Specs: 
*  Industry Standard wireless solution’s W-DMX header (compatible with internal or external antenna Nano boards & 2.4 or 5.8ghz) 
*  Standard WS2811 digital LEDs (and software upgradable to almost any NRZ [non-return-to-zero] digital LED protocol) • 5v or 7-24v DC input 
*  Battery voltage check mode 
*  Wired DMX input option 
*  Internal Temperature sensor 
*  Wired or Wireless RDM (Not implemented in software) 
*  Full SPI integration with the WDMX module (Not implemented in software) 
*  3 General Purpose digital I/O pins (2 interrupt compatible) with integrated hardware pull-ups & 1 ADC input pin. 
*  2 LED headers (1 of which connects directly to the WDMX module)

Refer to Projects for Improvements to be made. 

