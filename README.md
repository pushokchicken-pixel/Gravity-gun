--========================================================
-- GRAVITY GUN 2027
-- ONE LOCAL SCRIPT | MOBILE
-- FIXED SCROLLING | CUSTOM SLIDER INPUT
-- ROTATION 2 | 0.001 PRECISION | OBJECT CONTROL
--========================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local TOOL_NAME = "Gravity Gun"

local SETTINGS = {
	Distance = 12, MinDistance = 2, MaxDistance = 100,
	Height = 3, MinHeight = -20, MaxHeight = 50,
	Responsiveness = 35, MaxForce = 100000000,
	MaxVelocity = 100, SpinSpeed = 8,
	ESP = true, WorldESP = false, SpinOnHit = false,
	Enabled = true, RestorePosition = true,
	AutoShowCircle = true, KickPower = 100, PullPower = 85,
	ClickColor = Color3.fromRGB(235,245,255),
	NormalColor = Color3.fromRGB(70,130,255)
}

local MODES = {
	{Name = "Деталь / Деталь", Highlight = "Part", Attract = "Part"},
	{Name = "Модель / Модель", Highlight = "Model", Attract = "Model"},
	{Name = "Модель / Деталь", Highlight = "Model", Attract = "Part"},
	{Name = "Деталь / Модель", Highlight = "Part", Attract = "Model"}
}

local themes = {
	{name="Классика",bg=Color3.fromRGB(20,20,20),header=Color3.fromRGB(40,40,40),normal=Color3.fromRGB(120,120,120),grab=Color3.fromRGB(50,150,230),close=Color3.fromRGB(80,80,200)},
	{name="Лето",bg=Color3.fromRGB(25,75,48),header=Color3.fromRGB(40,125,75),normal=Color3.fromRGB(75,150,100),grab=Color3.fromRGB(50,210,125),close=Color3.fromRGB(70,130,190)},
	{name="Зима",bg=Color3.fromRGB(20,45,75),header=Color3.fromRGB(40,85,130),normal=Color3.fromRGB(75,125,170),grab=Color3.fromRGB(55,185,245),close=Color3.fromRGB(70,110,190)},
	{name="Новый год",bg=Color3.fromRGB(65,20,30),header=Color3.fromRGB(110,30,45),normal=Color3.fromRGB(145,65,75),grab=Color3.fromRGB(220,65,75),close=Color3.fromRGB(70,100,170)},
	{name="Хэллоуин",bg=Color3.fromRGB(35,20,15),header=Color3.fromRGB(90,40,15),normal=Color3.fromRGB(135,65,20),grab=Color3.fromRGB(255,125,25),close=Color3.fromRGB(150,65,20)},
	{name="Пасха",bg=Color3.fromRGB(65,45,75),header=Color3.fromRGB(115,75,135),normal=Color3.fromRGB(155,110,170),grab=Color3.fromRGB(230,135,190),close=Color3.fromRGB(100,110,190)},
	{name="Неон",bg=Color3.fromRGB(10,10,22),header=Color3.fromRGB(30,20,55),normal=Color3.fromRGB(75,45,115),grab=Color3.fromRGB(190,45,255),close=Color3.fromRGB(100,70,200)},
	{name="Океан",bg=Color3.fromRGB(10,40,55),header=Color3.fromRGB(20,75,100),normal=Color3.fromRGB(45,115,140),grab=Color3.fromRGB(35,195,225),close=Color3.fromRGB(60,110,190)},
	{name="Космос",bg=Color3.fromRGB(15,10,40),header=Color3.fromRGB(40,25,80),normal=Color3.fromRGB(80,60,130),grab=Color3.fromRGB(145,90,255),close=Color3.fromRGB(100,70,200)}
}

local selectedTheme = 1
local theme = themes[selectedTheme]
local selectedMode = 1

local character, humanoid, root
local tool, equipped, grabbed = nil, false, false
local target, clickedPart, selectedPart
local originalStates = {}
local attachment, alignPosition, angularVelocity
local rotation2Constraint
local rotation2Enabled = false
local rotation2Angles = Vector3.zero
local rotation2Step = 1
local rotation2StepOptions = {0.001, 0.01, 0.1, 1, 5, 15, 45}
local rotation2StepIndex = 4
local objectMoveX = 0
local objectMoveZ = 0
local highlights = {}
local worldHighlights = {}
local toolConnections = {}
local respawnGeneration = 0
local lastToolClick = 0
local noWeapon = false
local showCircle = true
local currentPage = "Main"

local gui, frame, header, status, circle, circleStroke
local mainPage, settingsPage, infoPage, objectsPage
local tabMain, tabSettings, tabInfo, tabObjects
local modeName, themeName
local objectListPage, objectDetailsPage
local objectCountLabel

local rotation2StatusLabel
local rotation2AngleButton
local rotation2StepLabel
local rotation2Input
local rotation2Panel
local objectControlStatus

local function make(className, properties, parent)
	local object = Instance.new(className)
	for key, value in pairs(properties or {}) do
		object[key] = value
	end
	object.Parent = parent
	return object
end

local function message(value)
	if status and status.Parent then
		status.Text = tostring(value)
	end
end

local function disconnectAll(list)
	for _, connection in ipairs(list) do
		if connection then connection:Disconnect() end
	end
	table.clear(list)
end

local function getCharacter()
	return player.Character
end

local function getRoot()
	local char = getCharacter()
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid()
	local char = getCharacter()
	return char and char:FindFirstChildOfClass("Humanoid")
end

local function isPlayerCharacter(part)
	if not part then return false end
	local model = part:FindFirstAncestorOfClass("Model")
	return model and Players:GetPlayerFromCharacter(model) ~= nil
end

local function validTarget(part)
	return part
		and part:IsA("BasePart")
		and part.Parent ~= nil
		and part:IsDescendantOf(Workspace)
		and not part.Anchored
		and not isPlayerCharacter(part)
end

local function getRayTarget(position)
	local camera = Workspace.CurrentCamera
	if not camera then return nil end

	local ray = camera:ViewportPointToRay(position.X, position.Y)
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.IgnoreWater = true

	local ignored = {}
	if getCharacter() then
		table.insert(ignored, getCharacter())
	end

	params.FilterDescendantsInstances = ignored
	local result = Workspace:Raycast(ray.Origin, ray.Direction * 1000, params)
	return result and result.Instance
end

local function getAssemblyParts(part)
	local result = {}
	local added = {}

	if not part or not part:IsA("BasePart") then
		return result
	end

	table.insert(result, part)
	added[part] = true

	for _, connected in ipairs(part:GetConnectedParts(true)) do
		if connected:IsA("BasePart") and not added[connected] then
			added[connected] = true
			table.insert(result, connected)
		end
	end

	return result
end

local function getAssemblyRoot(part)
	return part and (part.AssemblyRootPart or part)
end

local function getModelForPart(part)
	local model = part and part:FindFirstAncestorOfClass("Model")
	if model and not Players:GetPlayerFromCharacter(model) then
		return model
	end
	return part
end

local function saveOriginalStates(parts)
	table.clear(originalStates)
	for _, part in ipairs(parts) do
		if part and part.Parent then
			originalStates[part] = {
				CFrame = part.CFrame,
				Anchored = part.Anchored,
				CanCollide = part.CanCollide,
				CanTouch = part.CanTouch,
				CanQuery = part.CanQuery
			}
		end
	end
end

local function restoreOriginalStates()
	for part, state in pairs(originalStates) do
		if part and part.Parent then
			part.Anchored = state.Anchored
			part.CanCollide = state.CanCollide
			part.CanTouch = state.CanTouch
			part.CanQuery = state.CanQuery
		end
	end
end

local function restoreOriginalPosition()
	if not SETTINGS.RestorePosition then return end

	for part, state in pairs(originalStates) do
		if part and part.Parent and not state.Anchored then
			part.AssemblyLinearVelocity = Vector3.zero
			part.AssemblyAngularVelocity = Vector3.zero
			part.CFrame = state.CFrame
		end
	end
end

