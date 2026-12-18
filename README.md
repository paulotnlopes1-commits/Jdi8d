-- Made By Team Secret + Red Systems

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local ChatService = game:GetService("Chat")
local StarterGui = game:GetService("StarterGui")
local TextChatService = game:GetService("TextChatService")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local lastMovedGui = nil
local activeR6Body = nil
local activeR6WatchConn = nil
local activeR6DiedConn = nil
local activeR6AncestryConn = nil
local r15DeathTriggered = false

local function extractImageId(raw)
	if type(raw) ~= "string" or raw == "" then
		return nil
	end
	local digits = raw:match("(%d+)")
	if digits then
		return "rbxassetid://" .. digits
	end
	return nil
end

local function convertToSkyImage(raw)
	return extractImageId(raw)
end

local function getSingleInterfaceImage(container)
	local ids = {}
	local seen = {}
	if not container then
		return nil
	end

	for _, desc in ipairs(container:GetDescendants()) do
		if desc:IsA("ImageLabel") or desc:IsA("ImageButton") then
			local converted = convertToSkyImage(desc.Image)
			if converted and not seen[converted] then
				seen[converted] = true
				table.insert(ids, converted)
			end
		end
	end

	if #ids == 0 then
		return nil
	end
	return ids[math.random(1, #ids)]
end

local GenericFrameNames = {
	["frame"] = true,
	["main"] = true,
	["mainframe"] = true,
	["holder"] = true,
	["container"] = true,
	["background"] = true,
	["bg"] = true,
	["window"] = true,
	["panel"] = true,
}

local function getInterfaceDisplayText(container)
	if not container then
		return "R3D"
	end

	local mainFrame = nil
	for _, child in ipairs(container:GetChildren()) do
		if child:IsA("Frame") then
			mainFrame = child
			break
		end
	end

	if mainFrame then
		local rawName = mainFrame.Name:gsub("^%s+", ""):gsub("%s+$", "")
		if rawName ~= "" and not GenericFrameNames[rawName:lower()] then
			return rawName
		end
	end

	for _, desc in ipairs(container:GetDescendants()) do
		if desc:IsA("TextLabel") and desc.Visible then
			local txt = desc.Text:gsub("^%s+", ""):gsub("%s+$", "")
			if txt ~= "" and #txt > 1 then
				return txt
			end
		end
	end

	local guiName = container.Name:gsub("^%s+", ""):gsub("%s+$", "")
	if guiName ~= "" and guiName:lower() ~= "screengui" then
		return guiName
	end

	return "R3D"
end

local function cleanupR6Watcher()
	if activeR6WatchConn then
		activeR6WatchConn:Disconnect()
		activeR6WatchConn = nil
	end
	if activeR6DiedConn then
		activeR6DiedConn:Disconnect()
		activeR6DiedConn = nil
	end
	if activeR6AncestryConn then
		activeR6AncestryConn:Disconnect()
		activeR6AncestryConn = nil
	end
end

local function killOriginalR15AndRespawn()
	if r15DeathTriggered then
		return
	end
	r15DeathTriggered = true

	cleanupR6Watcher()

	local origChar = player.Character
	local origHum = origChar and origChar:FindFirstChildOfClass("Humanoid")

	local respawnConn
	respawnConn = player.CharacterAdded:Connect(function(newChar)
		if respawnConn then
			respawnConn:Disconnect()
			respawnConn = nil
		end
		activeR6Body = nil
		r15DeathTriggered = false

		local newHum = newChar:WaitForChild("Humanoid", 5)
		local newRoot = newChar:WaitForChild("HumanoidRootPart", 5)
		if newHum then
			newHum.WalkSpeed = 16
			newHum.JumpPower = 50
			newHum.UseJumpPower = true
		end
		if newRoot then
			workspace.CurrentCamera.CameraSubject = newHum or newRoot
		end
	end)

	if origHum then
		origHum.Health = 0
		origHum:ChangeState(Enum.HumanoidStateType.Dead)
	end
	if origChar then
		origChar:BreakJoints()
	end

	task.delay(0.35, function()
		local curChar = player.Character
		local curHum = curChar and curChar:FindFirstChildOfClass("Humanoid")
		if curChar and curHum and curHum.Health > 0 and curChar ~= activeR6Body then
			pcall(function()
				player:LoadCharacter()
			end)
		end
	end)
end

local function bindR6BodyDeathWatcher(r6Model)
	if not r6Model or not r6Model:IsA("Model") then
		return
	end

	cleanupR6Watcher()
	activeR6Body = r6Model
	r15DeathTriggered = false

	local function checkHealthOrState()
		if r15DeathTriggered then
			return
		end
		if not r6Model or not r6Model.Parent then
			killOriginalR15AndRespawn()
			return
		end

		local hum = r6Model:FindFirstChildOfClass("Humanoid")
		if not hum then
			killOriginalR15AndRespawn()
			return
		end

		local st = hum:GetState()
		if hum.Health <= 0 or st == Enum.HumanoidStateType.Dead then
			killOriginalR15AndRespawn()
		end
	end

	local hum = r6Model:FindFirstChildOfClass("Humanoid")
	if hum then
		activeR6DiedConn = hum.Died:Connect(function()
			killOriginalR15AndRespawn()
		end)
		hum:GetPropertyChangedSignal("Health"):Connect(function()
			if hum.Health <= 0 then
				killOriginalR15AndRespawn()
			end
		end)
		hum.StateChanged:Connect(function(_, newState)
			if newState == Enum.HumanoidStateType.Dead then
				killOriginalR15AndRespawn()
			end
		end)
	end

	activeR6AncestryConn = r6Model.AncestryChanged:Connect(function(_, parent)
		if not parent and not r15DeathTriggered then
			killOriginalR15AndRespawn()
		end
	end)

	activeR6WatchConn = RunService.Heartbeat:Connect(function()
		if r15DeathTriggered then
			return
		end
		checkHealthOrState()
	end)
end

local function isGeneratedR6Candidate(model)
	if not model or not model:IsA("Model") then
		return false
	end
	if model == player.Character then
		return false
	end
	local hum = model:FindFirstChildOfClass("Humanoid")
	if not hum then
		return false
	end
	if hum.RigType == Enum.HumanoidRigType.R6 then
		return true
	end
	if model:FindFirstChild("Torso") and (model:FindFirstChild("Left Arm") or model:FindFirstChild("Right Arm")) then
		return true
	end
	return false
end

local function scanAndWatchGeneratedR6()
	for _, obj in ipairs(workspace:GetDescendants()) do
		if isGeneratedR6Candidate(obj) and obj ~= activeR6Body then
			bindR6BodyDeathWatcher(obj)
			return obj
		end
	end
	return nil
end

local function runR6()
	r15DeathTriggered = false

	local ok, err = pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/TESTT27W6/Assigment/refs/heads/main/(Lua)%20R6%20V2"))()
	end)

	task.spawn(function()
		for _ = 1, 40 do
			local found = scanAndWatchGeneratedR6()
			if found then
				break
			end
			task.wait(0.05)
		end
	end)

	local descConn
	descConn = workspace.DescendantAdded:Connect(function(desc)
		local targetModel = desc:IsA("Model") and desc or desc:FindFirstAncestorOfClass("Model")
		if targetModel and isGeneratedR6Candidate(targetModel) and targetModel ~= activeR6Body then
			bindR6BodyDeathWatcher(targetModel)
			if descConn then
				descConn:Disconnect()
				descConn = nil
			end
		end
	end)

	task.delay(5, function()
		if descConn then
			descConn:Disconnect()
			descConn = nil
		end
	end)

	if not ok then
		warn(err)
	end
end

local function runDex()
	loadstring(game:HttpGet("https://raw.githubusercontent.com/Babyhamsta/RBLX_Scripts/main/Universal/BypassedDarkDexV3.lua", true))()
end

local function runLuaHammer()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Lua-Hammer-139112"))()
end

local function runSpookySkeletons()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Spooky-Scary-Skeletons-skybox-75188"))()
end

local function runJohnDoe()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-John-Doe-Made-by-11111-241514"))()
end

local function runNootNoot()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Noot-noot-fixed-audio-49735"))()
end

local function runF3X()
	loadstring(game:GetObjects("rbxassetid://6695644299")[1].Source)()
end

local function runChickenArms()
	loadstring(game:HttpGet("https://scriptblox.com/raw/angelo776's-Place-Chicken-arms-clientside-83302"))()
end

local function runVenguim()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Venguim-remake-by-S0ppyKidd-70912"))()
end

local function runStigma()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Stigma-utimate-Sorry-original-owner-fe-238529"))()
end

local function runCoolGui()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-c00lgui-212097"))()
end

local function runRc7Cloud()
	loadstring(game:HttpGet("https://scriptblox.com/raw/Universal-Script-Rc7-cloud-116661"))()
end

local headShakeEnabled = false
local headShakeConn = nil
local originalNeckC0 = {}

local function restoreHeadShake()
	for neck, origCF in pairs(originalNeckC0) do
		if neck and neck.Parent then
			neck.C0 = origCF
		end
	end
	table.clear(originalNeckC0)
end

local function findCharacterNeck(char)
	if not char then
		return nil
	end
	for _, desc in ipairs(char:GetDescendants()) do
		if desc:IsA("Motor6D") and desc.Name == "Neck" then
			return desc
		end
	end
	return nil
end

local function runHeadShake()
	headShakeEnabled = not headShakeEnabled

	if not headShakeEnabled then
		if headShakeConn then
			headShakeConn:Disconnect()
			headShakeConn = nil
		end
		restoreHeadShake()
		return
	end

	local elapsed = 0
	headShakeConn = RunService.RenderStepped:Connect(function(dt)
		elapsed += dt * 11
		local yaw = math.sin(elapsed) * math.rad(38)

		for _, plr in ipairs(Players:GetPlayers()) do
			local neck = findCharacterNeck(plr.Character)
			if neck then
				if originalNeckC0[neck] == nil then
					originalNeckC0[neck] = neck.C0
				end
				neck.C0 = originalNeckC0[neck] * CFrame.Angles(0, yaw, 0)
			end
		end
	end)
end

local function setHeadsScale(scaleValue)
	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		if char then
			local hum = char:FindFirstChildOfClass("Humanoid")
			if hum then
				local headScale = hum:FindFirstChild("HeadScale")
				if headScale and headScale:IsA("NumberValue") then
					headScale.Value = scaleValue
				end
			end
			local head = char:FindFirstChild("Head")
			if head and head:IsA("BasePart") then
				local mesh = head:FindFirstChildOfClass("SpecialMesh")
				if mesh then
					mesh.Scale = Vector3.new(scaleValue * 1.25, scaleValue * 1.25, scaleValue * 1.25)
				end
			end
		end
	end
end

local function runMiniHeadAll()
	setHeadsScale(0.45)
end

local function runGiantHeadAll()
	setHeadsScale(2.6)
end

local function runNormalHeadAll()
	setHeadsScale(1)
end

local function setAllCharactersVisible(isVisible)
	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		if char then
			for _, desc in ipairs(char:GetDescendants()) do
				if desc:IsA("BasePart") and desc.Name ~= "HumanoidRootPart" then
					desc.LocalTransparencyModifier = isVisible and 0 or 1
					desc.Transparency = isVisible and 0 or 1
				elseif desc:IsA("Decal") then
					desc.Transparency = isVisible and 0 or 1
				end
			end
		end
	end
end

local function runInvisibleAll()
	setAllCharactersVisible(false)
end

local function runVisibleAll()
	setAllCharactersVisible(true)
end

local function runRemoveAllFaces()
	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		local head = char and char:FindFirstChild("Head")
		if head then
			for _, child in ipairs(head:GetChildren()) do
				if child:IsA("Decal") then
					child:Destroy()
				end
			end
		end
	end
end

local function runFogComming()
	Lighting.FogColor = Color3.fromRGB(110, 12, 12)
	Lighting.FogStart = 10
	Lighting.FogEnd = 120
end

local function runFlood()
	local char = player.Character
	local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso"))
	local center = root and root.Position or Vector3.new(0, 0, 0)

	local oldFlood = workspace:FindFirstChild("R3D_FloodPart")
	if oldFlood then
		oldFlood:Destroy()
	end

	local water = Instance.new("Part")
	water.Name = "R3D_FloodPart"
	water.Size = Vector3.new(400, 18, 400)
	water.Position = Vector3.new(center.X, center.Y + 4, center.Z)
	water.Anchored = true
	water.CanCollide = false
	water.Material = Enum.Material.Glass
	water.Color = Color3.fromRGB(25, 110, 185)
	water.Transparency = 0.45
	water.Parent = workspace
end

local mode666Active = false
local rainingFireLoop = nil
local originalStates = {}
local originalLighting = {
	ClockTime = Lighting.ClockTime,
	FogColor = Lighting.FogColor,
	FogStart = Lighting.FogStart,
	FogEnd = Lighting.FogEnd,
	Ambient = Lighting.Ambient,
	OutdoorAmbient = Lighting.OutdoorAmbient,
}

local function captureOriginalState(character)
	local snap = {
		parts = {},
		humanoidState = nil,
	}
	for _, desc in ipairs(character:GetDescendants()) do
		if desc:IsA("BasePart") then
			snap.parts[desc] = {
				Color = desc.Color,
				Material = desc.Material,
				Transparency = desc.Transparency,
			}
		end
	end
	local hum = character:FindFirstChildOfClass("Humanoid")
	if hum then
		snap.humanoidState = hum:GetState()
	end
	return snap
end

local function apply666Effect(character)
	for _, desc in ipairs(character:GetDescendants()) do
		if desc:IsA("BasePart") and desc.Name ~= "HumanoidRootPart" then
			desc.Color = Color3.fromRGB(165, 15, 15)
			desc.Material = Enum.Material.Neon
			if not desc:FindFirstChild("R3D_666Fire") then
				local fire = Instance.new("Fire")
				fire.Name = "R3D_666Fire"
				fire.Color = Color3.fromRGB(255, 40, 20)
				fire.SecondaryColor = Color3.fromRGB(120, 0, 0)
				fire.Size = 4
				fire.Heat = 6
				fire.Parent = desc
			end
		end
	end
end

local function restoreOriginalState(character, snap)
	if not character or not snap then
		return
	end
	for part, data in pairs(snap.parts) do
		if part and part.Parent then
			part.Color = data.Color
			part.Material = data.Material
			part.Transparency = data.Transparency
			local fire = part:FindFirstChild("R3D_666Fire")
			if fire then
				fire:Destroy()
			end
		end
	end
end

local function apply666ToAllPlayers()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr.Character and not originalStates[plr.UserId] then
			originalStates[plr.UserId] = captureOriginalState(plr.Character)
		end
		if plr.Character then
			apply666Effect(plr.Character)
		end
	end
	Lighting.ClockTime = 0
	Lighting.FogColor = Color3.fromRGB(0, 0, 0)
	Lighting.FogStart = 0
	Lighting.FogEnd = 300
	Lighting.Ambient = Color3.fromRGB(0, 0, 0)
	Lighting.OutdoorAmbient = Color3.fromRGB(0, 0, 0)
end

local function remove666Effect()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr.Character and originalStates[plr.UserId] then
			restoreOriginalState(plr.Character, originalStates[plr.UserId])
		end
	end
	table.clear(originalStates)
	Lighting.ClockTime = originalLighting.ClockTime
	Lighting.FogColor = originalLighting.FogColor
	Lighting.FogStart = originalLighting.FogStart
	Lighting.FogEnd = originalLighting.FogEnd
	Lighting.Ambient = originalLighting.Ambient
	Lighting.OutdoorAmbient = originalLighting.OutdoorAmbient
end

local function spawnFire()
	local part = Instance.new("Part")
	part.Name = "R3D_RainFirePart"
	part.Size = Vector3.new(2, 2, 2)
	part.Transparency = 1
	part.CanCollide = false
	part.Anchored = false
	part.Position = Vector3.new(math.random(-140, 140), math.random(55, 110), math.random(-140, 140))

	local fire = Instance.new("Fire")
	fire.Color = Color3.fromRGB(255, 50, 15)
	fire.SecondaryColor = Color3.fromRGB(140, 0, 0)
	fire.Size = 7
	fire.Heat = 10
	fire.Parent = part

	part.Parent = workspace
	task.delay(4.5, function()
		if part and part.Parent then
			part:Destroy()
		end
	end)
end

local function startRainingFire()
	if rainingFireLoop then
		task.cancel(rainingFireLoop)
		rainingFireLoop = nil
	end
	rainingFireLoop = task.spawn(function()
		while mode666Active do
			spawnFire()
			task.wait(0.5)
		end
	end)
end

local function run666()
	mode666Active = not mode666Active
	if mode666Active then
		apply666ToAllPlayers()
		startRainingFire()
	else
		if rainingFireLoop then
			task.cancel(rainingFireLoop)
			rainingFireLoop = nil
		end
		remove666Effect()
	end
end

local function runDummy(button)
	local rawLabel = (button and button:IsA("TextButton") and button.Text:gsub("^%s+", ""):gsub("%s+$", "")) or ""
	local npcName = rawLabel ~= "" and rawLabel or "Dummy"

	local model = Instance.new("Model")
	model.Name = npcName

	local bodyColor = Color3.fromRGB(215, 217, 222)
	local limbColor = Color3.fromRGB(195, 198, 204)

	local function makePart(name, size, cf, col)
		local p = Instance.new("Part")
		p.Name = name
		p.Size = size
		p.CFrame = cf
		p.Color = col
		p.Material = Enum.Material.SmoothPlastic
		p.TopSurface = Enum.SurfaceType.Smooth
		p.BottomSurface = Enum.SurfaceType.Smooth
		p.CanCollide = name ~= "HumanoidRootPart"
		p.Transparency = name == "HumanoidRootPart" and 1 or 0
		p.Anchored = false
		p.Parent = model
		return p
	end

	local char = player.Character
	local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso"))
	local baseCF = root and (root.CFrame * CFrame.new(0, 0, -6)) or CFrame.new(0, 4, 0)

	local hrp = makePart("HumanoidRootPart", Vector3.new(2, 2, 1), baseCF, limbColor)
	local torso = makePart("Torso", Vector3.new(2, 2, 1), baseCF, bodyColor)
	local head = makePart("Head", Vector3.new(2, 1, 1), baseCF * CFrame.new(0, 1.5, 0), bodyColor)
	local leftArm = makePart("Left Arm", Vector3.new(1, 2, 1), baseCF * CFrame.new(-1.5, 0, 0), limbColor)
	local rightArm = makePart("Right Arm", Vector3.new(1, 2, 1), baseCF * CFrame.new(1.5, 0, 0), limbColor)
	local leftLeg = makePart("Left Leg", Vector3.new(1, 2, 1), baseCF * CFrame.new(-0.5, -2, 0), limbColor)
	local rightLeg = makePart("Right Leg", Vector3.new(1, 2, 1), baseCF * CFrame.new(0.5, -2, 0), limbColor)

	local function weldParts(part0, part1, c0, c1)
		local m = Instance.new("Motor6D")
		m.Part0 = part0
		m.Part1 = part1
		m.C0 = c0
		m.C1 = c1
		m.Parent = part0
	end

	weldParts(hrp, torso, CFrame.new(), CFrame.new())
	weldParts(torso, head, CFrame.new(0, 1, 0), CFrame.new(0, -0.5, 0))
	weldParts(torso, leftArm, CFrame.new(-1.5, 0, 0), CFrame.new(0, 0, 0))
	weldParts(torso, rightArm, CFrame.new(1.5, 0, 0), CFrame.new(0, 0, 0))
	weldParts(torso, leftLeg, CFrame.new(-0.5, -2, 0), CFrame.new(0, 0, 0))
	weldParts(torso, rightLeg, CFrame.new(0.5, -2, 0), CFrame.new(0, 0, 0))

	local hum = Instance.new("Humanoid")
	hum.RigType = Enum.HumanoidRigType.R6
	hum.Parent = model

	model.PrimaryPart = hrp
	model.Parent = workspace
end

local function runMessage()
	local msg = "I hacked this game!"

	local oldGui = playerGui:FindFirstChild("R3D_MessageGui")
	if oldGui then
		oldGui:Destroy()
	end

	local msgGui = Instance.new("ScreenGui")
	msgGui.Name = "R3D_MessageGui"
	msgGui.ResetOnSpawn = false
	msgGui.IgnoreGuiInset = true
	msgGui.DisplayOrder = 9800
	msgGui.Parent = playerGui

	local banner = Instance.new("Frame")
	banner.Size = UDim2.new(0.6, 0, 0, 44)
	banner.Position = UDim2.new(0.2, 0, 0.12, 0)
	banner.BackgroundColor3 = Color3.fromRGB(15, 15, 18)
	banner.BackgroundTransparency = 0.2
	banner.BorderSizePixel = 0
	banner.Parent = msgGui

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, -12, 1, 0)
	lbl.Position = UDim2.new(0, 6, 0, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = msg
	lbl.Font = Enum.Font.LuckiestGuy
	lbl.TextSize = 20
	lbl.TextColor3 = Color3.new(1, 1, 1)
	lbl.Parent = banner

	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		local head = char and char:FindFirstChild("Head")
		if head then
			pcall(function()
				ChatService:Chat(head, msg, Enum.ChatColor.White)
			end)
		end
	end

	pcall(function()
		StarterGui:SetCore("ChatMakeSystemMessage", {
			Text = msg,
			Color = Color3.fromRGB(255, 255, 255),
			Font = Enum.Font.SourceSansBold,
			TextSize = 18,
		})
	end)

	pcall(function()
		local channels = TextChatService:FindFirstChild("TextChannels")
		local general = channels and (channels:FindFirstChild("RBXGeneral") or channels:FindFirstChildOfClass("TextChannel"))
		if general then
			general:DisplaySystemMessage("<font color='#FFFFFF'><b>" .. msg .. "</b></font>")
		end
	end)

	task.delay(5, function()
		if msgGui and msgGui.Parent then
			msgGui:Destroy()
		end
	end)
end

local function getUiThemeColors(container)
	local palette = {}
	local lightScore = 0
	local darkScore = 0

	if container then
		for _, desc in ipairs(container:GetDescendants()) do
			if desc:IsA("GuiObject") then
				local col = desc.BackgroundColor3
				table.insert(palette, col)
				local brightness = (col.R + col.G + col.B) / 3
				if brightness >= 0.72 then
					lightScore += 1
				elseif brightness <= 0.28 then
					darkScore += 1
				end
			end
		end
	end

	local mode = "mix"
	if lightScore > darkScore and lightScore > 0 then
		mode = "white"
	elseif darkScore > lightScore and darkScore > 0 then
		mode = "black"
	end

	return mode, palette
end

local function runAvatarAll()
	local mode, palette = getUiThemeColors(lastMovedGui)

	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		if char then
			for _, item in ipairs(char:GetChildren()) do
				if item:IsA("Accoutrement") or item:IsA("Shirt") or item:IsA("Pants") or item:IsA("ShirtGraphic") or item:IsA("CharacterMesh") then
					item:Destroy()
				end
			end

			local hum = char:FindFirstChildOfClass("Humanoid")
			if hum then
				for _, scaleName in ipairs({ "BodyHeightScale", "BodyWidthScale", "BodyDepthScale", "HeadScale", "BodyProportionScale", "BodyTypeScale" }) do
					local val = hum:FindFirstChild(scaleName)
					if val and val:IsA("NumberValue") then
						val.Value = 1
					end
				end
			end

			for idx, part in ipairs(char:GetDescendants()) do
				if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
					for _, child in ipairs(part:GetChildren()) do
						if child:IsA("SpecialMesh") or child:IsA("BlockMesh") or child:IsA("CylinderMesh") then
							child:Destroy()
						end
					end

					if mode == "white" then
						part.Color = Color3.fromRGB(255, 255, 255)
					elseif mode == "black" then
						part.Color = Color3.fromRGB(15, 15, 15)
					elseif #palette > 0 then
						part.Color = palette[((idx - 1) % #palette) + 1]
					end
				end
			end
		end
	end
end

local function runRE()
	cleanupR6Watcher()
	activeR6Body = nil
	r15DeathTriggered = false

	local char = player.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum then
		hum.Health = 0
		hum:ChangeState(Enum.HumanoidStateType.Dead)
	end
	if char then
		char:BreakJoints()
	end

	local conn
	conn = player.CharacterAdded:Connect(function(newChar)
		if conn then
			conn:Disconnect()
			conn = nil
		end
		local newHum = newChar:WaitForChild("Humanoid", 3)
		if newHum then
			newHum.WalkSpeed = 16
			newHum.JumpPower = 50
		end
	end)
end

local discoEnabled = false
local discoConn = nil
local savedLighting = {
	Ambient = Lighting.Ambient,
	OutdoorAmbient = Lighting.OutdoorAmbient,
	ColorShift_Top = Lighting.ColorShift_Top,
	ColorShift_Bottom = Lighting.ColorShift_Bottom,
	FogColor = Lighting.FogColor,
}

local function runDisco()
	discoEnabled = not discoEnabled

	if discoEnabled then
		local hue = 0
		discoConn = RunService.RenderStepped:Connect(function(dt)
			hue = (hue + dt * 0.5) % 1
			local mainColor = Color3.fromHSV(hue, 1, 1)
			local secondaryColor = Color3.fromHSV((hue + 0.33) % 1, 1, 1)

			Lighting.Ambient = mainColor
			Lighting.OutdoorAmbient = secondaryColor
			Lighting.ColorShift_Top = mainColor
			Lighting.ColorShift_Bottom = secondaryColor
			Lighting.FogColor = mainColor
		end)
	else
		if discoConn then
			discoConn:Disconnect()
			discoConn = nil
		end
		Lighting.Ambient = savedLighting.Ambient
		Lighting.OutdoorAmbient = savedLighting.OutdoorAmbient
		Lighting.ColorShift_Top = savedLighting.ColorShift_Top
		Lighting.ColorShift_Bottom = savedLighting.ColorShift_Bottom
		Lighting.FogColor = savedLighting.FogColor
	end
end

local particlesActive = false
local particlesLoop = nil
local spawnedEmitters = {}

local function clearSpawnedEmitters()
	for _, emitter in ipairs(spawnedEmitters) do
		if emitter and emitter.Parent then
			emitter:Destroy()
		end
	end
	table.clear(spawnedEmitters)
end

local function runParticles()
	particlesActive = not particlesActive

	if not particlesActive then
		if particlesLoop then
			task.cancel(particlesLoop)
			particlesLoop = nil
		end
		clearSpawnedEmitters()
		return
	end

	local chosenImage = getSingleInterfaceImage(lastMovedGui)
	if not chosenImage then
		particlesActive = false
		return
	end

	particlesLoop = task.spawn(function()
		while particlesActive do
			clearSpawnedEmitters()
			for _, plr in ipairs(Players:GetPlayers()) do
				local char = plr.Character
				local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso"))
				if root and root:IsA("BasePart") then
					local emitter = Instance.new("ParticleEmitter")
					emitter.Name = "R3D_SpamParticle"
					emitter.Texture = chosenImage
					emitter.Rate = 30
					emitter.Lifetime = NumberRange.new(1, 2)
					emitter.Speed = NumberRange.new(2, 6)
					emitter.SpreadAngle = Vector2.new(360, 360)
					emitter.Size = NumberSequence.new({
						NumberSequenceKeypoint.new(0, 1.3),
						NumberSequenceKeypoint.new(1, 0.2),
					})
					emitter.Parent = root
					table.insert(spawnedEmitters, emitter)
				end
			end
			task.wait(1.5)
		end
	end)
end

local function runJumpScare()
	local chosenImage = getSingleInterfaceImage(lastMovedGui)
	if not chosenImage then
		return
	end

	local oldScare = playerGui:FindFirstChild("R3D_JumpScareGui")
	if oldScare then
		oldScare:Destroy()
	end

	local scareGui = Instance.new("ScreenGui")
	scareGui.Name = "R3D_JumpScareGui"
	scareGui.ResetOnSpawn = false
	scareGui.IgnoreGuiInset = true
	scareGui.DisplayOrder = 10000
	scareGui.Parent = playerGui

	local scareImg = Instance.new("ImageLabel")
	scareImg.Size = UDim2.new(1, 0, 1, 0)
	scareImg.Position = UDim2.new(0, 0, 0, 0)
	scareImg.BackgroundColor3 = Color3.new(0, 0, 0)
	scareImg.BackgroundTransparency = 0.15
	scareImg.Image = chosenImage
	scareImg.ScaleType = Enum.ScaleType.Fit
	scareImg.Parent = scareGui

	task.spawn(function()
		local elapsed = 0
		while elapsed < 1.2 and scareImg and scareImg.Parent do
			local dt = RunService.RenderStepped:Wait()
			elapsed += dt
			scareImg.Position = UDim2.new(0, math.random(-12, 12), 0, math.random(-12, 12))
			scareImg.Rotation = math.random(-6, 6)
		end
		if scareGui and scareGui.Parent then
			scareGui:Destroy()
		end
	end)
end

local function runHint()
	local msgText = getInterfaceDisplayText(lastMovedGui)

	for _, child in ipairs(workspace:GetChildren()) do
		if child:IsA("Hint") and child.Name == "R3D_ClassicHint" then
			child:Destroy()
		end
	end
	local oldHintGui = playerGui:FindFirstChild("R3D_ClassicHintGui")
	if oldHintGui then
		oldHintGui:Destroy()
	end

	local hintObj = Instance.new("Hint")
	hintObj.Name = "R3D_ClassicHint"
	hintObj.Text = msgText
	hintObj.Parent = workspace

	local hintGui = Instance.new("ScreenGui")
	hintGui.Name = "R3D_ClassicHintGui"
	hintGui.ResetOnSpawn = false
	hintGui.IgnoreGuiInset = true
	hintGui.DisplayOrder = 9500
	hintGui.Parent = playerGui

	local topBar = Instance.new("Frame")
	topBar.Size = UDim2.new(1, 0, 0, 26)
	topBar.Position = UDim2.new(0, 0, 0, 0)
	topBar.BackgroundColor3 = Color3.new(0, 0, 0)
	topBar.BackgroundTransparency = 0.25
	topBar.BorderSizePixel = 0
	topBar.Parent = hintGui

	local barLabel = Instance.new("TextLabel")
	barLabel.Size = UDim2.new(1, -16, 1, 0)
	barLabel.Position = UDim2.new(0, 8, 0, 0)
	barLabel.BackgroundTransparency = 1
	barLabel.Text = msgText
	barLabel.Font = Enum.Font.SourceSansBold
	barLabel.TextSize = 17
	barLabel.TextColor3 = Color3.new(1, 1, 1)
	barLabel.TextStrokeTransparency = 0.5
	barLabel.Parent = topBar

	task.delay(6, function()
		if hintObj and hintObj.Parent then
			hintObj:Destroy()
		end
		if hintGui and hintGui.Parent then
			hintGui:Destroy()
		end
	end)
end

local function runChatAll()
	local msgText = getInterfaceDisplayText(lastMovedGui)

	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		local head = char and char:FindFirstChild("Head")
		if head then
			pcall(function()
				ChatService:Chat(head, msgText, Enum.ChatColor.White)
			end)
		end

		pcall(function()
			StarterGui:SetCore("ChatMakeSystemMessage", {
				Text = "[" .. plr.DisplayName .. "]: " .. msgText,
				Color = Color3.fromRGB(255, 255, 255),
				Font = Enum.Font.SourceSansBold,
				TextSize = 18,
			})
		end)

		pcall(function()
			local channels = TextChatService:FindFirstChild("TextChannels")
			local general = channels and (channels:FindFirstChild("RBXGeneral") or channels:FindFirstChildOfClass("TextChannel"))
			if general then
				general:DisplaySystemMessage(string.format("<font color='#FFFFFF'><b>[%s]:</b> %s</font>", plr.DisplayName, msgText))
			end
		end)
	end
end

local function runShutdown()
	local msgText = getInterfaceDisplayText(lastMovedGui)
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= player and plr.Character then
			plr.Character:Destroy()
		end
	end
	task.wait(0.15)
	player:Kick("Shutdown by " .. msgText)
end

local function applySkyFromTexture(skyTexture)
	if not skyTexture then
		return
	end

	for _, child in ipairs(Lighting:GetChildren()) do
		if child:IsA("Sky") then
			child:Destroy()
		end
	end

	local sky = Instance.new("Sky")
	sky.Name = "R3D_ConvertedSky"
	sky.SkyboxBk = skyTexture
	sky.SkyboxDn = skyTexture
	sky.SkyboxFt = skyTexture
	sky.SkyboxLf = skyTexture
	sky.SkyboxRt = skyTexture
	sky.SkyboxUp = skyTexture
	sky.Parent = Lighting
end

local function runDecal()
	local rawImage = getSingleInterfaceImage(lastMovedGui)
	local convertedSky = convertToSkyImage(rawImage)
	if not convertedSky then
		return
	end

	applySkyFromTexture(convertedSky)

	local faces = {
		Enum.NormalId.Front,
		Enum.NormalId.Back,
		Enum.NormalId.Top,
		Enum.NormalId.Bottom,
		Enum.NormalId.Left,
		Enum.NormalId.Right,
	}

	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") and not Players:GetPlayerFromCharacter(obj.Parent) and not obj:IsA("Terrain") then
			obj.LocalTransparencyModifier = 0
			obj.Transparency = 0
			for _, child in ipairs(obj:GetChildren()) do
				if child:IsA("Decal") or child:IsA("Texture") then
					child:Destroy()
				end
			end
			for _, face in ipairs(faces) do
				local decal = Instance.new("Decal")
				decal.Face = face
				decal.Texture = convertedSky
				decal.Transparency = 0
				decal.Parent = obj
			end
		end
	end
end

local function runSkybox()
	local rawImage = getSingleInterfaceImage(lastMovedGui)
	local convertedSky = convertToSkyImage(rawImage)
	if not convertedSky then
		return
	end

	applySkyFromTexture(convertedSky)
end

local function runFaceAll()
	local chosenImage = getSingleInterfaceImage(lastMovedGui)
	if not chosenImage then
		return
	end

	local oldFaceGui = playerGui:FindFirstChild("R3D_FaceBillboardGui")
	if oldFaceGui then
		oldFaceGui:Destroy()
	end

	local faceGui = Instance.new("ScreenGui")
	faceGui.Name = "R3D_FaceBillboardGui"
	faceGui.ResetOnSpawn = false
	faceGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	faceGui.Parent = playerGui

	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		local head = char and char:FindFirstChild("Head")
		if head and head:IsA("BasePart") then
			local billboard = Instance.new("BillboardGui")
			billboard.Name = "Face_" .. plr.Name
			billboard.Adornee = head
			billboard.Size = UDim2.new(0, 110, 0, 110)
			billboard.StudsOffset = Vector3.new(0, 2.6, 0)
			billboard.AlwaysOnTop = true
			billboard.MaxDistance = math.huge
			billboard.Parent = faceGui

			local img = Instance.new("ImageLabel")
			img.Size = UDim2.new(1, 0, 1, 0)
			img.BackgroundTransparency = 1
			img.Image = chosenImage
			img.ScaleType = Enum.ScaleType.Fit
			img.Parent = billboard
		end
	end
end

local killAllRunning = false

local function executeKillAllCycle()
	if killAllRunning then
		return
	end
	killAllRunning = true

	task.spawn(function()
		local spawns = {}
		for _, obj in ipairs(workspace:GetDescendants()) do
			if obj:IsA("SpawnLocation") then
				table.insert(spawns, obj)
			end
		end

		local deathImage = getSingleInterfaceImage(lastMovedGui) or "rbxassetid://2415462172"
		local playerRecords = {}
		local deathParticles = {}

		for _, plr in ipairs(Players:GetPlayers()) do
			local char = plr.Character
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			local root = char and (char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso"))

			if char and root then
				local deathCFrame = root.CFrame
				local savedAnimIds = {}
				local origAnimate = char:FindFirstChild("Animate")
				if origAnimate then
					for _, animObj in ipairs(origAnimate:GetDescendants()) do
						if animObj:IsA("Animation") and animObj.Parent then
							table.insert(savedAnimIds, {
								folderName = animObj.Parent.Name,
								animName = animObj.Name,
								animId = animObj.AnimationId,
							})
						end
					end
				end

				local emitter = Instance.new("ParticleEmitter")
				emitter.Name = "R3D_DeathBurst"
				emitter.Texture = deathImage
				emitter.Rate = 45
				emitter.Lifetime = NumberRange.new(1, 2)
				emitter.Speed = NumberRange.new(3, 8)
				emitter.SpreadAngle = Vector2.new(360, 360)
				emitter.Size = NumberSequence.new({
					NumberSequenceKeypoint.new(0, 1.5),
					NumberSequenceKeypoint.new(1, 0),
				})
				emitter.Parent = root
				table.insert(deathParticles, emitter)

				if hum then
					hum.Health = 0
					hum:ChangeState(Enum.HumanoidStateType.Dead)
				end

				table.insert(playerRecords, {
					player = plr,
					character = char,
					deathCFrame = deathCFrame,
					savedAnimIds = savedAnimIds,
				})
			end
		end

		task.wait(5)

		for _, em in ipairs(deathParticles) do
			if em and em.Parent then
				em:Destroy()
			end
		end
		table.clear(deathParticles)

		local clones = {}

		for index, rec in ipairs(playerRecords) do
			local char = rec.character
			local npc = nil

			if char and char.Parent then
				char.Archivable = true
				npc = char:Clone()
				char.Archivable = false

				for _, desc in ipairs(char:GetDescendants()) do
					if desc:IsA("BasePart") then
						desc.LocalTransparencyModifier = 1
						desc.Transparency = 1
						desc.CanCollide = false
					elseif desc:IsA("Decal") then
						desc.Transparency = 1
					end
				end
			end

			if npc then
				npc.Name = rec.player.Name .. "_SpawnClone"
				for _, desc in ipairs(npc:GetDescendants()) do
					if desc:IsA("BasePart") then
						desc.CanCollide = desc.Name ~= "HumanoidRootPart"
						desc.LocalTransparencyModifier = 0
						desc.Transparency = desc.Name == "HumanoidRootPart" and 1 or 0
						desc.Anchored = false
					elseif desc:IsA("Decal") then
						desc.Transparency = 0
					elseif desc:IsA("Script") then
						desc:Destroy()
					end
				end

				local spawnCF = rec.deathCFrame
				if #spawns > 0 then
					local chosenSpawn = spawns[((index - 1) % #spawns) + 1]
					spawnCF = chosenSpawn.CFrame * CFrame.new(math.random(-4, 4), 3.5, math.random(-4, 4))
				end

				local npcRoot = npc:FindFirstChild("HumanoidRootPart")
				local npcHum = npc:FindFirstChildOfClass("Humanoid")
				if npcRoot then
					npcRoot.CFrame = spawnCF
				end

				local ff = Instance.new("ForceField")
				ff.Visible = true
				ff.Parent = npc

				npc.Parent = workspace

				local npcAnimate = npc:FindFirstChild("Animate")
				if npcAnimate then
					for _, info in ipairs(rec.savedAnimIds) do
						local folder = npcAnimate:FindFirstChild(info.folderName)
						local anim = folder and folder:FindFirstChild(info.animName)
						if anim and anim:IsA("Animation") then
							anim.AnimationId = info.animId
						end
					end
					if npcAnimate:IsA("LocalScript") then
						npcAnimate.Disabled = false
					end
				end

				if npcHum and npcRoot then
					task.spawn(function()
						for _ = 1, 2 do
							if not npc or not npc.Parent then
								break
							end
							npcHum:MoveTo(npcRoot.Position + Vector3.new(math.random(-14, 14), 0, math.random(-14, 14)))
							task.wait(1.1)
						end
					end)
				end

				table.insert(clones, {
					record = rec,
					npc = npc,
					npcHum = npcHum,
					npcRoot = npcRoot,
					forceField = ff,
				})
			end
		end

		task.wait(2.2)

		for _, c in ipairs(clones) do
			if c.forceField and c.forceField.Parent then
				c.forceField:Destroy()
			end
			if c.npc and c.npc.Parent and c.npcHum and c.npcRoot then
				c.npcHum:MoveTo(c.record.deathCFrame.Position)
			end
		end

		task.wait(2.2)

		for _, c in ipairs(clones) do
			local rec = c.record
			if c.npc and c.npc.Parent then
				c.npc:Destroy()
			end

			local char = rec.character
			if rec.player == player then
				if char and char.Parent then
					char:Destroy()
				end
				local conn
				conn = player.CharacterAdded:Connect(function(newChar)
					if conn then
						conn:Disconnect()
						conn = nil
					end
					local newRoot = newChar:WaitForChild("HumanoidRootPart", 4)
					local newHum = newChar:WaitForChild("Humanoid", 4)
					if newRoot then
						newRoot.CFrame = rec.deathCFrame * CFrame.new(0, 3, 0)
					end
					if newHum then
						newHum.WalkSpeed = 16
						newHum.JumpPower = 50
					end
				end)
				pcall(function()
					player:LoadCharacter()
				end)
			elseif char and char.Parent then
				local root = char:FindFirstChild("HumanoidRootPart")
				local hum = char:FindFirstChildOfClass("Humanoid")
				if root then
					root.CFrame = rec.deathCFrame * CFrame.new(0, 3, 0)
				end
				if hum then
					hum.Health = hum.MaxHealth > 0 and hum.MaxHealth or 100
					hum.WalkSpeed = 16
					hum.JumpPower = 50
					hum:ChangeState(Enum.HumanoidStateType.GettingUp)
				end
				for _, desc in ipairs(char:GetDescendants()) do
					if desc:IsA("BasePart") then
						desc.CanCollide = desc.Name ~= "HumanoidRootPart"
						desc.LocalTransparencyModifier = 0
						desc.Transparency = desc.Name == "HumanoidRootPart" and 1 or 0
					elseif desc:IsA("Decal") then
						desc.Transparency = 0
					end
				end
			end
		end

		killAllRunning = false
	end)
end

local function runKillAll()
	executeKillAllCycle()
end

local function runNuke()
	local nukeId = "rbxassetid://365003340"
	applySkyFromTexture(nukeId)

	Lighting.Ambient = Color3.fromRGB(95, 15, 15)
	Lighting.OutdoorAmbient = Color3.fromRGB(120, 18, 18)
	Lighting.FogColor = Color3.fromRGB(70, 10, 10)
	Lighting.FogEnd = 350

	local oldColorCorr = Lighting:FindFirstChild("R3D_NukeColor")
	if oldColorCorr then
		oldColorCorr:Destroy()
	end

	local colorCorr = Instance.new("ColorCorrectionEffect")
	colorCorr.Name = "R3D_NukeColor"
	colorCorr.TintColor = Color3.fromRGB(220, 95, 95)
	colorCorr.Brightness = -0.15
	colorCorr.Contrast = 0.2
	colorCorr.Parent = Lighting

	local rootChar = player.Character
	local rootPart = rootChar and (rootChar:FindFirstChild("HumanoidRootPart") or rootChar:FindFirstChild("Head"))
	if rootPart and rootPart:IsA("BasePart") then
		local snd = Instance.new("Sound")
		snd.Name = "R3D_NukeSound"
		snd.SoundId = nukeId
		snd.Volume = 1
		snd.Parent = rootPart
		pcall(function()
			snd:Play()
		end)
		task.delay(8, function()
			if snd and snd.Parent then
				snd:Destroy()
			end
		end)
	end

	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") and not Players:GetPlayerFromCharacter(obj.Parent) and not obj:IsA("Terrain") then
			obj.Material = Enum.Material.CorrodedMetal
			obj.Color = Color3.fromRGB(115, 58, 42)
		end
	end

	executeKillAllCycle()
end

local function runUnanchor()
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") and not obj:IsA("Terrain") and not Players:GetPlayerFromCharacter(obj.Parent) then
			obj.Anchored = false
		end
	end
end

local function runKickOthers()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= player and plr.Character then
			plr.Character:Destroy()
		end
	end

	local containers = { CoreGui, playerGui }
	for _, container in ipairs(containers) do
		pcall(function()
			for _, desc in ipairs(container:GetDescendants()) do
				if desc:IsA("GuiObject") then
					local lowerName = desc.Name:lower()
					if lowerName:find("playerlist")
						or lowerName:find("leaderboard")
						or lowerName:find("playerentry")
						or lowerName:find("playerdropdown")
						or lowerName:find("playerspage")
						or lowerName:find("playerstab")
					then
						desc.Visible = false
						desc:Destroy()
					end
				end
			end
		end)
	end
end

local function applyDefaultR15Animations(character, humanoid)
	local animator = humanoid:FindFirstChildOfClass("Animator")
	if not animator then
		animator = Instance.new("Animator")
		animator.Parent = humanoid
	end

	local animateScript = character:FindFirstChild("Animate")
	if animateScript and animateScript:IsA("LocalScript") then
		local idle = animateScript:FindFirstChild("idle")
		if idle then
			local anim1 = idle:FindFirstChild("Animation1")
			if anim1 and anim1:IsA("Animation") then
				anim1.AnimationId = "rbxassetid://507766666"
			end
			local anim2 = idle:FindFirstChild("Animation2")
			if anim2 and anim2:IsA("Animation") then
				anim2.AnimationId = "rbxassetid://507766951"
			end
		end

		local walk = animateScript:FindFirstChild("walk")
		if walk then
			local walkAnim = walk:FindFirstChild("WalkAnim")
			if walkAnim and walkAnim:IsA("Animation") then
				walkAnim.AnimationId = "rbxassetid://507777826"
			end
		end

		local run = animateScript:FindFirstChild("run")
		if run then
			local runAnim = run:FindFirstChild("RunAnim")
			if runAnim and runAnim:IsA("Animation") then
				runAnim.AnimationId = "rbxassetid://507767714"
			end
		end

		local jump = animateScript:FindFirstChild("jump")
		if jump then
			local jumpAnim = jump:FindFirstChild("JumpAnim")
			if jumpAnim and jumpAnim:IsA("Animation") then
				jumpAnim.AnimationId = "rbxassetid://507765000"
			end
		end

		local fall = animateScript:FindFirstChild("fall")
		if fall then
			local fallAnim = fall:FindFirstChild("FallAnim")
			if fallAnim and fallAnim:IsA("Animation") then
				fallAnim.AnimationId = "rbxassetid://507766388"
			end
		end

		animateScript.Disabled = true
		task.wait(0.05)
		animateScript.Disabled = false
	end
end

local function runR15()
	cleanupR6Watcher()
	activeR6Body = nil
	r15DeathTriggered = false

	local char = player.Character
	if not char then
		return
	end

	local hum = char:FindFirstChildOfClass("Humanoid")
	if hum then
		for _, scaleName in ipairs({ "BodyHeightScale", "BodyWidthScale", "BodyDepthScale", "HeadScale" }) do
			local scaleVal = hum:FindFirstChild(scaleName)
			if scaleVal and scaleVal:IsA("NumberValue") then
				scaleVal.Value = 1
			end
		end
		applyDefaultR15Animations(char, hum)
	end
end

local function findMainFrameAndSiblingOpeners(button)
	local current = button.Parent
	local targetFrame = nil
	while current and current ~= playerGui do
		if current:IsA("Frame") then
			targetFrame = current
			break
		end
		current = current.Parent
	end

	if not targetFrame then
		return nil, {}
	end

	local parentGui = targetFrame.Parent
	local siblingButtons = {}
	if parentGui then
		for _, child in ipairs(parentGui:GetChildren()) do
			if child ~= targetFrame and (child:IsA("TextButton") or child:IsA("ImageButton")) then
				table.insert(siblingButtons, child)
			end
		end
	end

	return targetFrame, siblingButtons
end

local function runCloseFrame(button)
	local targetFrame, siblingButtons = findMainFrameAndSiblingOpeners(button)
	if not targetFrame then
		return
	end

	targetFrame.Visible = false

	for _, sibBtn in ipairs(siblingButtons) do
		sibBtn.Visible = true
		if not sibBtn:GetAttribute("R3D_Sibling_Reopen_Hooked") then
			sibBtn:SetAttribute("R3D_Sibling_Reopen_Hooked", true)
			sibBtn.MouseButton1Click:Connect(function()
				if targetFrame and targetFrame.Parent then
					targetFrame.Visible = not targetFrame.Visible
				end
			end)
		end
	end
end

local function resolveActionByButtonText(rawText)
	local text = tostring(rawText or ""):lower()
	local compact = text:gsub("%s+", "")
	if compact == "" then
		return nil
	end

	if compact == "x" or text:match("^%s*x%s*$") then
		return runCloseFrame
	end
	if text:find("666") then
		return run666
	end
	if text:find("rc7") or text:find("cloud") then
		return runRc7Cloud
	end
	if text:find("venguim") or text:find("ven") then
		return runVenguim
	end
	if text:find("stigma") then
		return runStigma
	end
	if compact:find("c00l") or compact:find("cool") then
		return runCoolGui
	end
	if text:find("chicken") or text:find("arms") or text:find("braços") or text:find("bracos") or text:find("frango") then
		return runChickenArms
	end
	if text:find("mini") and text:find("head") then
		return runMiniHeadAll
	end
	if text:find("giant") and text:find("head") then
		return runGiantHeadAll
	end
	if text:find("normal") and text:find("head") then
		return runNormalHeadAll
	end
	if text:find("head") or text:find("shake") then
		return runHeadShake
	end
	if text:find("invisible") then
		return runInvisibleAll
	end
	if text:find("visible") then
		return runVisibleAll
	end
	if text:find("face") then
		return runRemoveAllFaces
	end
	if text:find("inunda") or text:find("flood") then
		return runFlood
	end
	if text:find("fog") then
		return runFogComming
	end
	if text:find("spook") or text:find("skeleton") or text:find("esqueleto") or text:find("assustador") then
		return runSpookySkeletons
	end
	if text:find("hammer") then
		return runLuaHammer
	end
	if text:find("john") or text:find("doe") then
		return runJohnDoe
	end
	if text:find("noot") or compact:find("n0ot") then
		return runNootNoot
	end
	if text:find("f3x") or text:find("building") or text:find("tools") then
		return runF3X
	end
	if text:find("dummy") then
		return runDummy
	end
	if text:find("avatar") then
		return runAvatarAll
	end
	if text:find("message") or compact == "msg" then
		return runMessage
	end
	if text:find("chat") then
		return runChatAll
	end
	if text:find("shutdown") then
		return runShutdown
	end
	if text:find("decal") then
		return runDecal
	end
	if text:find("skybox") or compact == "sky" then
		return runSkybox
	end
	if text:find("nuke") then
		return runNuke
	end
	if text:find("shedl") or text:find("expulsar") or (text:find("ban") and text:find("all")) or text:find("kill") or text:find("kick") then
		return runKillAll
	end
	if text:find("unanchor") then
		return runUnanchor
	end
	if text:find("disco") then
		return runDisco
	end
	if text:find("particle") then
		return runParticles
	end
	if text:find("jump") or text:find("scare") then
		return runJumpScare
	end
	if text:find("hint") then
		return runHint
	end
	if text:find("dex") then
		return runDex
	end
	if compact == "r6" then
		return runR6
	end
	if compact == "r15" then
		return runR15
	end
	if compact == "re" or compact == "rej" or compact == "re2" or text:find("respawn") then
		return runRE
	end

	return nil
end

local function enableSmoothDrag(targetGui)
	if not targetGui or not targetGui:IsA("GuiObject") then
		return
	end
	if targetGui:GetAttribute("R3D_DragEnabled") then
		return
	end
	targetGui:SetAttribute("R3D_DragEnabled", true)
	targetGui.Active = true

	local dragging = false
	local activeInput = nil
	local dragStartPos = nil
	local startGuiPos = nil
	local goalGuiPos = nil
	local DRAG_SPEED = 14

	local function lerp(a, b, m)
		return a + (b - a) * math.clamp(m, 0, 1)
	end

	local function stopDragging(input)
		if input == nil or input == activeInput then
			dragging = false
			activeInput = nil
		end
	end

	targetGui.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			targetGui.Active = true
			dragging = true
			activeInput = input
			dragStartPos = input.Position
			startGuiPos = targetGui.Position
			goalGuiPos = targetGui.Position
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == activeInput and dragStartPos and startGuiPos then
			local deltaX = input.Position.X - dragStartPos.X
			local deltaY = input.Position.Y - dragStartPos.Y
			goalGuiPos = UDim2.new(
				startGuiPos.X.Scale,
				startGuiPos.X.Offset + deltaX,
				startGuiPos.Y.Scale,
				startGuiPos.Y.Offset + deltaY
			)
			targetGui.Position = goalGuiPos
		end
	end)

	targetGui.InputEnded:Connect(function(input)
		stopDragging(input)
	end)

	UserInputService.InputEnded:Connect(function(input)
		stopDragging(input)
	end)

	task.spawn(function()
		while targetGui and targetGui.Parent do
			local dt = RunService.Heartbeat:Wait()
			if not dragging and goalGuiPos then
				local cur = targetGui.Position
				targetGui.Position = UDim2.new(
					goalGuiPos.X.Scale,
					lerp(cur.X.Offset, goalGuiPos.X.Offset, dt * DRAG_SPEED),
					goalGuiPos.Y.Scale,
					lerp(cur.Y.Offset, goalGuiPos.Y.Offset, dt * DRAG_SPEED)
				)
			end
		end
	end)
end

local function applyRootDragRule(screenGui)
	local children = screenGui:GetChildren()
	local firstChild = children[1]
	if not firstChild then
		return
	end

	if firstChild:IsA("TextButton") or firstChild:IsA("ImageButton") then
		return
	end

	if firstChild:IsA("Frame") or firstChild:IsA("ImageLabel") then
		enableSmoothDrag(firstChild)
	end
end

local function hookButtonsByText(container)
	if not container then
		return
	end
	for _, desc in ipairs(container:GetDescendants()) do
		if desc:IsA("TextButton") then
			if desc:GetAttribute("R3D_Text_Hooked") then
				continue
			end

			local action = resolveActionByButtonText(desc.Text)
			if action then
				desc:SetAttribute("R3D_Text_Hooked", true)
				desc.MouseButton1Click:Connect(function()
					pcall(action, desc)
				end)
			end
		end
	end
end

local LMG2L = {};

LMG2L["AIDS_1"] = Instance.new("ScreenGui", playerGui);
LMG2L["AIDS_1"]["Name"] = [[AIDS]];
LMG2L["AIDS_1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;
LMG2L["AIDS_1"]["ResetOnSpawn"] = false;

LMG2L["Lobby_2"] = Instance.new("Frame", LMG2L["AIDS_1"]);
LMG2L["Lobby_2"]["Active"] = true;
LMG2L["Lobby_2"]["BorderSizePixel"] = 0;
LMG2L["Lobby_2"]["BackgroundColor3"] = Color3.fromRGB(248, 248, 248);
LMG2L["Lobby_2"]["Size"] = UDim2.new(0, 758, 0, 30);
LMG2L["Lobby_2"]["Position"] = UDim2.new(0, -8, 0, 2);
LMG2L["Lobby_2"]["Name"] = [[Lobby]];

local UIScale_Lobby = Instance.new("UIScale");
UIScale_Lobby.Name = [[UIScale]];
UIScale_Lobby.Scale = 0.78;
UIScale_Lobby.Parent = LMG2L["Lobby_2"];

LMG2L["FreeBypis_3"] = Instance.new("Frame", LMG2L["Lobby_2"]);
LMG2L["FreeBypis_3"]["BorderSizePixel"] = 0;
LMG2L["FreeBypis_3"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["FreeBypis_3"]["Size"] = UDim2.new(0, 222, 0, 28);
LMG2L["FreeBypis_3"]["Position"] = UDim2.new(0, 536, 0, 0);
LMG2L["FreeBypis_3"]["Name"] = [[FreeBypis]];

LMG2L["TextButton2_4"] = Instance.new("TextButton", LMG2L["FreeBypis_3"]);
LMG2L["TextButton2_4"]["BorderSizePixel"] = 0;
LMG2L["TextButton2_4"]["TextSize"] = 14;
LMG2L["TextButton2_4"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextButton2_4"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
LMG2L["TextButton2_4"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextButton2_4"]["Size"] = UDim2.new(0, 30, 0, 28);
LMG2L["TextButton2_4"]["Text"] = [[–]];
LMG2L["TextButton2_4"]["Name"] = [[TextButton2]];
LMG2L["TextButton2_4"]["Position"] = UDim2.new(0, 86, 0, 0);

LMG2L["TextButton3_5"] = Instance.new("TextButton", LMG2L["FreeBypis_3"]);
LMG2L["TextButton3_5"]["BorderSizePixel"] = 0;
LMG2L["TextButton3_5"]["TextSize"] = 14;
LMG2L["TextButton3_5"]["BackgroundColor3"] = Color3.fromRGB(252, 252, 252);
LMG2L["TextButton3_5"]["TextColor3"] = Color3.fromRGB(195, 195, 195);
LMG2L["TextButton3_5"]["TextTransparency"] = 0.45;
LMG2L["TextButton3_5"]["AutoButtonColor"] = false;
LMG2L["TextButton3_5"]["Active"] = false;
LMG2L["TextButton3_5"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextButton3_5"]["Size"] = UDim2.new(0, 30, 0, 28);
LMG2L["TextButton3_5"]["Text"] = [[□]];
LMG2L["TextButton3_5"]["Name"] = [[TextButton3]];
LMG2L["TextButton3_5"]["Position"] = UDim2.new(0, 135, 0, 0);

LMG2L["UIStroke_6"] = Instance.new("UIStroke", LMG2L["TextButton3_5"]);
LMG2L["UIStroke_6"]["Thickness"] = 0.2;
LMG2L["UIStroke_6"]["Color"] = Color3.fromRGB(205, 205, 205);
LMG2L["UIStroke_6"]["Transparency"] = 0.45;

LMG2L["TextButton_7"] = Instance.new("TextButton", LMG2L["FreeBypis_3"]);
LMG2L["TextButton_7"]["BorderSizePixel"] = 0;
LMG2L["TextButton_7"]["TextSize"] = 14;
LMG2L["TextButton_7"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextButton_7"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
LMG2L["TextButton_7"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextButton_7"]["Size"] = UDim2.new(0, 30, 0, 28);
LMG2L["TextButton_7"]["Text"] = [[X]];
LMG2L["TextButton_7"]["Name"] = [[TextButton]];
LMG2L["TextButton_7"]["Position"] = UDim2.new(0, 179, 0, 0);

LMG2L["dragg_8"] = Instance.new("LocalScript", LMG2L["Lobby_2"]);
LMG2L["dragg_8"]["Name"] = [[dragg]];

LMG2L["TextLabel_9"] = Instance.new("TextLabel", LMG2L["Lobby_2"]);
LMG2L["TextLabel_9"]["TextWrapped"] = true;
LMG2L["TextLabel_9"]["BorderSizePixel"] = 0;
LMG2L["TextLabel_9"]["TextSize"] = 14;
LMG2L["TextLabel_9"]["TextXAlignment"] = Enum.TextXAlignment.Left;
LMG2L["TextLabel_9"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextLabel_9"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel_9"]["BackgroundTransparency"] = 1;
LMG2L["TextLabel_9"]["Size"] = UDim2.new(0, 190, 0, 26);
LMG2L["TextLabel_9"]["Text"] = [[AIDS - Premium Roblox Solution]];
LMG2L["TextLabel_9"]["Position"] = UDim2.new(0, 38, 0, 2);

LMG2L["INFO_a"] = Instance.new("Folder", LMG2L["Lobby_2"]);
LMG2L["INFO_a"]["Name"] = [[INFO]];

LMG2L["Reads_b"] = Instance.new("LocalScript", LMG2L["INFO_a"]);
LMG2L["Reads_b"]["Name"] = [[Reads]];

LMG2L["ImageLabel_c"] = Instance.new("ImageLabel", LMG2L["Lobby_2"]);
LMG2L["ImageLabel_c"]["BorderSizePixel"] = 0;
LMG2L["ImageLabel_c"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["ImageLabel_c"]["Image"] = [[rbxassetid://87704566766571]];
LMG2L["ImageLabel_c"]["Size"] = UDim2.new(0, 28, 0, 26);
LMG2L["ImageLabel_c"]["BackgroundTransparency"] = 1;
LMG2L["ImageLabel_c"]["Position"] = UDim2.new(0, 2, 0, 2);

LMG2L["Main_d"] = Instance.new("Frame", LMG2L["Lobby_2"]);
LMG2L["Main_d"]["BorderSizePixel"] = 0;
LMG2L["Main_d"]["BackgroundColor3"] = Color3.fromRGB(248, 248, 248);
LMG2L["Main_d"]["Size"] = UDim2.new(0, 758, 0, 460);
LMG2L["Main_d"]["Position"] = UDim2.new(0, 0, 0, 28);
LMG2L["Main_d"]["Name"] = [[Main]];

LMG2L["List_e"] = Instance.new("Frame", LMG2L["Main_d"]);
LMG2L["List_e"]["BorderSizePixel"] = 0;
LMG2L["List_e"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["List_e"]["Size"] = UDim2.new(0, 228, 0, 16);
LMG2L["List_e"]["Position"] = UDim2.new(0, 14, 0, 12);
LMG2L["List_e"]["Name"] = [[List]];
LMG2L["List_e"]["BackgroundTransparency"] = 1;

LMG2L["Executor_f"] = Instance.new("Frame", LMG2L["List_e"]);
LMG2L["Executor_f"]["BorderSizePixel"] = 0;
LMG2L["Executor_f"]["BackgroundColor3"] = Color3.fromRGB(233, 233, 233);
LMG2L["Executor_f"]["Size"] = UDim2.new(0, 50, 0, 16);
LMG2L["Executor_f"]["Name"] = [[Executor]];

LMG2L["TextButton_10"] = Instance.new("TextButton", LMG2L["Executor_f"]);
LMG2L["TextButton_10"]["TextWrapped"] = true;
LMG2L["TextButton_10"]["BorderSizePixel"] = 0;
LMG2L["TextButton_10"]["TextSize"] = 12;
LMG2L["TextButton_10"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextButton_10"]["FontFace"] = Font.new([[rbxasset://fonts/families/Roboto.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextButton_10"]["Size"] = UDim2.new(0, 48, 0, 16);
LMG2L["TextButton_10"]["Text"] = [[Executor]];
LMG2L["TextButton_10"]["Position"] = UDim2.new(0, 1, 0, 1);

LMG2L["TextLabel2_11"] = Instance.new("TextLabel", LMG2L["List_e"]);
LMG2L["TextLabel2_11"]["TextSize"] = 12;
LMG2L["TextLabel2_11"]["BackgroundColor3"] = Color3.fromRGB(247, 247, 247);
LMG2L["TextLabel2_11"]["FontFace"] = Font.new([[rbxasset://fonts/families/Roboto.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel2_11"]["Size"] = UDim2.new(0, 39, 0, 12);
LMG2L["TextLabel2_11"]["BorderColor3"] = Color3.fromRGB(233, 233, 233);
LMG2L["TextLabel2_11"]["Text"] = [[Settings]];
LMG2L["TextLabel2_11"]["Name"] = [[TextLabel2]];
LMG2L["TextLabel2_11"]["Position"] = UDim2.new(0, 120, 0, 3);

LMG2L["TextLabel_12"] = Instance.new("TextLabel", LMG2L["List_e"]);
LMG2L["TextLabel_12"]["TextSize"] = 12;
LMG2L["TextLabel_12"]["BackgroundColor3"] = Color3.fromRGB(247, 247, 247);
LMG2L["TextLabel_12"]["FontFace"] = Font.new([[rbxasset://fonts/families/Roboto.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel_12"]["Size"] = UDim2.new(0, 68, 0, 12);
LMG2L["TextLabel_12"]["BorderColor3"] = Color3.fromRGB(233, 233, 233);
LMG2L["TextLabel_12"]["Text"] = [[Admin Panel]];
LMG2L["TextLabel_12"]["Name"] = [[TextLabel]];
LMG2L["TextLabel_12"]["Position"] = UDim2.new(0, 50, 0, 3);

LMG2L["Tabs_13"] = Instance.new("Frame", LMG2L["Main_d"]);
LMG2L["Tabs_13"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["Tabs_13"]["Size"] = UDim2.new(0, 742, 0, 424);
LMG2L["Tabs_13"]["Position"] = UDim2.new(0, 14, 0, 28);
LMG2L["Tabs_13"]["BorderColor3"] = Color3.fromRGB(233, 233, 233);
LMG2L["Tabs_13"]["Name"] = [[Tabs]];

LMG2L["Clear_14"] = Instance.new("TextButton", LMG2L["Tabs_13"]);
LMG2L["Clear_14"]["BorderSizePixel"] = 2;
LMG2L["Clear_14"]["TextSize"] = 14;
LMG2L["Clear_14"]["BackgroundColor3"] = Color3.fromRGB(221, 221, 221);
LMG2L["Clear_14"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["Clear_14"]["Size"] = UDim2.new(0, 90, 0, 26);
LMG2L["Clear_14"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["Clear_14"]["Text"] = [[Clear]];
LMG2L["Clear_14"]["Name"] = [[Clear]];
LMG2L["Clear_14"]["Position"] = UDim2.new(0, 100, 0, 278);

LMG2L["LocalScript_15"] = Instance.new("LocalScript", LMG2L["Clear_14"]);

LMG2L["ScrollingFram_16"] = Instance.new("ScrollingFrame", LMG2L["Tabs_13"]);
LMG2L["ScrollingFram_16"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["ScrollingFram_16"]["Name"] = [[ScrollingFram]];
LMG2L["ScrollingFram_16"]["Size"] = UDim2.new(0, 190, 0, 412);
LMG2L["ScrollingFram_16"]["Position"] = UDim2.new(0, 548, 0, 6);
LMG2L["ScrollingFram_16"]["BorderColor3"] = Color3.fromRGB(191, 191, 191);
LMG2L["ScrollingFram_16"]["ScrollBarThickness"] = 6;
LMG2L["ScrollingFram_16"]["AutomaticCanvasSize"] = Enum.AutomaticSize.Y;

LMG2L["Execute_17"] = Instance.new("TextButton", LMG2L["Tabs_13"]);
LMG2L["Execute_17"]["BorderSizePixel"] = 2;
LMG2L["Execute_17"]["TextSize"] = 14;
LMG2L["Execute_17"]["BackgroundColor3"] = Color3.fromRGB(221, 221, 221);
LMG2L["Execute_17"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["Execute_17"]["Size"] = UDim2.new(0, 90, 0, 26);
LMG2L["Execute_17"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["Execute_17"]["Text"] = [[Execute]];
LMG2L["Execute_17"]["Name"] = [[Execute]];
LMG2L["Execute_17"]["Position"] = UDim2.new(0, 8, 0, 278);

LMG2L["Exe_18"] = Instance.new("LocalScript", LMG2L["Execute_17"]);
LMG2L["Exe_18"]["Name"] = [[Exe]];

LMG2L["OpenFile_19"] = Instance.new("TextButton", LMG2L["Tabs_13"]);
LMG2L["OpenFile_19"]["BorderSizePixel"] = 2;
LMG2L["OpenFile_19"]["TextSize"] = 14;
LMG2L["OpenFile_19"]["BackgroundColor3"] = Color3.fromRGB(221, 221, 221);
LMG2L["OpenFile_19"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["OpenFile_19"]["Size"] = UDim2.new(0, 90, 0, 26);
LMG2L["OpenFile_19"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["OpenFile_19"]["Text"] = [[Open File]];
LMG2L["OpenFile_19"]["Name"] = [[OpenFile]];
LMG2L["OpenFile_19"]["Position"] = UDim2.new(0, 192, 0, 278);

LMG2L["Command_1a"] = Instance.new("Frame", LMG2L["Tabs_13"]);
LMG2L["Command_1a"]["BorderSizePixel"] = 0;
LMG2L["Command_1a"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["Command_1a"]["Size"] = UDim2.new(0, 536, 0, 110);
LMG2L["Command_1a"]["Position"] = UDim2.new(0, 6, 0, 310);
LMG2L["Command_1a"]["Name"] = [[Command]];
LMG2L["Command_1a"]["BackgroundTransparency"] = 1;

LMG2L["Cmds_1b"] = Instance.new("Frame", LMG2L["Command_1a"]);
LMG2L["Cmds_1b"]["BorderSizePixel"] = 0;
LMG2L["Cmds_1b"]["BackgroundColor3"] = Color3.fromRGB(223, 223, 223);
LMG2L["Cmds_1b"]["Size"] = UDim2.new(0, 500, 0, 26);
LMG2L["Cmds_1b"]["Position"] = UDim2.new(0, 34, 0, 84);
LMG2L["Cmds_1b"]["Name"] = [[Cmds]];

LMG2L["TextBox_1c"] = Instance.new("TextBox", LMG2L["Cmds_1b"]);
LMG2L["TextBox_1c"]["TextXAlignment"] = Enum.TextXAlignment.Left;
LMG2L["TextBox_1c"]["BorderSizePixel"] = 0;
LMG2L["TextBox_1c"]["TextSize"] = 10;
LMG2L["TextBox_1c"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextBox_1c"]["Size"] = UDim2.new(0, 500, 0, 24);
LMG2L["TextBox_1c"]["Text"] = [[Coming Soon]];

LMG2L["TextLabel2_1d"] = Instance.new("TextLabel", LMG2L["Command_1a"]);
LMG2L["TextLabel2_1d"]["BorderSizePixel"] = 0;
LMG2L["TextLabel2_1d"]["TextSize"] = 14;
LMG2L["TextLabel2_1d"]["TextXAlignment"] = Enum.TextXAlignment.Left;
LMG2L["TextLabel2_1d"]["TextYAlignment"] = Enum.TextYAlignment.Top;
LMG2L["TextLabel2_1d"]["BackgroundColor3"] = Color3.fromRGB(247, 247, 247);
LMG2L["TextLabel2_1d"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel2_1d"]["RichText"] = true;
LMG2L["TextLabel2_1d"]["Size"] = UDim2.new(0, 534, 0, 79);
LMG2L["TextLabel2_1d"]["Text"] = [[>m AIDS Has Loaded]];
LMG2L["TextLabel2_1d"]["Name"] = [[TextLabel2]];
LMG2L["TextLabel2_1d"]["Position"] = UDim2.new(0, 2, 0, -1);

LMG2L["TextLabel3_1e"] = Instance.new("TextLabel", LMG2L["Command_1a"]);
LMG2L["TextLabel3_1e"]["BorderSizePixel"] = 0;
LMG2L["TextLabel3_1e"]["TextSize"] = 14;
LMG2L["TextLabel3_1e"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextLabel3_1e"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel3_1e"]["Size"] = UDim2.new(0, 24, 0, 22);
LMG2L["TextLabel3_1e"]["Text"] = [[>]];
LMG2L["TextLabel3_1e"]["Name"] = [[TextLabel3]];
LMG2L["TextLabel3_1e"]["Position"] = UDim2.new(0, 4, 0, 86);

LMG2L["TextLabel_1f"] = Instance.new("TextLabel", LMG2L["Command_1a"]);
LMG2L["TextLabel_1f"]["BorderSizePixel"] = 0;
LMG2L["TextLabel_1f"]["TextSize"] = 14;
LMG2L["TextLabel_1f"]["BackgroundColor3"] = Color3.fromRGB(223, 223, 223);
LMG2L["TextLabel_1f"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel_1f"]["Size"] = UDim2.new(0, 534, 0, 80);
LMG2L["TextLabel_1f"]["Text"] = [[You know Alright? This Illegal!!!]];
LMG2L["TextLabel_1f"]["Position"] = UDim2.new(0, 2, 0, 0);

LMG2L["Inject_20"] = Instance.new("TextButton", LMG2L["Tabs_13"]);
LMG2L["Inject_20"]["BorderSizePixel"] = 2;
LMG2L["Inject_20"]["TextSize"] = 14;
LMG2L["Inject_20"]["BackgroundColor3"] = Color3.fromRGB(221, 221, 221);
LMG2L["Inject_20"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["Inject_20"]["Size"] = UDim2.new(0, 76, 0, 24);
LMG2L["Inject_20"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["Inject_20"]["Text"] = [[Inject]];
LMG2L["Inject_20"]["Name"] = [[Inject]];
LMG2L["Inject_20"]["Position"] = UDim2.new(0, 464, 0, 278);

LMG2L["Yey_21"] = Instance.new("LocalScript", LMG2L["Inject_20"]);
LMG2L["Yey_21"]["Name"] = [[Yey]];

LMG2L["R6_22"] = Instance.new("TextButton", LMG2L["Tabs_13"]);
LMG2L["R6_22"]["BorderSizePixel"] = 2;
LMG2L["R6_22"]["TextSize"] = 14;
LMG2L["R6_22"]["BackgroundColor3"] = Color3.fromRGB(221, 221, 221);
LMG2L["R6_22"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["R6_22"]["Size"] = UDim2.new(0, 30, 0, 24);
LMG2L["R6_22"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["R6_22"]["Text"] = [[R6]];
LMG2L["R6_22"]["Name"] = [[R6]];
LMG2L["R6_22"]["Position"] = UDim2.new(0, 428, 0, 278);

LMG2L["LocalScript_23"] = Instance.new("LocalScript", LMG2L["R6_22"]);

LMG2L["Re_24"] = Instance.new("TextButton", LMG2L["Tabs_13"]);
LMG2L["Re_24"]["BorderSizePixel"] = 2;
LMG2L["Re_24"]["TextSize"] = 14;
LMG2L["Re_24"]["BackgroundColor3"] = Color3.fromRGB(221, 221, 221);
LMG2L["Re_24"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["Re_24"]["Size"] = UDim2.new(0, 40, 0, 24);
LMG2L["Re_24"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["Re_24"]["Text"] = [[RE]];
LMG2L["Re_24"]["Name"] = [[Re]];
LMG2L["Re_24"]["Position"] = UDim2.new(0, 386, 0, 278);

LMG2L["ClientServerSwitch_29"] = Instance.new("Frame", LMG2L["Tabs_13"]);
LMG2L["ClientServerSwitch_29"]["BorderSizePixel"] = 2;
LMG2L["ClientServerSwitch_29"]["BorderColor3"] = Color3.fromRGB(171, 171, 171);
LMG2L["ClientServerSwitch_29"]["BackgroundColor3"] = Color3.fromRGB(233, 233, 233);
LMG2L["ClientServerSwitch_29"]["Size"] = UDim2.new(0, 96, 0, 24);
LMG2L["ClientServerSwitch_29"]["Position"] = UDim2.new(0, 286, 0, 278);
LMG2L["ClientServerSwitch_29"]["Name"] = [[ClientServerSwitch]];

LMG2L["ClientServerLabel_2a"] = Instance.new("TextLabel", LMG2L["ClientServerSwitch_29"]);
LMG2L["ClientServerLabel_2a"]["BackgroundTransparency"] = 1;
LMG2L["ClientServerLabel_2a"]["BorderSizePixel"] = 0;
LMG2L["ClientServerLabel_2a"]["Size"] = UDim2.new(1, -26, 1, 0);
LMG2L["ClientServerLabel_2a"]["Position"] = UDim2.new(0, 24, 0, 0);
LMG2L["ClientServerLabel_2a"]["TextSize"] = 11;
LMG2L["ClientServerLabel_2a"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["ClientServerLabel_2a"]["TextColor3"] = Color3.fromRGB(20, 20, 20);
LMG2L["ClientServerLabel_2a"]["Text"] = [[Client]];
LMG2L["ClientServerLabel_2a"]["Name"] = [[ModeLabel]];

LMG2L["ClientServerKnob_2b"] = Instance.new("TextButton", LMG2L["ClientServerSwitch_29"]);
LMG2L["ClientServerKnob_2b"]["BorderSizePixel"] = 1;
LMG2L["ClientServerKnob_2b"]["BorderColor3"] = Color3.fromRGB(120, 120, 120);
LMG2L["ClientServerKnob_2b"]["BackgroundColor3"] = Color3.fromRGB(0, 120, 215);
LMG2L["ClientServerKnob_2b"]["TextColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["ClientServerKnob_2b"]["TextSize"] = 10;
LMG2L["ClientServerKnob_2b"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arimo.json]], Enum.FontWeight.Bold, Enum.FontStyle.Normal);
LMG2L["ClientServerKnob_2b"]["Size"] = UDim2.new(0, 20, 1, -4);
LMG2L["ClientServerKnob_2b"]["Position"] = UDim2.new(0, 2, 0, 2);
LMG2L["ClientServerKnob_2b"]["Text"] = [[ON]];
LMG2L["ClientServerKnob_2b"]["Name"] = [[SwitchKnob]];

LMG2L["ScrollingFrame_25"] = Instance.new("ScrollingFrame", LMG2L["Tabs_13"]);
LMG2L["ScrollingFrame_25"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["ScrollingFrame_25"]["Size"] = UDim2.new(0, 534, 0, 266);
LMG2L["ScrollingFrame_25"]["Position"] = UDim2.new(0, 8, 0, 6);
LMG2L["ScrollingFrame_25"]["BorderColor3"] = Color3.fromRGB(231, 231, 231);
LMG2L["ScrollingFrame_25"]["ScrollBarThickness"] = 6;
LMG2L["ScrollingFrame_25"]["AutomaticCanvasSize"] = Enum.AutomaticSize.Y;

LMG2L["TextLabel_26"] = Instance.new("TextLabel", LMG2L["ScrollingFrame_25"]);
LMG2L["TextLabel_26"]["BorderSizePixel"] = 0;
LMG2L["TextLabel_26"]["TextSize"] = 14;
LMG2L["TextLabel_26"]["TextYAlignment"] = Enum.TextYAlignment.Top;
LMG2L["TextLabel_26"]["BackgroundColor3"] = Color3.fromRGB(196, 196, 196);
LMG2L["TextLabel_26"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextLabel_26"]["TextColor3"] = Color3.fromRGB(71, 191, 131);
LMG2L["TextLabel_26"]["BackgroundTransparency"] = 1;
LMG2L["TextLabel_26"]["Size"] = UDim2.new(0, 74, 0, 266);
LMG2L["TextLabel_26"]["Text"] = [[1]];
LMG2L["TextLabel_26"]["Position"] = UDim2.new(0, 2, 0, 0);

LMG2L["TextBox_27"] = Instance.new("TextBox", LMG2L["ScrollingFrame_25"]);
LMG2L["TextBox_27"]["TextXAlignment"] = Enum.TextXAlignment.Left;
LMG2L["TextBox_27"]["BorderSizePixel"] = 0;
LMG2L["TextBox_27"]["TextEditable"] = true;
LMG2L["TextBox_27"]["TextSize"] = 14;
LMG2L["TextBox_27"]["TextColor3"] = Color3.fromRGB(0, 0, 0);
LMG2L["TextBox_27"]["TextYAlignment"] = Enum.TextYAlignment.Top;
LMG2L["TextBox_27"]["BackgroundColor3"] = Color3.fromRGB(255, 255, 255);
LMG2L["TextBox_27"]["FontFace"] = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal);
LMG2L["TextBox_27"]["MultiLine"] = true;
LMG2L["TextBox_27"]["ClearTextOnFocus"] = false;
LMG2L["TextBox_27"]["Size"] = UDim2.new(0, 458, 0, 266);
LMG2L["TextBox_27"]["Position"] = UDim2.new(0, 76, 0, 0);
LMG2L["TextBox_27"]["Text"] = [[-- Aids solution for hacked]];

LMG2L["FRR_28"] = Instance.new("LocalScript", LMG2L["TextBox_27"]);
LMG2L["FRR_28"]["Name"] = [[FRR]];

local ExecutorState = {
	Injected = false,
	ClientSide = true,
	AnimationPlayed = false,
	InjectBall = nil,
	OpenExecutor = nil,
	CloseExecutor = nil,
	MinimizeExecutor = nil,
	RefreshPack = nil,
	EnsureDrag = nil,
	LockEnglishText = nil,
	ExecuteCode = nil,
	HookGuiButtons = nil
};

ExecutorState.HookGuiButtons = hookButtonsByText;

local function attachLoadedGuiSystem(container)
	if not container then
		return
	end
	for _, child in ipairs(container:GetDescendants()) do
		if child:IsA("LocalScript") then
			child.Disabled = false
		end
	end
	applyRootDragRule(container)
	hookButtonsByText(container)
	lastMovedGui = container
end

local function loadAssetGuiWithButtonHooks(rawInput)
	local assetId = tostring(rawInput or ""):match("(%d+)")
	if not assetId then
		return false
	end

	local ok, objects = pcall(function()
		return game:GetObjects("rbxassetid://" .. assetId)
	end)

	if not ok or type(objects) ~= "table" or #objects == 0 then
		return false
	end

	local looseContainer = nil

	for _, rootObj in ipairs(objects) do
		local allNodes = { rootObj }
		for _, d in ipairs(rootObj:GetDescendants()) do
			table.insert(allNodes, d)
		end

		for _, node in ipairs(allNodes) do
			if node and (node.Parent ~= nil or node == rootObj) then
				if node:IsA("ScreenGui") then
					node.ResetOnSpawn = false
					node.Parent = playerGui
					attachLoadedGuiSystem(node)
				end
			end
		end

		for _, node in ipairs(allNodes) do
			if node and (node.Parent ~= nil or node == rootObj) then
				if node:IsA("GuiObject") and not node:IsDescendantOf(playerGui) then
					if not looseContainer then
						looseContainer = Instance.new("ScreenGui")
						looseContainer.Name = "MovedAssetGUI_" .. assetId
						looseContainer.ResetOnSpawn = false
						looseContainer.Parent = playerGui
					end
					node.Parent = looseContainer

					for _, child in ipairs(node:GetDescendants()) do
						if child:IsA("LocalScript") then
							child.Disabled = false
						end
					end
				end
			end
		end

		if looseContainer then
			attachLoadedGuiSystem(looseContainer)
		end

		if rootObj and rootObj.Parent ~= playerGui and not rootObj:IsDescendantOf(playerGui) then
			rootObj:Destroy()
		end
	end

	return true
end

local LockedEnglishTexts = {};
local function lockEnglishText(instanceObj, englishText)
	if not instanceObj or not (instanceObj:IsA("TextLabel") or instanceObj:IsA("TextButton") or instanceObj:IsA("TextBox")) then
		return;
	end
	LockedEnglishTexts[instanceObj] = tostring(englishText);
	if instanceObj.Text ~= LockedEnglishTexts[instanceObj] then
		instanceObj.Text = LockedEnglishTexts[instanceObj];
	end
	if not instanceObj:GetAttribute("EnglishGuardConnected") then
		instanceObj:SetAttribute("EnglishGuardConnected", true);
		instanceObj:GetPropertyChangedSignal("Text"):Connect(function()
			local expected = LockedEnglishTexts[instanceObj];
			if expected ~= nil and instanceObj.Text ~= expected then
				instanceObj.Text = expected;
			end
		end);
	end
end

local function applyAllEnglishLocks()
	lockEnglishText(LMG2L["TextButton2_4"], [[–]]);
	lockEnglishText(LMG2L["TextButton3_5"], [[□]]);
	lockEnglishText(LMG2L["TextButton_7"], [[X]]);
	lockEnglishText(LMG2L["TextLabel_9"], [[AIDS - Premium Roblox Solution]]);
	lockEnglishText(LMG2L["TextButton_10"], [[Executor]]);
	lockEnglishText(LMG2L["TextLabel2_11"], [[Settings]]);
	lockEnglishText(LMG2L["TextLabel_12"], [[Admin Panel]]);
	lockEnglishText(LMG2L["Clear_14"], [[Clear]]);
	lockEnglishText(LMG2L["Execute_17"], [[Execute]]);
	lockEnglishText(LMG2L["OpenFile_19"], [[Open File]]);
	lockEnglishText(LMG2L["TextBox_1c"], [[Coming Soon]]);
	lockEnglishText(LMG2L["TextLabel2_1d"], [[>m AIDS Has Loaded]]);
	lockEnglishText(LMG2L["TextLabel3_1e"], [[>]]);
	lockEnglishText(LMG2L["TextLabel_1f"], [[You know Alright? This Illegal!!!]]);
	lockEnglishText(LMG2L["Inject_20"], [[Inject]]);
	lockEnglishText(LMG2L["R6_22"], [[R6]]);
	lockEnglishText(LMG2L["Re_24"], [[RE]]);
end

ExecutorState.LockEnglishText = lockEnglishText;
applyAllEnglishLocks();
hookButtonsByText(LMG2L["AIDS_1"]);

local function syncClientServerVisual()
	local isClient = ExecutorState.ClientSide == true;
	local knob = LMG2L["ClientServerKnob_2b"];
	local lbl = LMG2L["ClientServerLabel_2a"];

	local targetPos = isClient and UDim2.new(0, 2, 0, 2) or UDim2.new(1, -22, 0, 2);
	local targetKnobColor = isClient and Color3.fromRGB(0, 120, 215) or Color3.fromRGB(165, 35, 35);

	TweenService:Create(knob, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
		Position = targetPos,
		BackgroundColor3 = targetKnobColor,
	}):Play();

	knob.Text = isClient and "ON" or "OFF";
	lbl.Text = isClient and "Client" or "Server";
	lbl.Position = isClient and UDim2.new(0, 24, 0, 0) or UDim2.new(0, 4, 0, 0);
end

local function toggleClientServerSide()
	ExecutorState.ClientSide = not (ExecutorState.ClientSide == true);
	syncClientServerVisual();
end

LMG2L["ClientServerKnob_2b"].MouseButton1Click:Connect(toggleClientServerSide);
LMG2L["ClientServerSwitch_29"].InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		toggleClientServerSide();
	end
end);
syncClientServerVisual();

local function hasExternalLink(codeStr)
	local lower = string.lower(tostring(codeStr or ""));
	if string.find(lower, "http://", 1, true) or string.find(lower, "https://", 1, true) or string.find(lower, "httpget", 1, true) then
		return true;
	end
	return false;
end

local function executeServerOrRawMode(rawCode)
	local trimmed = tostring(rawCode or ""):gsub("^%s+", ""):gsub("%s+$", "");
	if trimmed == "" then
		return;
	end

	if hasExternalLink(trimmed) then
		return;
	end

	local reqId = trimmed:match("^require%s*%(%s*([%d_]+)%s*%)%s*$") or trimmed:match("^rbxassetid://([%d_]+)$") or trimmed:match("^([%d_]+)$");
	if reqId then
		if loadAssetGuiWithButtonHooks(reqId) then
			return;
		end
		local numericId = tonumber(reqId);
		if numericId and type(require) == "function" then
			local okReq, resReq = pcall(require, numericId);
			if okReq and type(resReq) == "function" then
				pcall(resReq);
				return;
			end
		end
		return;
	end

	if string.find(trimmed, "require", 1, true) and type(require) == "function" and type(loadstring) == "function" then
		local fn = loadstring(trimmed, "@ServerRequire");
		if type(fn) == "function" then
			pcall(fn);
		end
		return;
	end

	if type(loadstring) == "function" then
		local fn = loadstring(trimmed, "@RawServerScript");
		if type(fn) == "function" then
			pcall(fn);
		end
	end
end

ExecutorState.ExecuteCode = function(codeStr)
	local trimmed = tostring(codeStr or ""):gsub("^%s+", ""):gsub("%s+$", "");
	if trimmed == "" then
		return;
	end

	if ExecutorState.ClientSide == true then
		local assetMatch = trimmed:match("^rbxassetid://(%d+)$") or trimmed:match("^(%d+)$");
		if assetMatch then
			loadAssetGuiWithButtonHooks(assetMatch);
			return;
		end
		assert(loadstring(codeStr))();
	else
		executeServerOrRawMode(codeStr);
	end
end;

local function openExecutorUI()
	LMG2L["Lobby_2"].Visible = true;
	LMG2L["Main_d"].Visible = true;
	LMG2L["Lobby_2"].Active = true;
	applyAllEnglishLocks();
	syncClientServerVisual();
	hookButtonsByText(LMG2L["AIDS_1"]);
	if type(ExecutorState.EnsureDrag) == "function" then
		pcall(ExecutorState.EnsureDrag);
	end
	if type(ExecutorState.RefreshPack) == "function" then
		pcall(ExecutorState.RefreshPack);
	end
end

local function closeExecutorUI()
	LMG2L["Lobby_2"].Visible = false;
end

local function minimizeExecutorUI()
	LMG2L["Lobby_2"].Visible = true;
	LMG2L["Main_d"].Visible = false;
end

ExecutorState.OpenExecutor = openExecutorUI;
ExecutorState.CloseExecutor = closeExecutorUI;
ExecutorState.MinimizeExecutor = minimizeExecutorUI;

LMG2L["TextButton2_4"].MouseButton1Click:Connect(function()
	if LMG2L["Main_d"].Visible then
		minimizeExecutorUI();
	else
		openExecutorUI();
	end
end);

LMG2L["TextButton_7"].MouseButton1Click:Connect(function()
	closeExecutorUI();
end);

local function C_8()
	local script = LMG2L["dragg_8"];
	local gui = script.Parent
	local dragging = false
	local activeInput = nil
	local dragStartPos = nil
	local startGuiPos = nil
	local goalGuiPos = nil
	local DRAG_SPEED = 14
	local loopRunning = false

	local function Lerp(a, b, m)
		return a + (b - a) * math.clamp(m, 0, 1)
	end

	local function stopDragging(input)
		if input == nil or input == activeInput then
			dragging = false
			activeInput = nil
		end
	end

	local function startDragging(input)
		if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then
			return
		end
		gui.Active = true
		dragging = true
		activeInput = input
		dragStartPos = input.Position
		startGuiPos = gui.Position
		goalGuiPos = gui.Position
	end

	local function updateDrag(dt)
		if not gui or not gui.Parent then return end
		gui.Active = true

		if dragging and activeInput and dragStartPos and startGuiPos then
			local currentPos = activeInput.Position
			local deltaX = currentPos.X - dragStartPos.X
			local deltaY = currentPos.Y - dragStartPos.Y
			goalGuiPos = UDim2.new(
				startGuiPos.X.Scale,
				startGuiPos.X.Offset + deltaX,
				startGuiPos.Y.Scale,
				startGuiPos.Y.Offset + deltaY
			)
			gui.Position = goalGuiPos
		elseif not dragging and goalGuiPos then
			local cur = gui.Position
			gui.Position = UDim2.new(
				goalGuiPos.X.Scale,
				Lerp(cur.X.Offset, goalGuiPos.X.Offset, dt * DRAG_SPEED),
				goalGuiPos.Y.Scale,
				Lerp(cur.Y.Offset, goalGuiPos.Y.Offset, dt * DRAG_SPEED)
			)
		end
	end

	local function startLoop()
		if loopRunning then return end
		loopRunning = true
		task.spawn(function()
			while gui and gui.Parent do
				local dt = RunService.Heartbeat:Wait()
				pcall(updateDrag, dt)
			end
			loopRunning = false
		end)
	end

	gui.InputBegan:Connect(function(input)
		startDragging(input)
	end)

	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == activeInput then
			updateDrag(1 / 60)
		end
	end)

	gui.InputEnded:Connect(function(input)
		stopDragging(input)
	end)

	UserInputService.InputEnded:Connect(function(input)
		stopDragging(input)
	end)

	ExecutorState.EnsureDrag = function()
		gui.Active = true
		startLoop()
	end

	startLoop()
end;
task.spawn(C_8);

local function C_b()
	local script = LMG2L["Reads_b"];
	print("AIDS Windows10Engine64Bit//Run//DLL")
end;
task.spawn(C_b);

local function C_15()
	local script = LMG2L["LocalScript_15"];
	script.Parent.MouseButton1Click:Connect(function()
		script.Parent.Parent:WaitForChild("ScrollingFrame").TextBox.Text = ""
	end)
end;
task.spawn(C_15);

local function C_18()
	local script = LMG2L["Exe_18"];

	script.Parent.MouseButton1Click:Connect(function()
		if type(ExecutorState.EnsureDrag) == "function" then
			pcall(ExecutorState.EnsureDrag)
		end
		if type(ExecutorState.RefreshPack) == "function" then
			pcall(ExecutorState.RefreshPack)
		end
		local codeText = script.Parent.Parent:WaitForChild("ScrollingFrame").TextBox.Text
		if type(ExecutorState.ExecuteCode) == "function" then
			ExecutorState.ExecuteCode(codeText)
		elseif ExecutorState.ClientSide == true then
			assert(loadstring(codeText))()
		else
			executeServerOrRawMode(codeText)
		end
		applyAllEnglishLocks()
		syncClientServerVisual()
		hookButtonsByText(LMG2L["AIDS_1"])
		if type(ExecutorState.EnsureDrag) == "function" then
			pcall(ExecutorState.EnsureDrag)
		end
	end)
end;
task.spawn(C_18);

local function C_21()
	local script = LMG2L["Yey_21"];

	script.Parent.MouseButton1Click:Connect(function()
		if ExecutorState.AnimationPlayed then
			ExecutorState.Injected = true
			return
		end

		ExecutorState.AnimationPlayed = true
		ExecutorState.Injected = true

		local gui = Instance.new("ScreenGui")
		gui.Parent = Players.LocalPlayer.PlayerGui
		gui.ResetOnSpawn = false

		local chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
		local function randomString(length)
			local s = ""
			for i = 1, length do
				local r = math.random(1, #chars)
				s = s .. chars:sub(r, r)
			end
			return s
		end

		gui.Name = randomString(15)

		local Ball = Instance.new("ImageButton")
		Ball.Name = "InjectedLogoButton"
		Ball.Size = UDim2.new(0, 140, 0, 130)
		Ball.Position = UDim2.new(-0.127000004, 0, 0.407999992, 0)
		Ball.BackgroundColor3 = Color3.new(0, 0, 0)
		Ball.ImageColor3 = Color3.new(1, 1, 1)
		Ball.Image = "rbxassetid://87704566766571"
		Ball.ImageTransparency = 0
		Ball.BackgroundTransparency = 1
		Ball.Active = true
		Ball.Parent = gui

		ExecutorState.InjectBall = Ball

		Ball.MouseButton1Click:Connect(function()
			if ExecutorState.Injected and type(ExecutorState.OpenExecutor) == "function" then
				ExecutorState.OpenExecutor()
			end
		end)

		Ball:TweenPosition(UDim2.new(0.410, 0, 0.400, 0), "Out", "Linear", 0.4, false)
		task.wait(3)
		Ball:TweenPosition(UDim2.new(0.01, 0, 0.813, 0), "Out", "Sine", 0.7, false)

		task.wait(1)

		local info = TweenInfo.new(
			1.3,
			Enum.EasingStyle.Sine,
			Enum.EasingDirection.InOut
		)

		local tweenUp = TweenService:Create(Ball, info, {Rotation = 5})
		local tweenDown = TweenService:Create(Ball, info, {Rotation = -5})

		while Ball and Ball.Parent do
			tweenUp:Play()
			tweenUp.Completed:Wait()

			tweenDown:Play()
			tweenDown.Completed:Wait()
		end
	end)
end;
task.spawn(C_21);

local function C_23()
	local script = LMG2L["LocalScript_23"];
	script.Parent.MouseButton1Click:Connect(function()
		runR6()
	end)
end;
task.spawn(C_23);

local function C_28()
	local script = LMG2L["FRR_28"];
	local textBox = script.Parent
	local lineLabel = textBox.Parent:WaitForChild("TextLabel")
	local scrollFrame = textBox.Parent

	textBox.TextEditable = true
	textBox.ClearTextOnFocus = false
	textBox.MultiLine = true
	scrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y

	local function refreshEditorLayout()
		local rawText = textBox.Text
		local lines = rawText:split("\n")
		local lineText = ""
		local estimatedWrappedLines = 0

		for i = 1, #lines do
			lineText = lineText .. tostring(i) .. "\n"
			local lineLen = #lines[i]
			local extraWraps = math.max(0, math.floor(lineLen / 52))
			estimatedWrappedLines = estimatedWrappedLines + 1 + extraWraps
		end

		lineLabel.Text = lineText

		local totalLines = math.max(#lines, estimatedWrappedLines)
		local totalHeight = math.max(266, totalLines * 20 + 120)
		lineLabel.Size = UDim2.new(0, 74, 0, totalHeight)
		textBox.Size = UDim2.new(0, 458, 0, totalHeight)
		scrollFrame.CanvasSize = UDim2.new(0, 0, 0, totalHeight + 80)
	end

	textBox:GetPropertyChangedSignal("Text"):Connect(refreshEditorLayout)
	textBox:GetPropertyChangedSignal("CursorPosition"):Connect(function()
		local lines = textBox.Text:split("\n")
		local totalHeight = math.max(266, #lines * 20 + 120)
		if scrollFrame.CanvasSize.Y.Offset < totalHeight + 80 then
			refreshEditorLayout()
		end
	end)
	refreshEditorLayout()
end;
task.spawn(C_28);

local function C_ScriptPackLoader()
	local scrollFrame = LMG2L["ScrollingFram_16"]
	local editorBox = LMG2L["TextBox_27"]
	local executorName = "AIDS"
	local packFolderName = executorName .. " script pack"

	scrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y

	local uiListLayout = Instance.new("UIListLayout")
	uiListLayout.Parent = scrollFrame
	uiListLayout.Padding = UDim.new(0, 0)
	uiListLayout.SortOrder = Enum.SortOrder.Name

	local uiPadding = Instance.new("UIPadding")
	uiPadding.Parent = scrollFrame
	uiPadding.PaddingTop = UDim.new(0, 1)
	uiPadding.PaddingBottom = UDim.new(0, 1)
	uiPadding.PaddingLeft = UDim.new(0, 2)
	uiPadding.PaddingRight = UDim.new(0, 2)

	local selectedButton = nil
	local textExtensions = {
		[".txt"] = true,
		[".lua"] = true,
		[".luau"] = true,
		[".json"] = true,
		[".md"] = true,
		[".cfg"] = true,
		[".ini"] = true,
		[".log"] = true
	}

	local function applySelectedStyle(btn)
		btn.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	end

	local function applyNormalStyle(btn)
		if selectedButton == btn then
			applySelectedStyle(btn)
		else
			btn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
			btn.TextColor3 = Color3.fromRGB(0, 0, 0)
		end
	end

	local function hasReadableTextExtension(path)
		local lowerPath = string.lower(tostring(path))
		for ext in pairs(textExtensions) do
			if string.sub(lowerPath, -string.len(ext)) == ext then
				return true
			end
		end
		return false
	end

	local function ensureScriptPackFolder()
		if type(makefolder) ~= "function" then
			return nil, false
		end

		local exists = false
		if type(isfolder) == "function" then
			local ok, res = pcall(isfolder, packFolderName)
			exists = ok and res == true
		end

		if not exists then
			pcall(makefolder, packFolderName)
			if type(isfolder) == "function" then
				local ok, res = pcall(isfolder, packFolderName)
				exists = ok and res == true
			end
		end

		return packFolderName, exists
	end

	local function clearListEntries()
		for _, child in ipairs(scrollFrame:GetChildren()) do
			if child:IsA("TextButton") or child:IsA("TextLabel") then
				child:Destroy()
			end
		end
	end

	local function createStatusLabel(messageText)
		local lbl = Instance.new("TextLabel")
		lbl.Parent = scrollFrame
		lbl.Size = UDim2.new(1, -4, 0, 22)
		lbl.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		lbl.TextColor3 = Color3.fromRGB(0, 0, 0)
		lbl.BorderSizePixel = 0
		lbl.TextSize = 12
		lbl.TextWrapped = true
		lbl.TextXAlignment = Enum.TextXAlignment.Left
		lbl.FontFace = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal)
		lbl.Text = messageText
		lockEnglishText(lbl, messageText)
		return lbl
	end

	local function updateListCanvas()
		local totalContentHeight = math.max(412, uiListLayout.AbsoluteContentSize.Y + 80)
		scrollFrame.CanvasSize = UDim2.new(0, 0, 0, totalContentHeight)
	end

	uiListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateListCanvas)

	local function populateScriptList()
		clearListEntries()
		selectedButton = nil

		local folderPath, folderReady = ensureScriptPackFolder()
		if not folderReady or type(listfiles) ~= "function" or type(readfile) ~= "function" then
			createStatusLabel("Script pack folder unavailable in current environment")
			updateListCanvas()
			return
		end

		local okList, entries = pcall(listfiles, folderPath)
		if not okList or type(entries) ~= "table" then
			createStatusLabel("Could not read " .. packFolderName)
			updateListCanvas()
			return
		end

		local addedCount = 0
		for _, fullPath in ipairs(entries) do
			local isDir = false
			if type(isfolder) == "function" then
				local okDir, resDir = pcall(isfolder, fullPath)
				isDir = okDir and resDir == true
			end

			if not isDir and hasReadableTextExtension(fullPath) then
				local okRead, content = pcall(readfile, fullPath)
				if okRead and type(content) == "string" and #content > 0 then
					addedCount = addedCount + 1

					local fileName = tostring(fullPath):match("([^/\\]+)$") or tostring(fullPath)
					local itemBtn = Instance.new("TextButton")
					itemBtn.Name = fileName
					itemBtn.Parent = scrollFrame
					itemBtn.Size = UDim2.new(1, -4, 0, 20)
					itemBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
					itemBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
					itemBtn.BorderSizePixel = 0
					itemBtn.TextSize = 12
					itemBtn.TextXAlignment = Enum.TextXAlignment.Left
					itemBtn.TextTruncate = Enum.TextTruncate.AtEnd
					itemBtn.FontFace = Font.new([[rbxasset://fonts/families/Arial.json]], Enum.FontWeight.Regular, Enum.FontStyle.Normal)
					itemBtn.Text = " " .. fileName

					applyNormalStyle(itemBtn)

					itemBtn.MouseEnter:Connect(function()
						applySelectedStyle(itemBtn)
					end)

					itemBtn.InputBegan:Connect(function(input)
						if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement then
							applySelectedStyle(itemBtn)
						end
					end)

					itemBtn.MouseLeave:Connect(function()
						applyNormalStyle(itemBtn)
					end)

					itemBtn.InputEnded:Connect(function(input)
						if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement then
							applyNormalStyle(itemBtn)
						end
					end)

					itemBtn.MouseButton1Click:Connect(function()
						local previous = selectedButton
						selectedButton = itemBtn
						if previous and previous.Parent then
							applyNormalStyle(previous)
						end
						applySelectedStyle(itemBtn)

						local okFresh, freshContent = pcall(readfile, fullPath)
						if okFresh and type(freshContent) == "string" then
							editorBox.Text = freshContent
						else
							editorBox.Text = content
						end
					end)
				end
			end
		end

		if addedCount == 0 then
			createStatusLabel("No readable text files found in " .. packFolderName)
		end

		updateListCanvas()
	end

	ExecutorState.RefreshPack = populateScriptList

	LMG2L["OpenFile_19"].MouseButton1Click:Connect(function()
		populateScriptList()
	end)

	populateScriptList()
end
task.spawn(C_ScriptPackLoader);

return LMG2L["AIDS_1"], require;
