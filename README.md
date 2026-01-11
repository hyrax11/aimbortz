local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- ================== SERVIÇOS & VARIÁVEIS ==================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- ================== CONFIGURAÇÕES GLOBAIS ==================
local Settings = {
    Aimlock = {
        Enabled = false,
        IsHeld = false, 
        KeybindMode = "Hold",
        Smoothing = 5,
        FOV = 100,
        TargetPart = "Head",
        ShowFOV = true
    },
    Triggerbot = {
        Enabled = false,
        IsHeld = false, -- Controlado pela Bind
        Delay = 0.1, 
        TeamCheck = true, 
        IsShooting = false 
    },
    ESP = {
        Enabled = false,
        Chams = true,
        Names = true,
        FillColor = Color3.fromRGB(255, 0, 0),
        OutlineColor = Color3.fromRGB(255, 255, 255)
    }
}

local Cleanup = { Connections = {}, ESPObjects = {} }

-- ================== SISTEMA DE TRIGGERBOT (COM BIND) ==================
local function IsEnemy(model)
    local player = Players:GetPlayerFromCharacter(model)
    if not player then return true end 
    if Settings.Triggerbot.TeamCheck then
        if player.Team == LocalPlayer.Team and player.Team ~= nil then
            return false 
        end
    end
    return true 
end

local TriggerLoop = RunService.RenderStepped:Connect(function()
    -- Só funciona se estiver Habilitado (Menu) E Segurando a Tecla (Bind)
    if not Settings.Triggerbot.Enabled or not Settings.Triggerbot.IsHeld or Settings.Triggerbot.IsShooting then return end

    local target = Mouse.Target
    
    if target and target.Parent then
        local model = target.Parent
        local humanoid = model:FindFirstChild("Humanoid") or model.Parent:FindFirstChild("Humanoid")
        
        if humanoid and humanoid.Health > 0 then
            local characterModel = humanoid.Parent
            if IsEnemy(characterModel) then
                Settings.Triggerbot.IsShooting = true
                mouse1press()
                task.wait(math.max(0.01, Settings.Triggerbot.Delay))
                mouse1release()
                Settings.Triggerbot.IsShooting = false
            end
        end
    end
end)
table.insert(Cleanup.Connections, TriggerLoop)

-- ================== SISTEMA DE AIMLOCK (MANTIDO) ==================
local DrawingLib = Drawing or require(script.Parent.Drawing)
local FOVCircle = DrawingLib.new("Circle")
_G.FOVCircle = FOVCircle
FOVCircle.Thickness = 2
FOVCircle.NumSides = 60
FOVCircle.Filled = false
FOVCircle.Transparency = 1

local function GetClosestPlayer()
    local target = nil
    local shortestDist = math.huge
    local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

    for _, v in pairs(Players:GetPlayers()) do
        if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
            if v.Team ~= LocalPlayer.Team or v.Team == nil then
                local part = v.Character:FindFirstChild(Settings.Aimlock.TargetPart)
                if part then
                    local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
                    if onScreen then
                        local dist = (Vector2.new(screenPos.X, screenPos.Y) - centerScreen).Magnitude
                        if dist < Settings.Aimlock.FOV and dist < shortestDist then
                            shortestDist = dist
                            target = v
                        end
                    end
                end
            end
        end
    end
    return target
end

local AimLoop = RunService.RenderStepped:Connect(function()
    local centerScreen = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

    if _G.FOVCircle then
        FOVCircle.Position = centerScreen 
        FOVCircle.Radius = Settings.Aimlock.FOV
        FOVCircle.Visible = Settings.Aimlock.ShowFOV and Settings.Aimlock.Enabled
        FOVCircle.Color = Color3.fromRGB(255, 255, 255)
    end

    if Settings.Aimlock.Enabled and Settings.Aimlock.IsHeld then
        local target = GetClosestPlayer()
        if target and target.Character then
            local targetPart = target.Character[Settings.Aimlock.TargetPart]
            local currentCF = Camera.CFrame
            local targetPos = targetPart.Position
            local lookAtCF = CFrame.new(currentCF.Position, targetPos)
            local alpha = 1 / math.max(Settings.Aimlock.Smoothing, 1)
            Camera.CFrame = currentCF:Lerp(lookAtCF, alpha)
        end
    end
end)
table.insert(Cleanup.Connections, AimLoop)

-- ================== SISTEMA DE ESP (MANTIDO) ==================
local function RemoveESP(player)
    if Cleanup.ESPObjects[player] then
        if Cleanup.ESPObjects[player].Highlight then Cleanup.ESPObjects[player].Highlight:Destroy() end
        if Cleanup.ESPObjects[player].Billboard then Cleanup.ESPObjects[player].Billboard:Destroy() end
        Cleanup.ESPObjects[player] = nil
    end
end

