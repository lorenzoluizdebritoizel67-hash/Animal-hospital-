-- xX_Xx Hub - Animal Hospital (Base UI + Botão Arrastável + ESP + Auto Prompt)
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Remove versão anterior se reexecutar
if PlayerGui:FindFirstChild("xX_Xx_Hub_AnimalHospital") then
	PlayerGui.xX_Xx_Hub_AnimalHospital:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "xX_Xx_Hub_AnimalHospital"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

--==================================================
-- 1. BOTÃO FLUTUANTE ARRASTÁVEL (CÍRCULO PRETO + ID)
--==================================================
local FloatingBtn = Instance.new("ImageButton")
FloatingBtn.Name = "xX_Xx_FloatingButton"
FloatingBtn.Size = UDim2.new(0, 64, 0, 64)
FloatingBtn.Position = UDim2.new(0.05, 0, 0.25, 0)
FloatingBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
FloatingBtn.BackgroundTransparency = 0
FloatingBtn.BorderSizePixel = 0
FloatingBtn.Image = "rbxassetid://137465016379895"
FloatingBtn.ImageColor3 = Color3.fromRGB(255, 255, 255)
FloatingBtn.ScaleType = Enum.ScaleType.Crop
FloatingBtn.Active = true
FloatingBtn.ZIndex = 20
FloatingBtn.Parent = ScreenGui

local BtnCorner = Instance.new("UICorner")
BtnCorner.CornerRadius = UDim.new(1, 0)
BtnCorner.Parent = FloatingBtn

local BtnStroke = Instance.new("UIStroke")
BtnStroke.Color = Color3.fromRGB(220, 38, 38)
BtnStroke.Thickness = 2
BtnStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
BtnStroke.Parent = FloatingBtn

--==================================================
-- 2. JANELA PRINCIPAL (FUNDO PRETO + LETRAS VERMELHAS)
--==================================================
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainHub"
MainFrame.Size = UDim2.new(0, 340, 0, 390)
MainFrame.Position = UDim2.new(0.5, -170, 0.5, -195)
MainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
MainFrame.BorderSizePixel = 0
MainFrame.Visible = true
MainFrame.ZIndex = 10
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 14)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(185, 28, 28)
MainStroke.Thickness = 1.5
MainStroke.Parent = MainFrame

local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 44)
TitleBar.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
TitleBar.BorderSizePixel = 0
TitleBar.ZIndex = 11
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 14)
TitleCorner.Parent = TitleBar

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, -20, 1, 0)
TitleLabel.Position = UDim2.new(0, 14, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "xX_Xx hub | Animal Hospital"
TitleLabel.TextColor3 = Color3.fromRGB(255, 45, 45)
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 16
TitleLabel.ZIndex = 12
TitleLabel.Parent = TitleBar

local ScrollList = Instance.new("ScrollingFrame")
ScrollList.Size = UDim2.new(1, -16, 1, -56)
ScrollList.Position = UDim2.new(0, 8, 0, 50)
ScrollList.BackgroundTransparency = 1
ScrollList.ScrollBarThickness = 4
ScrollList.ScrollBarImageColor3 = Color3.fromRGB(220, 38, 38)
ScrollList.CanvasSize = UDim2.new(0, 0, 0, 0)
ScrollList.AutomaticCanvasSize = Enum.AutomaticSize.Y
ScrollList.ZIndex = 11
ScrollList.Parent = MainFrame

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Padding = UDim.new(0, 8)
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Parent = ScrollList

-- Função para deixar qualquer GuiObject arrastável (Touch + Mouse)
local function makeDraggable(guiObject, onClickCallback)
	local dragging = false
	local dragMoved = false
	local dragInput = nil
	local dragStart = Vector2.zero
	local startPos = UDim2.zero

	guiObject.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragMoved = false
			dragStart = input.Position
			startPos = guiObject.Position
			dragInput = input

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
					if not dragMoved and onClickCallback then
						onClickCallback()
					end
				end
			end)
		end
	end)

	guiObject.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == dragInput then
			local delta = input.Position - dragStart
			if delta.Magnitude > 6 then
				dragMoved = true
			end
			guiObject.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end)
end

makeDraggable(FloatingBtn, function()
	MainFrame.Visible = not MainFrame.Visible
end)

--==================================================
-- 3. ESTADO DAS FUNÇÕES E HELPER DE TOGGLE
--==================================================
local States = {
	EspAnomalias = false,
	EspNormais = false,
	AutoAtendimento = false,
	AutoFicha = false,
	AutoAmbulancia = false,
	AutoLimparChao = false,
	AutoCha = false,
	AutoPromptLoop = false,
}

