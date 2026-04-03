--[[
    RoadScripts - Versão Otimizada para XENO
--]]

-- ANTI-LOG
local function antiLog()
    local oldWrite = writefile or (syn and syn.writefile) or nil
    if oldWrite then
        writefile = function(file, content, ...)
            if not string.find(file, "RoadScripts") then
                return oldWrite(file, content, ...)
            end
        end
    end
end
antiLog()

-- Variáveis
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Configs
local aimbotActive = false
local aimbotMode = "Desativado"
local fovRadius = 120
local smoothing = 0.3
local fovCircle = nil
local menuVisible = true
local menuKeybind = "F"
local aimbotKeybind = "F"
local fovVisible = true
local ignoreTeam = false
local espEnabled = false
local infiniteJumpEnabled = false
local tptoolEnabled = false

-- Cores
local fovColor = Color3.fromRGB(255, 0, 0)
local espColor = Color3.fromRGB(0, 255, 0)

-- Objetos ESP
local espObjects = {}

-- Criar GUI simplificada (sem blur para Xeno)
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RoadScripts"
screenGui.Parent = game:GetService("CoreGui")
screenGui.Enabled = true

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 380, 0, 500)
mainFrame.Position = UDim2.new(0.5, -190, 0.5, -250)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
mainFrame.BackgroundTransparency = 0.05
mainFrame.BorderSizePixel = 0
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = mainFrame

-- Barra de título
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 40)
titleBar.BackgroundColor3 = Color3.fromRGB(0, 150, 200)
titleBar.BackgroundTransparency = 0.3
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleBarCorner = Instance.new("UICorner")
titleBarCorner.CornerRadius = UDim.new(0, 12)
titleBarCorner.Parent = titleBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 1, 0)
title.BackgroundTransparency = 1
title.Text = "RoadScripts XENO"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 18
title.Font = Enum.Font.GothamBold
title.Parent = titleBar

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -40, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
closeBtn.BackgroundTransparency = 0.3
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 16
closeBtn.Font = Enum.Font.GothamBold
closeBtn.BorderSizePixel = 0
closeBtn.Parent = titleBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = closeBtn

-- Abas
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(1, 0, 0, 35)
tabBar.Position = UDim2.new(0, 0, 0, 40)
tabBar.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
tabBar.BackgroundTransparency = 0.5
tabBar.Parent = mainFrame

local function createTab(name, text, x)
    local tab = Instance.new("TextButton")
    tab.Size = UDim2.new(0, 90, 1, 0)
    tab.Position = UDim2.new(0, x, 0, 0)
    tab.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    tab.Text = text
    tab.TextColor3 = Color3.fromRGB(200, 200, 200)
    tab.TextSize = 13
    tab.Font = Enum.Font.GothamBold
    tab.BorderSizePixel = 0
    tab.Parent = tabBar
    tab.Name = name
    
    local tabCorner = Instance.new("UICorner")
    tabCorner.CornerRadius = UDim.new(0, 6)
    tabCorner.Parent = tab
    
    return tab
end

local aimbotTabBtn = createTab("Aimbot", "Aimbot", 0)
local espTabBtn = createTab("ESP", "ESP", 95)
local movementTabBtn = createTab("Movement", "Move", 190)
local settingsTabBtn = createTab("Settings", "Config", 285)

-- Container de conteúdo
local contentContainer = Instance.new("Frame")
contentContainer.Size = UDim2.new(1, -20, 1, -95)
contentContainer.Position = UDim2.new(0, 10, 0, 85)
contentContainer.BackgroundTransparency = 1
contentContainer.Parent = mainFrame

-- Conteúdo Aimbot
local aimbotContent = Instance.new("ScrollingFrame")
aimbotContent.Size = UDim2.new(1, 0, 1, 0)
aimbotContent.BackgroundTransparency = 1
aimbotContent.ScrollBarThickness = 4
aimbotContent.CanvasSize = UDim2.new(0, 0, 0, 400)
aimbotContent.Parent = contentContainer

