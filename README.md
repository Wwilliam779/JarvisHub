local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")

local localPlayer = Players.LocalPlayer
local mouse = localPlayer:GetMouse()
local camera = workspace.CurrentCamera

--------------------------------------------------------------------------------
-- CONFIGURAÇÕES PRINCIPAIS E ID DA IMAGEM
--------------------------------------------------------------------------------
local RAW_ID = "89073539162350"
local IMAGE_ID = "rbxassetid://" .. RAW_ID
local ALT_IMAGE_ID = "https://www.roblox.com/asset-thumbnail/image?assetId=" .. RAW_ID .. "&width=420&height=420&format=png"

-- Estados das Funções
local isFlying = false
local noclipEnabled = false
local flingEnabled = false
local invisibleEnabled = false
local espEnabled = false
local aimbotEnabled = false
local clickTpEnabled = false
local godModeEnabled = false
local targetSpeed = 16

-- Guardar transparências originais para o modo Invisível
local originalTransparencies = {}

-- Variáveis de controle de Voo
local flyBV, flyBG

-- Variáveis do Modo Espião (Freecam)
local freecamEnabled = false
local freecamRotX = 0
local freecamRotY = 0

-- Tabela para guardar os Highlights do ESP
local espHighlights = {}

-- Configurações do Aimbot
local aimbotFOV = 100
local aimbotSmoothness = 0.15
local fovCircle = Drawing.new("Circle")
fovCircle.Thickness = 1.5
fovCircle.Color = Color3.fromRGB(0, 255, 170)
fovCircle.Filled = false
fovCircle.Transparency = 1
fovCircle.NumSides = 30
fovCircle.Visible = false

-- Conexão do HealthChanged para God Mode
local healthConnection = nil

-- Tabela para gerenciar instâncias com Borda RGB
local rgbStrokes = {}

-- Função auxiliar para carregar a imagem
local function applyImageToLabel(guiElement)
    guiElement.Image = IMAGE_ID
    task.delay(1, function()
        if guiElement and not guiElement.IsLoaded then
            guiElement.Image = ALT_IMAGE_ID
        end
    end)
end

--------------------------------------------------------------------------------
-- 1. CRIAÇÃO DA INTERFACE JARVIS (LAYOUT REORGANIZADO E RGB)
--------------------------------------------------------------------------------
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "JarvisHubGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = localPlayer:WaitForChild("PlayerGui")

-- Botão Flutuante (Bolinha JARVIS)
local toggleCircle = Instance.new("ImageButton")
toggleCircle.Name = "ToggleCircle"
toggleCircle.Size = UDim2.new(0, 55, 0, 55)
toggleCircle.Position = UDim2.new(0, 20, 0.2, 0)
toggleCircle.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
toggleCircle.ScaleType = Enum.ScaleType.Crop
toggleCircle.Active = true
toggleCircle.Parent = screenGui
applyImageToLabel(toggleCircle)

local circleCorner = Instance.new("UICorner")
circleCorner.CornerRadius = UDim.new(1, 0)
circleCorner.Parent = toggleCircle

local circleStroke = Instance.new("UIStroke")
circleStroke.Thickness = 2
circleStroke.Parent = toggleCircle
table.insert(rgbStrokes, circleStroke)

-- Painel Principal (380x320)
local hubFrame = Instance.new("Frame")
hubFrame.Name = "HubFrame"
hubFrame.Size = UDim2.new(0, 380, 0, 320)
hubFrame.Position = UDim2.new(0, 85, 0.2, 0)
hubFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 24)
hubFrame.Visible = false
hubFrame.Active = true
hubFrame.ClipsDescendants = true
hubFrame.Parent = screenGui

local hubCorner = Instance.new("UICorner")
hubCorner.CornerRadius = UDim.new(0, 14)
hubCorner.Parent = hubFrame

local hubStroke = Instance.new("UIStroke")
hubStroke.Thickness = 2
hubStroke.Transparency = 0
hubStroke.Parent = hubFrame
table.insert(rgbStrokes, hubStroke)

