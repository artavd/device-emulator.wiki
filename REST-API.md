Different application services supports different API layers, i.e. started Device Emulator Console application support only features related to emulators and ports controlling and mapping whereas Device Emulator Server supports the same features and additionally some personalization (list of available agents per user, list of available devices, etc).

So we have the following API layers:
* **Navigation API** - methods on this layer are used to identify which functionality is available on specific end-point
* **Layer-1 API** (or Simple API) - methods supported both by agents and server
* **Layer-2 API** (or Extended API) - methods supported only by server
* **Auth API** - methods which used to authentication / authorization / personalization

# Navigation API
| URL | Method | Parameters | Description | 
|-----|--------|------------|-------------|
| /api/devices | GET | | Returns the list of registered devices |
| /api/devices/{name} | GET | | Returns the request device |
| | POST | @Body | Add device from request body to configuration |

# Simple API
## Devices
## Ports
## Dispatch

# Extended API
# Auth API