-- FOV Slider
local fovLabel = Instance.new("TextLabel")
fovLabel.Size = UDim2.new(1, 0, 0, 20)
fovLabel.Position = UDim2.new(0, 0, 0, 5)
fovLabel.BackgroundTransparency = 1
fovLabel.Text = "FOV Radius: " .. fovRadius
fovLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
fovLabel.TextSize = 13
fovLabel.Font = Enum.Font.Gotham
fovLabel.Parent = aimbotContent

local fovSlider = Instance.new("Frame")
fovSlider.Size = UDim2.new(1, 0, 0, 4)
fovSlider.Position = UDim2.new(0, 0, 0, 28)
fovSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
fovSlider.BorderSizePixel = 0
fovSlider.Parent = aimbotContent

local fovFill = Instance.new("Frame")
fovFill.Size = UDim2.new(fovRadius/300, 0, 1, 0)
fovFill.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
fovFill.BorderSizePixel = 0
fovFill.Parent = fovSlider

-- Smoothing
local smoothLabel = Instance.new("TextLabel")
smoothLabel.Size = UDim2.new(1, 0, 0, 20)
smoothLabel.Position = UDim2.new(0, 0, 0, 45)
smoothLabel.BackgroundTransparency = 1
smoothLabel.Text = "Smoothing: " .. smoothing
smoothLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
smoothLabel.TextSize = 13
smoothLabel.Font = Enum.Font.Gotham
smoothLabel.Parent = aimbotContent

local smoothBox = Instance.new("TextBox")
smoothBox.Size = UDim2.new(1, 0, 0, 30)
smoothBox.Position = UDim2.new(0, 0, 0, 68)
smoothBox.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
smoothBox.Text = "0.3"
smoothBox.TextColor3 = Color3.fromRGB(255, 255, 255)
smoothBox.TextSize = 13
smoothBox.Font = Enum.Font.Gotham
smoothBox.Parent = aimbotContent

local smoothBoxCorner = Instance.new("UICorner")
smoothBoxCorner.CornerRadius = UDim.new(0, 4)
smoothBoxCorner.Parent = smoothBox

-- Botões Aimbot
local headBtn = Instance.new("TextButton")
headBtn.Size = UDim2.new(1, 0, 0, 35)
headBtn.Position = UDim2.new(0, 0, 0, 115)
headBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
headBtn.Text = "MIRAR CABEÇA"
headBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
headBtn.TextSize = 13
headBtn.Font = Enum.Font.GothamBold
headBtn.BorderSizePixel = 0
headBtn.Parent = aimbotContent

local headCorner = Instance.new("UICorner")
headCorner.CornerRadius = UDim.new(0, 6)
headCorner.Parent = headBtn

local bodyBtn = Instance.new("TextButton")
bodyBtn.Size = UDim2.new(1, 0, 0, 35)
bodyBtn.Position = UDim2.new(0, 0, 0, 155)
bodyBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
bodyBtn.Text = "MIRAR CORPO"
bodyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
bodyBtn.TextSize = 13
bodyBtn.Font = Enum.Font.GothamBold
bodyBtn.BorderSizePixel = 0
bodyBtn.Parent = aimbotContent

local bodyCorner = Instance.new("UICorner")
bodyCorner.CornerRadius = UDim.new(0, 6)
bodyCorner.Parent = bodyBtn

local disableBtn = Instance.new("TextButton")
disableBtn.Size = UDim2.new(1, 0, 0, 35)
disableBtn.Position = UDim2.new(0, 0, 0, 195)
disableBtn.BackgroundColor3 = Color3.fromRGB(60, 40, 40)
disableBtn.Text = "DESATIVAR"
disableBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
disableBtn.TextSize = 13
disableBtn.Font = Enum.Font.GothamBold
disableBtn.BorderSizePixel = 0
disableBtn.Parent = aimbotContent

local disableCorner = Instance.new("UICorner")
disableCorner.CornerRadius = UDim.new(0, 6)
disableCorner.Parent = disableBtn

-- Status
local statusText = Instance.new("TextLabel")
statusText.Size = UDim2.new(1, 0, 0, 25)
statusText.Position = UDim2.new(0, 0, 1, -30)
statusText.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
statusText.Text = "Status: Desativado"
statusText.TextColor3 = Color3.fromRGB(255, 100, 100)
statusText.TextSize = 12
statusText.Font = Enum.Font.Gotham
statusText.Parent = aimbotContent

