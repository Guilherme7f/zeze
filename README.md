-- MENU DE PODERES - ESTILO MARVEL
-- Apenas para jogos próprios

local player = game.Players.LocalPlayer
local UIS = game:GetService("UserInputService")

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "MarvelMenu"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 300, 0, 250)
frame.Position = UDim2.new(0.5, -150, 0.5, -125)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
frame.Visible = false
frame.Parent = gui

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0, 12)

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.Text = "MARVEL MENU"
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 22
title.Parent = frame

-- Função botão
local function criarBotao(texto, posY, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -20, 0, 40)
	btn.Position = UDim2.new(0, 10, 0, posY)
	btn.Text = texto
	btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
	btn.TextColor3 = Color3.new(1,1,1)
	btn.Font = Enum.Font.Gotham
	btn.TextSize = 16
	btn.Parent = frame

	local c = Instance.new("UICorner", btn)
	c.CornerRadius = UDim.new(0, 8)

	btn.MouseButton1Click:Connect(callback)
end

-- PODERES
criarBotao("⚡ Super Velocidade", 50, function()
	local hum = player.Character:FindFirstChild("Humanoid")
	if hum then
		hum.WalkSpeed = 80
	end
end)

criarBotao("💪 Super Força", 100, function()
	local hum = player.Character:FindFirstChild("Humanoid")
	if hum then
		hum.MaxHealth = 500
		hum.Health = 500
	end
end)

criarBotao("🔥 Poder Especial", 150, function()
	local hrp = player.Character:FindFirstChild("HumanoidRootPart")
	if hrp then
		local blast = Instance.new("Explosion")
		blast.Position = hrp.Position
		blast.BlastRadius = 15
		blast.BlastPressure = 0
		blast.Parent = workspace
	end
end)

-- ABRIR / FECHAR MENU (M)
UIS.InputBegan:Connect(function(input, gpe)
	if gpe then return end
	if input.KeyCode == Enum.KeyCode.M then
		frame.Visible = not frame.Visible
	end
end)