local function createToggle(text, key, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, 0, 0, 38)
	btn.BackgroundColor3 = Color3.fromRGB(14, 14, 14)
	btn.BorderSizePixel = 0
	btn.Text = "[OFF] " .. text
	btn.TextColor3 = Color3.fromRGB(239, 68, 68)
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 14
	btn.ZIndex = 12
	btn.Parent = ScrollList

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = btn

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(127, 29, 29)
	stroke.Thickness = 1
	stroke.Parent = btn

	btn.MouseButton1Click:Connect(function()
		States[key] = not States[key]
		local active = States[key]
		btn.Text = (active and "[ON]  " or "[OFF] ") .. text
		btn.BackgroundColor3 = active and Color3.fromRGB(35, 6, 6) or Color3.fromRGB(14, 14, 14)
		stroke.Color = active and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(127, 29, 29)
		if callback then
			task.spawn(callback, active)
		end
	end)
end

local function createActionButton(text, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, 0, 0, 38)
	btn.BackgroundColor3 = Color3.fromRGB(20, 4, 4)
	btn.BorderSizePixel = 0
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(255, 60, 60)
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 14
	btn.ZIndex = 12
	btn.Parent = ScrollList

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 8)
	corner.Parent = btn

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(220, 38, 38)
	stroke.Thickness = 1.2
	stroke.Parent = btn

	btn.MouseButton1Click:Connect(function()
		if callback then
			task.spawn(callback)
		end
	end)
end

