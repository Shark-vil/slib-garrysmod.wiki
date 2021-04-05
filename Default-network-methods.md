# SNet
This library implements simplified creation of network variables.

## Comparison
Gmod standard net library:
```lua
if SERVER then
   util.AddNetworkString('sv_custom_function_call')
   util.AddNetworkString('cl_custom_function_call')

   net.Receive('sv_custom_function_call', function(len, ply)
      if not ply:IsAdmin() and not ply:IsSuperAdmin() then return end

      local text = net.ReadString()
      local done = net.ReadBool()
      if done and text == 'ok' then
         net.Start('cl_custom_function_call')
         net.WriteString('Hello ' .. ply:Nick())
         net.Send(ply)
      end
   end)
else
   net.Start('sv_custom_function_call')
   net.WriteString('ok')
   net.WriteBool(true)
   net.SendToServer()

   net.Receive('cl_custom_function_call', function()
      local text = net.ReadString()
      MsgN('Result: ' .. text)
   end)
end
```
SNet library:
```lua
if SERVER then
   -- Hook registration with built-in admin check
   snet.Callback('sv_custom_function_call', function(ply, text, done)
      if done and text == 'ok' then
         snet.Invoke('cl_custom_function_call', ply, 'Hello ' .. ply:Nick())
      end
   end).Protect().Register()
else
   snet.InvokeServer('sv_custom_function_call', 'ok', true)

   snet.RegisterCallback('cl_custom_function_call', function(ply, text)
      MsgN('Result: ' .. text)
   end)
end
```

## Methods
### Registration
**Simple registration:**

```lua
snet.RegisterCallback(nethook_name, function(player, arguments...))
```
similarly:
```lua
snet.Callback(nethook_name, function(player, arguments...)).Register()
```
Clarification: on the client, "player" will always return the LocalPLayer().

***

**Checked for administrator:**

```lua
snet.Callback(nethook_name, function(player, arguments...))
.Protect().Register()
```

***

**Validated:**

```lua
snet.Callback(nethook_name, function(player, arguments...))
.Validator(function(request_id, nethook_name, player, arguments...)).Register()
```
There is a built-in validator that guarantees delivery of an entity, even if it is not on the client yet. When using this validator, the entity must always be passed as the first argument.

Example:
```lua
-- Client only
snet.Callback('example_network_name', function(ply, ent, color)
   -- Set the color for the entity on the client.
   ent:SetColor(color)
emd).Validator(SNET_ENTITY_VALIDATOR).Register()
```

***

**Automatic remove:**

Removes a network hook after the first successful call.
```lua
snet.Callback(nethook_name, function(player, arguments...))
.AutoRemove().Register()
```

***

**Call period:**

Sets the delay between calls to the net hook. Suitable for cases when you want to track spam by network messages from a player.
```lua
snet.Callback(nethook_name, function(player, arguments...))
.Period(delay, limit, warning(ply, nethook_name)).Register()
```
* **number** delay - sets the delay time between requests.
* **number** limit - sets a limit on erroneous requests from a client. If the limit is reached, all subsequent requests will be rejected until the timer expires.
* **function** warning (Optional) - a function that is called every time the limit is reached. If the function is not specified, a message will be displayed to the console with information about the player and the name of the network hook to which he is sending requests.

### Calling