-- Conteúdo ESP
local espContent = Instance.new("ScrollingFrame")
espContent.Size = UDim2.new(1, 0, 1, 0)
espContent.BackgroundTransparency = 1
espContent.ScrollBarThickness = 4
espContent.CanvasSize = UDim2.new(0, 0, 0, 300)
espContent.Visible = false
espContent.Parent = contentContainer

local espToggle = Instance.new("TextButton")
espToggle.Size = UDim2.new(1, 0, 0, 40)
espToggle.Position = UDim2.new(0, 0, 0, 5)
espToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espToggle.Text = "ESP: OFF"
espToggle.TextColor3 = Color3.fromRGB(255, 100, 100)
espToggle.TextSize = 14
espToggle.Font = Enum.Font.GothamBold
espToggle.BorderSizePixel = 0
espToggle.Parent = espContent

local espColorPicker = Instance.new("TextBox")
espColorPicker.Size = UDim2.new(1, 0, 0, 35)
espColorPicker.Position = UDim2.new(0, 0, 0, 55)
espColorPicker.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
espColorPicker.Text = "Cor ESP (R,G,B): 0,255,0"
espColorPicker.TextColor3 = Color3.fromRGB(200, 200, 200)
espColorPicker.TextSize = 12
espColorPicker.Font = Enum.Font.Gotham
espColorPicker.Parent = espContent

-- Conteúdo Movement
local movementContent = Instance.new("ScrollingFrame")
movementContent.Size = UDim2.new(1, 0, 1, 0)
movementContent.BackgroundTransparency = 1
movementContent.ScrollBarThickness = 4
movementContent.CanvasSize = UDim2.new(0, 0, 0, 200)
movementContent.Visible = false
movementContent.Parent = contentContainer

local infiniteJumpBtn = Instance.new("TextButton")
infiniteJumpBtn.Size = UDim2.new(1, 0, 0, 45)
infiniteJumpBtn.Position = UDim2.new(0, 0, 0, 5)
infiniteJumpBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
infiniteJumpBtn.Text = "INFINITE JUMP: OFF"
infiniteJumpBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
infiniteJumpBtn.TextSize = 14
infiniteJumpBtn.Font = Enum.Font.GothamBold
infiniteJumpBtn.BorderSizePixel = 0
infiniteJumpBtn.Parent = movementContent

local tptoolBtn = Instance.new("TextButton")
tptoolBtn.Size = UDim2.new(1, 0, 0, 45)
tptoolBtn.Position = UDim2.new(0, 0, 0, 60)
tptoolBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
tptoolBtn.Text = "TP TOOL: OFF"
tptoolBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
tptoolBtn.TextSize = 14
tptoolBtn.Font = Enum.Font.GothamBold
tptoolBtn.BorderSizePixel = 0
tptoolBtn.Parent = movementContent

-- Conteúdo Settings
local settingsContent = Instance.new("ScrollingFrame")
settingsContent.Size = UDim2.new(1, 0, 1, 0)
settingsContent.BackgroundTransparency = 1
settingsContent.ScrollBarThickness = 4
settingsContent.CanvasSize = UDim2.new(0, 0, 0, 250)
settingsContent.Visible = false
settingsContent.Parent = contentContainer

local menuKeyLabel = Instance.new("TextLabel")
menuKeyLabel.Size = UDim2.new(1, 0, 0, 25)
menuKeyLabel.Position = UDim2.new(0, 0, 0, 5)
menuKeyLabel.BackgroundTransparency = 1
menuKeyLabel.Text = "Menu Keybind: F"
menuKeyLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
menuKeyLabel.TextSize = 13
menuKeyLabel.Font = Enum.Font.Gotham
menuKeyLabel.Parent = settingsContent