--==================================================
-- 4. AUTO PROMPT (1 CLIQUE OU LOOP)
--==================================================
local function triggerPrompt(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") or not prompt.Enabled then
		return false
	end

	if typeof(fireproximityprompt) == "function" then
		pcall(fireproximityprompt, prompt)
		return true
	end

	pcall(function()
		prompt:InputHoldBegin()
		task.wait(math.clamp(prompt.HoldDuration or 0.05, 0.02, 0.35))
		prompt:InputHoldEnd()
	end)
	return true
end

local function acionarPromptsProximos(raioMaximo)
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not root then return 0 end

	local count = 0
	for _, desc in ipairs(workspace:GetDescendants()) do
		if desc:IsA("ProximityPrompt") and desc.Enabled then
			local parentPart = desc.Parent:IsA("BasePart") and desc.Parent or desc.Parent and desc.Parent:FindFirstChildWhichIsA("BasePart")
			if parentPart and (parentPart.Position - root.Position).Magnitude <= (raioMaximo or 25) then
				if triggerPrompt(desc) then
					count += 1
				end
			end
		end
	end
	return count
end

--==================================================
-- 5. ESP ANOMALIAS E ESP NORMAIS
--==================================================
local EspFolder = Instance.new("Folder")
EspFolder.Name = "xX_Xx_ESP_Folder"
EspFolder.Parent = ScreenGui

local function clearEspByTag(tag)
	for _, item in ipairs(EspFolder:GetChildren()) do
		if item:GetAttribute("EspTag") == tag then
			item:Destroy()
		end
	end
end

local function addEspToTarget(target, labelText, color, tag)
	if not target or not target.Parent then return end
	local adornee = target:IsA("BasePart") and target or target:FindFirstChildWhichIsA("BasePart", true)
	if not adornee then return end

	local hl = Instance.new("Highlight")
	hl.Name = "ESP_HL"
	hl.Adornee = target:IsA("Model") and target or adornee
	hl.FillColor = color
	hl.OutlineColor = color
	hl.FillTransparency = 0.55
	hl.OutlineTransparency = 0
	hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	hl:SetAttribute("EspTag", tag)
	hl.Parent = EspFolder

	local bill = Instance.new("BillboardGui")
	bill.Name = "ESP_Tag"
	bill.Adornee = adornee
	bill.Size = UDim2.new(0, 140, 0, 24)
	bill.StudsOffset = Vector3.new(0, 3, 0)
	bill.AlwaysOnTop = true
	bill:SetAttribute("EspTag", tag)
	bill.Parent = EspFolder

	local txt = Instance.new("TextLabel")
	txt.Size = UDim2.new(1, 0, 1, 0)
	txt.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
	txt.BackgroundTransparency = 0.35
	txt.Text = labelText
	txt.TextColor3 = color
	txt.Font = Enum.Font.GothamBold
	txt.TextSize = 12
	txt.Parent = bill
end

local function isAnomalyName(nameStr)
	local s = string.lower(tostring(nameStr or ""))
	return string.find(s, "anomal") or string.find(s, "glitch") or string.find(s, "corrupt")
		or string.find(s, "mutant") or string.find(s, "weird") or string.find(s, "cursed")
end

local function refreshEsp(mode)
	if mode == "Anomalias" then
		clearEspByTag("Anomalias")
		if not States.EspAnomalias then return end
		for _, obj in ipairs(workspace:GetDescendants()) do
			if (obj:IsA("Model") or obj:IsA("BasePart")) and isAnomalyName(obj.Name) then
				addEspToTarget(obj, "[ANOMALIA] " .. obj.Name, Color3.fromRGB(255, 35, 35), "Anomalias")
			end
		end
	elseif mode == "Normais" then
		clearEspByTag("Normais")
		if not States.EspNormais then return end
		for _, obj in ipairs(workspace:GetDescendants()) do
			if obj:IsA("Model") and obj:FindFirstChildOfClass("Humanoid") then
				local plr = Players:GetPlayerFromCharacter(obj)
				if plr ~= LocalPlayer and not isAnomalyName(obj.Name) then
					addEspToTarget(obj, "[NORMAL] " .. obj.Name, Color3.fromRGB(248, 113, 113), "Normais")
				end
			end
		end
	end
end

--==================================================
-- 6. AUTOMAÇÕES DE ANIMAL HOSPITAL (BUSCA INTELIGENTE)
--==================================================
local function interactByKeywords(keywords, raio)
	local char = LocalPlayer.Character
	local root = char and char:FindFirstChild("HumanoidRootPart")
	if not root then return end

	for _, desc in ipairs(workspace:GetDescendants()) do
		if desc:IsA("ProximityPrompt") and desc.Enabled then
			local fullName = string.lower(desc:GetFullName() .. " " .. tostring(desc.ActionText) .. " " .. tostring(desc.ObjectText))
			for _, kw in ipairs(keywords) do
				if string.find(fullName, kw) then
					local part = desc.Parent:IsA("BasePart") and desc.Parent or desc.Parent and desc.Parent:FindFirstChildWhichIsA("BasePart")
					if part and (part.Position - root.Position).Magnitude <= (raio or 45) then
						triggerPrompt(desc)
						return
					end
				end
			end
		end
	end
end

-- Botões no Hub
createActionButton("Auto Prompt (1 Clique)", function()
	acionarPromptsProximos(30)
end)

createToggle("Auto Prompt (Loop)", "AutoPromptLoop", function(active)
	while States.AutoPromptLoop do
		acionarPromptsProximos(30)
		task.wait(0.35)
	end
end)

createToggle("ESP Anomalias", "EspAnomalias", function(active)
	refreshEsp("Anomalias")
	while States.EspAnomalias do
		task.wait(2)
		refreshEsp("Anomalias")
	end
end)

createToggle("ESP Normais", "EspNormais", function(active)
	refreshEsp("Normais")
	while States.EspNormais do
		task.wait(2.5)
		refreshEsp("Normais")
	end
end)

createToggle("Auto Atendimento", "AutoAtendimento", function(active)
	while States.AutoAtendimento do
		interactByKeywords({ "atend", "treat", "heal", "cure", "exam", "check", "patient", "pacient" }, 50)
		task.wait(0.8)
	end
end)

createToggle("Auto Ficha do Paciente", "AutoFicha", function(active)
	while States.AutoFicha do
		interactByKeywords({ "ficha", "clip", "board", "chart", "form", "register", "record", "doc" }, 50)
		task.wait(0.8)
	end
end)

createToggle("Auto Ambulância", "AutoAmbulancia", function(active)
	while States.AutoAmbulancia do
		interactByKeywords({ "ambul", "van", "stretcher", "maca", "rescue", "siren" }, 80)
		task.wait(1)
	end
end)

createToggle("Auto Limpar Chão", "AutoLimparChao", function(active)
	while States.AutoLimparChao do
		interactByKeywords({ "clean", "limp", "mop", "trash", "dirt", "mess", "puddle", "poop", "vomit", "spill" }, 50)
		task.wait(0.8)
	end
end)

createToggle("Auto Chá", "AutoCha", function(active)
	while States.AutoCha do
		interactByKeywords({ "tea", "cha", "chá", "kettle", "brew", "cup", "drink" }, 50)
		task.wait(0.8)
	end
end)
