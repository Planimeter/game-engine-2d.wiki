Game Loop
=========

<div class="alert alert-info">
  **HC SVNT DRACONES**  
  This article outlines engine-level behavior. The following information is best
  suited for engine modders rather than game developers.
</div>

`engine`
```lua
function love.update( dt )
	dt = host_timescale:getNumber() * dt
	if ( _DEBUG and _DEDICATED ) then
		package.update( dt )
	end

	accumulator = accumulator + dt

	while ( accumulator >= timestep ) do
		local entity  = _G.entity
		local _CLIENT = _CLIENT
		local _SERVER = _SERVER or _G._SERVER

		if ( entity ) then
			local entities = entity.getAll()
			for _, entity in ipairs( entities ) do
				entity:update( timestep )
			end
		end

		if ( _SERVER ) then
			engine.server.update( timestep )
		end

		if ( _CLIENT ) then
			engine.client.update( timestep )
		end

		accumulator = accumulator - timestep
	end

	if ( _CLIENT ) then
		gui.update( dt )
	end
end
```
