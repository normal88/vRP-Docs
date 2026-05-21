# Proxy & Tunnel

vRP+ exposes its interfaces via exports, Proxy, and Tunnel — three ways for other resources to access the `vRP` and `vRPClient` objects.

---

## Recommended: exports

The cleanest approach for modern resources.

```lua
-- Server-side (in any resource)
vRP = exports["vrp"]:getvRP()

-- Client-side (in any resource)
vRPclient = exports["vrp"]:getvRPClient()
```

---

## Proxy

`Proxy` wraps the export call and is typically used inside vRP's own modules.

```lua
-- Server
local vRP = Proxy.getInterface()

-- or bind (returns same thing)
local vRP = Proxy.bindInterface()
```

```lua
-- Client
local vRPClient = Proxy.getInterface()
```

---

## Tunnel

`Tunnel` is the IPC communication system used for server ↔ client method calls. It's compatible with both vRP+ style and the legacy dunko vRP protocol.

```lua
-- Server: get a tunnel interface to call client-side methods
local vRPClient = Tunnel.getInterface("vRP", "myResource:server")

-- Client: bind an interface so the server can call its methods
Tunnel.bindInterface("vRP", vRPClientImpl)
```

> For new resources, use the **exports** approach. Tunnel is mainly used internally and for backwards compatibility with old vRP scripts.

---

## Compatibility

Resources listed in `OldCompatScripts` in the framework config automatically use the legacy dunko tunnel protocol, so existing old vRP scripts continue to work without modification.