local function removeHighlight()
	for _, highlight in ipairs(highlights) do
		if highlight and highlight.Parent then
			highlight:Destroy()
		end
	end
	table.clear(highlights)
end

local function updateHighlight()
	removeHighlight()

	if not SETTINGS.ESP or not grabbed or not clickedPart then
		return
	end

	local adornee = MODES[selectedMode].Highlight == "Model"
		and getModelForPart(clickedPart)
		or clickedPart

	if adornee and adornee.Parent then
		table.insert(highlights, make("Highlight", {
			Adornee = adornee,
			FillColor = theme.grab,
			OutlineColor = Color3.fromRGB(220,240,255),
			FillTransparency = 0.7,
			OutlineTransparency = 0,
			DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		}, playerGui))
	end
end

local function removeWorldESP()
	for part, highlight in pairs(worldHighlights) do
		if highlight and highlight.Parent then
			highlight:Destroy()
		end
		worldHighlights[part] = nil
	end
end

local function addWorldESP(part)
	if not SETTINGS.WorldESP or not validTarget(part) then return end
	if worldHighlights[part] then return end

	worldHighlights[part] = make("Highlight", {
		Adornee = part,
		FillColor = Color3.fromRGB(255,190,65),
		OutlineColor = Color3.fromRGB(255,245,180),
		FillTransparency = 0.82,
		DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	}, playerGui)
end

local function refreshWorldESP()
	if not SETTINGS.WorldESP then
		removeWorldESP()
		return
	end

	removeWorldESP()

	for _, item in ipairs(Workspace:GetDescendants()) do
		if item:IsA("BasePart") then
			addWorldESP(item)
		end
	end
end

local function setWorldESP(value)
	SETTINGS.WorldESP = value
	refreshWorldESP()
end

Workspace.DescendantAdded:Connect(function(item)
	if item:IsA("BasePart") and SETTINGS.WorldESP then
		task.defer(function()
			addWorldESP(item)
		end)
	end
end)

Workspace.DescendantRemoving:Connect(function(item)
	local highlight = worldHighlights[item]
	if highlight then
		highlight:Destroy()
		worldHighlights[item] = nil
	end
end)

local function updateModeDisplay()
	if modeName then
		modeName.Text = "Режим: " .. MODES[selectedMode].Name
	end
	if grabbed then
		updateHighlight()
	end
end

--========================================================
-- OLD ROTATION SYSTEM - НЕ ИЗМЕНЕНА
--========================================================

local function stopSpin()
	if angularVelocity then
		angularVelocity:Destroy()
		angularVelocity = nil
	end
end

local function startSpin()
	if not target or not attachment then return end
	stopSpin()

	angularVelocity = make("AngularVelocity", {
		Attachment0 = attachment,
		RelativeTo = Enum.ActuatorRelativeTo.World,
		AngularVelocity = Vector3.new(0, SETTINGS.SpinSpeed, 0),
		MaxTorque = SETTINGS.MaxForce
	}, target)
end

--========================================================
-- ROTATION 2 - ОТДЕЛЬНАЯ СИСТЕМА
--========================================================

local function formatAngle(number)
	return string.format("%.3f", number)
end

local function updateRotation2Display()
	if rotation2StatusLabel then
		rotation2StatusLabel.Text = rotation2Enabled
			and "Вращение 2: ВКЛ"
			or "Вращение 2: ВЫКЛ"
	end

	if rotation2AngleButton then
		rotation2AngleButton.Text =
			"X: " .. formatAngle(rotation2Angles.X)
			.. "°   Y: " .. formatAngle(rotation2Angles.Y)
			.. "°   Z: " .. formatAngle(rotation2Angles.Z) .. "°"
	end

	if rotation2StepLabel then
		rotation2StepLabel.Text = "Шаг поворота: " .. tostring(rotation2Step)
	end

	if objectControlStatus then
		objectControlStatus.Text = grabbed
			and ("Управляется: " .. (clickedPart and clickedPart.Name or "предмет"))
			or "Предмет не захвачен"
	end
end

local function getRotation2CFrame()
	return CFrame.fromOrientation(
		math.rad(rotation2Angles.X),
		math.rad(rotation2Angles.Y),
		math.rad(rotation2Angles.Z)
	)
end

local function stopRotation2()
	rotation2Enabled = false

	if rotation2Constraint then
		rotation2Constraint:Destroy()
		rotation2Constraint = nil
	end

	if target and target.Parent then
		target.AssemblyAngularVelocity = Vector3.zero
	end

	updateRotation2Display()
end

local function enableRotation2()
	if not grabbed or not target or not target.Parent or not attachment then
		message("Сначала захвати предмет")
		return
	end

	if rotation2Enabled then
		message("Вращение 2 уже включено")
		return
	end

	local rx, ry, rz = target.CFrame:ToOrientation()
	rotation2Angles = Vector3.new(
		math.deg(rx),
		math.deg(ry),
		math.deg(rz)
	)

	rotation2Constraint = make("AlignOrientation", {
		Name = "GravityGunRotation2",
		Mode = Enum.OrientationAlignmentMode.OneAttachment,
		Attachment0 = attachment,
		CFrame = getRotation2CFrame(),
		Responsiveness = 30,
		MaxTorque = SETTINGS.MaxForce,
		RigidityEnabled = false
	}, target)

	rotation2Enabled = true
	updateRotation2Display()
	message("Вращение 2 включено")
end

local function setRotation2Enabled(value)
	if value then
		enableRotation2()
	else
		stopRotation2()
		message("Вращение 2 выключено")
	end
end

local function rotate2(axis, direction)
	if not grabbed or not target or not target.Parent then
		message("Сначала захвати предмет")
		return
	end

	if not rotation2Enabled then
		enableRotation2()
		if not rotation2Enabled then return end
	end

	local amount = rotation2Step * direction

	if axis == "X" then
		rotation2Angles = Vector3.new(
			rotation2Angles.X + amount,
			rotation2Angles.Y,
			rotation2Angles.Z
		)
	elseif axis == "Y" then
		rotation2Angles = Vector3.new(
			rotation2Angles.X,
			rotation2Angles.Y + amount,
			rotation2Angles.Z
		)
	elseif axis == "Z" then
		rotation2Angles = Vector3.new(
			rotation2Angles.X,
			rotation2Angles.Y,
			rotation2Angles.Z + amount
		)
	end

	if rotation2Constraint and rotation2Constraint.Parent then
		rotation2Constraint.CFrame = getRotation2CFrame()
	end

	updateRotation2Display()
end