-- Imagem de Fundo
local bgImage = Instance.new("ImageLabel")
bgImage.Name = "BackgroundImage"
bgImage.Size = UDim2.new(1, 0, 1, 0)
bgImage.Position = UDim2.new(0, 0, 0, 0)
bgImage.BackgroundTransparency = 1
bgImage.ImageTransparency = 0.75
bgImage.ScaleType = Enum.ScaleType.Crop
bgImage.ZIndex = 1
bgImage.Parent = hubFrame
applyImageToLabel(bgImage)

-- Texto de Créditos
local creditsLabel = Instance.new("TextLabel")
creditsLabel.Name = "CreditsLabel"
creditsLabel.Size = UDim2.new(1, 0, 0, 20)
creditsLabel.Position = UDim2.new(0, 0, 1, -22)
creditsLabel.BackgroundTransparency = 1
creditsLabel.Text = "feito por nojento2342!!!"
creditsLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
creditsLabel.TextSize = 12
creditsLabel.Font = Enum.Font.SourceSans
creditsLabel.ZIndex = 2
creditsLabel.Parent = hubFrame

-- Título
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "TitleLabel"
titleLabel.Size = UDim2.new(1, 0, 0, 35)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "JARVIS QUE COISA LINDA"
titleLabel.TextColor3 = Color3.fromRGB(0, 255, 170)
titleLabel.TextSize = 15
titleLabel.Font = Enum.Font.SourceSansSemibold
titleLabel.ZIndex = 2
titleLabel.Parent = hubFrame

-- Slider de Velocidade
local speedTitle = Instance.new("TextLabel")
speedTitle.Size = UDim2.new(1, -20, 0, 20)
speedTitle.Position = UDim2.new(0, 10, 0, 35)
speedTitle.BackgroundTransparency = 1
speedTitle.Text = "Velocidade: 16"
speedTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
speedTitle.TextSize = 13
speedTitle.Font = Enum.Font.SourceSans
speedTitle.ZIndex = 2
speedTitle.Parent = hubFrame

local sliderBackground = Instance.new("Frame")
sliderBackground.Size = UDim2.new(1, -20, 0, 8)
sliderBackground.Position = UDim2.new(0, 10, 0, 58)
sliderBackground.BackgroundColor3 = Color3.fromRGB(35, 35, 50)
sliderBackground.BackgroundTransparency = 0.2
sliderBackground.ZIndex = 2
sliderBackground.Parent = hubFrame

local sliderBgCorner = Instance.new("UICorner")
sliderBgCorner.CornerRadius = UDim.new(1, 0)
sliderBgCorner.Parent = sliderBackground

local sliderFill = Instance.new("Frame")
sliderFill.Size = UDim2.new(0, 0, 1, 0)
sliderFill.BackgroundColor3 = Color3.fromRGB(0, 255, 170)
sliderFill.ZIndex = 2
sliderFill.Parent = sliderBackground

local sliderFillCorner = Instance.new("UICorner")
sliderFillCorner.CornerRadius = UDim.new(1, 0)
sliderFillCorner.Parent = sliderFill

local sliderButton = Instance.new("TextButton")
sliderButton.Size = UDim2.new(0, 16, 0, 16)
sliderButton.Position = UDim2.new(0, -8, 0.5, -8)
sliderButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
sliderButton.Text = ""
sliderButton.ZIndex = 3
sliderButton.Parent = sliderBackground

local btnCorner = Instance.new("UICorner")
btnCorner.CornerRadius = UDim.new(1, 0)
btnCorner.Parent = sliderButton

-- Construtor de Botões Toggles em Grid (2 Colunas)
local function createToggleButton(text, column, row)
    local width = 170
    local height = 34
    local posX = (column == 1) and 15 or 195
    local posY = 75 + ((row - 1) * 40)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, width, 0, height)
    btn.Position = UDim2.new(0, posX, 0, posY)
    btn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
    btn.BackgroundTransparency = 0.3
    btn.Text = text .. ": OFF"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.SourceSans
    btn.TextSize = 13
    btn.ZIndex = 2
    btn.Parent = hubFrame

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = btn

    local btnStroke = Instance.new("UIStroke")
    btnStroke.Color = Color3.fromRGB(80, 80, 120)
    btnStroke.Thickness = 1
    btnStroke.Parent = btn

    return btn
