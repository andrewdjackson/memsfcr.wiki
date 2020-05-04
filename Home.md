# MEMS 1.6/1.9 Fault Code Reader and Analyser
## MemsFCR

### Architecture
```mermaid
sequenceDiagram
WebView ->> websocket: onmessage
websocket ->> webinterface.go : wsHandler
webinterface.go-->> fcr.go: FromWebChannel
fcr.go-->> rosco.go: FCRToECU channel
rosco.go-->> serialPort: TxECU channel
serialPort-->>ECU: byte array
ECU-->>ECU: execute command
ECU-->>serialPort: byte array
serialPort-->>rosco.go: RxECU channel
rosco.go-->>fcr.go: ECUToFCR channel
fcr.go-->>webinterface.go: ToWebChannel
webinterface.go->>websocket : sendToWeb()
websocket->>WebView:onmessage
```

@startuml
skinparam monochrome true
Alpha -> Bravo
Bravo -> Alpha
@enduml