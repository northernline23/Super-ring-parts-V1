-- Identify the executor's hidden UI container
local UIContainer = nil
if gethui then
    UIContainer = gethui()
elseif syn and syn.protect_gui then
    local ScreenGui = Instance.new("ScreenGui")
    syn.protect_gui(ScreenGui)
    ScreenGui.Parent = game:GetService("CoreGui")
    UIContainer = ScreenGui
else
    UIContainer = game:GetService("CoreGui")
end

-- 1. Screen Container
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "XenoSlidingMagnet"
ScreenGui.Parent = UIContainer
ScreenGui.ResetOnSpawn = false

-- 2. Expanded Main Window Frame
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 320, 0, 320) -- Tall window to fit the sliders
MainFrame.Position = UDim2.new(0.5, -160, 0.5, -160)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = MainFrame

-- 3. Menu Title
local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Text = "Super ring parts V1 by Foxy9694"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 18
Title.Font = Enum.Font.SourceSansBold
Title.Parent = MainFrame

-- 4. Magnet Toggle Button
local ActionButton = Instance.new("TextButton")
ActionButton.Name = "ActionButton"
ActionButton.Size = UDim2.new(0, 240, 0, 45)
ActionButton.Position = UDim2.new(0.5, -120, 0, 50)
ActionButton.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
ActionButton.Text = "Magnet: OFF"
ActionButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ActionButton.TextSize = 16
ActionButton.Font = Enum.Font.SourceSans
ActionButton.Parent = MainFrame

local ButtonCorner = Instance.new("UICorner")
ButtonCorner.CornerRadius = UDim.new(0, 6)
ButtonCorner.Parent = ActionButton

-- 5. Close Button
local CloseButton = Instance.new("TextButton")
CloseButton.Name = "CloseButton"
CloseButton.Size = UDim2.new(0, 30, 0, 30)
CloseButton.Position = UDim2.new(1, -35, 0, 5)
CloseButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 14
CloseButton.Font = Enum.Font.SourceSansBold
CloseButton.Parent = MainFrame

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 4)
CloseCorner.Parent = CloseButton

-- ==================== SLIDER CREATION FUNCTION ====================

-- Live values updated by the sliders
local currentRadius = 15 -- Default radius
local currentSpeed = 0.04 -- Default spin speed

local function CreateSlider(name, text, minY, minVal, maxVal, defaultVal, callback)
    -- Label text
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(0, 240, 0, 20)
    Label.Position = UDim2.new(0.5, -120, 0, minY)
    Label.BackgroundTransparency = 1
    Label.Text = text .. ": " .. tostring(defaultVal)
    Label.TextColor3 = Color3.fromRGB(200, 200, 200)
    Label.TextSize = 14
    Label.Font = Enum.Font.SourceSans
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = MainFrame

    -- Slider track background
    local Track = Instance.new("Frame")
    Track.Size = UDim2.new(0, 240, 0, 8)
    Track.Position = UDim2.new(0.5, -120, 0, minY + 25)
    Track.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    Track.BorderSizePixel = 0
    Track.Parent = MainFrame
    
    local TrackCorner = Instance.new("UICorner")
    TrackCorner.CornerRadius = UDim.new(0, 4)
    TrackCorner.Parent = Track

    -- Interactive sliding button knob
    local Knob = Instance.new("TextButton")
    Knob.Size = UDim2.new(0, 16, 0, 16)
    Knob.Position = UDim2.new((defaultVal - minVal) / (maxVal - minVal), -8, 0.5, -8)
    Knob.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
    Knob.Text = ""
    Knob.Parent = Track

    local KnobCorner = Instance.new("UICorner")
    KnobCorner.CornerRadius = UDim.new(1, 0)
    KnobCorner.Parent = Knob

    -- Dragging variables
    local UserInputService = game:GetService("UserInputService")
    local isDragging = false

    Knob.MouseButton1Down:Connect(function()
        isDragging = true
    end)

    UserInputService.InputChanged:Connect(function(input)
        if isDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            -- Bound movement inside track dimensions
            local trackLength = Track.AbsoluteSize.X
            local mouseX = input.Position.X
            local relativeX = math.clamp(mouseX - Track.AbsolutePosition.X, 0, trackLength)
            
            local alpha = relativeX / trackLength
            local calculatedValue = minVal + (alpha * (maxVal - minVal))
            
            -- Rounding values visually
            if maxVal > 10 then
                calculatedValue = math.round(calculatedValue)
            else
                calculatedValue = math.round(calculatedValue * 100) / 100 -- Keep decimals for speed
            end
            
            Knob.Position = UDim2.new(alpha, -8, 0.5, -8)
            Label.Text = text .. ": " .. tostring(calculatedValue)
            callback(calculatedValue)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            isDragging = false
        end
    end)
end

-- Instantiate Range Slider (Limits: 5 to 50 studs)
CreateSlider("RangeSlider", "Orbit Radius (Studs)", 120, 5, 50, currentRadius, function(value)
    currentRadius = value
end)

-- Instantiate Speed Slider (Limits: 0.01 to 0.20 velocity scale)
CreateSlider("SpeedSlider", "Rotation Speed", 190, 0.01, 0.20, currentSpeed, function(value)
    currentSpeed = value
end)

-- ==================== PHYSICS LOOP ====================

local magnetEnabled = false
local orbitAngle = 0
local overlapParams = OverlapParams.new()
overlapParams.FilterType = Enum.RaycastFilterType.Exclude

task.spawn(function()
    while true do
        task.wait(0.03) -- 30Hz loop calculation
        
        if magnetEnabled then
            local lp = game.Players.LocalPlayer
            if lp and lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
                local rootPart = lp.Character.HumanoidRootPart
                orbitAngle = orbitAngle + currentSpeed -- Uses live slider speed value
                
                overlapParams.FilterDescendantsInstances = {lp.Character}
                
                -- Dynamic scanning bounds up to 60 studs out to match max slider configurations safely
                local nearbyParts = workspace:GetPartBoundsInRadius(rootPart.Position, 60, overlapParams)
                
                for _, part in ipairs(nearbyParts) do
                    if not part.Anchored and part.Parent ~= lp.Character then
                        -- Uses live slider radius value
                        local offsetX = math.sin(orbitAngle) * currentRadius 
                        local offsetZ = math.cos(orbitAngle) * currentRadius
                        
                        local targetPosition = rootPart.Position + Vector3.new(offsetX, 3, offsetZ)
                        part.AssemblyLinearVelocity = (targetPosition - part.Position) * 7
                    end
                end
            end
        end
    end
end)

-- Window Closure
CloseButton.MouseButton1Click:Connect(function()
    magnetEnabled = false
    ScreenGui:Destroy()
end)

-- Button Click Toggle
ActionButton.MouseButton1Click:Connect(function()
    magnetEnabled = not magnetEnabled
    if magnetEnabled then
        ActionButton.BackgroundColor3 = Color3.fromRGB(46, 204, 113)
        ActionButton.Text = "Magnet: ON"
    else
        ActionButton.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
        ActionButton.Text = "Magnet: OFF"
    end
end)
