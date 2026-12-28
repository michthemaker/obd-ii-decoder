
# UDS Service Identifiers (SIDs)

## Diagnostic and Communications Management

| UDS SID (Request) | UDS SID (Response) | Service Name | Details |
|---|---|---|---|
| `0x10` | `0x50` | DiagnosticSessionControl | Control which UDS services are available |
| `0x11` | `0x51` | ECUReset | Reset the ECU (hard reset, key off, soft reset) |
| `0x27` | `0x67` | SecurityAccess | Enable use of security-critical services via authentication |
| `0x28` | `0x68` | CommunicationControl | Turn sending/receiving of messages on/off in the ECU |
| `0x29` | `0x69` | Authentication | Enable more advanced authentication vs. 0x27 (PKI-based exchange) |
| `0x3E` | `0x7E` | TesterPresent | Send a heartbeat periodically to remain in the current session |
| `0x83` | `0xC3` | AccessTimingParameter | View/modify timing parameters used in client/server communication |
| `0x84` | `0xC4` | SecuredDataTransmission | Send encrypted data via ISO 15764 (Extended Data Link Security) |
| `0x85` | `0xC5` | ControlDTCSetting | Enable/disable detection of errors |
| `0x86` | `0xC6` | ResponseOnEvent | Request that an ECU processes a service request if an event happens |
| `0x87` | `0xC7` | LinkControl | Set the baud rate for diagnostic access |

## Data Transmission

| UDS SID (Request) | UDS SID (Response) | Service Name | Details |
|---|---|---|---|
| `0x22` | `0x62` | ReadDataByIdentifier | Read data from targeted ECU (e.g. VIN, sensor data values) |
| `0x23` | `0x63` | ReadMemoryByAddress | Read data from physical memory |
| `0x24` | `0x64` | ReadScalingDataByIdentifier | Read information about how to scale data identifiers |
| `0x2A` | `0x6A` | ReadDataByPeriodicIdentifier | Request ECU to broadcast sensor data at slow/medium/fast/stop rate |
| `0x2C` | `0x6C` | DynamicallyDefineDataIdentifier | Define data parameter for use in 0x22 or 0x2A dynamically |
| `0x2E` | `0x6E` | WriteDataByIdentifier | Program specific variables determined by data parameters |
| `0x3D` | `0x7D` | WriteMemoryByAddress | Write information to the ECU's memory |

## Diagnostic Trouble Codes (DTCs)

| UDS SID (Request) | UDS SID (Response) | Service Name | Details |
|---|---|---|---|
| `0x14` | `0x54` | ClearDiagnosticInformation | Delete stored DTCs |
| `0x19` | `0x59` | ReadDTCInformation | Read stored DTCs, as well as related information |

## Input/Output Control

| UDS SID (Request) | UDS SID (Response) | Service Name | Details |
|---|---|---|---|
| `0x2F` | `0x6F` | InputOutputControlByIdentifier | Gain control over ECU analog/digital inputs/outputs |

## Routine Control

| UDS SID (Request) | UDS SID (Response) | Service Name | Details |
|---|---|---|---|
| `0x31` | `0x71` | RoutineControl | Initiate/stop routines (e.g. self-testing, erasing of flash memory) |

## Upload/Download

| UDS SID (Request) | UDS SID (Response) | Service Name | Details |
|---|---|---|---|
| `0x34` | `0x74` | RequestDownload | Start request to add software/data to ECU (including location/size) |
| `0x35` | `0x75` | RequestUpload | Start request to read software/data from ECU (including location/size) |
| `0x36` | `0x76` | TransferData | Perform actual transfer of data following use of 0x74/0x75 |
| `0x37` | `0x77` | RequestTransferExit | Stop the transfer of data |
| `0x38` | `0x78` | RequestFileTransfer | Perform a file download/upload to/from the ECU |

## Negative Response

| UDS SID (Response) | Service Name | Details |
|---|---|---|
| `0x7F` | NegativeResponse | Sent with a Negative Response Code when a request cannot be handled |
