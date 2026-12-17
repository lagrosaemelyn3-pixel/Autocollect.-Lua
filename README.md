# Autocollect.-Lua
local ReplicatedStorage = game:GetService("ReplicatedStorage") local Players = game:GetService("Players")  local player = Players.LocalPlayer local event = ReplicatedStorage:WaitForChild("AutoCollectEvent")  local selectedEgg = "GoldenEgg"  event:FireServer(selectedEgg)  print("Auto-collect request sent!")
