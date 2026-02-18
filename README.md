-- ================================
--        RAINBOT v4.1
--   by Rain | Key System Edition
-- ================================
-- Pasang di: StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local Settings = {
    JangkauanMaksimal = 500,
    KecepatanFlick    = 1,
    AimKeKepala       = true,
    WallCheck         = true,
    Password          = "112013",
    GetKeyLink        = "https://wa.me/qr/CKNCNG7XBZG5C1",
}

local ValidKeys = {
    ["Key-71818"]    = "normal",
    ["Key-9898"]     = "normal",
    ["Key-9282827"]  = "normal",
    ["Key-82826288"] = "normal",
    ["Key-676767"]   = "esp",
}

local State = {
    isAiming         = false,
    espUnlocked      = false,
    passwordUnlocked = false,
    fpsEnabled       = false,
    -- ESP getters (diisi saat menu dibuka)
    espActive        = false,
    nameActive       = true,
    healthActive     = true,
    distActive       = true,
}

-- Warna normal (ungu)
local CN = {
    bg      = Color3.fromRGB(12, 8, 30),
    panel   = Color3.fromRGB(20, 12, 45),
    accent  = Color3.fromRGB(140, 60, 255),
    accent2 = Color3.fromRGB(180, 80, 255),
    neon    = Color3.fromRGB(200, 100, 255),
    stroke  = Color3.fromRGB(140, 60, 255),
}

-- Warna VIP (emas)
local CV = {
    bg      = Color3.fromRGB(20, 15, 5),
    panel   = Color3.fromRGB(35, 25, 5),
    accent  = Color3.fromRGB(210, 160, 20),
    accent2 = Color3.fromRGB(255, 200, 50),
    neon    = Color3.fromRGB(255, 220, 80),
    stroke  = Color3.fromRGB(210, 160, 20),
}

local C = {
    text    = Color3.fromRGB(230, 220, 255),
    subtext = Color3.fromRGB(150, 130, 200),
    green   = Color3.fromRGB(50, 220, 100),
    red     = Color3.fromRGB(220, 60, 60),
    yellow  = Color3.fromRGB(255, 210, 50),
    dark    = Color3.fromRGB(8, 5, 20),
}

local function getTheme()
    return State.espUnlocked and CV or CN
end

