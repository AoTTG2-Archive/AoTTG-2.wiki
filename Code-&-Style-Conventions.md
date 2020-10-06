## Photon Networking

#### PhotonView.RPC
Do **not** use a hardcoded string for PhotonView.RPC, instead make use of nameof(methodRpc). Using nameof allows us to easily see which methods are used and makes renaming RPCs easier.

Invalid
`photonView.RPC("MethodRpc"`

Valid
`photonView.RPC(nameof(MethodRpc)`