local function setRotation2Step(index)
	rotation2StepIndex = math.clamp(index, 1, #rotation2StepOptions)
	rotation2Step = rotation2StepOptions[rotation2StepIndex]
	updateRotation2Display()
	message("Шаг поворота: " .. tostring(rotation2Step))
end

local function applyRotation2Input()
	if not rotation2Input then return end

	local raw = rotation2Input.Text
	local x, y, z = raw:match("^%s*([%+%-%.%d]+)%s*[,; ]%s*([%+%-%.%d]+)%s*[,; ]%s*([%+%-%.%d]+)%s*$")

	if not x then
		message("Введи три угла: X, Y, Z")
		return
	end

	x, y, z = tonumber(x), tonumber(y), tonumber(z)

	if not x or not y or not z
		or x ~= x or y ~= y or z ~= z
		or math.abs(x) == math.huge
		or math.abs(y) == math.huge
		or math.abs(z) == math.huge then
		message("Некорректные углы")
		return
	end

	rotation2Angles = Vector3.new(x, y, z)

	if not rotation2Enabled then
		enableRotation2()
	end

	if rotation2Enabled and rotation2Constraint then
		rotation2Constraint.CFrame = getRotation2CFrame()
	end

	updateRotation2Display()
	rotation2Input.Visible = false
	rotation2Input:ReleaseFocus()
	message("Углы установлены")
end

--========================================================
-- OBJECT CONTROL
--========================================================

local function moveControlledObject(direction)
	if not grabbed or not target or not target.Parent then
		message("Сначала захвати предмет")
		return
	end

	local step = 1.5

	if direction == "Forward" then
		objectMoveZ -= step
	elseif direction == "Backward" then
		objectMoveZ += step
	elseif direction == "Left" then
		objectMoveX -= step
	elseif direction == "Right" then
		objectMoveX += step
	elseif direction == "Up" then
		SETTINGS.Height = math.clamp(
			SETTINGS.Height + step,
			SETTINGS.MinHeight,
			SETTINGS.MaxHeight
		)
	elseif direction == "Down" then
		SETTINGS.Height = math.clamp(
			SETTINGS.Height - step,
			SETTINGS.MinHeight,
			SETTINGS.MaxHeight
		)
	end

	message("Положение предмета изменено")
end

local function resetObjectControl()
	objectMoveX = 0
	objectMoveZ = 0
	SETTINGS.Height = 3
	message("Положение управления сброшено")
end

--========================================================
-- RELEASE / GRAB
--========================================================

local function releaseObject()
	if not grabbed and not target then return end

	grabbed = false
	stopSpin()
	stopRotation2()
	removeHighlight()

	if alignPosition then
		alignPosition:Destroy()
		alignPosition = nil
	end

	if attachment then
		attachment:Destroy()
		attachment = nil
	end

	target = nil
	clickedPart = nil
	objectMoveX = 0
	objectMoveZ = 0

	restoreOriginalStates()
	table.clear(originalStates)

	updateRotation2Display()
	message("Предмет отпущен")
end

local function grabObject(part)
	if not SETTINGS.Enabled then
		message("Пушка выключена")
		return
	end

	if grabbed then
		releaseObject()
	end

	if not validTarget(part) then
		message("Нельзя захватить эту деталь")
		return
	end

	local attractionTarget = MODES[selectedMode].Attract == "Model"
		and getAssemblyRoot(part)
		or part

	if not attractionTarget or attractionTarget.Anchored then
		message("Предмет недоступен")
		return
	end

	local parts = MODES[selectedMode].Attract == "Model"
		and getAssemblyParts(part)
		or {part}

	if #parts == 0 then
		message("Нет доступных частей")
		return
	end

	clickedPart = part
	selectedPart = part
	target = attractionTarget

	saveOriginalStates(parts)

	attachment = make("Attachment", {
		Name = "GravityGunAttachment"
	}, target)

	alignPosition = make("AlignPosition", {
		Name = "GravityGunPosition",
		Mode = Enum.PositionAlignmentMode.OneAttachment,
		Attachment0 = attachment,
		ApplyAtCenterOfMass = true,
		MaxForce = SETTINGS.MaxForce,
		MaxVelocity = SETTINGS.MaxVelocity,
		Responsiveness = SETTINGS.Responsiveness,
		RigidityEnabled = false,
		Position = target.Position
	}, target)

	grabbed = true
	objectMoveX = 0
	objectMoveZ = 0

	updateHighlight()
	updateRotation2Display()
	message("Захвачено: " .. part.Name)
end

local function getSelectedTarget()
	if selectedPart and validTarget(selectedPart) then
		return selectedPart
	end

	local part = getRayTarget(UIS:GetMouseLocation())
	if part and validTarget(part) then
		selectedPart = part
		return part
	end

	return nil
end

local function teleportPlayerToObject(part)
	part = part or getSelectedTarget()

	if not part or not validTarget(part) then
		message("Выбери доступный предмет")
		return
	end

	local currentRoot = getRoot()
	if not currentRoot then return end

	local destination = part.CFrame * CFrame.new(0, 3, 5)
	currentRoot.AssemblyLinearVelocity = Vector3.zero
	currentRoot.CFrame = CFrame.lookAt(destination.Position, part.Position)

	message("Перемещение к: " .. part.Name)
end

local function pullObjectToPlayer(part)
	part = part or getSelectedTarget()

	if not part or not validTarget(part) then
		message("Предмет недоступен")
		return
	end

	local currentRoot = getRoot()
	if not currentRoot then return end

	local assemblyRoot = getAssemblyRoot(part)
	local direction = currentRoot.Position - assemblyRoot.Position

	if direction.Magnitude < 0.1 then
		direction = currentRoot.CFrame.LookVector
	end

	assemblyRoot.AssemblyLinearVelocity =
		direction.Unit * SETTINGS.PullPower + Vector3.new(0,18,0)

	assemblyRoot.AssemblyAngularVelocity = Vector3.zero
	message("Притягивание: " .. part.Name)
end

local function kickGrabbedObject()
	if not grabbed or not target or not target.Parent then
		message("Сначала захвати предмет")
		return
	end

	local currentRoot = getRoot()
	if not currentRoot then
		releaseObject()
		return
	end

	local kicked = target
	local direction = kicked.Position - currentRoot.Position

	if direction.Magnitude < 0.1 then
		direction = currentRoot.CFrame.LookVector
	end

	if alignPosition then
		alignPosition:Destroy()
		alignPosition = nil
	end

	if attachment then
		attachment:Destroy()
		attachment = nil
	end

	stopSpin()
	stopRotation2()
	removeHighlight()
	grabbed = false

	kicked.AssemblyLinearVelocity = direction.Unit * SETTINGS.KickPower
	kicked.AssemblyAngularVelocity = Vector3.zero

	target = nil
	clickedPart = nil
	objectMoveX = 0
	objectMoveZ = 0
	table.clear(originalStates)

	updateRotation2Display()
	message("Предмет отброшен")
end

local function activateGun()
	if not SETTINGS.Enabled then
		message("Пушка выключена")
		return
	end

	if not noWeapon and not equipped then
		message("Экипируй Gravity Gun")
		return
	end

	if grabbed then
		local now = os.clock()

		if now - lastToolClick <= 0.35 then
			lastToolClick = 0
			kickGrabbedObject()
		else
			lastToolClick = now
			message("Нажми ещё раз для отбрасывания")
		end
		return
	end

	local part = getRayTarget(UIS:GetMouseLocation())

	if part and validTarget(part) then
		selectedPart = part
		grabObject(part)
	else
		message("Предмет не найден")
	end
end

local function clearToolConnections()
	disconnectAll(toolConnections)
end

local function connectTool(newTool)
	if not newTool or not newTool:IsA("Tool") then return end
	if tool == newTool and #toolConnections > 0 then return end

	clearToolConnections()
	tool = newTool

	table.insert(toolConnections, newTool.Equipped:Connect(function()
		equipped = true
		message("Gravity Gun готов")
	end))

	table.insert(toolConnections, newTool.Unequipped:Connect(function()
		equipped = false
		if not noWeapon then
			releaseObject()
		end
	end))

	table.insert(toolConnections, newTool.Activated:Connect(function()
		if not noWeapon then
			activateGun()
		end
	end))

	table.insert(toolConnections, newTool.Destroying:Connect(function()
		if tool == newTool then
			equipped = false
			tool = nil
			releaseObject()
			clearToolConnections()
		end
	end))
end

local function findGravityTool()
	local backpack = player:FindFirstChildOfClass("Backpack")
	local found = backpack and backpack:FindFirstChild(TOOL_NAME)

	if found then return found end

	local char = getCharacter()
	return char and char:FindFirstChild(TOOL_NAME)
end

local function ensureTool()
	local found = findGravityTool()

	if found then
		connectTool(found)
		return found
	end

	local backpack = player:WaitForChild("Backpack")
	local newTool = make("Tool", {
		Name = TOOL_NAME,
		RequiresHandle = false,
		CanBeDropped = false,
		ToolTip = "Gravity Gun"
	}, backpack)

	connectTool(newTool)
	return newTool
end

--========================================================
-- GUI
--========================================================

local oldGui = playerGui:FindFirstChild("GravityGunMenu")
if oldGui then
	oldGui:Destroy()
end

gui = make("ScreenGui", {
	Name = "GravityGunMenu",
	ResetOnSpawn = false,
	DisplayOrder = 100,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling
}, playerGui)

circle = make("TextButton", {
	Name = "Circle",
	Size = UDim2.new(0,60,0,60),
	Position = UDim2.new(0,20,0.6,0),
	BackgroundColor3 = SETTINGS.NormalColor,
	Text = "🧲",
	TextScaled = true,
	TextColor3 = Color3.new(1,1,1),
	BorderSizePixel = 0,
	AutoButtonColor = false,
	Active = true
}, gui)

make("UICorner", {CornerRadius=UDim.new(1,0)}, circle)
circleStroke = make("UIStroke", {
	Color = Color3.fromRGB(190,220,255),
	Thickness = 2
}, circle)

frame = make("Frame", {
	Name = "MainFrame",
	Size = UDim2.new(0,280,0,410),
	Position = UDim2.new(0.5,-140,0.5,-205),
	BackgroundColor3 = theme.bg,
	BackgroundTransparency = 0.3,
	Visible = false,
	Active = true,
	BorderSizePixel = 0
}, gui)

make("UICorner", {CornerRadius=UDim.new(0,12)}, frame)

header = make("TextLabel", {
	Size = UDim2.new(1,0,0,36),
	BackgroundColor3 = theme.header,
	Text = "Gravity Gun 2027",
	TextScaled = true,
	TextColor3 = Color3.new(1,1,1),
	Active = true
}, frame)

make("UICorner", {CornerRadius=UDim.new(0,12)}, header)

status = make("TextLabel", {
	Size = UDim2.new(0.9,0,0,20),
	Position = UDim2.new(0.05,0,0,37),
	BackgroundTransparency = 1,
	Text = "Готов к работе",
	TextColor3 = Color3.new(1,1,1),
	TextScaled = true
}, frame)

local function makeButton(parent, textValue, callback, color)
	local button = make("TextButton", {
		Size = UDim2.new(1,-5,0,35),
		BackgroundColor3 = color or theme.normal,
		Text = textValue,
		TextScaled = true,
		TextWrapped = true,
		TextColor3 = Color3.new(1,1,1),
		BorderSizePixel = 0,
		AutoButtonColor = true
	}, parent)

	make("UICorner", {CornerRadius=UDim.new(0,6)}, button)
	button.Activated:Connect(callback)

	return button
end

local function makeLabel(parent, textValue, height)
	return make("TextLabel", {
		Size = UDim2.new(1,-5,0,height or 32),
		BackgroundTransparency = 1,
		Text = textValue,
		TextScaled = true,
		TextColor3 = Color3.new(1,1,1),
		TextWrapped = true
	}, parent)
end

--========================================================
-- FIXED SCROLLING PAGES
--========================================================

local function newPage(name, parent)
	local page = make("ScrollingFrame", {
		Name = name,
		Size = UDim2.new(1,-8,1,-139),
		Position = UDim2.new(0,4,0,94),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 10,
		ScrollBarImageColor3 = theme.grab,
		CanvasSize = UDim2.new(0,0,0,0),
		AutomaticCanvasSize = Enum.AutomaticSize.None,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		ScrollingEnabled = true,
		Active = true,
		Selectable = false,
		ElasticBehavior = Enum.ElasticBehavior.Always,
		Visible = false,
		ClipsDescendants = true
	}, parent)

	local layout = make("UIListLayout", {
		Padding = UDim.new(0,6),
		SortOrder = Enum.SortOrder.LayoutOrder
	}, page)

	make("UIPadding", {
		PaddingTop = UDim.new(0,5),
		PaddingLeft = UDim.new(0,5),
		PaddingRight = UDim.new(0,5),
		PaddingBottom = UDim.new(0,20)
	}, page)

	local function updateCanvas()
		page.CanvasSize = UDim2.new(
			0,0,
			0,layout.AbsoluteContentSize.Y + 35
		)
	end

	layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateCanvas)
	page:GetPropertyChangedSignal("AbsoluteSize"):Connect(updateCanvas)

	task.defer(updateCanvas)

	return page