end

-- Layout em duas colunas
local flyBtn = createToggleButton("Voo", 1, 1)
local noclipBtn = createToggleButton("Noclip", 2, 1)
local flingBtn = createToggleButton("Fling", 1, 2)
local freecamBtn = createToggleButton("Espiao (Freecam)", 2, 2)
local invisibleBtn = createToggleButton("Invisibilidade", 1, 3)
local espBtn = createToggleButton("ESP Highlight", 2, 3)
local aimbotBtn = createToggleButton("Aimbot", 1, 4)
local clickTpBtn = createToggleButton("Click TP (Ctrl+Click)", 2, 4)
local godModeBtn = createToggleButton("God Mode (Imortal)", 1, 5)

--------------------------------------------------------------------------------
-- CICLO DE COR RGB (EFEITO CHROMA)
--------------------------------------------------------------------------------
RunService.RenderStepped:Connect(function()
    local hue = (tick() % 5) / 5
    local rgbColor = Color3.fromHSV(hue, 1, 1)
    
    for _, stroke in ipairs(rgbStrokes) do
        if stroke and stroke.Parent then
            stroke.Color = rgbColor
        end
    end
end)

--------------------------------------------------------------------------------
-- 2. SISTEMA DE ARRASTAR A BOLINHA E O HUB
--------------------------------------------------------------------------------
local function makeDraggable(guiObject, dragHandle)
    dragHandle = dragHandle or guiObject
    local dragging = false
    local wasDragged = false
    local dragStartPos = nil
    local startPos = nil

    dragHandle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            wasDragged = false
            dragStartPos = input.Position
            startPos = guiObject.Position
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStartPos
            if delta.Magnitude > 5 then
                wasDragged = true
                guiObject.Position = UDim2.new(
                    startPos.X.Scale,
                    startPos.X.Offset + delta.X,
                    startPos.Y.Scale,
                    startPos.Y.Offset + delta.Y
                )
            end
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            if dragging then
                dragging = false
                if guiObject == toggleCircle and not wasDragged then
                    hubFrame.Visible = not hubFrame.Visible
                end
            end
        end
    end)
end

makeDraggable(toggleCircle)
makeDraggable(hubFrame, titleLabel)

--------------------------------------------------------------------------------
-- 3. SLIDER DE VELOCIDADE
--------------------------------------------------------------------------------
local draggingSlider = false

local function updateSpeed(input)
    local posX = math.clamp(input.Position.X - sliderBackground.AbsolutePosition.X, 0, sliderBackground.AbsoluteSize.X)
    local percentage = posX / sliderBackground.AbsoluteSize.X
    
    sliderButton.Position = UDim2.new(percentage, -8, 0.5, -8)
    sliderFill.Size = UDim2.new(percentage, 0, 1, 0)
    
    targetSpeed = math.floor(16 + (percentage * (500 - 16)))
    speedTitle.Text = string.format("Velocidade: %d", targetSpeed)
    
    local character = localPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = targetSpeed
        end
    end
end

sliderButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingSlider = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingSlider = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if draggingSlider and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        updateSpeed(input)
    end
end)

--------------------------------------------------------------------------------
-- 4. VOO (FLY)
--------------------------------------------------------------------------------
local function toggleFly()
    isFlying = not isFlying
    local character = localPlayer.Character
    if not character then return end
    local hrp = character:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    if isFlying then
        flyBtn.Text = "Voo: ON"
        flyBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
        
        flyBV = Instance.new("BodyVelocity")
        flyBV.MaxForce = Vector3.new(1e6, 1e6, 1e6)
        flyBV.Velocity = Vector3.new(0, 0, 0)
        flyBV.Parent = hrp

        flyBG = Instance.new("BodyGyro")
        flyBG.MaxTorque = Vector3.new(1e6, 1e6, 1e6)
        flyBG.CFrame = hrp.CFrame
        flyBG.Parent = hrp
    else
        flyBtn.Text = "Voo: OFF"
        flyBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
        if flyBV then flyBV:Destroy() end
        if flyBG then flyBG:Destroy() end
    end
