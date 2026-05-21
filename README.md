# Introduction

Welcome to the **vRP+ (VisionX)** framework documentation. This covers all server-side API functions, client-side API functions, events, and integrations available to script developers.

## What is vRP+?

vRP+ is a FiveM framework built on top of ESX and the original vRP, extended with VisionX-specific features. It exposes two primary interfaces:

| Interface   | Side   | Access                          |
| ----------- | ------ | ------------------------------- |
| `vRP`       | Server | `exports["vrp"]:getvRP()`       |
| `vRPClient` | Client | `exports["vrp"]:getvRPClient()` |

## Quick Import

```lua
-- Server-side
vRP = exports["vrp"]:getvRP()
-- OR OLD STYLE - NOT Recommended
local Tunnel = module("vrp", "lib/Tunnel")
local Proxy = module("vrp", "lib/Proxy")
local vRP = Proxy.getInterface("vRP")

-- Client-side
vRPclient = exports["vrp"]:getvRPClient()
```

## Sections

* [Server API](server-api/) — All server-side `vRP.*` functions
* [Client API](client-api/) — All client-side `vRPClient.*` functions and events
* [ESX Integration](esx-integration/) — ESX `xPlayer` methods and callbacks
* [MySQL](esx-integration/mysql.md) — Database operations (MySQL & oxmysql)
* [Utilities](utilities/) — Proxy, Tunnel, globals, and helpers