local aimbotKeyLabel = Instance.new("TextLabel")
aimbotKeyLabel.Size = UDim2.new(1, 0, 0, 25)
aimbotKeyLabel.Position = UDim2.new(0, 0, 0, 35)
aimbotKeyLabel.BackgroundTransparency = 1
aimbotKeyLabel.Text = "Aimbot Keybind: F (Toggle)"
aimbotKeyLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
aimbotKeyLabel.TextSize = 13
aimbotKeyLabel.Font = Enum.Font.Gotham
aimbotKeyLabel.Parent = settingsContent

local fovVisibleBtn = Instance.new("TextButton")
fovVisibleBtn.Size = UDim2.new(1, 0, 0, 35)
fovVisibleBtn.Position = UDim2.new(0, 0, 0, 70)
fovVisibleBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
fovVisibleBtn.Text = "FOV: VISÍVEL"
fovVisibleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
fovVisibleBtn.TextSize = 13
fovVisibleBtn.Font = Enum.Font.GothamBold
fovVisibleBtn.BorderSizePixel = 0
fovVisibleBtn.Parent = settingsContent

local ignoreTeamBtn = Instance.new("TextButton")
ignoreTeamBtn.Size = UDim2.new(1, 0, 0, 35)
ignoreTeamBtn.Position = UDim2.new(0, 0, 0, 115)
ignoreTeamBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
ignoreTeamBtn.Text = "IGNORAR TIME: OFF"
ignoreTeamBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ignoreTeamBtn.TextSize = 13
ignoreTeamBtn.Font = Enum.Font.GothamBold
ignoreTeamBtn.BorderSizePixel = 0
ignoreTeamBtn.Parent = settingsContent

-- Funções
local function createFOVCircle()
    if fovCircle then fovCircle:Remove() end
    local center = Camera.ViewportSize / 2
    fovCircle = Drawing.new("Circle")
    fovCircle.Position = Vector2.new(center.X, center.Y)
    fovCircle.Radius = fovRadius
    fovCircle.Thickness = 2
    fovCircle.Color = fovColor
    fovCircle.Filled = false
    fovCircle.Visible = aimbotActive and fovVisible
    fovCircle.Transparency = 0.7
    fovCircle.NumSides = 64
end

local function updateFOVCircle()
    if fovCircle then
        local center = Camera.ViewportSize / 2
        fovCircle.Position = Vector2.new(center.X, center.Y)
        fovCircle.Radius = fovRadius
        fovCircle.Color = fovColor
        fovCircle.Visible = aimbotActive and fovVisible
    end
end

local function getTargetPos(player, mode)
    if not player or not player.Character then return nil end
    local char = player.Character
    local hum = char:FindFirstChild("Humanoid")
    if not hum or hum.Health <= 0 then return nil end
    
    if mode == "Cabeca" then
        local head = char:FindFirstChild("Head")
        if head then return head.Position end
    elseif mode == "Corpo" then
        local torso = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
        if torso then return torso.Position end
    end
    return nil
end

local function getClosestPlayer()
    local center = Camera.ViewportSize / 2
    local closest, closestDist = nil, fovRadius + 1
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            if ignoreTeam and LocalPlayer.Team and player.Team == LocalPlayer.Team then
                continue
            end
            local pos = getTargetPos(player, aimbotMode)
            if pos then
                local screenPos, onScreen = Camera:WorldToScreenPoint(pos)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                    if dist < closestDist and dist <= fovRadius then
                        closestDist = dist
                        closest = player
                    end
                end
            end
        end
    end
    return closest
end

-- ESP
local function updateESP()
    if not espEnabled then
        for _, obj in pairs(espObjects) do
            if obj then pcall(function() obj:Remove() end) end
        end
        espObjects = {}
        return
    end
    
    for _, obj in pairs(espObjects) do
        if obj then pcall(function() obj:Remove() end) end
    end
    espObjects = {}
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Humanoid") then
            local hum = player.Character.Humanoid
            if hum.Health > 0 then
                local root = player.Character:FindFirstChild("HumanoidRootPart")
                if root then
                    local pos, onScreen = Camera:WorldToScreenPoint(root.Position)
                    if onScreen then
                        local espText = Instance.new("TextLabel")
                        espText.Size = UDim2.new(0, 200, 0, 20)
                        espText.BackgroundTransparency = 1
                        espText.Text = player.Name
                        espText.TextColor3 = espColor
                        espText.TextSize = 12
                        espText.Font = Enum.Font.GothamBold
                        espText.Parent = screenGui
                        espText.Position = UDim2.new(0, pos.X - 100, 0, pos.Y - 30)
                        table.insert(espObjects, espText)
                    end
                end
            end
        end
    end
