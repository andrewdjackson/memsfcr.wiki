# MEMS 1.6/1.9 Fault Code Reader and Analyser
## MemsFCR

### Architecture

            --------------------------------
WebView                index.html
                  
            --------------------------------
                       memsdata.js
Websocket            ↑            ↓
Client
            --------------------------------
                     webinterface.go
Websocket            ↑            ↓
Server         ToWebChannel  FromWebChannel
            --------------------------------
                         fcr.go
Fault Code           ↑            ↓
Reader           ECUToFCR     FCRToECU
            --------------------------------
ECU Serial               rosco.go
Comms                ↑            ↓
                   RxECU        TxECU

            =================================

                      Physical ECU or
            Virtual Serial Port -> Memsulator