end

local tabBar = make("Frame", {
	Size = UDim2.new(1,-8,0,30),
	Position = UDim2.new(0,4,0,60),
	BackgroundTransparency = 1
}, frame)

make("UIListLayout", {
	FillDirection = Enum.FillDirection.Horizontal,
	HorizontalAlignment = Enum.HorizontalAlignment.Center,
	VerticalAlignment = Enum.VerticalAlignment.Center,
	Padding = UDim.new(0,4),
	SortOrder = Enum.SortOrder.LayoutOrder
}, tabBar)

local function makeTab(textValue)
	local button = make("TextButton", {
		Size = UDim2.new(0.24,0,1,0),
		BackgroundColor3 = theme.normal,
		Text = textValue,
		TextScaled = true,
		TextColor3 = Color3.new(1,1,1),
		BorderSizePixel = 0
	}, tabBar)

	make("UICorner", {CornerRadius=UDim.new(0,5)}, button)
	return button
end

tabMain = makeTab("Главная")
tabSettings = makeTab("Настройки")
tabInfo = makeTab("Инфо")
tabObjects = makeTab("Предметы")

mainPage = newPage("Main", frame)
settingsPage = newPage("Settings", frame)
infoPage = newPage("Info", frame)
objectsPage = newPage("Objects", frame)

--========================================================
-- SLIDERS WITH DOUBLE TAP INPUT
--========================================================

local function makeSlider(parent, labelText, minimum, maximum, initial, callback)
	local container = make("Frame", {
		Size = UDim2.new(1,-5,0,76),
		BackgroundColor3 = theme.header,
		BorderSizePixel = 0,
		ClipsDescendants = false
	}, parent)

	make("UICorner", {CornerRadius=UDim.new(0,6)}, container)

	local value = initial
	local lastTapTime = 0
	local dragging = false
	local activeInput = nil
	local inputBoxOpen = false

	local title = make("TextLabel", {
		Size = UDim2.new(1,-12,0,27),
		Position = UDim2.new(0,6,0,0),
		BackgroundTransparency = 1,
		Text = labelText .. ": " .. tostring(value),
		TextColor3 = Color3.new(1,1,1),
		TextScaled = true
	}, container)

	local bar = make("TextButton", {
		Size = UDim2.new(1,-24,0,14),
		Position = UDim2.new(0,12,0,43),
		BackgroundColor3 = Color3.fromRGB(65,75,90),
		BorderSizePixel = 0,
		Text = "",
		AutoButtonColor = false,
		Active = true
	}, container)

	make("UICorner", {CornerRadius=UDim.new(1,0)}, bar)

	local fill = make("Frame", {
		Size = UDim2.new(0,0,1,0),
		BackgroundColor3 = theme.grab,
		BorderSizePixel = 0
	}, bar)

	make("UICorner", {CornerRadius=UDim.new(1,0)}, fill)

	local knob = make("Frame", {
		Size = UDim2.new(0,20,0,20),
		AnchorPoint = Vector2.new(0.5,0.5),
		Position = UDim2.new(0,0,0.5,0),
		BackgroundColor3 = Color3.new(1,1,1),
		BorderSizePixel = 0,
		Active = false
	}, bar)

	make("UICorner", {CornerRadius=UDim.new(1,0)}, knob)

	local editBox = make("TextBox", {
		Size = UDim2.new(1,-16,0,34),
		Position = UDim2.new(0,8,0,21),
		BackgroundColor3 = Color3.fromRGB(25,30,40),
		TextColor3 = Color3.new(1,1,1),
		PlaceholderColor3 = Color3.fromRGB(180,190,205),
		PlaceholderText = "Число: -1, 0.1, 25.5",
		Text = "",
		TextScaled = true,
		ClearTextOnFocus = false,
		Visible = false,
		BorderSizePixel = 0,
		ZIndex = 20,
		MultiLine = false
	}, container)

	make("UICorner", {CornerRadius=UDim.new(0,6)}, editBox)
	make("UIStroke", {
		Color = theme.grab,
		Thickness = 2
	}, editBox)

	local function getProgress(number)
		local range = maximum - minimum
		if range == 0 then return 0 end
		return math.clamp((number - minimum) / range, 0, 1)
	end

	local function updateVisual()
		local progress = getProgress(value)

		fill.Size = UDim2.new(progress,0,1,0)
		knob.Position = UDim2.new(progress,0,0.5,0)

		title.Text = labelText .. ": " .. tostring(value)

		if value < minimum or value > maximum then
			title.Text = labelText .. ": " .. tostring(value) .. " (вне шкалы)"
		end
	end

	local function setValue(number)
		if typeof(number) ~= "number" then return end
		if number ~= number or number == math.huge or number == -math.huge then
			return
		end

		value = number
		updateVisual()
		callback(value)
	end

	local function closeInput()
		inputBoxOpen = false
		editBox:ReleaseFocus()
		editBox.Visible = false
		bar.Visible = true
		knob.Visible = true
	end

	local function openInput()
		if inputBoxOpen then return end

		inputBoxOpen = true
		dragging = false
		activeInput = nil

		bar.Visible = false
		knob.Visible = false
		editBox.Visible = true
		editBox.Text = tostring(value)
		editBox:CaptureFocus()

		task.defer(function()
			if editBox.Parent and editBox.Visible then
				editBox.CursorPosition = #editBox.Text + 1
			end
		end)
	end

	local function submitInput()
		local raw = editBox.Text:gsub(",", ".")
		local number = tonumber(raw)

		if number ~= nil
			and number == number
			and number ~= math.huge
			and number ~= -math.huge then

			setValue(number)
			message(labelText .. " установлено: " .. tostring(number))
			closeInput()
		else
			message("Введи корректное число")
			editBox.Text = tostring(value)
			editBox:CaptureFocus()
		end
	end

	editBox.FocusLost:Connect(function(enterPressed)
		if not inputBoxOpen then return end

		if enterPressed then
			submitInput()
		else
			closeInput()
		end
	end)

	local function updateFromX(x)
		local width = math.max(bar.AbsoluteSize.X,1)
		local alpha = math.clamp(
			(x - bar.AbsolutePosition.X) / width,
			0,1
		)

		local number = minimum + (maximum-minimum)*alpha
		number = math.floor(number + 0.5)

		setValue(number)
	end

	local function beginDrag(input)
		if inputBoxOpen then return end

		local now = os.clock()

		if now - lastTapTime <= 0.35 then
			lastTapTime = 0
			openInput()
			return
		end

		lastTapTime = now
		dragging = true
		activeInput = input
		updateFromX(input.Position.X)
	end

	bar.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch
			or input.UserInputType == Enum.UserInputType.MouseButton1 then
			beginDrag(input)
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if not dragging or inputBoxOpen then return end

		if input.UserInputType == Enum.UserInputType.MouseMovement then
			updateFromX(input.Position.X)
		elseif input.UserInputType == Enum.UserInputType.Touch then
			if activeInput and input == activeInput then
				updateFromX(input.Position.X)
			end
		end
	end)

	UIS.InputEnded:Connect(function(input)
		if input == activeInput
			or input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = false
			activeInput = nil
		end
	end)

	updateVisual()
	return container