end

flyBtn.MouseButton1Click:Connect(toggleFly)

RunService.RenderStepped:Connect(function()
    if isFlying and localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local moveDir = Vector3.new()
        
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir = moveDir + camera.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir = moveDir - camera.CFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir = moveDir - camera.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir = moveDir + camera.CFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir = moveDir + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then moveDir = moveDir - Vector3.new(0, 1, 0) end

        if flyBV then flyBV.Velocity = moveDir * math.clamp(targetSpeed, 50, 500) end
        if flyBG then flyBG.CFrame = camera.CFrame end
    end
end)

--------------------------------------------------------------------------------
-- 5. NOCLIP
--------------------------------------------------------------------------------
noclipBtn.MouseButton1Click:Connect(function()
    noclipEnabled = not noclipEnabled
    if noclipEnabled then
        noclipBtn.Text = "Noclip: ON"
        noclipBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
    else
        noclipBtn.Text = "Noclip: OFF"
        noclipBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
    end
end)

RunService.Stepped:Connect(function()
    if (noclipEnabled or flingEnabled) and localPlayer.Character then
        for _, part in ipairs(localPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

--------------------------------------------------------------------------------
-- 6. FLING
--------------------------------------------------------------------------------
flingBtn.MouseButton1Click:Connect(function()
    flingEnabled = not flingEnabled
    if flingEnabled then
        flingBtn.Text = "Fling: ON"
        flingBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
    else
        flingBtn.Text = "Fling: OFF"
        flingBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
        local character = localPlayer.Character
        if character then
            local hrp = character:FindFirstChild("HumanoidRootPart")
            if hrp then
                hrp.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
            end
        end
    end
end)

RunService.Heartbeat:Connect(function()
    if flingEnabled and localPlayer.Character then
        local character = localPlayer.Character
        local hrp = character:FindFirstChild("HumanoidRootPart")
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        
        if hrp and humanoid then
            humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
            hrp.AssemblyAngularVelocity = Vector3.new(0, 50000, 0)
        end
    end
end)

--------------------------------------------------------------------------------
-- 7. MODO ESPIÃO (FREECAM)
--------------------------------------------------------------------------------
local function toggleFreecam()
    freecamEnabled = not freecamEnabled
    local character = localPlayer.Character

    if freecamEnabled then
        freecamBtn.Text = "Espiao: ON"
        freecamBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
        
        local rx, ry, rz = camera.CFrame:ToOrientation()
        freecamRotX = rx
        freecamRotY = ry

        camera.CameraType = Enum.CameraType.Scriptable
        
        if character and character:FindFirstChild("HumanoidRootPart") then
            character.HumanoidRootPart.Anchored = true
        end
    else
        freecamBtn.Text = "Espiao: OFF"
        freecamBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
        
        camera.CameraType = Enum.CameraType.Custom
        
        if character then
            local humanoid = character:FindFirstChildOfClass("Humanoid")
            if humanoid then camera.CameraSubject = humanoid end
            local hrp = character:FindFirstChild("HumanoidRootPart")
            if hrp then hrp.Anchored = false end
        end
        UserInputService.MouseBehavior = Enum.MouseBehavior.Default
    end
end

freecamBtn.MouseButton1Click:Connect(toggleFreecam)

UserInputService.InputChanged:Connect(function(input)
    if freecamEnabled and input.UserInputType == Enum.UserInputType.MouseMovement then
        local sensitivity = 0.004
        freecamRotY = freecamRotY - input.Delta.X * sensitivity
        freecamRotX = math.clamp(freecamRotX - input.Delta.Y * sensitivity, math.rad(-89), math.rad(89))
    end
end)

RunService.RenderStepped:Connect(function()
    if freecamEnabled then
        if UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) or not hubFrame.Visible then
            UserInputService.MouseBehavior = Enum.MouseBehavior.LockCurrentPosition
        else
            UserInputService.MouseBehavior = Enum.MouseBehavior.Default
        end

        local moveSpeed = 1.2
        local currentPos = camera.CFrame.Position
        local rotationCFrame = CFrame.Angles(0, freecamRotY, 0) * CFrame.Angles(freecamRotX, 0, 0)
        
        local moveDir = Vector3.new()
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir = moveDir + rotationCFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir = moveDir - rotationCFrame.LookVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir = moveDir - rotationCFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir = moveDir + rotationCFrame.RightVector end
        if UserInputService:IsKeyDown(Enum.KeyCode.E) then moveDir = moveDir + Vector3.new(0, 1, 0) end
        if UserInputService:IsKeyDown(Enum.KeyCode.Q) then moveDir = moveDir - Vector3.new(0, 1, 0) end

        camera.CFrame = CFrame.new(currentPos + (moveDir * moveSpeed)) * rotationCFrame
    end
end)

--------------------------------------------------------------------------------
-- 8. INVISIBILIDADE (CLIENT)
--------------------------------------------------------------------------------
invisibleBtn.MouseButton1Click:Connect(function()
    invisibleEnabled = not invisibleEnabled
    local character = localPlayer.Character
    if not character then return end

    if invisibleEnabled then
        invisibleBtn.Text = "Invisibilidade: ON"
        invisibleBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)

        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") or part:IsA("Decal") then
                originalTransparencies[part] = part.Transparency
                part.Transparency = 1
            end
        end
    else
        invisibleBtn.Text = "Invisibilidade: OFF"
        invisibleBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)

        for part, transparency in pairs(originalTransparencies) do
            if part and part.Parent then
                part.Transparency = transparency
            end
        end
        originalTransparencies = {}
    end
