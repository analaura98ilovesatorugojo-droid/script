local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local camera = workspace.CurrentCamera

-- GUI
local screenGui = Instance.new("ScreenGui", player.PlayerGui)
local frame = Instance.new("Frame", screenGui)
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Position = UDim2.new(0, 10, 0, 10)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.BackgroundTransparency = 0.3

local label = Instance.new("TextLabel", frame)
label.Size = UDim2.new(1,0,0.5,0)
label.Position = UDim2.new(0,0,0,0)
label.Text = "Wallhop Script"
label.TextColor3 = Color3.new(1,1,1)
label.BackgroundTransparency = 1

local toggle = Instance.new("TextButton", frame)
toggle.Size = UDim2.new(1,0,0.5,0)
toggle.Position = UDim2.new(0,0,0.5,0)
toggle.Text = "Ativar"
toggle.BackgroundColor3 = Color3.fromRGB(50,150,50)
toggle.TextColor3 = Color3.new(1,1,1)

local ativo = false

toggle.MouseButton1Click:Connect(function()
    ativo = not ativo
    toggle.Text = ativo and "Desativar" or "Ativar"
    toggle.BackgroundColor3 = ativo and Color3.fromRGB(200,50,50) or Color3.fromRGB(50,150,50)
end)

-- Função para girar a câmera ao pular
humanoid.StateChanged:Connect(function(old, new)
    if ativo and new == Enum.HumanoidStateType.Jumping then
        -- Gira a câmera 90 graus para a direita
        local currentCFrame = camera.CFrame
        local rotation = CFrame.Angles(0, math.rad(90), 0)
        camera.CFrame = currentCFrame * rotation
    end
end)