end

local function makeToggle(parent, getValue, setValue, labelText)
	local button

	local function refresh()
		local value = getValue()
		button.Text = labelText .. (value and ": ВКЛ" or ": ВЫКЛ")
		button.BackgroundColor3 = value and theme.grab or theme.normal
	end

	button = makeButton(parent, "", function()
		setValue(not getValue())
		refresh()
	end)

	refresh()
	return button
end

--========================================================
-- MAIN PAGE
--========================================================

makeLabel(mainPage, "УПРАВЛЕНИЕ ПРЕДМЕТОМ", 30)

makeButton(mainPage, "Захватить / отпустить предмет", function()
	if noWeapon then
		activateGun()
	else
		message("Экипируй Gravity Gun")
	end
end, theme.grab)

makeButton(mainPage, "Отпустить предмет", releaseObject)

makeButton(mainPage, "Поднять предмет выше", function()
	SETTINGS.Height = math.clamp(SETTINGS.Height + 2, SETTINGS.MinHeight, SETTINGS.MaxHeight)
	message("Высота: " .. SETTINGS.Height)
end)

makeButton(mainPage, "Опустить предмет ниже", function()
	SETTINGS.Height = math.clamp(SETTINGS.Height - 2, SETTINGS.MinHeight, SETTINGS.MaxHeight)
	message("Высота: " .. SETTINGS.Height)
end)

makeButton(mainPage, "Сбросить высоту", function()
	SETTINGS.Height = 3
	message("Высота сброшена")
end)

makeButton(mainPage, "Приблизить предмет", function()
	SETTINGS.Distance = math.clamp(SETTINGS.Distance - 2, SETTINGS.MinDistance, SETTINGS.MaxDistance)
	message("Дистанция: " .. SETTINGS.Distance)
end)

makeButton(mainPage, "Отдалить предмет", function()
	SETTINGS.Distance = math.clamp(SETTINGS.Distance + 2, SETTINGS.MinDistance, SETTINGS.MaxDistance)
	message("Дистанция: " .. SETTINGS.Distance)
end)

makeButton(mainPage, "Скрыть кружок", function()
	showCircle = false
	circle.Visible = false
end)

makeButton(mainPage, "Показать кружок", function()
	showCircle = true
	circle.Visible = true
end)

makeButton(mainPage, "Восстановить инструмент", ensureTool)

makeButton(mainPage, "Вернуть предмет на место", function()
	if not grabbed then
		message("Сначала захвати предмет")
		return
	end
	restoreOriginalPosition()
	releaseObject()
end)

makeLabel(mainPage, "ДОПОЛНИТЕЛЬНЫЕ ДЕЙСТВИЯ", 30)

makeButton(mainPage, "Выбрать предмет под прицелом", function()
	local part = getRayTarget(UIS:GetMouseLocation())
	if not validTarget(part) then
		message("Физический предмет не найден")
		return
	end
	selectedPart = part
	message("Выбран: " .. part.Name)
end, theme.grab)

makeButton(mainPage, "Телепортироваться к выбранному предмету", function()
	teleportPlayerToObject()
end)

makeButton(mainPage, "Притянуть выбранный предмет ко мне", function()
	pullObjectToPlayer()
end)

makeButton(mainPage, "Отбросить захваченный предмет", kickGrabbedObject)

--========================================================
-- ROTATION 2 GUI
--========================================================

makeLabel(mainPage, "ВРАЩЕНИЕ 2 — ТОЧНОСТЬ 0.001°", 34)

rotation2StatusLabel = makeLabel(mainPage, "Вращение 2: ВЫКЛ", 30)

makeToggle(mainPage, function()
	return rotation2Enabled
end, function(value)
	setRotation2Enabled(value)
end, "Вращение 2")

rotation2AngleButton = makeButton(mainPage, "X: 0.000°   Y: 0.000°   Z: 0.000°", function()
	rotation2Input.Visible = not rotation2Input.Visible
	if rotation2Input.Visible then
		rotation2Input.Text = string.format(
			"%s, %s, %s",
			formatAngle(rotation2Angles.X),
			formatAngle(rotation2Angles.Y),
			formatAngle(rotation2Angles.Z)
		)
		rotation2Input:CaptureFocus()
	end
end, theme.header)

rotation2Input = make("TextBox", {
	Size = UDim2.new(1,-5,0,36),
	BackgroundColor3 = Color3.fromRGB(20,25,35),
	TextColor3 = Color3.new(1,1,1),
	PlaceholderText = "Углы X, Y, Z например 45.125, 0, -90",
	PlaceholderColor3 = Color3.fromRGB(180,190,205),
	Text = "",
	TextScaled = true,
	ClearTextOnFocus = false,
	Visible = false,
	BorderSizePixel = 0,
	MultiLine = false
}, mainPage)

make("UICorner", {CornerRadius=UDim.new(0,6)}, rotation2Input)

rotation2Input.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		applyRotation2Input()
	else
		rotation2Input.Visible = false
	end
end)

makeButton(mainPage, "Применить введённые углы", applyRotation2Input, theme.grab)

makeLabel(mainPage, "ОСЬ X — НАКЛОН ВПЕРЁД / НАЗАД", 30)