end)

--------------------------------------------------------------------------------
-- 9. ESP HIGHLIGHT
--------------------------------------------------------------------------------
local function applyHighlight(player)
    if player == localPlayer then return end
    
    local function characterAdded(character)
        if not espEnabled then return end
        
        local highlight = Instance.new("Highlight")
        highlight.Name = "JarvisESP"
        highlight.FillColor = Color3.fromRGB(0, 255, 170)
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.FillTransparency = 0.5
        highlight.OutlineTransparency = 0
        highlight.Adornee = character
        highlight.Parent = character
        
        espHighlights[player] = highlight
    end

    if player.Character then
        characterAdded(player.Character)
    end
    player.CharacterAdded:Connect(characterAdded)
end

local function removeHighlights()
    for player, highlight in pairs(espHighlights) do
        if highlight and highlight.Parent then
            highlight:Destroy()
        end
    end
    espHighlights = {}
end

espBtn.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    if espEnabled then
        espBtn.Text = "ESP Highlight: ON"
        espBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
        
        for _, player in ipairs(Players:GetPlayers()) do
            applyHighlight(player)
        end
    else
        espBtn.Text = "ESP Highlight: OFF"
        espBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
        removeHighlights()
    end
end)

Players.PlayerAdded:Connect(applyHighlight)

--------------------------------------------------------------------------------
-- 10. AIMBOT
--------------------------------------------------------------------------------
local function getClosestPlayer()
    local closestPlayer = nil
    local shortestDistance = aimbotFOV
    local mousePos = UserInputService:GetMouseLocation()

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= localPlayer and player.Character then
            local head = player.Character:FindFirstChild("Head")
            local humanoid = player.Character:FindFirstChildOfClass("Humanoid")

            if head and humanoid and humanoid.Health > 0 then
                local screenPos, onScreen = camera:WorldToViewportPoint(head.Position)
                if onScreen then
                    local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                    if distance < shortestDistance then
                        shortestDistance = distance
                        closestPlayer = player
                    end
                end
            end
        end
    end
    return closestPlayer
end

aimbotBtn.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    if aimbotEnabled then
        aimbotBtn.Text = "Aimbot: ON"
        aimbotBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
        fovCircle.Visible = true
    else
        aimbotBtn.Text = "Aimbot: OFF"
        aimbotBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
        fovCircle.Visible = false
    end
end)