local function UpdateESP()
    for _, player in pairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Head") and player.Character:FindFirstChild("Humanoid") then
            if not Cleanup.ESPObjects[player] then Cleanup.ESPObjects[player] = {} end
            local visuals = Cleanup.ESPObjects[player]
            local isTeammate = (player.Team == LocalPlayer.Team and player.Team ~= nil)
            if not Settings.ESP.Enabled or isTeammate then RemoveESP(player) continue end
            
            if Settings.ESP.Chams then
                if not visuals.Highlight or visuals.Highlight.Parent ~= player.Character then
                    if visuals.Highlight then visuals.Highlight:Destroy() end
                    local hl = Instance.new("Highlight")
                    hl.Name = "ESPHighlight"
                    hl.FillTransparency = 0.5
                    hl.OutlineTransparency = 0
                    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    hl.Adornee = player.Character
                    hl.Parent = player.Character
                    visuals.Highlight = hl
                end
                visuals.Highlight.FillColor = Settings.ESP.FillColor
                visuals.Highlight.OutlineColor = Settings.ESP.OutlineColor
            else
                if visuals.Highlight then visuals.Highlight:Destroy(); visuals.Highlight = nil end
            end

            if Settings.ESP.Names then
                if not visuals.Billboard or visuals.Billboard.Parent ~= player.Character.Head then
                    if visuals.Billboard then visuals.Billboard:Destroy() end
                    local bg = Instance.new("BillboardGui")
                    bg.Name = "ESPNameTag"
                    bg.AlwaysOnTop = true
                    bg.Size = UDim2.new(0, 200, 0, 50)
                    bg.StudsOffset = Vector3.new(0, 3.5, 0)
                    bg.Parent = player.Character.Head
                    local lbl = Instance.new("TextLabel", bg)
                    lbl.Name = "Info"
                    lbl.BackgroundTransparency = 1
                    lbl.Size = UDim2.new(1,0,1,0)
                    lbl.TextColor3 = Color3.new(1,1,1)
                    lbl.TextStrokeTransparency = 0.5
                    lbl.Font = Enum.Font.GothamBold
                    visuals.Billboard = bg
                end
                local dist = math.floor((LocalPlayer.Character.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude)
                local hp = math.floor(player.Character.Humanoid.Health)
                visuals.Billboard.Info.Text = string.format("%s\n[%dm] HP:%d", player.Name, dist, hp)
            else
                if visuals.Billboard then visuals.Billboard:Destroy(); visuals.Billboard = nil end
            end
        else
            RemoveESP(player)
        end
    end
end
local ESPLoop = RunService.RenderStepped:Connect(UpdateESP)
table.insert(Cleanup.Connections, ESPLoop)
local PlayerRemoving = Players.PlayerRemoving:Connect(function(player) RemoveESP(player) end)
table.insert(Cleanup.Connections, PlayerRemoving)

-- ================== INTERFACE (UI) ==================
local Window = Rayfield:CreateWindow({
    Name = "🔥 Perplexity | V13 (Trigger Bind)",
    LoadingTitle = "Injetando...",
    ConfigurationSaving = { Enabled = false },
    KeySystem = false,
})

-- [[ ABA COMBATE ]] --
local CombatTab = Window:CreateTab("🔫 Combate", 4483362458)

local AimSection = CombatTab:CreateSection("Aimlock")
CombatTab:CreateToggle({Name = "Habilitar Aimlock", CurrentValue = false, Callback = function(v) Settings.Aimlock.Enabled = v end})
CombatTab:CreateKeybind({Name = "Tecla Aimlock", CurrentKeybind = "LeftClick", HoldToInteract = true, Flag = "AimKeybind", Callback = function(Keybind) Settings.Aimlock.IsHeld = Keybind end})
CombatTab:CreateSlider({Name = "Suavização", Range = {1, 20}, Increment = 1, CurrentValue = 5, Callback = function(v) Settings.Aimlock.Smoothing = v end})
CombatTab:CreateSlider({Name = "FOV Tamanho", Range = {50, 600}, Increment = 10, CurrentValue = 100, Callback = function(v) Settings.Aimlock.FOV = v end})
CombatTab:CreateToggle({Name = "Mostrar FOV", CurrentValue = true, Callback = function(v) Settings.Aimlock.ShowFOV = v end})

local TriggerSection = CombatTab:CreateSection("Triggerbot")
CombatTab:CreateToggle({Name = "Ativar Triggerbot", CurrentValue = false, Callback = function(v) Settings.Triggerbot.Enabled = v end})

-- KEYBIND ADICIONADA: MOUSE5 (MouseButton2 no Enum, mas no menu é 'MouseButton2' ou similar)
-- Se o jogo não reconhecer 'Mouse5' direto, o Rayfield geralmente pede para apertar a tecla.
CombatTab:CreateKeybind({
    Name = "Tecla Triggerbot",
    CurrentKeybind = "Enum.UserInputType.MouseButton2", -- Placeholder, você clica e aperta a tecla desejada
    HoldToInteract = true, 
    Flag = "TriggerBind", 
    Callback = function(Keybind) Settings.Triggerbot.IsHeld = Keybind end,
})

CombatTab:CreateToggle({Name = "Team Check", CurrentValue = true, Callback = function(v) Settings.Triggerbot.TeamCheck = v end})
CombatTab:CreateSlider({Name = "Delay (s)", Range = {0, 1}, Increment = 0.05, CurrentValue = 0.1, Callback = function(v) Settings.Triggerbot.Delay = v end})

-- [[ ABA VISUALS ]] --
local VisualTab = Window:CreateTab("👁 Visuals", 4483362458)
VisualTab:CreateToggle({Name = "Ativar ESP Mestre", CurrentValue = false, Callback = function(v) Settings.ESP.Enabled = v end})
VisualTab:CreateToggle({Name = "Chams", CurrentValue = true, Callback = function(v) Settings.ESP.Chams = v end})
VisualTab:CreateColorPicker({Name = "Cor Chams", Color = Color3.fromRGB(255, 0, 0), Callback = function(v) Settings.ESP.FillColor = v end})
VisualTab:CreateToggle({Name = "Nomes", CurrentValue = true, Callback = function(v) Settings.ESP.Names = v end})

-- [[ ABA CONFIG ]] --
local ConfigTab = Window:CreateTab("⚙ Config", 4483362458)
ConfigTab:CreateButton({
    Name = "❌ UNLOAD",
    Callback = function()
        for _, conn in pairs(Cleanup.Connections) do conn:Disconnect() end
        for _, player in pairs(Players:GetPlayers()) do RemoveESP(player) end
        if _G.FOVCircle then _G.FOVCircle:Remove() end
        Rayfield:Destroy()
    end,
})