local axisXRow = make("Frame", {
	Size = UDim2.new(1,-5,0,38),
	BackgroundTransparency = 1
}, mainPage)

make("UIListLayout", {
	FillDirection = Enum.FillDirection.Horizontal,
	HorizontalAlignment = Enum.HorizontalAlignment.Center,
	Padding = UDim.new(0,5)
}, axisXRow)

local function makeAxisButton(parent, textValue, callback)
	local button = make("TextButton", {
		Size = UDim2.new(0.48,0,1,0),
		BackgroundColor3 = theme.normal,
		Text = textValue,
		TextColor3 = Color3.new(1,1,1),
		TextScaled = true,
		BorderSizePixel = 0
	}, parent)

	make("UICorner", {CornerRadius=UDim.new(0,6)}, button)
	button.Activated:Connect(callback)
	return button
end

makeAxisButton(axisXRow, "− X", function()
	rotate2("X", -1)
end)

makeAxisButton(axisXRow, "+ X", function()
	rotate2("X", 1)
end)

makeLabel(mainPage, "ОСЬ Y — ПОВОРОТ ВЛЕВО / ВПРАВО", 30)

local axisYRow = make("Frame", {
	Size = UDim2.new(1,-5,0,38),
	BackgroundTransparency = 1
}, mainPage)

make("UIListLayout", {
	FillDirection = Enum.FillDirection.Horizontal,
	HorizontalAlignment = Enum.HorizontalAlignment.Center,
	Padding = UDim.new(0,5)
}, axisYRow)

makeAxisButton(axisYRow, "− Y", function()
	rotate2("Y", -1)
end)

makeAxisButton(axisYRow, "+ Y", function()
	rotate2("Y", 1)
end)

makeLabel(mainPage, "ОСЬ Z — НАКЛОН ВЛЕВО / ВПРАВО", 30)

local axisZRow = make("Frame", {
	Size = UDim2.new(1,-5,0,38),
	BackgroundTransparency = 1
}, mainPage)

make("UIListLayout", {
	FillDirection = Enum.FillDirection.Horizontal,
	HorizontalAlignment = Enum.HorizontalAlignment.Center,
	Padding = UDim.new(0,5)
}, axisZRow)

makeAxisButton(axisZRow, "− Z", function()
	rotate2("Z", -1)
end)

makeAxisButton(axisZRow, "+ Z", function()
	rotate2("Z", 1)
end)

rotation2StepLabel = makeLabel(mainPage, "Шаг поворота: 1", 30)

local stepRow = make("Frame", {
	Size = UDim2.new(1,-5,0,38),
	BackgroundTransparency = 1
}, mainPage)

make("UIListLayout", {
	FillDirection = Enum.FillDirection.Horizontal,
	HorizontalAlignment = Enum.HorizontalAlignment.Center,
	Padding = UDim.new(0,5)
}, stepRow)

makeAxisButton(stepRow, "Шаг меньше", function()
	setRotation2Step(rotation2StepIndex - 1)
end)

makeAxisButton(stepRow, "Шаг больше", function()
	setRotation2Step(rotation2StepIndex + 1)
end)

makeButton(mainPage, "Сбросить углы вращения 2", function()
	rotation2Angles = Vector3.zero

	if rotation2Enabled and rotation2Constraint then
		rotation2Constraint.CFrame = getRotation2CFrame()
	end

	updateRotation2Display()
	message("Углы сброшены")
end)

makeButton(mainPage, "Выключить вращение 2", function()
	stopRotation2()
	message("Вращение 2 выключено")
end)

--========================================================
-- OBJECT CONTROL GUI
--========================================================

makeLabel(mainPage, "УПРАВЛЕНИЕ ПРЕДМЕТОМ — КНОПКИ", 34)

objectControlStatus = makeLabel(mainPage, "Предмет не захвачен", 30)

makeLabel(mainPage, "Движение выполняется только при нажатии кнопок.", 38)

local function makeMovementRow(parent, leftText, leftCallback, rightText, rightCallback)
	local row = make("Frame", {
		Size = UDim2.new(1,-5,0,42),
		BackgroundTransparency = 1
	}, parent)

	make("UIListLayout", {
		FillDirection = Enum.FillDirection.Horizontal,
		HorizontalAlignment = Enum.HorizontalAlignment.Center,
		Padding = UDim.new(0,5)
	}, row)

	makeAxisButton(row, leftText, leftCallback)
	makeAxisButton(row, rightText, rightCallback)

	return row
end

makeMovementRow(
	mainPage,
	"ВЛЕВО",
	function() moveControlledObject("Left") end,
	"ВПРАВО",
	function() moveControlledObject("Right") end
)

makeMovementRow(
	mainPage,
	"ВПЕРЁД",
	function() moveControlledObject("Forward") end,
	"НАЗАД",
	function() moveControlledObject("Backward") end
)

makeMovementRow(
	mainPage,
	"ВВЕРХ",
	function() moveControlledObject("Up") end,
	"ВНИЗ",
	function() moveControlledObject("Down") end
)

makeButton(mainPage, "Сбросить положение управления", resetObjectControl)

--========================================================
-- SETTINGS PAGE
--========================================================

makeLabel(settingsPage, "ОСНОВНЫЕ НАСТРОЙКИ", 30)

makeToggle(settingsPage, function()
	return SETTINGS.Enabled
end, function(value)
	SETTINGS.Enabled = value
	if not value then releaseObject() end
end, "Гравитационная пушка")

makeToggle(settingsPage, function()
	return noWeapon
end, function(value)
	noWeapon = value
	if value then
		message("Режим без оружия включён")
	else
		ensureTool()
		message("Обычный режим включён")
	end
end, "Без оружия")

makeToggle(settingsPage, function()
	return SETTINGS.ESP
end, function(value)
	SETTINGS.ESP = value
	updateHighlight()
end, "ESP захваченного предмета")

makeToggle(settingsPage, function()
	return SETTINGS.WorldESP
end, function(value)
	setWorldESP(value)
end, "ESP всех физических предметов")

makeToggle(settingsPage, function()
	return SETTINGS.SpinOnHit
end, function(value)
	SETTINGS.SpinOnHit = value
	if not value then stopSpin() end
end, "Вращение при столкновении")

makeLabel(settingsPage, "РЕЖИМ ЗАХВАТА", 30)

modeName = makeLabel(settingsPage, "Режим: " .. MODES[selectedMode].Name, 32)

makeButton(settingsPage, "◀ Назад", function()
	selectedMode = (selectedMode - 2) % #MODES + 1
	updateModeDisplay()
end, theme.grab)

makeButton(settingsPage, "Вперёд ▶", function()
	selectedMode = selectedMode % #MODES + 1
	updateModeDisplay()
end, theme.grab)

makeButton(settingsPage, "Сбросить режим", function()
	selectedMode = 1
	updateModeDisplay()
end)

makeLabel(settingsPage, "ПЕРЕМЕЩЕНИЕ", 30)

makeToggle(settingsPage, function()
	return SETTINGS.RestorePosition
end, function(value)
	SETTINGS.RestorePosition = value
end, "Запоминать исходное положение")

makeSlider(settingsPage, "Дистанция", 2, 100, SETTINGS.Distance, function(value)
	SETTINGS.Distance = value
end)

makeSlider(settingsPage, "Высота", -20, 50, SETTINGS.Height, function(value)
	SETTINGS.Height = value
end)

makeSlider(settingsPage, "Сила отбрасывания", 1, 1000, SETTINGS.KickPower, function(value)
	SETTINGS.KickPower = value
end)

makeSlider(settingsPage, "Сила притягивания", 1, 1000, SETTINGS.PullPower, function(value)
	SETTINGS.PullPower = value
end)

makeLabel(settingsPage, "ОФОРМЛЕНИЕ", 30)

themeName = makeLabel(settingsPage, "Тема: " .. theme.name, 30)

--========================================================
-- OBJECT DATABASE
--========================================================

makeLabel(objectsPage, "БАЗА ФИЗИЧЕСКИХ ПРЕДМЕТОВ", 34)
makeLabel(objectsPage, "Нажми на название, чтобы открыть действия.", 42)