RunService.RenderStepped:Connect(function()
    local mousePos = UserInputService:GetMouseLocation()
    fovCircle.Position = mousePos
    fovCircle.Radius = aimbotFOV

    local isOverriding = UserInputService:IsKeyDown(Enum.KeyCode.LeftShift)

    if aimbotEnabled and not isOverriding then
        local target = getClosestPlayer()
        if target and target.Character and target.Character:FindFirstChild("Head") then
            local targetHead = target.Character.Head
            camera.CFrame = camera.CFrame:Lerp(
                CFrame.new(camera.CFrame.Position, targetHead.Position),
                aimbotSmoothness
            )
        end
    end
end)

--------------------------------------------------------------------------------
-- 11. CLICK TELEPORT (CTRL + CLIQUE)
--------------------------------------------------------------------------------
clickTpBtn.MouseButton1Click:Connect(function()
    clickTpEnabled = not clickTpEnabled
    if clickTpEnabled then
        clickTpBtn.Text = "Click TP: ON"
        clickTpBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
    else
        clickTpBtn.Text = "Click TP: OFF"
        clickTpBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
    end
end)

--------------------------------------------------------------------------------
-- 12. GOD MODE (DANO SIM, MORTE NÃO) + ANTI-KNOCKBACK / ANTI-RAGDOLL
--------------------------------------------------------------------------------
local function setupGodMode(character)
    if not character then return end
    local humanoid = character:WaitForChild("Humanoid", 5)
    if not humanoid then return end

    if healthConnection then healthConnection:Disconnect() end

    healthConnection = humanoid.HealthChanged:Connect(function(health)
        if godModeEnabled and health <= 1 then
            humanoid.Health = 1
        end
    end)
end

godModeBtn.MouseButton1Click:Connect(function()
    godModeEnabled = not godModeEnabled
    if godModeEnabled then
        godModeBtn.Text = "God Mode: ON"
        godModeBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
        setupGodMode(localPlayer.Character)
    else
        godModeBtn.Text = "God Mode: OFF"
        godModeBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
        if healthConnection then
            healthConnection:Disconnect()
            healthConnection = nil
        end
    end
end)

-- Prevenção contínua de Ragdoll e Empurrões
RunService.Heartbeat:Connect(function()
    if godModeEnabled and localPlayer.Character then
        local character = localPlayer.Character
        local hrp = character:FindFirstChild("HumanoidRootPart")
        local humanoid = character:FindFirstChildOfClass("Humanoid")

        if humanoid then
            humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
            humanoid:SetStateEnabled(Enum.HumanoidStateType.Physics, false)
            
            if humanoid:GetState() == Enum.HumanoidStateType.Ragdoll or humanoid:GetState() == Enum.HumanoidStateType.FallingDown then
                humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
            end
        end

        if hrp then
            local currentVel = hrp.AssemblyLinearVelocity
            hrp.AssemblyLinearVelocity = Vector3.new(0, currentVel.Y > 0 and 0 or currentVel.Y, 0)
            hrp.AssemblyAngularVelocity = Vector3.new(0, 0, 0)
        end
    end
end)

--------------------------------------------------------------------------------
-- 13. CLICK TELEPORT INPUT
--------------------------------------------------------------------------------
UserInputService.InputBegan:Connect(function(input, gameProcessedEvent)
    if gameProcessedEvent then return end

    -- Lógica do Click Teleport
    if clickTpEnabled and input.UserInputType == Enum.UserInputType.MouseButton1 then
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.RightControl) then
            local character = localPlayer.Character
            if character then
                local hrp = character:FindFirstChild("HumanoidRootPart")
                if hrp and mouse.Hit then
                    hrp.CFrame = mouse.Hit + Vector3.new(0, 3, 0)
                end
            end
        end
    end
end)

--------------------------------------------------------------------------------
-- 14. RESPAWN
--------------------------------------------------------------------------------
localPlayer.CharacterAdded:Connect(function(character)
    local humanoid = character:WaitForChild("Humanoid")
    humanoid.WalkSpeed = targetSpeed
    if isFlying then toggleFly() end
    if freecamEnabled then toggleFreecam() end
    if godModeEnabled then setupGodMode(character) end
    invisibleEnabled = false
    invisibleBtn.Text = "Invisibilidade: OFF"
    invisibleBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
    originalTransparencies = {}
end)