end

-- Infinite Jump
local function setupInfiniteJump()
    local player = LocalPlayer
    local char = player.Character or player.CharacterAdded:Wait()
    local hum = char:WaitForChild("Humanoid")
    
    local jumpConn
    jumpConn = game:GetService("UserInputService").JumpRequest:Connect(function()
        if infiniteJumpEnabled and hum then
            hum:ChangeState(Enum.HumanoidStateType.Jumping)
            wait(0.1)
            hum:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end)
    
    player.CharacterAdded:Connect(function(newChar)
        char = newChar
        hum = char:WaitForChild("Humanoid")
    end)
end

-- Aimbot loop
RunService.RenderStepped:Connect(function()
    if aimbotActive and aimbotMode ~= "Desativado" then
        local target = getClosestPlayer()
        if target then
            local targetPos = getTargetPos(target, aimbotMode)
            if targetPos then
                local newCF = CFrame.new(Camera.CFrame.Position, targetPos)
                Camera.CFrame = Camera.CFrame:Lerp(newCF, smoothing)
            end
        end
    end
    updateESP()
end)

Camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateFOVCircle)
RunService.RenderStepped:Connect(updateFOVCircle)

-- Eventos UI
headBtn.MouseButton1Click:Connect(function()
    aimbotActive = true
    aimbotMode = "Cabeca"
    statusText.Text = "Status: MIRANDO CABEÇA"
    statusText.TextColor3 = Color3.fromRGB(255, 100, 100)
    createFOVCircle()
end)

bodyBtn.MouseButton1Click:Connect(function()
    aimbotActive = true
    aimbotMode = "Corpo"
    statusText.Text = "Status: MIRANDO CORPO"
    statusText.TextColor3 = Color3.fromRGB(100, 150, 255)
    createFOVCircle()
end)

disableBtn.MouseButton1Click:Connect(function()
    aimbotActive = false
    aimbotMode = "Desativado"
    statusText.Text = "Status: Desativado"
    statusText.TextColor3 = Color3.fromRGB(255, 100, 100)
    if fovCircle then fovCircle.Visible = false end
end)

smoothBox.FocusLost:Connect(function()
    local val = tonumber(smoothBox.Text)
    if val then
        smoothing = math.clamp(val, 0.1, 1)
        smoothLabel.Text = "Smoothing: " .. string.format("%.2f", smoothing)
    end
    smoothBox.Text = string.format("%.2f", smoothing)
end)

espToggle.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    espToggle.Text = espEnabled and "ESP: ON" or "ESP: OFF"
    espToggle.TextColor3 = espEnabled and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
end)

espColorPicker.FocusLost:Connect(function()
    local rgb = {}
    for num in string.gmatch(espColorPicker.Text, "%d+") do
        table.insert(rgb, tonumber(num))
    end
    if #rgb >= 3 then
        espColor = Color3.fromRGB(rgb[1], rgb[2], rgb[3])
    end
end)

infiniteJumpBtn.MouseButton1Click:Connect(function()
    infiniteJumpEnabled = not infiniteJumpEnabled
    infiniteJumpBtn.Text = infiniteJumpEnabled and "INFINITE JUMP: ON" or "INFINITE JUMP: OFF"
    infiniteJumpBtn.TextColor3 = infiniteJumpEnabled and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
    if infiniteJumpEnabled then
        setupInfiniteJump()
    end
end)