local function tw(obj, t, props, style)
    return TweenService:Create(obj, TweenInfo.new(t, style or Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props)
end
local function addCorner(p, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 10)
    c.Parent = p
    return c
end
local function addStroke(p, col, th)
    local s = Instance.new("UIStroke")
    s.Color = col or CN.accent
    s.Thickness = th or 2
    s.Parent = p
    return s
end
local function makeLabel(parent, text, size, pos, font, color, z)
    local l = Instance.new("TextLabel")
    l.Size = size l.Position = pos l.BackgroundTransparency = 1
    l.Text = text l.TextColor3 = color or C.text l.TextScaled = true
    l.Font = font or Enum.Font.GothamBold l.ZIndex = z or 10 l.Parent = parent
    return l
end

-- =====================
-- GUI ROOT
-- =====================
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RainBotGUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.DisplayOrder = 999
screenGui.Parent = LocalPlayer.PlayerGui

-- =====================
-- LOADING SCREEN
-- =====================
local loadBg = Instance.new("Frame")
loadBg.Size = UDim2.new(1,0,1,0)
loadBg.BackgroundColor3 = C.dark
loadBg.BorderSizePixel = 0
loadBg.ZIndex = 100
loadBg.Parent = screenGui

local loadFrame = Instance.new("Frame")
loadFrame.Size = UDim2.new(0,300,0,215)
loadFrame.AnchorPoint = Vector2.new(0.5,0.5)
loadFrame.Position = UDim2.new(0.5,0,0.5,0)
loadFrame.BackgroundColor3 = Color3.fromRGB(20,12,45)
loadFrame.BorderSizePixel = 0
loadFrame.ZIndex = 101
loadFrame.Parent = loadBg
addCorner(loadFrame,18)
addStroke(loadFrame, CN.accent, 2)

local loadTitle = makeLabel(loadFrame,"🌧 RainBot v4.1",UDim2.new(1,0,0,44),UDim2.new(0,0,0,8),Enum.Font.GothamBold,CN.neon,102)
makeLabel(loadFrame,"by Rain",UDim2.new(1,0,0,20),UDim2.new(0,0,0,50),Enum.Font.Gotham,C.subtext,102)

local clipMsg = makeLabel(loadFrame,
    "📋 Link telah disalin!\nBuka Chrome → paste link → kamu akan\ndiarahkan ke WA untuk minta key\nke developer.",
    UDim2.new(0.9,0,0,68),UDim2.new(0.05,0,0,72),
    Enum.Font.Gotham,C.yellow,102)
clipMsg.TextScaled = false clipMsg.TextSize = 12 clipMsg.TextWrapped = true

local barBg = Instance.new("Frame")
barBg.Size = UDim2.new(0.85,0,0,8) barBg.Position = UDim2.new(0.075,0,0,155)
barBg.BackgroundColor3 = C.dark barBg.BorderSizePixel = 0 barBg.ZIndex = 102 barBg.Parent = loadFrame
addCorner(barBg,4)

local barFill = Instance.new("Frame")
barFill.Size = UDim2.new(0,0,1,0) barFill.BackgroundColor3 = CN.accent
barFill.BorderSizePixel = 0 barFill.ZIndex = 103 barFill.Parent = barBg
addCorner(barFill,4)

local loadStatus = makeLabel(loadFrame,"Starting...",UDim2.new(1,0,0,20),UDim2.new(0,0,0,170),Enum.Font.Gotham,C.subtext,102)
loadStatus.TextScaled = false loadStatus.TextSize = 12

task.spawn(function()
    local cols = {CN.neon, CN.accent2, CN.accent, CN.accent2}
    local i = 1
    while loadBg.Visible do
        i = (i%#cols)+1
        tw(loadTitle,0.8,{TextColor3=cols[i]}):Play()
        task.wait(0.8)
    end
end)

-- =====================
-- KEY POPUP
-- =====================
local function showKeyPopup()
    local overlay = Instance.new("Frame")
    overlay.Size = UDim2.new(1,0,1,0)
    overlay.BackgroundColor3 = Color3.fromRGB(0,0,0)
    overlay.BackgroundTransparency = 0.45
    overlay.ZIndex = 55
    overlay.Parent = screenGui

    local popup = Instance.new("Frame")
    popup.Size = UDim2.new(0,300,0,0)
    popup.AnchorPoint = Vector2.new(0.5,0.5)
    popup.Position = UDim2.new(0.5,0,0.5,0)
    popup.BackgroundColor3 = Color3.fromRGB(20,12,45)
    popup.BorderSizePixel = 0 popup.ZIndex = 56 popup.Parent = screenGui
    addCorner(popup,18) addStroke(popup,CN.accent,2)

    tw(popup,0.45,{Size=UDim2.new(0,300,0,255)},Enum.EasingStyle.Back):Play()
    task.wait(0.45)

    makeLabel(popup,"🔑 Masukkan Key",UDim2.new(1,0,0,42),UDim2.new(0,0,0,8),Enum.Font.GothamBold,CN.neon,57)

    local info = makeLabel(popup,
        "Belum punya key? Link WA sudah tersalin!\nBuka Chrome → paste → hubungi developer.",
        UDim2.new(0.9,0,0,40),UDim2.new(0.05,0,0,52),Enum.Font.Gotham,C.yellow,57)
    info.TextScaled = false info.TextSize = 12 info.TextWrapped = true

    local keyBox = Instance.new("TextBox")
    keyBox.Size = UDim2.new(0.88,0,0,42) keyBox.Position = UDim2.new(0.06,0,0,100)
    keyBox.BackgroundColor3 = C.dark keyBox.TextColor3 = C.text
    keyBox.PlaceholderText = "Contoh: Key-71818" keyBox.PlaceholderColor3 = C.subtext
    keyBox.Text = "" keyBox.TextScaled = true keyBox.Font = Enum.Font.Gotham
    keyBox.BorderSizePixel = 0 keyBox.ZIndex = 57 keyBox.Parent = popup
    addCorner(keyBox,10) addStroke(keyBox,CN.accent,1)

    local keyStatus = makeLabel(popup,"",UDim2.new(1,0,0,22),UDim2.new(0,0,0,150),Enum.Font.Gotham,C.red,57)
    keyStatus.TextScaled = false keyStatus.TextSize = 13

    local confirmBtn = Instance.new("TextButton")
    confirmBtn.Size = UDim2.new(0.88,0,0,42) confirmBtn.Position = UDim2.new(0.06,0,0,198)
    confirmBtn.BackgroundColor3 = CN.accent confirmBtn.TextColor3 = Color3.fromRGB(255,255,255)
    confirmBtn.Text = "Verifikasi Key ✓" confirmBtn.TextScaled = true
    confirmBtn.Font = Enum.Font.GothamBold confirmBtn.BorderSizePixel = 0
    confirmBtn.ZIndex = 57 confirmBtn.Parent = popup
    addCorner(confirmBtn,10)

    confirmBtn.MouseButton1Click:Connect(function()
        local keyType = ValidKeys[keyBox.Text]
        if keyType then
            State.espUnlocked = (keyType == "esp")
            if State.espUnlocked then
                keyStatus.TextColor3 = C.yellow
                keyStatus.Text = "⭐ VIP Key! ESP + Aimbot terbuka."
            else
                keyStatus.TextColor3 = C.green
                keyStatus.Text = "✅ Key valid! Aimbot terbuka."
            end
            task.wait(0.9)
            tw(popup,0.2,{Size=UDim2.new(0,300,0,0)}):Play()
            task.wait(0.25)
            popup:Destroy() overlay:Destroy()
            task.wait(0.1)
            openMainMenu()
        else
            keyStatus.Text = "❌ Key tidak valid, coba lagi!"
            keyStatus.TextColor3 = C.red keyBox.Text = ""
            for i=1,4 do
                task.wait(0.05) tw(popup,0.05,{Position=UDim2.new(0.5,8,0.5,0)}):Play()
                task.wait(0.05) tw(popup,0.05,{Position=UDim2.new(0.5,-8,0.5,0)}):Play()
            end
            tw(popup,0.05,{Position=UDim2.new(0.5,0,0.5,0)}):Play()
        end
    end)
end

-- =====================
-- MAIN MENU
-- =====================
function openMainMenu()
    local T = getTheme() -- tema berdasarkan VIP atau normal

    local FULL_H = 430
    local TITLE_H = 45

    local mainWin = Instance.new("Frame")
    mainWin.Size = UDim2.new(0,320,0,0)
    mainWin.AnchorPoint = Vector2.new(0.5,0.5)
    mainWin.Position = UDim2.new(0.5,0,0.5,0)
    mainWin.BackgroundColor3 = T.bg
    mainWin.BorderSizePixel = 0 mainWin.ZIndex = 10 mainWin.Parent = screenGui
    addCorner(mainWin,16)
    local winStroke = addStroke(mainWin,T.stroke,2)

    -- Semua konten dalam frame yang bisa di-hide saat minimize
    local bodyFrame = Instance.new("Frame")
    bodyFrame.Size = UDim2.new(1,0,1,-TITLE_H)
    bodyFrame.Position = UDim2.new(0,0,0,TITLE_H)
    bodyFrame.BackgroundTransparency = 1
    bodyFrame.ClipsDescendants = true
    bodyFrame.ZIndex = 10
    bodyFrame.Parent = mainWin

    tw(mainWin,0.45,{Size=UDim2.new(0,320,0,FULL_H)},Enum.EasingStyle.Back):Play()
    task.wait(0.45)

    -- TITLEBAR
    local titleBar = Instance.new("Frame")
    titleBar.Size = UDim2.new(1,0,0,TITLE_H)
    titleBar.Position = UDim2.new(0,0,0,0)
    titleBar.BackgroundColor3 = T.panel
    titleBar.BorderSizePixel = 0 titleBar.ZIndex = 11 titleBar.Parent = mainWin
    addCorner(titleBar,16)

    -- Fix bottom radius titlebar
    local tbFix = Instance.new("Frame")
    tbFix.Size = UDim2.new(1,0,0.5,0) tbFix.Position = UDim2.new(0,0,0.5,0)
    tbFix.BackgroundColor3 = T.panel tbFix.BorderSizePixel = 0 tbFix.ZIndex = 11 tbFix.Parent = titleBar

    -- Corner deco
    local function deco(side)
        local d = Instance.new("Frame") d.Size = UDim2.new(0,28,0,4)
        d.Position = side=="L" and UDim2.new(0,8,0,8) or UDim2.new(1,-36,0,8)
        d.BackgroundColor3 = T.accent d.BorderSizePixel=0 d.ZIndex=12 d.Parent=titleBar addCorner(d,2)
        local d2 = Instance.new("Frame") d2.Size = UDim2.new(0,18,0,4)
        d2.Position = side=="L" and UDim2.new(0,8,0,15) or UDim2.new(1,-26,0,15)
        d2.BackgroundColor3 = T.accent2 d2.BorderSizePixel=0 d2.ZIndex=12 d2.Parent=titleBar addCorner(d2,2)
    end
    deco("L") deco("R")

    makeLabel(titleBar,"🌧  RainBot v4.1",UDim2.new(0.55,0,1,0),UDim2.new(0.22,0,0,0),Enum.Font.GothamBold,T.neon,12)

    local badge = makeLabel(titleBar,
        State.espUnlocked and "⭐ VIP" or "🔑 Normal",
        UDim2.new(0,55,0,18),UDim2.new(0,44,0.5,-9),
        Enum.Font.Gotham, State.espUnlocked and C.yellow or C.green, 12)
    badge.TextScaled = false badge.TextSize = 11

    local minBtn = Instance.new("TextButton")
    minBtn.Size=UDim2.new(0,26,0,22) minBtn.Position=UDim2.new(1,-60,0.5,-11)
    minBtn.BackgroundColor3=T.accent minBtn.Text="–" minBtn.TextColor3=Color3.fromRGB(255,255,255)
    minBtn.TextScaled=true minBtn.Font=Enum.Font.GothamBold minBtn.BorderSizePixel=0 minBtn.ZIndex=15 minBtn.Parent=titleBar
    addCorner(minBtn,6)

    local closeBtn = Instance.new("TextButton")
    closeBtn.Size=UDim2.new(0,26,0,22) closeBtn.Position=UDim2.new(1,-28,0.5,-11)
    closeBtn.BackgroundColor3=C.red closeBtn.Text="✕" closeBtn.TextColor3=Color3.fromRGB(255,255,255)
    closeBtn.TextScaled=true closeBtn.Font=Enum.Font.GothamBold closeBtn.BorderSizePixel=0 closeBtn.ZIndex=15 closeBtn.Parent=titleBar
    addCorner(closeBtn,6)

    -- isi body (semua di dalam bodyFrame)

    -- USER BAR
    local userBar = Instance.new("Frame")
    userBar.Size=UDim2.new(1,-20,0,30) userBar.Position=UDim2.new(0,10,0,6)
    userBar.BackgroundColor3=T.panel userBar.BorderSizePixel=0 userBar.ZIndex=11 userBar.Parent=bodyFrame
    addCorner(userBar,8) addStroke(userBar,T.stroke,1)
    local ul = makeLabel(userBar,"👤 "..LocalPlayer.Name.."   |   🛠 by Rain",UDim2.new(1,0,1,0),UDim2.new(0,0,0,0),Enum.Font.Gotham,C.subtext,12)
    ul.TextScaled=false ul.TextSize=12

    -- FPS BAR
    local fpsBar = Instance.new("Frame")
    fpsBar.Size=UDim2.new(1,-20,0,28) fpsBar.Position=UDim2.new(0,10,0,41)
    fpsBar.BackgroundColor3=T.panel fpsBar.BorderSizePixel=0 fpsBar.ZIndex=11 fpsBar.Parent=bodyFrame
    addCorner(fpsBar,8)

    local fpsLabel = makeLabel(fpsBar,"📊 FPS: (off)",UDim2.new(0.6,0,1,0),UDim2.new(0,8,0,0),Enum.Font.Gotham,C.subtext,12)
    fpsLabel.TextXAlignment=Enum.TextXAlignment.Left fpsLabel.TextScaled=false fpsLabel.TextSize=12

    local fpsBg = Instance.new("Frame")
    fpsBg.Size=UDim2.new(0,44,0,20) fpsBg.Position=UDim2.new(1,-50,0.5,-10)
    fpsBg.BackgroundColor3=Color3.fromRGB(70,70,70) fpsBg.BorderSizePixel=0 fpsBg.ZIndex=12 fpsBg.Parent=fpsBar
    addCorner(fpsBg,10)
    local fpsKnob = Instance.new("Frame")
    fpsKnob.Size=UDim2.new(0,16,0,16) fpsKnob.Position=UDim2.new(0,2,0.5,-8)
    fpsKnob.BackgroundColor3=Color3.fromRGB(255,255,255) fpsKnob.BorderSizePixel=0 fpsKnob.ZIndex=13 fpsKnob.Parent=fpsBg
    addCorner(fpsKnob,8)
    local fpsSwitchBtn = Instance.new("TextButton")
    fpsSwitchBtn.Size=UDim2.new(1,0,1,0) fpsSwitchBtn.BackgroundTransparency=1 fpsSwitchBtn.Text=""
    fpsSwitchBtn.ZIndex=14 fpsSwitchBtn.Parent=fpsBg

    local fpsOn = false
    fpsSwitchBtn.MouseButton1Click:Connect(function()
        fpsOn = not fpsOn State.fpsEnabled = fpsOn
        tw(fpsBg,0.2,{BackgroundColor3=fpsOn and C.green or Color3.fromRGB(70,70,70)}):Play()
        tw(fpsKnob,0.2,{Position=fpsOn and UDim2.new(1,-18,0.5,-8) or UDim2.new(0,2,0.5,-8)}):Play()
        if not fpsOn then fpsLabel.Text="📊 FPS: (off)" fpsLabel.TextColor3=C.subtext end
    end)

    task.spawn(function()
        local last=tick() local frames=0 local conn
        conn = RunService.RenderStepped:Connect(function()
            if not mainWin.Parent then conn:Disconnect() return end
            frames+=1
            local now=tick()
            if now-last>=0.5 then
                if State.fpsEnabled then
                    local fps=math.floor(frames/(now-last))
                    fpsLabel.Text="📊 FPS: "..fps
                    fpsLabel.TextColor3=fps>=50 and C.green or fps>=30 and C.yellow or C.red
                end
                frames=0 last=now
            end
        end)
    end)

    -- TABS
    local tabBar = Instance.new("Frame")
    tabBar.Size=UDim2.new(1,-20,0,32) tabBar.Position=UDim2.new(0,10,0,74)
    tabBar.BackgroundColor3=T.panel tabBar.BorderSizePixel=0 tabBar.ZIndex=11 tabBar.Parent=bodyFrame
    addCorner(tabBar,10)

    local function makeTab(label,xpos,active)
        local btn = Instance.new("TextButton")
        btn.Size=UDim2.new(0.48,0,1,0) btn.Position=UDim2.new(xpos,0,0,0)
        btn.BackgroundColor3=active and T.accent or T.panel
        btn.Text=label btn.TextColor3=C.text btn.TextScaled=true
        btn.Font=Enum.Font.GothamBold btn.BorderSizePixel=0 btn.ZIndex=12 btn.Parent=tabBar
        addCorner(btn,8) return btn
    end
    local tabHome   = makeTab("🏠 Home",  0.01, true)
    local tabVisual = makeTab("👁 Visual", 0.51, false)

    -- CONTENT
    local content = Instance.new("Frame")
    content.Size=UDim2.new(1,-20,0,250) content.Position=UDim2.new(0,10,0,112)
    content.BackgroundTransparency=1 content.ZIndex=11 content.Parent=bodyFrame

    -- SWITCH MAKER
    local function makeSwitch(parent,yPos,labelText,defaultOn)
        local row = Instance.new("Frame")
        row.Size=UDim2.new(1,0,0,42) row.Position=UDim2.new(0,0,0,yPos)
        row.BackgroundColor3=T.panel row.BorderSizePixel=0 row.ZIndex=12 row.Parent=parent
        addCorner(row,10)
        local lbl = makeLabel(row,labelText,UDim2.new(0.65,0,1,0),UDim2.new(0,12,0,0),Enum.Font.Gotham,C.text,13)
        lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.TextScaled=false lbl.TextSize=14
        local bg = Instance.new("Frame")
        bg.Size=UDim2.new(0,52,0,26) bg.Position=UDim2.new(1,-60,0.5,-13)
        bg.BackgroundColor3=defaultOn and C.green or Color3.fromRGB(70,70,70)
        bg.BorderSizePixel=0 bg.ZIndex=13 bg.Parent=row addCorner(bg,13)
        local knob = Instance.new("Frame")
        knob.Size=UDim2.new(0,20,0,20)
        knob.Position=defaultOn and UDim2.new(1,-22,0.5,-10) or UDim2.new(0,2,0.5,-10)
        knob.BackgroundColor3=Color3.fromRGB(255,255,255) knob.BorderSizePixel=0 knob.ZIndex=14 knob.Parent=bg
        addCorner(knob,10)
        local btn = Instance.new("TextButton")
        btn.Size=UDim2.new(1,0,1,0) btn.BackgroundTransparency=1 btn.Text="" btn.ZIndex=15 btn.Parent=bg
        local isOn = defaultOn or false
        btn.MouseButton1Click:Connect(function()
            isOn=not isOn
            tw(bg,0.2,{BackgroundColor3=isOn and C.green or Color3.fromRGB(70,70,70)}):Play()
            tw(knob,0.2,{Position=isOn and UDim2.new(1,-22,0.5,-10) or UDim2.new(0,2,0.5,-10)}):Play()
        end)
        return btn,
            function() return isOn end,
            function(v)
                isOn=v
                tw(bg,0.2,{BackgroundColor3=isOn and C.green or Color3.fromRGB(70,70,70)}):Play()
                tw(knob,0.2,{Position=isOn and UDim2.new(1,-22,0.5,-10) or UDim2.new(0,2,0.5,-10)}):Play()
            end
    end

    -- HOME TAB
    local homeContent = Instance.new("Frame")
    homeContent.Size=UDim2.new(1,0,1,0) homeContent.BackgroundTransparency=1 homeContent.ZIndex=12 homeContent.Parent=content

    local hl = makeLabel(homeContent,"⚙️  Aimbot Settings",UDim2.new(1,0,0,18),UDim2.new(0,0,0,0),Enum.Font.GothamBold,T.accent2,12)
    hl.TextXAlignment=Enum.TextXAlignment.Left hl.TextScaled=false hl.TextSize=13

    local aimBtn, getAim, setAim = makeSwitch(homeContent, 22,  "🎯  Aimbot",       false)
    local wallBtn, getWall       = makeSwitch(homeContent, 68,  "🧱  Wall Check",    true)
    local headBtn, getHead       = makeSwitch(homeContent, 114, "💀  Aim ke Kepala", true)

    -- VISUAL TAB
    local visualContent = Instance.new("Frame")
    visualContent.Size=UDim2.new(1,0,1,0) visualContent.BackgroundTransparency=1
    visualContent.ZIndex=12 visualContent.Visible=false visualContent.Parent=content

    local vl = makeLabel(visualContent,"👁️  ESP Settings",UDim2.new(1,0,0,18),UDim2.new(0,0,0,0),Enum.Font.GothamBold,T.accent2,12)
    vl.TextXAlignment=Enum.TextXAlignment.Left vl.TextScaled=false vl.TextSize=13

    local espBtn, getEsp, setEsp
    local nameBtn, getName
    local healthBtn, getHealth
    local distBtn, getDist

    if State.espUnlocked then
        espBtn,    getEsp,    setEsp = makeSwitch(visualContent, 22,  "👁  ESP",         false)
        nameBtn,   getName          = makeSwitch(visualContent, 68,  "🏷  Nama Musuh",  true)
        healthBtn, getHealth        = makeSwitch(visualContent, 114, "❤️  Health Bar",  true)
        distBtn,   getDist          = makeSwitch(visualContent, 160, "📏  Jarak",        true)
    else
        local lockF = Instance.new("Frame")
        lockF.Size=UDim2.new(1,0,0,195) lockF.Position=UDim2.new(0,0,0,22)
        lockF.BackgroundColor3=T.panel lockF.BorderSizePixel=0 lockF.ZIndex=12 lockF.Parent=visualContent
        addCorner(lockF,14) addStroke(lockF,C.red,1.5)
        makeLabel(lockF,"🔒",UDim2.new(1,0,0,55),UDim2.new(0,0,0,18),Enum.Font.GothamBold,C.red,13)
        local lt=makeLabel(lockF,"ESP Terkunci!",UDim2.new(1,0,0,28),UDim2.new(0,0,0,78),Enum.Font.GothamBold,C.red,13)
        lt.TextScaled=false lt.TextSize=17
        local ls=makeLabel(lockF,"Gunakan Key-676767\nuntuk unlock fitur ESP.",UDim2.new(0.9,0,0,44),UDim2.new(0.05,0,0,112),Enum.Font.Gotham,C.subtext,13)
        ls.TextScaled=false ls.TextSize=13 ls.TextWrapped=true
    end

    -- Sambungkan getter ESP ke State
    State.getEsp    = getEsp    or function() return false end
    State.getName   = getName   or function() return true  end
    State.getHealth = getHealth or function() return true  end
    State.getDist   = getDist   or function() return true  end

    -- TAB SWITCH
    local function switchTab(tab)
        if tab=="Home" then
            homeContent.Visible=true visualContent.Visible=false
            tw(tabHome,0.2,{BackgroundColor3=T.accent}):Play()
            tw(tabVisual,0.2,{BackgroundColor3=T.panel}):Play()
        else
            homeContent.Visible=false visualContent.Visible=true
            tw(tabHome,0.2,{BackgroundColor3=T.panel}):Play()
            tw(tabVisual,0.2,{BackgroundColor3=T.accent}):Play()
        end
    end
    tabHome.MouseButton1Click:Connect(function() switchTab("Home") end)
    tabVisual.MouseButton1Click:Connect(function() switchTab("Visual") end)

    -- STATUS BAR
    local statusBar = Instance.new("Frame")
    statusBar.Size=UDim2.new(1,-20,0,28) statusBar.Position=UDim2.new(0,10,0,368)
    statusBar.BackgroundColor3=T.panel statusBar.BorderSizePixel=0 statusBar.ZIndex=11 statusBar.Parent=bodyFrame
    addCorner(statusBar,8) addStroke(statusBar,T.stroke,1)

    local statusLabel = makeLabel(statusBar,"🔴 Aimbot: OFF",UDim2.new(0.6,0,1,0),UDim2.new(0,8,0,0),Enum.Font.Gotham,C.red,12)
    statusLabel.TextXAlignment=Enum.TextXAlignment.Left statusLabel.TextScaled=false statusLabel.TextSize=12
    local rl = makeLabel(statusBar,"Rain v4.1",UDim2.new(0.35,0,1,0),UDim2.new(0.63,0,0,0),Enum.Font.Gotham,C.subtext,12)
    rl.TextScaled=false rl.TextSize=12

    -- PASSWORD POPUP
    local function showPwPopup()
        local ov=Instance.new("Frame")
        ov.Size=UDim2.new(1,0,1,0) ov.BackgroundColor3=Color3.fromRGB(0,0,0)
        ov.BackgroundTransparency=0.5 ov.ZIndex=70 ov.Parent=screenGui

        local pp=Instance.new("Frame")
        pp.Size=UDim2.new(0,280,0,0) pp.AnchorPoint=Vector2.new(0.5,0.5)
        pp.Position=UDim2.new(0.5,0,0.5,0) pp.BackgroundColor3=T.panel
        pp.BorderSizePixel=0 pp.ZIndex=71 pp.Parent=screenGui
        addCorner(pp,18) addStroke(pp,T.stroke,2)
        tw(pp,0.35,{Size=UDim2.new(0,280,0,195)},Enum.EasingStyle.Back):Play()
        task.wait(0.35)

        makeLabel(pp,"🔐 Password Required",UDim2.new(1,0,0,40),UDim2.new(0,0,0,8),Enum.Font.GothamBold,T.neon,72)

        local pb=Instance.new("TextBox")
        pb.Size=UDim2.new(0.88,0,0,40) pb.Position=UDim2.new(0.06,0,0,58)
        pb.BackgroundColor3=C.dark pb.TextColor3=C.text pb.PlaceholderText="Password..."
        pb.PlaceholderColor3=C.subtext pb.Text="" pb.TextScaled=true
        pb.Font=Enum.Font.Gotham pb.BorderSizePixel=0 pb.ZIndex=72 pb.Parent=pp
        addCorner(pb,10) addStroke(pb,T.stroke,1)

        local ps=makeLabel(pp,"",UDim2.new(1,0,0,22),UDim2.new(0,0,0,106),Enum.Font.Gotham,C.red,72)
        ps.TextScaled=false ps.TextSize=13

        local pc=Instance.new("TextButton")
        pc.Size=UDim2.new(0.88,0,0,38) pc.Position=UDim2.new(0.06,0,0,148)
        pc.BackgroundColor3=T.accent pc.TextColor3=Color3.fromRGB(255,255,255)
        pc.Text="Konfirmasi ✓" pc.TextScaled=true pc.Font=Enum.Font.GothamBold
        pc.BorderSizePixel=0 pc.ZIndex=72 pc.Parent=pp addCorner(pc,10)

        local function closePw()
            tw(pp,0.2,{Size=UDim2.new(0,280,0,0)}):Play()
            task.wait(0.25) pp:Destroy() ov:Destroy()
        end

        pc.MouseButton1Click:Connect(function()
            if pb.Text==Settings.Password then
                State.passwordUnlocked=true
                setAim(true) State.isAiming=true
                statusLabel.Text="🟢 Aimbot: ON" statusLabel.TextColor3=C.green
                closePw()
                local wl=Instance.new("TextLabel")
                wl.Size=UDim2.new(0,260,0,50) wl.AnchorPoint=Vector2.new(0.5,0.5)
                wl.Position=UDim2.new(0.5,0,0.5,0) wl.BackgroundTransparency=1
                wl.Text="✅ Welcome, Rain!" wl.TextColor3=C.green wl.TextScaled=true
                wl.Font=Enum.Font.GothamBold wl.ZIndex=80 wl.Parent=screenGui
                tw(wl,0.3,{Size=UDim2.new(0,320,0,60)},Enum.EasingStyle.Back):Play()
                task.wait(1.8) tw(wl,0.4,{TextTransparency=1}):Play()
                task.wait(0.4) wl:Destroy()
            else
                ps.Text="❌ Password salah!" pb.Text=""
                for i=1,4 do
                    task.wait(0.05) tw(pp,0.05,{Position=UDim2.new(0.5,8,0.5,0)}):Play()
                    task.wait(0.05) tw(pp,0.05,{Position=UDim2.new(0.5,-8,0.5,0)}):Play()
                end
                tw(pp,0.05,{Position=UDim2.new(0.5,0,0.5,0)}):Play()
            end
        end)
    end

    -- AIMBOT TOGGLE
    aimBtn.MouseButton1Click:Connect(function()
        task.wait(0.05)
        local on = getAim()
        if on and not State.passwordUnlocked then setAim(false) showPwPopup() return end
        State.isAiming = on
        statusLabel.Text = on and "🟢 Aimbot: ON" or "🔴 Aimbot: OFF"
        statusLabel.TextColor3 = on and C.green or C.red
    end)
    wallBtn.MouseButton1Click:Connect(function() task.wait(0.05) Settings.WallCheck = getWall() end)
    headBtn.MouseButton1Click:Connect(function() task.wait(0.05) Settings.AimKeKepala = getHead() end)
    if espBtn then
        espBtn.MouseButton1Click:Connect(function()
            task.wait(0.05)
            State.espActive = getEsp()
        end)
    end

    -- DRAG
    local dg,ds,wp=false,nil,nil
    titleBar.InputBegan:Connect(function(i)
        if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
            dg=true ds=i.Position wp=mainWin.Position
            i.Changed:Connect(function() if i.UserInputState==Enum.UserInputState.End then dg=false end end)
        end
    end)
    titleBar.InputChanged:Connect(function(i)
        if dg and (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMove) then
            local d=i.Position-ds
            mainWin.Position=UDim2.new(wp.X.Scale,wp.X.Offset+d.X,wp.Y.Scale,wp.Y.Offset+d.Y)
        end
    end)

    -- MINIMIZE — hanya tampilkan titlebar, sembunyikan body
    local isMin = false
    minBtn.MouseButton1Click:Connect(function()
        isMin = not isMin
        if isMin then
            tw(mainWin,0.3,{Size=UDim2.new(0,320,0,TITLE_H)}):Play()
            task.wait(0.3)
            bodyFrame.Visible = false
        else
            bodyFrame.Visible = true
            tw(mainWin,0.35,{Size=UDim2.new(0,320,0,FULL_H)},Enum.EasingStyle.Back):Play()
        end
    end)

    -- CLOSE
    closeBtn.MouseButton1Click:Connect(function()
        tw(mainWin,0.25,{Size=UDim2.new(0,320,0,0)}):Play()
        task.wait(0.3) mainWin:Destroy()
    end)
end

-- =====================
-- LOADING TASK
-- =====================
task.spawn(function()
    local steps={
        {t=0.2, text="Loading modules..."},
        {t=0.4, text="Menyiapkan ESP..."},
        {t=0.6, text="Menyiapkan aimbot..."},
        {t=0.8, text="Menyalin link key..."},
        {t=1.0, text="✅ Selesai!"},
    }
    for _,s in ipairs(steps) do
        task.wait(0.55)
        loadStatus.Text = s.text
        tw(barFill,0.35,{Size=UDim2.new(s.t,0,1,0)}):Play()
    end

    pcall(function() setclipboard(Settings.GetKeyLink) end)
    task.wait(0.6)

    -- Fade out
    tw(loadBg,    0.5,{BackgroundTransparency=1}):Play()
    tw(loadFrame, 0.5,{BackgroundTransparency=1}):Play()
    tw(loadTitle, 0.5,{TextTransparency=1}):Play()
    tw(clipMsg,   0.5,{TextTransparency=1}):Play()
    tw(loadStatus,0.5,{TextTransparency=1}):Play()
    tw(barBg,     0.5,{BackgroundTransparency=1}):Play()
    tw(barFill,   0.5,{BackgroundTransparency=1}):Play()
    task.wait(0.5)
    loadBg.Visible = false

    task.wait(0.2)
    showKeyPopup()
end)

-- =====================
-- AIMBOT & ESP LOOP
-- =====================
local espObjects = {}
local function clearEsp()
    for _,objs in pairs(espObjects) do
        for _,o in pairs(objs) do pcall(function() o:Destroy() end) end
    end
    espObjects = {}
end

RunService.RenderStepped:Connect(function()
    -- AIMBOT
    if State.isAiming then
        local ch = LocalPlayer.Character
        local rp = ch and ch:FindFirstChild("HumanoidRootPart")
        if rp then
            local best, bd = nil, Settings.JangkauanMaksimal
            for _,p in ipairs(Players:GetPlayers()) do
                if p==LocalPlayer then continue end
                local ec=p.Character if not ec then continue end
                local eh=ec:FindFirstChild("Humanoid")
                local er=ec:FindFirstChild("HumanoidRootPart")
                if not eh or not er or eh.Health<=0 then continue end
                if Settings.WallCheck then
                    local params=RaycastParams.new()
                    params.FilterDescendantsInstances={ch,ec}
                    params.FilterType=Enum.RaycastFilterType.Exclude
                    if workspace:Raycast(rp.Position,er.Position-rp.Position,params) then continue end
                end
                local d=(rp.Position-er.Position).Magnitude
                if d<bd then bd=d best=ec end
            end
            if best then
                local ap=(Settings.AimKeKepala and best:FindFirstChild("Head")) or best:FindFirstChild("HumanoidRootPart")
                if ap then
                    Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position,ap.Position),Settings.KecepatanFlick)
                end
            end
        end
    end

    -- ESP — hanya jika VIP key dan switch ESP ON
    local espOn = State.espUnlocked and State.espActive
    if not espOn then clearEsp() return end

    local toRemove = {}
    for name in pairs(espObjects) do toRemove[name]=true end

    for _,p in ipairs(Players:GetPlayers()) do
        if p==LocalPlayer then continue end
        local ec=p.Character if not ec then continue end
        local eh=ec:FindFirstChild("Humanoid")
        local head=ec:FindFirstChild("Head")
        local er=ec:FindFirstChild("HumanoidRootPart")
        if not eh or not head or not er then continue end
        toRemove[p.Name]=nil
        if not espObjects[p.Name] then espObjects[p.Name]={} end
        local objs=espObjects[p.Name]

        local sp,onScreen,depth=Camera:WorldToViewportPoint(er.Position)
        local sp2=Camera:WorldToViewportPoint(head.Position+Vector3.new(0,0.5,0))
        if not onScreen or depth<0 then
            for _,o in pairs(objs) do if o.Visible~=nil then o.Visible=false end end
            continue
        end
        local scale=math.clamp(1000/depth,5,50)
        local sx,sy=sp.X,sp.Y
        local hx,hy=sp2.X,sp2.Y

        -- Nama
        if State.getName() then
            if not objs.name then
                local l=Instance.new("TextLabel") l.BackgroundTransparency=1
                l.TextColor3=Color3.fromRGB(255,80,80) l.Font=Enum.Font.GothamBold l.ZIndex=5 l.Parent=screenGui
                objs.name=l
            end
            objs.name.Visible=true objs.name.Text=p.Name
            objs.name.TextSize=math.clamp(scale*0.6,9,18)
            objs.name.Size=UDim2.new(0,120,0,20)
            objs.name.Position=UDim2.new(0,hx-60,0,hy-22)
        elseif objs.name then objs.name.Visible=false end

        -- Health
        if State.getHealth() then
            local hp=eh.Health/eh.MaxHealth
            if not objs.hbg then
                local bg=Instance.new("Frame") bg.BackgroundColor3=Color3.fromRGB(50,50,50)
                bg.BorderSizePixel=0 bg.ZIndex=5 bg.Parent=screenGui addCorner(bg,2) objs.hbg=bg
                local fill=Instance.new("Frame") fill.BorderSizePixel=0 fill.ZIndex=6 fill.Parent=bg addCorner(fill,2) objs.hfill=fill
            end
            local bw=math.clamp(scale*2,30,80)
            objs.hbg.Visible=true objs.hbg.Size=UDim2.new(0,bw,0,5)
            objs.hbg.Position=UDim2.new(0,sx-bw/2,0,sy+scale+4)
            objs.hfill.Size=UDim2.new(hp,0,1,0)
            objs.hfill.BackgroundColor3=hp>0.5 and C.green or hp>0.25 and C.yellow or C.red
        elseif objs.hbg then objs.hbg.Visible=false end

        -- Jarak
        if State.getDist() then
            local myR=LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
            if myR then
                local dist=math.floor((myR.Position-er.Position).Magnitude)
                if not objs.dist then
                    local dl=Instance.new("TextLabel") dl.BackgroundTransparency=1
                    dl.TextColor3=Color3.fromRGB(200,200,255) dl.Font=Enum.Font.Gotham dl.ZIndex=5 dl.Parent=screenGui objs.dist=dl
                end
                objs.dist.Visible=true objs.dist.Text=dist.."m"
                objs.dist.TextSize=math.clamp(scale*0.5,8,14)
                objs.dist.Size=UDim2.new(0,60,0,16)
                objs.dist.Position=UDim2.new(0,sx-30,0,sy+scale+12)
            end
        elseif objs.dist then objs.dist.Visible=false end
    end

    for name in pairs(toRemove) do
        if espObjects[name] then
            for _,o in pairs(espObjects[name]) do pcall(function() o:Destroy() end) end
            espObjects[name]=nil
        end
    end
end)

print("✅ RainBot v4.1 by Rain | Loaded!")
