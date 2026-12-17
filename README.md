-- Admin por chat. Prefixo ":" (ex: :cmds, :fly, :noclip)
-- Também tem uma barra de comandos na tela (tecla ; foca nela no PC).
-- :cmds abre a lista com busca.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local VirtualUser = game:GetService("VirtualUser")
local Workspace = game:GetService("Workspace")
local TextChatService = game:GetService("TextChatService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

if _G.AdminCleanup then pcall(_G.AdminCleanup) end

local lp = Players.LocalPlayer
local prefix = ":"
local state = { flySpeed = 60, noclip = false, god = false, noragdoll = false }
local conns = {}

local function setConn(name, c)
	if conns[name] then conns[name]:Disconnect() end
	conns[name] = c
end

local function dropConn(name)
	if conns[name] then
		conns[name]:Disconnect()
		conns[name] = nil
	end
end

local function getChar()
	local c = lp.Character
	local hum = c and c:FindFirstChildOfClass("Humanoid")
	local root = c and c:FindFirstChild("HumanoidRootPart")
	return c, hum, root
end

local function num(v, d)
	return tonumber(v) or d
end

local function findPlayer(q)
	if not q or q == "" then return nil end
	q = q:lower()
	if q == "me" then return lp end
	if q == "random" then
		local l = Players:GetPlayers()
		return l[math.random(#l)]
	end
	local found
	for _, p in ipairs(Players:GetPlayers()) do
		local n, d = p.Name:lower(), p.DisplayName:lower()
		if n == q or d == q then return p end
		if not found and (n:find(q, 1, true) or d:find(q, 1, true)) then found = p end
	end
	return found
end

-- GUI base
local function guiParent()
	local ok, h = pcall(function() return gethui and gethui() end)
	if ok and h then return h end
	return lp:WaitForChild("PlayerGui")
end

local gui = Instance.new("ScreenGui")
gui.Name = "AdminGui"
gui.ResetOnSpawn = false
gui.Parent = guiParent()

-- TEMAS / CONFIG DA UI
local themes = {
	dark = {
		bg = Color3.fromRGB(24, 24, 28), item = Color3.fromRGB(34, 34, 40),
		text = Color3.fromRGB(230, 230, 230), sub = Color3.fromRGB(140, 140, 140),
		accent = Color3.fromRGB(90, 140, 255),
	},
	light = {
		bg = Color3.fromRGB(245, 245, 248), item = Color3.fromRGB(228, 228, 234),
		text = Color3.fromRGB(30, 30, 36), sub = Color3.fromRGB(110, 110, 120),
		accent = Color3.fromRGB(60, 110, 230),
	},
	midnight = {
		bg = Color3.fromRGB(10, 12, 24), item = Color3.fromRGB(20, 24, 44),
		text = Color3.fromRGB(220, 228, 255), sub = Color3.fromRGB(110, 120, 160),
		accent = Color3.fromRGB(130, 100, 255),
	},
	ocean = {
		bg = Color3.fromRGB(14, 30, 40), item = Color3.fromRGB(22, 48, 62),
		text = Color3.fromRGB(220, 240, 245), sub = Color3.fromRGB(120, 160, 175),
		accent = Color3.fromRGB(40, 200, 220),
	},
	forest = {
		bg = Color3.fromRGB(18, 30, 22), item = Color3.fromRGB(28, 48, 34),
		text = Color3.fromRGB(225, 240, 228), sub = Color3.fromRGB(125, 160, 132),
		accent = Color3.fromRGB(90, 200, 120),
	},
	rose = {
		bg = Color3.fromRGB(36, 22, 28), item = Color3.fromRGB(52, 32, 40),
		text = Color3.fromRGB(250, 228, 236), sub = Color3.fromRGB(170, 130, 145),
		accent = Color3.fromRGB(255, 110, 150),
	},
	mono = {
		bg = Color3.fromRGB(0, 0, 0), item = Color3.fromRGB(20, 20, 20),
		text = Color3.fromRGB(255, 255, 255), sub = Color3.fromRGB(130, 130, 130),
		accent = Color3.fromRGB(255, 255, 255),
	},
}
local themeOrder = { "dark", "light", "midnight", "ocean", "forest", "rose", "mono" }

local CONFIG_FILE = "admin_config.json"
local config = { theme = "dark", scale = 1, transparency = 0 }

local function loadConfig()
	if not (isfile and readfile) then return end
	pcall(function()
		if not isfile(CONFIG_FILE) then return end
		local d = HttpService:JSONDecode(readfile(CONFIG_FILE))
		if themes[d.theme] then config.theme = d.theme end
		config.scale = math.clamp(tonumber(d.scale) or 1, 0.6, 1.6)
		config.transparency = math.clamp(tonumber(d.transparency) or 0, 0, 0.8)
	end)
end

local function saveConfig()
	if not writefile then return end
	pcall(function()
		writefile(CONFIG_FILE, HttpService:JSONEncode(config))
	end)
end

loadConfig()

local themed, scalers = {}, {}
local refreshSettings, showSettings

-- aplica a cor do tema e guarda o objeto para trocar depois
local function paint(inst, prop, key)
	inst[prop] = themes[config.theme][key]
	if prop == "BackgroundColor3" then
		inst.BackgroundTransparency = config.transparency
	end
	table.insert(themed, { inst, prop, key })
end

local function applyTheme()
	local t = themes[config.theme]
	for i = #themed, 1, -1 do
		local e = themed[i]
		local inst = e[1]
		if inst:IsDescendantOf(gui) then
			inst[e[2]] = t[e[3]]
			if e[2] == "BackgroundColor3" then
				inst.BackgroundTransparency = config.transparency
			end
		else
			table.remove(themed, i)
		end
	end
end

local function addScale(inst)
	local s = Instance.new("UIScale")
	s.Scale = config.scale
	s.Parent = inst
	table.insert(scalers, s)
end

local function setTheme(name)
	if not themes[name] then return false end
	config.theme = name
	applyTheme()
	saveConfig()
	if refreshSettings then refreshSettings() end
	return true
end

local function setScale(n)
	config.scale = math.clamp(math.floor(n * 10 + 0.5) / 10, 0.6, 1.6)
	for _, s in ipairs(scalers) do s.Scale = config.scale end
	saveConfig()
	if refreshSettings then refreshSettings() end
end

local function setTransparency(n)
	config.transparency = math.clamp(math.floor(n * 10 + 0.5) / 10, 0, 0.8)
	applyTheme()
	saveConfig()
	if refreshSettings then refreshSettings() end
end

local toast = Instance.new("TextLabel")
toast.Size = UDim2.fromOffset(320, 30)
toast.AnchorPoint = Vector2.new(0.5, 0)
toast.Position = UDim2.new(0.5, 0, 0, 12)
paint(toast, "BackgroundColor3", "bg")
paint(toast, "TextColor3", "text")
toast.Font = Enum.Font.Gotham
toast.TextSize = 13
toast.TextTruncate = Enum.TextTruncate.AtEnd
toast.Visible = false
toast.Parent = gui
Instance.new("UICorner", toast).CornerRadius = UDim.new(0, 8)
addScale(toast)

local toastId = 0
local function notify(text)
	toastId = toastId + 1
	local id = toastId
	toast.Text = text
	toast.Visible = true
	task.delay(2.5, function()
		if id == toastId then toast.Visible = false end
	end)
end

local clip = setclipboard or toclipboard
local function copy(text)
	if clip then
		clip(text)
		notify("copiado")
	else
		notify(text)
	end
end

local commands, order = {}, {}
local showCmds, refreshRows, bar

local function add(name, desc, fn, aliases)
	local cmd = { name = name, desc = desc, fn = fn }
	commands[name] = cmd
	table.insert(order, name)
	for _, al in ipairs(aliases or {}) do commands[al] = cmd end
end

-- FLY
local flyObjs = {}

local function stopFly()
	dropConn("fly")
	for _, o in ipairs(flyObjs) do o:Destroy() end
	flyObjs = {}
	local _, hum = getChar()
	if hum then hum.PlatformStand = false end
end

local function startFly()
	stopFly()
	local _, hum, root = getChar()
	if not (hum and root) then return end

	local bv = Instance.new("BodyVelocity")
	bv.MaxForce = Vector3.one * 1e9
	bv.Velocity = Vector3.zero
	bv.Parent = root

	local bg = Instance.new("BodyGyro")
	bg.MaxTorque = Vector3.one * 1e9
	bg.P = 1e4
	bg.Parent = root

	flyObjs = { bv, bg }
	hum.PlatformStand = true

	setConn("fly", RunService.RenderStepped:Connect(function()
		local cam = Workspace.CurrentCamera
		local vel = Vector3.zero
		local move = hum.MoveDirection
		if move.Magnitude > 0 then
			local l = cam.CFrame:VectorToObjectSpace(move)
			vel = cam.CFrame.LookVector * (-l.Z) + cam.CFrame.RightVector * l.X
		end
		if UIS:IsKeyDown(Enum.KeyCode.E) then vel = vel + Vector3.yAxis end
		if UIS:IsKeyDown(Enum.KeyCode.Q) then vel = vel - Vector3.yAxis end
		if vel.Magnitude > 0 then vel = vel.Unit end
		bv.Velocity = vel * state.flySpeed
		bg.CFrame = cam.CFrame
	end))
end

-- NOCLIP
local function setNoclip(on)
	state.noclip = on
	dropConn("noclip")
	if not on then return end
	setConn("noclip", RunService.Stepped:Connect(function()
		local c = lp.Character
		if not c then return end
		for _, p in ipairs(c:GetDescendants()) do
			if p:IsA("BasePart") and p.CanCollide then
				p.CanCollide = false
			end
		end
	end))
end

-- GOD / RAGDOLL
local function bindGod()
	local _, hum = getChar()
	if not hum then return end
	setConn("god", hum.HealthChanged:Connect(function()
		if hum.Health > 0 and hum.Health < hum.MaxHealth then
			hum.Health = hum.MaxHealth
		end
	end))
	hum.Health = hum.MaxHealth
end

local function applyNoRagdoll(on)
	local _, hum = getChar()
	if not hum then return end
	hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, not on)
	hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, not on)
end

-- SPIN
local spinObj
local function unspin()
	if spinObj then spinObj:Destroy() spinObj = nil end
end

-- LIGHTING
local origLight
local function saveLight()
	if origLight then return end
	origLight = {
		Brightness = Lighting.Brightness,
		ClockTime = Lighting.ClockTime,
		FogEnd = Lighting.FogEnd,
		GlobalShadows = Lighting.GlobalShadows,
		Ambient = Lighting.Ambient,
		OutdoorAmbient = Lighting.OutdoorAmbient,
	}
end

local function restoreLight()
	if not origLight then return end
	for k, v in pairs(origLight) do Lighting[k] = v end
end

-- ESP
local espObjs, espChar = {}, {}

local function removeEspObjs(p)
	local d = espObjs[p]
	if d then
		for _, o in ipairs(d.objs) do o:Destroy() end
		espObjs[p] = nil
	end
end

local function buildEsp(p)
	removeEspObjs(p)
	local c = p.Character
	local head = c and c:FindFirstChild("Head")
	if not head then return end

	local hl = Instance.new("Highlight")
	hl.Adornee = c
	hl.FillColor = Color3.fromRGB(255, 60, 60)
	hl.FillTransparency = 0.7
	hl.OutlineColor = Color3.new(1, 1, 1)
	hl.Parent = gui

	local bb = Instance.new("BillboardGui")
	bb.Adornee = head
	bb.Size = UDim2.fromOffset(160, 24)
	bb.StudsOffset = Vector3.new(0, 2.5, 0)
	bb.AlwaysOnTop = true
	bb.Parent = gui

	local lab = Instance.new("TextLabel")
	lab.Size = UDim2.fromScale(1, 1)
	lab.BackgroundTransparency = 1
	lab.TextColor3 = Color3.new(1, 1, 1)
	lab.TextStrokeTransparency = 0.3
	lab.Font = Enum.Font.GothamBold
	lab.TextSize = 12
	lab.Text = p.DisplayName
	lab.Parent = bb

	espObjs[p] = { objs = { hl, bb }, label = lab }
end

local function watchEsp(p)
	if p == lp then return end
	if espChar[p] then espChar[p]:Disconnect() end
	espChar[p] = p.CharacterAdded:Connect(function(c)
		c:WaitForChild("Head", 5)
		buildEsp(p)
	end)
	buildEsp(p)
end

local function setEsp(on)
	dropConn("espAdd")
	dropConn("espRemove")
	dropConn("espLoop")
	for p in pairs(espObjs) do removeEspObjs(p) end
	for p, c in pairs(espChar) do
		c:Disconnect()
		espChar[p] = nil
	end
	if not on then return end

	for _, p in ipairs(Players:GetPlayers()) do watchEsp(p) end
	setConn("espAdd", Players.PlayerAdded:Connect(watchEsp))
	setConn("espRemove", Players.PlayerRemoving:Connect(function(p)
		removeEspObjs(p)
		if espChar[p] then
			espChar[p]:Disconnect()
			espChar[p] = nil
		end
	end))
	setConn("espLoop", RunService.Heartbeat:Connect(function()
		local _, _, myRoot = getChar()
		for p, d in pairs(espObjs) do
			local c = p.Character
			local root = c and c:FindFirstChild("HumanoidRootPart")
			local hum = c and c:FindFirstChildOfClass("Humanoid")
			if root and myRoot and hum then
				d.label.Text = string.format("%s [%.0f] %.0fhp", p.DisplayName,
					(root.Position - myRoot.Position).Magnitude, hum.Health)
			end
		end
	end))
end

-- XRAY
local xrayParts = {}
local function setXray(on)
	for _, p in ipairs(xrayParts) do
		if p.Parent then p.LocalTransparencyModifier = 0 end
	end
	xrayParts = {}
	if not on then return end
	for _, d in ipairs(Workspace:GetDescendants()) do
		if d:IsA("BasePart") and not d:IsA("Terrain") then
			local m = d:FindFirstAncestorOfClass("Model")
			if not (m and m:FindFirstChildOfClass("Humanoid")) then
				d.LocalTransparencyModifier = 0.6
				table.insert(xrayParts, d)
			end
		end
	end
end

-- CARGOS / TAGS ENTRE USUARIOS DO SCRIPT
local PASSWORD = "caracóis tem aura"
local ADMIN_TITLE = "ADIMIN"

-- marcador invisivel enviado no chat para os usuarios do script se reconhecerem
local MARK = "\u{2060}\u{200B}\u{200C}\u{200D}\u{2060}"
local CODE_USER = "\u{200B}"
local CODE_ADMIN = "\u{200C}"

local ROLE_STYLE = {
	user = { text = "SCRIPT", color = Color3.fromRGB(170, 170, 170) },
	admin = { text = ADMIN_TITLE, color = Color3.fromRGB(255, 200, 40) },
}

local role = "user"
local scriptUsers, greeted, tags = {}, {}, {}
local lastAnnounce = 0

local function normalize(s)
	s = s:lower():gsub("Ó", "o"):gsub("ó", "o")
	s = s:gsub("%s+", " "):gsub("^ ", ""):gsub(" $", "")
	return s
end

local function sendChat(msg)
	pcall(function()
		if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
			TextChatService.TextChannels.RBXGeneral:SendAsync(msg)
		else
			ReplicatedStorage.DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
		end
	end)
end

local function announce(force)
	local now = os.clock()
	if not force and now - lastAnnounce < 8 then return end
	lastAnnounce = now
	sendChat(MARK .. (role == "admin" and CODE_ADMIN or CODE_USER))
end

local function removeTag(p)
	if tags[p] then
		tags[p]:Destroy()
		tags[p] = nil
	end
end

local function refreshTag(p)
	removeTag(p)
	local style = ROLE_STYLE[scriptUsers[p]]
	local head = p.Character and p.Character:FindFirstChild("Head")
	if not (style and head) then return end

	local bb = Instance.new("BillboardGui")
	bb.Adornee = head
	bb.Size = UDim2.fromOffset(140, 22)
	bb.StudsOffset = Vector3.new(0, 3.6, 0)
	bb.AlwaysOnTop = true
	bb.Parent = gui

	local lab = Instance.new("TextLabel")
	lab.Size = UDim2.fromScale(1, 1)
	lab.BackgroundTransparency = 1
	lab.Text = style.text
	lab.TextColor3 = style.color
	lab.TextStrokeTransparency = 0.2
	lab.Font = Enum.Font.GothamBold
	lab.TextSize = 14
	lab.Parent = bb

	tags[p] = bb
end

local function watchChar(p)
	setConn("tagchar" .. p.UserId, p.CharacterAdded:Connect(function(c)
		c:WaitForChild("Head", 5)
		refreshTag(p)
	end))
end

local function setRole(r)
	role = r
	scriptUsers[lp] = r
	refreshTag(lp)
	announce(true)
end

local function handleMark(p, text)
	if p == lp or type(text) ~= "string" then return end
	if text:sub(1, #MARK) ~= MARK then return end
	local rest = text:sub(#MARK + 1)
	local r
	if rest:find(CODE_ADMIN, 1, true) == 1 then
		r = "admin"
	elseif rest:find(CODE_USER, 1, true) == 1 then
		r = "user"
	end
	if not r then return end

	local isNew = scriptUsers[p] == nil
	scriptUsers[p] = r
	watchChar(p)
	refreshTag(p)
	if isNew then notify(p.DisplayName .. " usa o script") end
	if not greeted[p] then
		greeted[p] = true
		task.delay(math.random(15, 45) / 10, function() announce(false) end)
	end
end

local function hookLegacy(p)
	if p == lp then return end
	setConn("legacy" .. p.UserId, p.Chatted:Connect(function(msg) handleMark(p, msg) end))
end

for _, p in ipairs(Players:GetPlayers()) do hookLegacy(p) end
setConn("tagAdd", Players.PlayerAdded:Connect(hookLegacy))
setConn("tagRemove", Players.PlayerRemoving:Connect(function(p)
	scriptUsers[p] = nil
	greeted[p] = nil
	removeTag(p)
	dropConn("tagchar" .. p.UserId)
	dropConn("legacy" .. p.UserId)
end))

task.spawn(function()
	local ok, ch = pcall(function()
		return TextChatService:WaitForChild("TextChannels", 5):WaitForChild("RBXGeneral", 5)
	end)
	if ok and ch then
		setConn("tcs", ch.MessageReceived:Connect(function(m)
			local src = m.TextSource
			local p = src and Players:GetPlayerByUserId(src.UserId)
			if p then handleMark(p, m.Text) end
		end))
	end
end)

scriptUsers[lp] = "user"
watchChar(lp)
refreshTag(lp)
task.delay(2, function() announce(true) end)

-- TELA DE BLOQUEIO
local lock = Instance.new("Frame")
lock.Size = UDim2.fromScale(1, 1)
lock.BackgroundColor3 = Color3.new(0, 0, 0)
lock.BackgroundTransparency = 0.35
lock.BorderSizePixel = 0
lock.Active = true
lock.Visible = false
lock.ZIndex = 50
lock.Parent = gui

local card = Instance.new("Frame")
card.Size = UDim2.fromOffset(300, 190)
card.AnchorPoint = Vector2.new(0.5, 0.5)
card.Position = UDim2.fromScale(0.5, 0.5)
card.Parent = lock
paint(card, "BackgroundColor3", "bg")
Instance.new("UICorner", card).CornerRadius = UDim.new(0, 10)
addScale(card)

local function lockText(text, y, size, key, font)
	local l = Instance.new("TextLabel")
	l.Size = UDim2.new(1, -40, 0, 24)
	l.Position = UDim2.fromOffset(20, y)
	l.BackgroundTransparency = 1
	l.Text = text
	l.Font = font or Enum.Font.Gotham
	l.TextSize = size
	l.Parent = card
	paint(l, "TextColor3", key)
	return l
end

lockText("Tela de bloqueio", 12, 17, "accent", Enum.Font.GothamBold)
lockText("você precisa de uma senha", 42, 14, "text")

local input = Instance.new("TextBox")
input.Size = UDim2.fromOffset(260, 34)
input.Position = UDim2.fromOffset(20, 78)
input.PlaceholderText = "senha"
input.Text = ""
input.ClearTextOnFocus = false
input.Font = Enum.Font.Gotham
input.TextSize = 14
input.Parent = card
paint(input, "BackgroundColor3", "item")
paint(input, "TextColor3", "text")
paint(input, "PlaceholderColor3", "sub")
Instance.new("UICorner", input).CornerRadius = UDim.new(0, 6)

local status = lockText("", 116, 12, "text")
status.TextColor3 = Color3.fromRGB(255, 90, 90)

local function lockButton(text, x)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(125, 30)
	b.Position = UDim2.fromOffset(x, 146)
	b.Text = text
	b.Font = Enum.Font.GothamBold
	b.TextSize = 13
	b.Parent = card
	paint(b, "BackgroundColor3", "item")
	paint(b, "TextColor3", "text")
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	return b
end

local enterBtn = lockButton("Entrar", 20)
local cancelBtn = lockButton("Cancelar", 155)

local function showLock()
	input.Text = ""
	status.Text = ""
	lock.Visible = true
	task.delay(0.15, function()
		if lock.Visible then input:CaptureFocus() end
	end)
end

local function submit()
	if normalize(input.Text) == normalize(PASSWORD) then
		input.Text = ""
		status.Text = ""
		lock.Visible = false
		setRole("admin")
		notify("cargo " .. ADMIN_TITLE .. " liberado")
	else
		status.Text = "senha incorreta"
		task.spawn(function()
			for i = 1, 6 do
				card.Position = UDim2.new(0.5, (i % 2 == 0) and 8 or -8, 0.5, 0)
				task.wait(0.04)
			end
			card.Position = UDim2.fromScale(0.5, 0.5)
		end)
	end
end

enterBtn.MouseButton1Click:Connect(submit)
cancelBtn.MouseButton1Click:Connect(function() lock.Visible = false end)
input.FocusLost:Connect(function(enter)
	if enter then submit() end
end)

-- WAYPOINTS
local waypoints = {}

-- FPS
local fpsLabel
local function stopFps()
	dropConn("fps")
	if fpsLabel then fpsLabel:Destroy() fpsLabel = nil end
end

----------------------------------------------------------------
-- COMANDOS
----------------------------------------------------------------

-- geral
add("cmds", "mostra todos os comandos", function() showCmds() end, { "commands" })
add("help", "ajuda de um comando: help [cmd]", function(a)
	local c = commands[(a[1] or ""):lower()]
	if c then notify(prefix .. c.name .. " - " .. c.desc) else notify("comando nao encontrado") end
end)
add("prefix", "muda o prefixo: prefix [caractere]", function(a)
	local p = a[1]
	if p and #p == 1 then
		prefix = p
		bar.PlaceholderText = p .. "comando"
		refreshRows()
		notify("prefixo: " .. p)
	else
		notify("use 1 caractere")
	end
end)
add("exit", "descarrega o admin", function()
	if _G.AdminCleanup then _G.AdminCleanup() end
end, { "unload" })

add("settings", "abre a configuracao da interface", function() showSettings() end, { "config", "ui" })
add("theme", "troca o tema: theme [nome]", function(a)
	if not a[1] then return notify("temas: " .. table.concat(themeOrder, ", ")) end
	local n = a[1]:lower()
	if setTheme(n) then notify("tema: " .. n) else notify("tema nao existe") end
end)
add("themes", "lista os temas", function() notify(table.concat(themeOrder, ", ")) end)
add("uiscale", "tamanho da interface: uiscale [0.6-1.6]", function(a)
	setScale(num(a[1], 1))
	notify("tamanho " .. config.scale)
end)
add("uitrans", "transparencia da interface: uitrans [0-0.8]", function(a)
	setTransparency(num(a[1], 0))
	notify("transparencia " .. config.transparency)
end)
add("uireset", "restaura o visual padrao", function()
	setScale(1)
	setTransparency(0)
	setTheme("dark")
	notify("interface restaurada")
end)

add("admin", "pede a senha e libera o cargo " .. ADMIN_TITLE, function()
	if role == "admin" then return notify("voce ja e " .. ADMIN_TITLE) end
	showLock()
end)
add("unadmin", "remove o cargo " .. ADMIN_TITLE, function()
	setRole("user")
	notify("cargo removido")
end)
add("users", "lista quem usa o script e o cargo", function()
	local n = {}
	for p, r in pairs(scriptUsers) do
		table.insert(n, p.DisplayName .. " (" .. ROLE_STYLE[r].text .. ")")
	end
	notify(#n > 0 and table.concat(n, ", ") or "ninguem")
end)
add("adm", "abre o painel " .. ADMIN_TITLE .. " (precisa do cargo, script separado)", function()
	local api = getgenv().AdminAPI
	if api and api.showAdm then
		api.showAdm()
	else
		notify("execute o admin_adm.lua tambem")
	end
end)

-- voo e colisao
add("fly", "voa (WASD/joystick, E sobe, Q desce)", function() startFly() notify("fly on") end)
add("unfly", "para de voar", function() stopFly() notify("fly off") end)
add("flyspeed", "velocidade do voo: flyspeed [n]", function(a)
	state.flySpeed = num(a[1], 60)
	notify("flyspeed " .. state.flySpeed)
end, { "fs" })
add("noclip", "atravessa paredes", function() setNoclip(true) notify("noclip on") end)
add("clip", "desliga o noclip", function() setNoclip(false) notify("noclip off") end, { "unnoclip" })

-- movimento
add("speed", "velocidade de andar: speed [n]", function(a)
	local _, hum = getChar()
	if hum then hum.WalkSpeed = num(a[1], 16) end
end, { "ws", "walkspeed" })
add("loopspeed", "mantem a velocidade: loopspeed [n]", function(a)
	local n = num(a[1], 50)
	setConn("loopspeed", RunService.Heartbeat:Connect(function()
		local _, hum = getChar()
		if hum then hum.WalkSpeed = n end
	end))
	notify("loopspeed " .. n)
end, { "lws" })
add("unloopspeed", "para o loopspeed", function() dropConn("loopspeed") end, { "unlws" })
add("jump", "forca do pulo: jump [n]", function(a)
	local _, hum = getChar()
	if hum then
		hum.UseJumpPower = true
		hum.JumpPower = num(a[1], 50)
	end
end, { "jp", "jumppower" })
add("infjump", "pulo infinito", function()
	setConn("infjump", UIS.JumpRequest:Connect(function()
		local _, hum = getChar()
		if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
	end))
	notify("infjump on")
end)
add("uninfjump", "desliga o pulo infinito", function() dropConn("infjump") notify("infjump off") end)
add("gravity", "gravidade: gravity [n] (padrao 196.2)", function(a)
	Workspace.Gravity = num(a[1], 196.2)
end, { "grav" })
add("hipheight", "altura do quadril: hipheight [n]", function(a)
	local _, hum = getChar()
	if hum then hum.HipHeight = num(a[1], 2) end
end)
add("sit", "senta", function()
	local _, hum = getChar()
	if hum then hum.Sit = true end
end)
add("noragdoll", "impede cair/ragdoll", function()
	state.noragdoll = true
	applyNoRagdoll(true)
	notify("noragdoll on")
end)
add("ragdoll", "volta ao normal", function()
	state.noragdoll = false
	applyNoRagdoll(false)
	notify("noragdoll off")
end)
add("freeze", "congela o personagem", function()
	local _, _, root = getChar()
	if root then root.Anchored = true end
end, { "anchor" })
add("unfreeze", "descongela", function()
	local _, _, root = getChar()
	if root then root.Anchored = false end
end, { "unanchor" })
add("spin", "gira: spin [velocidade]", function(a)
	unspin()
	local _, _, root = getChar()
	if not root then return end
	local bav = Instance.new("BodyAngularVelocity")
	bav.MaxTorque = Vector3.new(0, 1e9, 0)
	bav.AngularVelocity = Vector3.new(0, num(a[1], 20), 0)
	bav.Parent = root
	spinObj = bav
end)
add("unspin", "para de girar", function() unspin() end)

-- teleporte e jogadores
add("goto", "vai ate um jogador: goto [nome]", function(a)
	local p = findPlayer(a[1])
	local tr = p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
	local _, _, root = getChar()
	if tr and root then
		root.CFrame = tr.CFrame * CFrame.new(0, 0, 3)
	else
		notify("jogador nao encontrado")
	end
end, { "to" })
add("tp", "vai para coordenadas: tp [x] [y] [z]", function(a)
	local _, _, root = getChar()
	if root and a[1] and a[2] and a[3] then
		root.CFrame = CFrame.new(num(a[1], 0), num(a[2], 0), num(a[3], 0))
	else
		notify("uso: tp x y z")
	end
end)
add("follow", "segue um jogador: follow [nome]", function(a)
	local p = findPlayer(a[1])
	if not p then return notify("jogador nao encontrado") end
	setConn("follow", RunService.Heartbeat:Connect(function()
		local _, _, root = getChar()
		local tr = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if root and tr then root.CFrame = tr.CFrame * CFrame.new(0, 0, 4) end
	end))
	notify("seguindo " .. p.DisplayName)
end)
add("unfollow", "para de seguir", function() dropConn("follow") end)
add("setwp", "salva posicao: setwp [nome]", function(a)
	local _, _, root = getChar()
	if root then
		waypoints[(a[1] or "1"):lower()] = root.CFrame
		notify("salvo: " .. (a[1] or "1"))
	end
end, { "waypoint" })
add("wp", "vai ao waypoint: wp [nome]", function(a)
	local cf = waypoints[(a[1] or "1"):lower()]
	local _, _, root = getChar()
	if cf and root then root.CFrame = cf else notify("waypoint nao existe") end
end)
add("wps", "lista os waypoints", function()
	local n = {}
	for k in pairs(waypoints) do table.insert(n, k) end
	notify(#n > 0 and table.concat(n, ", ") or "nenhum waypoint")
end)
add("delwp", "apaga waypoint: delwp [nome]", function(a)
	waypoints[(a[1] or "1"):lower()] = nil
end)
add("view", "observa um jogador: view [nome]", function(a)
	local p = findPlayer(a[1])
	local hum = p and p.Character and p.Character:FindFirstChildOfClass("Humanoid")
	if hum then
		Workspace.CurrentCamera.CameraSubject = hum
		notify("vendo " .. p.DisplayName)
	else
		notify("jogador nao encontrado")
	end
end, { "spectate" })
add("unview", "volta a camera para voce", function()
	local _, hum = getChar()
	if hum then Workspace.CurrentCamera.CameraSubject = hum end
end, { "unspectate" })
add("clicktp", "Ctrl + clique teleporta", function()
	local mouse = lp:GetMouse()
	setConn("clicktp", mouse.Button1Down:Connect(function()
		if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
			local _, _, root = getChar()
			if root and mouse.Hit then
				root.CFrame = CFrame.new(mouse.Hit.Position + Vector3.new(0, 3, 0))
			end
		end
	end))
	notify("clicktp on")
end)
add("unclicktp", "desliga o clicktp", function() dropConn("clicktp") end)
add("clickdel", "Alt + clique apaga a peca (so para voce)", function()
	local mouse = lp:GetMouse()
	setConn("clickdel", mouse.Button1Down:Connect(function()
		if UIS:IsKeyDown(Enum.KeyCode.LeftAlt) then
			local t = mouse.Target
			if t and not (lp.Character and t:IsDescendantOf(lp.Character)) then
				t:Destroy()
			end
		end
	end))
	notify("clickdel on")
end)
add("unclickdel", "desliga o clickdel", function() dropConn("clickdel") end)

-- personagem
add("reset", "reinicia o personagem", function()
	local _, hum = getChar()
	if hum then hum.Health = 0 end
end, { "respawn", "re" })
add("god", "tenta manter a vida cheia (depende do jogo)", function()
	state.god = true
	bindGod()
	notify("god on")
end)
add("ungod", "desliga o god", function()
	state.god = false
	dropConn("god")
	notify("god off")
end)
add("light", "luz no personagem", function()
	local c = lp.Character
	local head = c and c:FindFirstChild("Head")
	if head and not head:FindFirstChild("AdminLight") then
		local l = Instance.new("PointLight")
		l.Name = "AdminLight"
		l.Brightness = 3
		l.Range = 40
		l.Parent = head
	end
end)
add("unlight", "remove a luz", function()
	local c = lp.Character
	local head = c and c:FindFirstChild("Head")
	local l = head and head:FindFirstChild("AdminLight")
	if l then l:Destroy() end
end)
add("noanim", "desliga as animacoes", function()
	local c = lp.Character
	local an = c and c:FindFirstChild("Animate")
	if an then an.Disabled = true end
end)
add("anim", "liga as animacoes", function()
	local c = lp.Character
	local an = c and c:FindFirstChild("Animate")
	if an then an.Disabled = false end
end)

-- camera
add("fov", "campo de visao: fov [n]", function(a)
	Workspace.CurrentCamera.FieldOfView = num(a[1], 70)
end)
add("maxzoom", "zoom maximo: maxzoom [n]", function(a)
	lp.CameraMaxZoomDistance = num(a[1], 400)
end)
add("minzoom", "zoom minimo: minzoom [n]", function(a)
	lp.CameraMinZoomDistance = num(a[1], 0.5)
end)
add("firstperson", "forca primeira pessoa", function()
	lp.CameraMode = Enum.CameraMode.LockFirstPerson
end, { "fp" })
add("thirdperson", "volta a terceira pessoa", function()
	lp.CameraMode = Enum.CameraMode.Classic
end, { "tp3" })

-- visual
add("fullbright", "ilumina o mapa todo", function()
	saveLight()
	setConn("fullbright", RunService.RenderStepped:Connect(function()
		Lighting.Brightness = 2
		Lighting.ClockTime = 14
		Lighting.FogEnd = 1e9
		Lighting.GlobalShadows = false
		Lighting.Ambient = Color3.fromRGB(178, 178, 178)
		Lighting.OutdoorAmbient = Color3.fromRGB(178, 178, 178)
	end))
	notify("fullbright on")
end, { "fb" })
add("unfullbright", "volta a iluminacao original", function()
	dropConn("fullbright")
	restoreLight()
	notify("fullbright off")
end, { "unfb" })
add("nofog", "remove a neblina", function()
	saveLight()
	Lighting.FogEnd = 1e9
	for _, v in ipairs(Lighting:GetChildren()) do
		if v:IsA("Atmosphere") then v.Density = 0 end
	end
end)
add("time", "hora do dia: time [0-24]", function(a)
	saveLight()
	Lighting.ClockTime = num(a[1], 14)
end)
add("day", "dia", function() saveLight() Lighting.ClockTime = 14 end)
add("night", "noite", function() saveLight() Lighting.ClockTime = 0 end)
add("brightness", "brilho: brightness [n]", function(a)
	saveLight()
	Lighting.Brightness = num(a[1], 2)
end)
add("shadows", "liga as sombras", function() Lighting.GlobalShadows = true end)
add("noshadows", "desliga as sombras", function() Lighting.GlobalShadows = false end)
add("esp", "mostra jogadores (nome, distancia, vida)", function() setEsp(true) notify("esp on") end)
add("unesp", "desliga o esp", function() setEsp(false) notify("esp off") end)
add("xray", "deixa o mapa transparente", function() setXray(true) notify("xray on") end)
add("unxray", "desliga o xray", function() setXray(false) notify("xray off") end)

-- utilidades
add("antiafk", "evita ser kickado por ficar parado", function()
	setConn("antiafk", lp.Idled:Connect(function()
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end))
	notify("antiafk on")
end, { "afk" })
add("unantiafk", "desliga o antiafk", function() dropConn("antiafk") notify("antiafk off") end)
add("fps", "mostra o FPS na tela", function()
	if fpsLabel then return end
	fpsLabel = Instance.new("TextLabel")
	fpsLabel.Size = UDim2.fromOffset(80, 22)
	fpsLabel.AnchorPoint = Vector2.new(1, 0)
	fpsLabel.Position = UDim2.new(1, -10, 0, 8)
	paint(fpsLabel, "BackgroundColor3", "bg")
	paint(fpsLabel, "TextColor3", "text")
	fpsLabel.Font = Enum.Font.Gotham
	fpsLabel.TextSize = 12
	fpsLabel.Text = "... FPS"
	fpsLabel.Parent = gui
	addScale(fpsLabel)
	Instance.new("UICorner", fpsLabel).CornerRadius = UDim.new(0, 6)
	local frames, t0 = 0, os.clock()
	setConn("fps", RunService.RenderStepped:Connect(function()
		frames = frames + 1
		local now = os.clock()
		if now - t0 >= 1 then
			fpsLabel.Text = frames .. " FPS"
			frames, t0 = 0, now
		end
	end))
end)
add("unfps", "esconde o FPS", function() stopFps() end)
add("ping", "mostra o ping", function()
	notify(string.format("ping: %.0f ms", lp:GetNetworkPing() * 1000))
end)
add("pos", "mostra sua posicao", function()
	local _, _, root = getChar()
	if root then
		local p = root.Position
		notify(string.format("%.1f, %.1f, %.1f", p.X, p.Y, p.Z))
	end
end)
add("players", "lista os jogadores (console)", function()
	local n = {}
	for _, p in ipairs(Players:GetPlayers()) do table.insert(n, p.Name) end
	print(table.concat(n, ", "))
	notify(#n .. " jogadores (veja o console)")
end)
add("whois", "info de um jogador: whois [nome]", function(a)
	local p = findPlayer(a[1] or "me")
	if not p then return notify("jogador nao encontrado") end
	notify(string.format("%s (@%s) id %d, conta %d dias", p.DisplayName, p.Name, p.UserId, p.AccountAge))
end)
add("copypos", "copia sua posicao", function()
	local _, _, root = getChar()
	if root then
		local p = root.Position
		copy(string.format("%.2f, %.2f, %.2f", p.X, p.Y, p.Z))
	end
end)
add("copyjob", "copia o JobId do servidor", function() copy(game.JobId) end)
add("copyplace", "copia o PlaceId", function() copy(tostring(game.PlaceId)) end)
add("rejoin", "reentra no servidor", function()
	if #Players:GetPlayers() <= 1 then
		TeleportService:Teleport(game.PlaceId, lp)
	else
		TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, lp)
	end
end, { "rj" })
add("serverhop", "troca para outro servidor", function()
	local req = request or http_request or (syn and syn.request)
	if not req then return notify("executor sem request") end
	local ok, res = pcall(req, {
		Url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100",
		Method = "GET",
	})
	if not (ok and res and res.Body) then return notify("falha ao buscar servidores") end
	local ok2, data = pcall(function() return HttpService:JSONDecode(res.Body) end)
	if not (ok2 and data and data.data) then return notify("resposta invalida") end
	for _, s in ipairs(data.data) do
		if s.id ~= game.JobId and s.playing < s.maxPlayers then
			notify("trocando de servidor...")
			TeleportService:TeleportToPlaceInstance(game.PlaceId, s.id, lp)
			return
		end
	end
	notify("nenhum servidor disponivel")
end, { "hop" })

----------------------------------------------------------------
-- EXECUCAO
----------------------------------------------------------------

local function run(msg)
	msg = msg:gsub("^%s+", "")
	if msg:sub(1, #prefix) ~= prefix then return end
	local args = {}
	for w in msg:sub(#prefix + 1):gmatch("%S+") do
		table.insert(args, w)
	end
	local name = table.remove(args, 1)
	local cmd = name and commands[name:lower()]
	if cmd then
		local ok, err = pcall(cmd.fn, args)
		if not ok then
			warn("[admin] erro:", err)
			notify("erro: " .. tostring(err))
		end
	else
		notify("comando desconhecido")
	end
end

----------------------------------------------------------------
-- PAINEL DE COMANDOS
----------------------------------------------------------------

local panel = Instance.new("Frame")
panel.Size = UDim2.fromOffset(340, 340)
panel.Position = UDim2.fromScale(0.5, 0.5)
panel.AnchorPoint = Vector2.new(0.5, 0.5)
paint(panel, "BackgroundColor3", "bg")
panel.Visible = false
panel.Parent = gui
addScale(panel)
Instance.new("UICorner", panel).CornerRadius = UDim.new(0, 8)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -90, 0, 32)
title.Position = UDim2.fromOffset(12, 0)
title.BackgroundTransparency = 1
title.Text = "Comandos"
paint(title, "TextColor3", "accent")
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = panel

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(28, 28)
close.Position = UDim2.new(1, -32, 0, 2)
close.BackgroundTransparency = 1
close.Text = "X"
paint(close, "TextColor3", "text")
close.Font = Enum.Font.GothamBold
close.TextSize = 14
close.Parent = panel
close.MouseButton1Click:Connect(function() panel.Visible = false end)

local search = Instance.new("TextBox")
search.Size = UDim2.new(1, -16, 0, 28)
search.Position = UDim2.fromOffset(8, 34)
paint(search, "BackgroundColor3", "item")
search.PlaceholderText = "buscar..."
paint(search, "PlaceholderColor3", "sub")
search.Text = ""
paint(search, "TextColor3", "text")
search.Font = Enum.Font.Gotham
search.TextSize = 13
search.ClearTextOnFocus = false
search.Parent = panel
Instance.new("UICorner", search).CornerRadius = UDim.new(0, 6)

local list = Instance.new("ScrollingFrame")
list.Size = UDim2.new(1, -16, 1, -72)
list.Position = UDim2.fromOffset(8, 66)
list.BackgroundTransparency = 1
list.BorderSizePixel = 0
list.ScrollBarThickness = 4
list.CanvasSize = UDim2.new()
list.AutomaticCanvasSize = Enum.AutomaticSize.Y
list.Parent = panel

local layout = Instance.new("UIListLayout", list)
layout.Padding = UDim.new(0, 4)

local rows = {}
for _, name in ipairs(order) do
	local l = Instance.new("TextLabel")
	l.Size = UDim2.new(1, -8, 0, 28)
	paint(l, "BackgroundColor3", "item")
	paint(l, "TextColor3", "text")
	l.Font = Enum.Font.Gotham
	l.TextSize = 12
	l.TextXAlignment = Enum.TextXAlignment.Left
	l.TextTruncate = Enum.TextTruncate.AtEnd
	l.Parent = list
	Instance.new("UICorner", l).CornerRadius = UDim.new(0, 6)
	table.insert(rows, { label = l, name = name, desc = commands[name].desc })
end

local function applyFilter()
	local q = search.Text:lower()
	for _, r in ipairs(rows) do
		r.label.Visible = q == "" or (r.name .. " " .. r.desc):lower():find(q, 1, true) ~= nil
	end
end

refreshRows = function()
	for _, r in ipairs(rows) do
		r.label.Text = "  " .. prefix .. r.name .. " - " .. r.desc
	end
	applyFilter()
end

search:GetPropertyChangedSignal("Text"):Connect(applyFilter)
showCmds = function() panel.Visible = true end

-- painel de configuracao da UI
local settings = Instance.new("Frame")
settings.Size = UDim2.fromOffset(300, 276)
settings.AnchorPoint = Vector2.new(0.5, 0.5)
settings.Position = UDim2.fromScale(0.5, 0.5)
settings.Visible = false
settings.Parent = gui
paint(settings, "BackgroundColor3", "bg")
Instance.new("UICorner", settings).CornerRadius = UDim.new(0, 8)
addScale(settings)

local function mkLabel(parent, text, x, y, w, h, key)
	local l = Instance.new("TextLabel")
	l.Size = UDim2.fromOffset(w, h)
	l.Position = UDim2.fromOffset(x, y)
	l.BackgroundTransparency = 1
	l.Text = text
	l.Font = Enum.Font.Gotham
	l.TextSize = 13
	l.TextXAlignment = Enum.TextXAlignment.Left
	l.Parent = parent
	paint(l, "TextColor3", key or "text")
	return l
end

local function mkButton(parent, text, x, y, w, h)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(w, h)
	b.Position = UDim2.fromOffset(x, y)
	b.Text = text
	b.Font = Enum.Font.GothamBold
	b.TextSize = 13
	b.Parent = parent
	paint(b, "BackgroundColor3", "item")
	paint(b, "TextColor3", "text")
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	return b
end

local sTitle = mkLabel(settings, "Configuracao da interface", 12, 4, 240, 28, "accent")
sTitle.Font = Enum.Font.GothamBold
sTitle.TextSize = 16

local sClose = mkButton(settings, "X", 268, 4, 28, 24)
sClose.MouseButton1Click:Connect(function() settings.Visible = false end)

mkLabel(settings, "Tema", 12, 36, 100, 20, "sub")

local grid = Instance.new("Frame")
grid.Size = UDim2.fromOffset(284, 108)
grid.Position = UDim2.fromOffset(8, 58)
grid.BackgroundTransparency = 1
grid.Parent = settings
local gl = Instance.new("UIGridLayout", grid)
gl.CellSize = UDim2.fromOffset(88, 32)
gl.CellPadding = UDim2.fromOffset(6, 6)

local themeStrokes = {}
for _, name in ipairs(themeOrder) do
	local t = themes[name]
	local b = Instance.new("TextButton")
	b.BackgroundColor3 = t.bg
	b.TextColor3 = t.text
	b.Text = name
	b.Font = Enum.Font.GothamBold
	b.TextSize = 12
	b.Parent = grid
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	local st = Instance.new("UIStroke")
	st.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	st.Thickness = 0
	st.Parent = b
	paint(st, "Color", "accent")
	b.MouseButton1Click:Connect(function() setTheme(name) end)
	themeStrokes[name] = st
end

local function stepper(y, text, onMinus, onPlus)
	mkLabel(settings, text, 12, y, 140, 28)
	local minus = mkButton(settings, "-", 160, y, 28, 28)
	local val = mkLabel(settings, "", 192, y, 52, 28)
	val.TextXAlignment = Enum.TextXAlignment.Center
	local plus = mkButton(settings, "+", 248, y, 28, 28)
	minus.MouseButton1Click:Connect(onMinus)
	plus.MouseButton1Click:Connect(onPlus)
	return val
end

local scaleVal = stepper(176, "Tamanho", function()
	setScale(config.scale - 0.1)
end, function()
	setScale(config.scale + 0.1)
end)

local transVal = stepper(212, "Transparencia", function()
	setTransparency(config.transparency - 0.1)
end, function()
	setTransparency(config.transparency + 0.1)
end)

local resetBtn = mkButton(settings, "Restaurar padrao", 12, 246, 276, 24)
resetBtn.MouseButton1Click:Connect(function()
	setScale(1)
	setTransparency(0)
	setTheme("dark")
end)

refreshSettings = function()
	for name, st in pairs(themeStrokes) do
		st.Thickness = (name == config.theme) and 2 or 0
	end
	scaleVal.Text = string.format("%.1fx", config.scale)
	transVal.Text = string.format("%.0f%%", config.transparency * 100)
end
showSettings = function() settings.Visible = true end
refreshSettings()

-- botao de config dentro da lista de comandos
local cfgBtn = mkButton(panel, "cfg", 0, 0, 40, 24)
cfgBtn.Position = UDim2.new(1, -76, 0, 4)
cfgBtn.MouseButton1Click:Connect(function() settings.Visible = true end)

-- expõe o necessário para o script separado admin_adm.lua (aba ADM)
getgenv().AdminAPI = {
	gui = gui,
	paint = paint,
	addScale = addScale,
	mkLabel = mkLabel,
	mkButton = mkButton,
	getChar = getChar,
	scriptUsers = scriptUsers,
	ROLE_STYLE = ROLE_STYLE,
	lp = lp,
	RunService = RunService,
	setConn = setConn,
	sendChat = sendChat,
	notify = notify,
	ADMIN_TITLE = ADMIN_TITLE,
	getRole = function() return role end,
}

-- barra de comandos
bar = Instance.new("TextBox")
bar.Size = UDim2.fromOffset(220, 32)
bar.AnchorPoint = Vector2.new(0, 1)
bar.Position = UDim2.new(0, 10, 1, -12)
paint(bar, "BackgroundColor3", "bg")
bar.PlaceholderText = prefix .. "comando"
paint(bar, "PlaceholderColor3", "sub")
bar.Text = ""
bar.ClearTextOnFocus = true
paint(bar, "TextColor3", "text")
bar.Font = Enum.Font.Gotham
bar.TextSize = 14
bar.Parent = gui
addScale(bar)
Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 8)

bar.FocusLost:Connect(function(enter)
	if not enter then return end
	local t = bar.Text
	bar.Text = ""
	if t == "" then return end
	if t:sub(1, #prefix) ~= prefix then t = prefix .. t end
	run(t)
end)

refreshRows()

-- eventos
setConn("chat", lp.Chatted:Connect(run))

setConn("key", UIS.InputBegan:Connect(function(input, gp)
	if not gp and input.KeyCode == Enum.KeyCode.Semicolon then
		task.spawn(function()
			bar:CaptureFocus()
			task.wait()
			bar.Text = ""
		end)
	end
end))

setConn("char", lp.CharacterAdded:Connect(function(char)
	stopFly()
	local hum = char:WaitForChild("Humanoid", 10)
	if not hum then return end
	if state.god then bindGod() end
	if state.noragdoll then applyNoRagdoll(true) end
end))

_G.AdminCleanup = function()
	stopFly()
	unspin()
	setNoclip(false)
	setEsp(false)
	setXray(false)
	stopFps()
	restoreLight()
	for _, c in pairs(conns) do c:Disconnect() end
	conns = {}
	gui:Destroy()
	_G.AdminCleanup = nil
end

showCmds()
notify("admin carregado - prefixo " .. prefix)