objectCountLabel = makeLabel(objectsPage, "Предметов: 0", 30)

objectListPage = make("Frame", {
	Size = UDim2.new(1,0,0,0),
	AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1
}, objectsPage)

local objectListLayout = make("UIListLayout", {
	Padding = UDim.new(0,5),
	SortOrder = Enum.SortOrder.LayoutOrder
}, objectListPage)

objectDetailsPage = make("Frame", {
	Size = UDim2.new(1,0,0,0),
	AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1,
	Visible = false
}, objectsPage)

local objectDetailsLayout = make("UIListLayout", {
	Padding = UDim.new(0,5),
	SortOrder = Enum.SortOrder.LayoutOrder
}, objectDetailsPage)

local function updateObjectCanvas()
	objectsPage.CanvasSize = UDim2.new(
		0,0,
		0,objectListLayout.AbsoluteContentSize.Y
			+ objectDetailsLayout.AbsoluteContentSize.Y
			+ 350
	)
end

objectListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateObjectCanvas)
objectDetailsLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateObjectCanvas)

local function clearObjectList()
	for _, child in ipairs(objectListPage:GetChildren()) do
		if not child:IsA("UIListLayout") then
			child:Destroy()
		end
	end
end

local function clearObjectDetails()
	for _, child in ipairs(objectDetailsPage:GetChildren()) do
		if not child:IsA("UIListLayout") then
			child:Destroy()
		end
	end
end

local function showObjectDetails(part)
	if not validTarget(part) then
		message("Предмет больше недоступен")
		return
	end

	selectedPart = part
	objectListPage.Visible = false
	objectDetailsPage.Visible = true
	clearObjectDetails()

	makeLabel(objectDetailsPage, "ПРЕДМЕТ: " .. part.Name, 38)
	makeLabel(objectDetailsPage, "Класс: " .. part.ClassName, 30)
	makeLabel(objectDetailsPage, "Позиция: " .. tostring(part.Position), 55)
	makeLabel(objectDetailsPage, "Размер: " .. tostring(part.Size), 45)

	makeButton(objectDetailsPage, "Захватить этот предмет", function()
		grabObject(part)
	end, theme.grab)

	makeButton(objectDetailsPage, "Телепортироваться к этому предмету", function()
		teleportPlayerToObject(part)
	end)

	makeButton(objectDetailsPage, "Притянуть этот предмет ко мне", function()
		pullObjectToPlayer(part)
	end)

	makeButton(objectDetailsPage, "Выбрать этот предмет", function()
		selectedPart = part
		message("Выбран: " .. part.Name)
	end)

	makeButton(objectDetailsPage, "Назад к списку", function()
		objectDetailsPage.Visible = false
		objectListPage.Visible = true
		updateObjectCanvas()
	end)

	message("Открыт предмет: " .. part.Name)
	task.defer(updateObjectCanvas)
end

local function refreshObjectList()
	clearObjectList()
	objectListPage.Visible = true
	objectDetailsPage.Visible = false

	local found = {}
	local models = {}

	for _, item in ipairs(Workspace:GetDescendants()) do
		if item:IsA("BasePart") and validTarget(item) then
			table.insert(found, item)

			local model = item:FindFirstAncestorOfClass("Model")
			if model and not Players:GetPlayerFromCharacter(model) then
				models[model] = true
			end
		end
	end

	table.sort(found, function(a,b)
		return a.Name:lower() < b.Name:lower()
	end)

	local modelList = {}
	for model in pairs(models) do
		table.insert(modelList, model)
	end

	table.sort(modelList, function(a,b)
		return a.Name:lower() < b.Name:lower()
	end)

	objectCountLabel.Text =
		"Моделей: " .. #modelList .. " | Частей: " .. #found

	if #found == 0 then
		makeLabel(objectListPage, "Физические предметы не найдены.", 40)
		task.defer(updateObjectCanvas)
		return
	end

	local index = 0

	for _, model in ipairs(modelList) do
		index += 1

		local modelButton = makeButton(
			objectListPage,
			"МОДЕЛЬ: " .. model.Name,
			function()
				local part = model.PrimaryPart
					or model:FindFirstChildWhichIsA("BasePart", true)

				if part and validTarget(part) then
					showObjectDetails(part)
				else
					message("У модели нет доступной детали")
				end
			end,
			theme.grab
		)

		modelButton.LayoutOrder = index
	end

	for _, part in ipairs(found) do
		index += 1

		local entry = makeButton(
			objectListPage,
			"ЧАСТЬ: " .. part.Name,
			function()
				showObjectDetails(part)
			end
		)

		entry.LayoutOrder = index
	end

	task.defer(updateObjectCanvas)
end

makeButton(objectsPage, "Обновить таблицу предметов", refreshObjectList, theme.grab)

makeButton(objectsPage, "Показать выбранный предмет", function()
	if selectedPart and validTarget(selectedPart) then
		showObjectDetails(selectedPart)
	else
		message("Сначала выбери предмет")
	end
end)

makeButton(objectsPage, "Сбросить выбор", function()
	selectedPart = nil
	message("Выбор сброшен")
end)

--========================================================
-- INFO PAGE
--========================================================

makeLabel(infoPage, "GRAVITY GUN 2027", 35)
makeLabel(infoPage, "Инструмент автоматически восстанавливается после смерти.", 55)
makeLabel(infoPage, "Каждая вкладка прокручивается отдельно.", 45)
makeLabel(infoPage, "Вкладка «Предметы» показывает физические модели и детали.", 55)
makeLabel(infoPage, "Нажми на предмет, чтобы открыть таблицу действий.", 55)
makeLabel(infoPage, "Можно переместиться к предмету или притянуть его к себе.", 55)
makeLabel(infoPage, "Сила отбрасывания регулируется от 1 до 1000.", 45)
makeLabel(infoPage, "Сила притягивания регулируется отдельно от 1 до 1000.", 45)
makeLabel(infoPage, "ESP захваченного предмета и общий ESP работают отдельно.", 55)
makeLabel(infoPage, "Игроков нельзя выбирать как физические предметы.", 45)

makeLabel(infoPage, "ВРАЩЕНИЕ 2", 35)
makeLabel(infoPage, "Вращение 2 — отдельная система и не заменяет старое вращение.", 55)
makeLabel(infoPage, "Управление выполняется кнопками по осям X, Y и Z.", 55)
makeLabel(infoPage, "Можно вводить точные углы с тремя знаками после запятой.", 55)
makeLabel(infoPage, "Для ручного ввода нажми на строку с углами.", 55)
makeLabel(infoPage, "Шаг вращения изменяется отдельными кнопками.", 55)
makeLabel(infoPage, "При выключении вращения 2 предмет не должен продолжать вращаться.", 55)

makeLabel(infoPage, "УПРАВЛЕНИЕ ПРЕДМЕТОМ", 35)
makeLabel(infoPage, "Перемещение предмета выполняется отдельными кнопками.", 55)
makeLabel(infoPage, "Вверх, вниз, вперёд, назад, влево и вправо.", 55)

makeLabel(infoPage, "ВВОД СОБСТВЕННЫХ ЗНАЧЕНИЙ", 35)
makeLabel(infoPage, "Дважды быстро нажми на полосу любого слайдера.", 45)
makeLabel(infoPage, "Откроется поле ввода с клавиатурой.", 45)
makeLabel(infoPage, "Можно вводить десятичные числа: 0.1, 2.75, 10.5.", 50)
makeLabel(infoPage, "Можно вводить отрицательные числа: -1, -0.5, -25.", 50)
makeLabel(infoPage, "Введённое число не ограничивается краями полосы.", 50)
makeLabel(infoPage, "Для применения нажми Enter на клавиатуре.", 45)

makeSlider(infoPage, "Тестовая полоска", 0, 1000, 50, function(value)
	-- Тестовый слайдер
end)

--========================================================
-- THEME UPDATE
--========================================================