tptoolBtn.MouseButton1Click:Connect(function()
    tptoolEnabled = not tptoolEnabled
    tptoolBtn.Text = tptoolEnabled and "TP TOOL: ON (Click on player)" or "TP TOOL: OFF"
    tptoolBtn.TextColor3 = tptoolEnabled and Color3.fromRGB(100, 255, 100) or Color3.fromRGB(255, 100, 100)
    
    if tptoolEnabled then
        local mouse = LocalPlayer:GetMouse()
        local tpConn
        tpConn = mouse.Button1Down:Connect(function()
            if tptoolEnabled and mouse.Target then
                local humanoid = mouse.Target.Parent:FindFirstChild("Humanoid") or mouse.Target.Parent.Parent:FindFirstChild("Humanoid")
                if humanoid and humanoid.Parent ~= LocalPlayer.Character then
                    local root = humanoid.Parent:FindFirstChild("HumanoidRootPart")
                    if root and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                        LocalPlayer.Character.HumanoidRootPart.CFrame = root.CFrame + Vector3.new(0, 3, 0)
                    end
                end
            end
        end)
    end
end)

fovVisibleBtn.MouseButton1Click:Connect(function()
    fovVisible = not fovVisible
    fovVisibleBtn.Text = fovVisible and "FOV: VISÍVEL" or "FOV: INVISÍVEL"
    if fovCircle then fovCircle.Visible = aimbotActive and fovVisible end
end)

ignoreTeamBtn.MouseButton1Click:Connect(function()
    ignoreTeam = not ignoreTeam
    ignoreTeamBtn.Text = ignoreTeam and "IGNORAR TIME: ON" or "IGNORAR TIME: OFF"
end)

closeBtn.MouseButton1Click:Connect(function()
    if fovCircle then fovCircle:Remove() end
    for _, obj in pairs(espObjects) do pcall(function() obj:Remove() end) end
    screenGui:Destroy()
end)

-- Sistema de abas
local function switchTab(activeTab)
    aimbotContent.Visible = false
    espContent.Visible = false
    movementContent.Visible = false
    settingsContent.Visible = false
    
    if activeTab == "Aimbot" then aimbotContent.Visible = true
    elseif activeTab == "ESP" then espContent.Visible = true
    elseif activeTab == "Movement" then movementContent.Visible = true
    elseif activeTab == "Settings" then settingsContent.Visible = true
    end
end

aimbotTabBtn.MouseButton1Click:Connect(function() switchTab("Aimbot") end)
espTabBtn.MouseButton1Click:Connect(function() switchTab("ESP") end)
movementTabBtn.MouseButton1Click:Connect(function() switchTab("Movement") end)
settingsTabBtn.MouseButton1Click:Connect(function() switchTab("Settings") end)

-- Keybinds
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    -- Menu Keybind
    if input.KeyCode == Enum.KeyCode.F then
        menuVisible = not menuVisible
        screenGui.Enabled = menuVisible
    end
    
    -- Aimbot Toggle
    if input.KeyCode == Enum.KeyCode.RightAlt then
        if aimbotActive then
            aimbotActive = false
            aimbotMode = "Desativado"
            statusText.Text = "Status: Desativado"
            if fovCircle then fovCircle.Visible = false end
        else
            if aimbotMode == "Desativado" then
                aimbotMode = "Cabeca"
                aimbotActive = true
                statusText.Text = "Status: MIRANDO CABEÇA"
                createFOVCircle()
            end
        end
    end
end)

-- Slider FOV
local dragging = false
fovSlider.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local mousePos = UserInputService:GetMouseLocation()
        local sliderPos = fovSlider.AbsolutePosition
        local percent = math.clamp((mousePos.X - sliderPos.X) / fovSlider.AbsoluteSize.X, 0, 1)
        fovRadius = math.clamp(50 + percent * 250, 50, 300)
        fovFill.Size = UDim2.new((fovRadius - 50) / 250, 0, 1, 0)
        fovLabel.Text = "FOV Radius: " .. math.floor(fovRadius)
        updateFOVCircle()
    end
end)

-- Arrastar UI
local dragStartPos, dragStartMouse
titleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragStartPos = mainFrame.Position
        dragStartMouse = input.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragStartPos and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStartMouse
        mainFrame.Position = UDim2.new(dragStartPos.X.Scale, dragStartPos.X.Offset + delta.X, dragStartPos.Y.Scale, dragStartPos.Y.Offset + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragStartPos = nil
    end
end)

-- Inicialização
createFOVCircle()
switchTab("Aimbot")
print("RoadScripts XENO carregado com sucesso!")