local function updateTheme()
	theme = themes[selectedTheme]

	frame.BackgroundColor3 = theme.bg
	header.BackgroundColor3 = theme.header
	circleStroke.Color = theme.grab

	for _, page in ipairs({mainPage, settingsPage, infoPage, objectsPage}) do
		page.ScrollBarImageColor3 = theme.grab

		for _, object in ipairs(page:GetDescendants()) do
			if object:IsA("TextButton") then
				object.BackgroundColor3 = theme.normal
			elseif object:IsA("Frame") and object.Name == "Frame" then
				object.BackgroundColor3 = theme.header
			end
		end
	end

	themeName.Text = "Тема: " .. theme.name
	updateHighlight()
	updateModeDisplay()
	updateRotation2Display()
end

makeButton(settingsPage, "Предыдущая тема", function()
	selectedTheme = (selectedTheme - 2) % #themes + 1
	updateTheme()
end)

makeButton(settingsPage, "Следующая тема", function()
	selectedTheme = selectedTheme % #themes + 1
	updateTheme()
end)

makeButton(settingsPage, "Вернуть классику", function()
	selectedTheme = 1
	updateTheme()
end)

--========================================================
-- PAGE NAVIGATION
--========================================================

local pages = {
	Main = mainPage,
	Settings = settingsPage,
	Info = infoPage,
	Objects = objectsPage
}

local function openPage(name)
	currentPage = name

	for pageName, page in pairs(pages) do
		page.Visible = pageName == name
		page.CanvasPosition = Vector2.zero
	end

	tabMain.BackgroundColor3 = name == "Main" and theme.grab or theme.normal
	tabSettings.BackgroundColor3 = name == "Settings" and theme.grab or theme.normal
	tabInfo.BackgroundColor3 = name == "Info" and theme.grab or theme.normal
	tabObjects.BackgroundColor3 = name == "Objects" and theme.grab or theme.normal

	if name == "Objects" then
		refreshObjectList()
	end
end

tabMain.Activated:Connect(function()
	openPage("Main")
end)

tabSettings.Activated:Connect(function()
	openPage("Settings")
end)

tabInfo.Activated:Connect(function()
	openPage("Info")
end)

tabObjects.Activated:Connect(function()
	openPage("Objects")
end)

--========================================================
-- CLOSE BUTTON
--========================================================

local closeButton = makeButton(frame, "Свернуть", function()
	frame.Visible = false
end, theme.close)

closeButton.Position = UDim2.new(0.05,0,1,-35)
closeButton.Size = UDim2.new(0.9,0,0,30)

--========================================================
-- DRAG WINDOW
--========================================================

local function makeDraggable(object, handle)
	local dragging = false
	local startInput
	local startPosition
	local activeInput

	handle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch
			or input.UserInputType == Enum.UserInputType.MouseButton1 then

			dragging = true
			activeInput = input
			startInput = input.Position
			startPosition = object.Position
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if not dragging then return end

		if input.UserInputType == Enum.UserInputType.MouseMovement
			or (input.UserInputType == Enum.UserInputType.Touch and input == activeInput) then

			local delta = input.Position - startInput

			object.Position = UDim2.new(
				startPosition.X.Scale,
				startPosition.X.Offset + delta.X,
				startPosition.Y.Scale,
				startPosition.Y.Offset + delta.Y
			)
		end
	end)

	UIS.InputEnded:Connect(function(input)
		if input == activeInput
			or input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = false
			activeInput = nil
		end
	end)
end

makeDraggable(frame, header)

--========================================================
-- CIRCLE DRAG / HOLD
--========================================================

local circleHolding = false
local circleMoved = false
local circleStartInput
local circleStartPosition
local circleActiveInput
local holdToken = 0

circle.InputBegan:Connect(function(input)
	if input.UserInputType ~= Enum.UserInputType.Touch
		and input.UserInputType ~= Enum.UserInputType.MouseButton1 then
		return
	end

	TweenService:Create(circle, TweenInfo.new(0.12), {
		BackgroundColor3 = SETTINGS.ClickColor
	}):Play()

	circleHolding = true
	circleMoved = false
	circleActiveInput = input
	circleStartInput = input.Position
	circleStartPosition = circle.Position

	holdToken += 1
	local token = holdToken

	task.delay(2, function()
		if circleHolding and not circleMoved and token == holdToken then
			circle.Visible = false
			showCircle = false
			message("Кружок скрыт")
		end
	end)
end)

UIS.InputChanged:Connect(function(input)
	if not circleHolding or not circleStartInput then return end

	if input.UserInputType == Enum.UserInputType.MouseMovement
		or (input.UserInputType == Enum.UserInputType.Touch and input == circleActiveInput) then

		local delta = input.Position - circleStartInput

		if delta.Magnitude > 12 then
			circleMoved = true
			holdToken += 1

			circle.Position = UDim2.new(
				circleStartPosition.X.Scale,
				circleStartPosition.X.Offset + delta.X,
				circleStartPosition.Y.Scale,
				circleStartPosition.Y.Offset + delta.Y
			)
		end
	end
end)

UIS.InputEnded:Connect(function(input)
	if input == circleActiveInput
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		circleHolding = false
		circleActiveInput = nil
		holdToken += 1

		TweenService:Create(circle, TweenInfo.new(0.15), {
			BackgroundColor3 = SETTINGS.NormalColor
		}):Play()
	end
end)

circle.Activated:Connect(function()
	if not circleMoved and circle.Visible then
		frame.Visible = not frame.Visible
	end
	circleMoved = false
end)

--========================================================
-- HEARTBEAT
--========================================================

RunService.Heartbeat:Connect(function()
	if not grabbed then return end

	if not target or not target.Parent then
		releaseObject()
		return
	end

	local currentRoot = getRoot()

	if not currentRoot or not alignPosition then
		releaseObject()
		return
	end

	local rightOffset = currentRoot.CFrame.RightVector * objectMoveX
	local forwardOffset = currentRoot.CFrame.LookVector * objectMoveZ

	alignPosition.Position =
		currentRoot.Position
		+ currentRoot.CFrame.LookVector * SETTINGS.Distance
		+ Vector3.new(0, SETTINGS.Height, 0)
		+ rightOffset
		+ forwardOffset

	if rotation2Enabled and rotation2Constraint and rotation2Constraint.Parent then
		rotation2Constraint.CFrame = getRotation2CFrame()
	end
end)

--========================================================
-- RESPAWN / TOOL
--========================================================

local function restoreGravityGun()
	respawnGeneration += 1
	local generation = respawnGeneration

	task.spawn(function()
		local char = player.Character or player.CharacterAdded:Wait()

		if generation ~= respawnGeneration then return end

		character = char
		humanoid = char:WaitForChild("Humanoid")
		root = char:WaitForChild("HumanoidRootPart")

		task.wait(0.5)

		if generation ~= respawnGeneration then return end

		ensureTool()
		gui.Enabled = true
		circle.Visible = showCircle
		message("Gravity Gun восстановлен")
	end)
end

player.CharacterRemoving:Connect(function()
	releaseObject()
	equipped = false
end)

player.CharacterAdded:Connect(restoreGravityGun)

local backpackConnection

local function monitorBackpack()
	if backpackConnection then
		backpackConnection:Disconnect()
	end

	local backpack = player:WaitForChild("Backpack")

	backpackConnection = backpack.ChildAdded:Connect(function(child)
		if child:IsA("Tool") and child.Name == TOOL_NAME then
			connectTool(child)
		end
	end)

	local existing = backpack:FindFirstChild(TOOL_NAME)
	if existing then
		connectTool(existing)
	end
end

monitorBackpack()

player.ChildAdded:Connect(function(child)
	if child:IsA("Backpack") then
		task.defer(function()
			monitorBackpack()
			ensureTool()
		end)
	end
end)

--========================================================
-- START
--========================================================

character = player.Character
humanoid = getHumanoid()
root = getRoot()

gui.Enabled = true
circle.Visible = showCircle

ensureTool()
openPage("Main")
updateTheme()
updateModeDisplay()
updateRotation2Display()

message("Gravity Gun готов")

--========================================================
-- END
--========================================================
