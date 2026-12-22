--[[
	HubMenu  -  LocalScript
	Put in: StarterPlayer > StarterPlayerScripts   (a plain LocalScript)

	UI only. Every control just fires a callback you provide; the demo at the
	bottom of the file shows how to add tabs, sections and controls.

	Window features
	  - Drag by the header, resize with the bottom-right grip
	  - X button minimizes to a small pill, click the pill to reopen
	  - Pill is draggable too
	  - Search box filters the controls on the current tab
	  - Collapsible sections, two columns
	  - RightControl toggles the whole menu
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")

local player = Players.LocalPlayer

------------------------------------------------------------------------
-- Theme
------------------------------------------------------------------------
local C = {
	Window   = Color3.fromRGB(16, 20, 30),
	Sidebar  = Color3.fromRGB(14, 17, 26),
	Panel    = Color3.fromRGB(22, 28, 41),
	Row      = Color3.fromRGB(28, 36, 52),
	Stroke   = Color3.fromRGB(44, 56, 78),
	Text     = Color3.fromRGB(236, 240, 248),
	SubText  = Color3.fromRGB(140, 152, 175),
	Accent   = Color3.fromRGB(236, 64, 92),
	AccentDk = Color3.fromRGB(70, 30, 44),
	Off      = Color3.fromRGB(38, 48, 68),
}
local FONT, FONT_BOLD = Enum.Font.Gotham, Enum.Font.GothamBold

------------------------------------------------------------------------
-- Helpers
------------------------------------------------------------------------
local function create(class, props, children)
	local inst = Instance.new(class)
	local parent
	for k, v in pairs(props or {}) do
		if k == "Parent" then parent = v else inst[k] = v end
	end
	for _, child in ipairs(children or {}) do child.Parent = inst end
	inst.Parent = parent
	return inst
end

local function corner(r) return create("UICorner", { CornerRadius = UDim.new(0, r) }) end
local function stroke(color, t, tr)
	return create("UIStroke", { Color = color or C.Stroke, Thickness = t or 1, Transparency = tr or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border })
end
local function padding(l, t, r, b)
	return create("UIPadding", { PaddingLeft = UDim.new(0, l), PaddingTop = UDim.new(0, t),
		PaddingRight = UDim.new(0, r), PaddingBottom = UDim.new(0, b) })
end
local function list(pad, dir)
	return create("UIListLayout", { Padding = UDim.new(0, pad or 0), SortOrder = Enum.SortOrder.LayoutOrder,
		FillDirection = dir or Enum.FillDirection.Vertical })
end
local function tween(obj, t, props)
	TweenService:Create(obj, TweenInfo.new(t, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props):Play()
end
local function label(props)
	local p = { BackgroundTransparency = 1, Font = FONT, TextSize = 13, TextColor3 = C.Text,
		TextXAlignment = Enum.TextXAlignment.Left }
	for k, v in pairs(props) do p[k] = v end
	return create("TextLabel", p)
end

local function isPress(i)
	return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch
end
local function isMove(i)
	return i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch
end

-- Drag `target` by grabbing `handle`. onClick fires if released without moving.
local function makeDraggable(handle, target, onClick)
	local dragging, moved, startMouse, startPos = false, false, nil, nil
	handle.InputBegan:Connect(function(input)
		if isPress(input) then
			dragging, moved = true, false
			startMouse, startPos = input.Position, target.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
					if not moved and onClick then onClick() end
				end
			end)
		end
	end)
	UIS.InputChanged:Connect(function(input)
		if dragging and isMove(input) then
			local d = input.Position - startMouse
			if d.Magnitude > 5 then moved = true end
			if moved then
				target.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
					startPos.Y.Scale, startPos.Y.Offset + d.Y)
			end
		end
	end)
end

------------------------------------------------------------------------
-- Library
------------------------------------------------------------------------
local Section = {}
Section.__index = Section
local Tab = {}
Tab.__index = Tab
local Hub = {}
Hub.__index = Hub

-- Choose a GUI container that works across common executor environments.
-- Prefer hidden UI containers when exposed; otherwise use CoreGui or PlayerGui.
local function getGuiParent()
	local candidates = {}

	local ok, hidden = pcall(function()
		if type(gethui) == "function" then return gethui() end
		return nil
	end)
	if ok and typeof(hidden) == "Instance" then table.insert(candidates, hidden) end

	ok, hidden = pcall(function()
		if type(get_hidden_gui) == "function" then return get_hidden_gui() end
		return nil
	end)
	if ok and typeof(hidden) == "Instance" then table.insert(candidates, hidden) end

	ok, hidden = pcall(function() return game:GetService("CoreGui") end)
	if ok and typeof(hidden) == "Instance" then table.insert(candidates, hidden) end

	local playerGui = player:WaitForChild("PlayerGui", 10)
	if playerGui then table.insert(candidates, playerGui) end

	for _, candidate in ipairs(candidates) do
		local success = pcall(function()
			local test = Instance.new("ScreenGui")
			test.Parent = candidate
			test:Destroy()
		end)
		if success then return candidate end
	end

	error("Unable to find a GUI parent. Try running the script after your character has loaded.")
end

function Hub.new(title, subtitle)
	local self = setmetatable({ tabs = {}, activeTab = nil }, Hub)

	local gui = create("ScreenGui", {
		Name = "ZestoHub", ResetOnSpawn = false, IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 50,
		Parent = getGuiParent(),
	})
	self.gui = gui

	-- Window ----------------------------------------------------------
	local window = create("Frame", {
		Name = "Window", Size = UDim2.fromOffset(580, 350), AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = C.Window, BorderSizePixel = 0,
		ClipsDescendants = true, Parent = gui,
	}, { corner(12), stroke(C.Stroke, 1) })
	local scale = create("UIScale", { Scale = 1, Parent = window })
	self.window = window

	-- Keep the menu inside the usable screen area on phones and tablets.
	local function fitWindow()
		local camera = workspace.CurrentCamera
		if not camera then return end
		local viewport = camera.ViewportSize
		local fit = math.min(1, (viewport.X * 0.96) / 580, (viewport.Y * 0.94) / 350)
		scale.Scale = math.clamp(fit, 0.5, 1)
	end
	fitWindow()
	if workspace.CurrentCamera then
		workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(fitWindow)
	end
	workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
		if workspace.CurrentCamera then
			workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(fitWindow)
			fitWindow()
		end
	end)

	-- Sidebar
	local sidebar = create("Frame", {
		Size = UDim2.new(0, 160, 1, 0), BackgroundColor3 = C.Sidebar, BorderSizePixel = 0, Parent = window,
	})
	create("Frame", { Size = UDim2.new(0, 1, 1, 0), Position = UDim2.new(1, -1, 0, 0),
		BackgroundColor3 = C.Stroke, BorderSizePixel = 0, Parent = sidebar })

	local logo = create("Frame", { Size = UDim2.fromOffset(34, 34), Position = UDim2.fromOffset(12, 12),
		BackgroundColor3 = C.Accent, Parent = sidebar }, { corner(9) })
	label({ Size = UDim2.fromScale(1, 1), Text = string.upper(string.sub(title, 1, 1)), Font = FONT_BOLD,
		TextSize = 18, TextXAlignment = Enum.TextXAlignment.Center, Parent = logo })
	label({ Position = UDim2.fromOffset(54, 11), Size = UDim2.new(1, -62, 0, 18), Text = title,
		Font = FONT_BOLD, TextSize = 15, Parent = sidebar })
	label({ Position = UDim2.fromOffset(54, 29), Size = UDim2.new(1, -62, 0, 16), Text = subtitle or "",
		TextSize = 11, TextColor3 = C.SubText, TextTruncate = Enum.TextTruncate.AtEnd, Parent = sidebar })

	local searchBox = create("TextBox", {
		Position = UDim2.fromOffset(10, 58), Size = UDim2.new(1, -20, 0, 30), BackgroundColor3 = C.Panel,
		Text = "", PlaceholderText = "Search", PlaceholderColor3 = C.SubText, TextColor3 = C.Text,
		Font = FONT, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = false,
		Parent = sidebar,
	}, { corner(8), stroke(C.Stroke, 1), padding(10, 0, 8, 0) })

	local tabList = create("ScrollingFrame", {
		Position = UDim2.fromOffset(0, 98), Size = UDim2.new(1, 0, 1, -124), BackgroundTransparency = 1,
		BorderSizePixel = 0, ScrollBarThickness = 0, CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = sidebar,
	}, { list(4), padding(8, 0, 8, 0) })
	self.tabList = tabList

	-- Small Coming Soon label on the left sidebar, above the version text.
	label({ Position = UDim2.new(0, 12, 1, -48), Size = UDim2.new(1, -24, 0, 16),
		Text = "COMING SOON", Font = FONT_BOLD, TextSize = 10, TextColor3 = C.Accent,
		TextXAlignment = Enum.TextXAlignment.Left, Parent = sidebar })
	label({ Position = UDim2.new(0, 12, 1, -22), Size = UDim2.fromOffset(80, 16), Text = "v1.0",
		TextSize = 11, TextColor3 = C.SubText, Parent = sidebar })

	-- Header
	local header = create("Frame", {
		Position = UDim2.fromOffset(160, 0), Size = UDim2.new(1, -160, 0, 58), BackgroundTransparency = 1,
		Parent = window,
	})
	local headerTitle = label({ Position = UDim2.fromOffset(18, 10), Size = UDim2.new(1, -80, 0, 22),
		Text = "", Font = FONT_BOLD, TextSize = 20, Parent = header })
	local headerSub = label({ Position = UDim2.fromOffset(18, 33), Size = UDim2.new(1, -80, 0, 16),
		Text = "", TextSize = 12, TextColor3 = C.SubText, Parent = header })
	self.headerTitle, self.headerSub = headerTitle, headerSub

	local closeBtn = create("TextButton", {
		Size = UDim2.fromOffset(34, 34), Position = UDim2.new(1, -46, 0, 12), BackgroundColor3 = C.Panel,
		Text = "X", Font = FONT_BOLD, TextSize = 14, TextColor3 = C.Text, AutoButtonColor = false,
		Parent = header,
	}, { corner(8), stroke(C.Stroke, 1) })
	closeBtn.MouseEnter:Connect(function() tween(closeBtn, 0.12, { BackgroundColor3 = C.AccentDk }) end)
	closeBtn.MouseLeave:Connect(function() tween(closeBtn, 0.12, { BackgroundColor3 = C.Panel }) end)

	create("Frame", { Position = UDim2.fromOffset(160 + 14, 58), Size = UDim2.new(1, -188, 0, 1),
		BackgroundColor3 = C.Stroke, BorderSizePixel = 0, Parent = window })

	-- Pages container
	self.pages = create("Frame", {
		Position = UDim2.fromOffset(160, 64), Size = UDim2.new(1, -160, 1, -64),
		BackgroundTransparency = 1, Parent = window,
	})

	-- Resize grip
	local grip = create("TextButton", {
		Size = UDim2.fromOffset(22, 22), Position = UDim2.new(1, -24, 1, -24), BackgroundColor3 = C.Panel,
		Text = "", AutoButtonColor = false, ZIndex = 5, Parent = window,
	}, { corner(6) })
	for i = 0, 2 do
		for j = 0, i do
			create("Frame", { Size = UDim2.fromOffset(2, 2), BackgroundColor3 = C.SubText, BorderSizePixel = 0,
				Position = UDim2.fromOffset(15 - j * 4, 5 + i * 4),
				ZIndex = 6, Parent = grip }, { corner(1) })
		end
	end
	do
		local resizing, startMouse, startSize = false, nil, nil
		grip.InputBegan:Connect(function(input)
			if isPress(input) then
				resizing, startMouse, startSize = true, input.Position, window.AbsoluteSize
				input.Changed:Connect(function()
					if input.UserInputState == Enum.UserInputState.End then resizing = false end
				end)
			end
		end)
		UIS.InputChanged:Connect(function(input)
			if resizing and isMove(input) then
				local d = input.Position - startMouse
				window.Size = UDim2.fromOffset(math.max(420, startSize.X + d.X), math.max(280, startSize.Y + d.Y))
			end
		end)
	end

	-- Minimized pill ---------------------------------------------------
	local pill = create("Frame", {
		Name = "Pill", Size = UDim2.fromOffset(150, 38), Position = UDim2.fromOffset(60, 70),
		BackgroundColor3 = C.Window, Visible = false, Parent = gui,
	}, { corner(10), stroke(C.Stroke, 1) })
	local pillLogo = create("Frame", { Size = UDim2.fromOffset(24, 24), Position = UDim2.fromOffset(8, 7),
		BackgroundColor3 = C.Accent, Parent = pill }, { corner(7) })
	label({ Size = UDim2.fromScale(1, 1), Text = string.upper(string.sub(title, 1, 1)), Font = FONT_BOLD,
		TextSize = 13, TextXAlignment = Enum.TextXAlignment.Center, Parent = pillLogo })
	label({ Position = UDim2.fromOffset(40, 0), Size = UDim2.new(1, -84, 1, 0), Text = title, Font = FONT_BOLD,
		TextSize = 14, TextTruncate = Enum.TextTruncate.AtEnd, Parent = pill })
	local chev = create("Frame", { Size = UDim2.fromOffset(26, 26), Position = UDim2.new(1, -34, 0, 6),
		BackgroundColor3 = C.Panel, Parent = pill }, { corner(13) })
	label({ Size = UDim2.fromScale(1, 1), Text = ">", Font = FONT_BOLD, TextSize = 13, Rotation = 90,
		TextXAlignment = Enum.TextXAlignment.Center, Parent = chev })
	local pillHit = create("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
		Text = "", ZIndex = 5, Parent = pill })
	self.pill = pill

	-- Show / hide -------------------------------------------------------
	function self:Minimize()
		if not window.Visible then return end
		tween(scale, 0.15, { Scale = 0.92 })
		task.delay(0.12, function()
			window.Visible = false
			pill.Visible = true
		end)
	end
	function self:Restore()
		pill.Visible = false
		scale.Scale = 0.92
		window.Visible = true
		tween(scale, 0.15, { Scale = 1 })
	end
	function self:Toggle()
		if window.Visible then self:Minimize() else self:Restore() end
	end

	closeBtn.MouseButton1Click:Connect(function() self:Minimize() end)
	makeDraggable(header, window)
	makeDraggable(pillHit, pill, function() self:Restore() end)

	UIS.InputBegan:Connect(function(input, processed)
		if not processed and input.KeyCode == Enum.KeyCode.RightControl then self:Toggle() end
	end)

	-- Search ------------------------------------------------------------
	searchBox:GetPropertyChangedSignal("Text"):Connect(function()
		if self.activeTab then self.activeTab:_filter(searchBox.Text) end
	end)
	self.searchBox = searchBox

	return self
end

function Hub:AddTab(name, subtitle)
	local tab = setmetatable({ hub = self, name = name, subtitle = subtitle or "", elements = {} }, Tab)

	local btn = create("TextButton", {
		Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = C.Row, BackgroundTransparency = 1,
		Text = "", AutoButtonColor = false, Parent = self.tabList,
	}, { corner(8) })
	local bar = create("Frame", { Size = UDim2.fromOffset(3, 18), Position = UDim2.new(0, 2, 0.5, -9),
		BackgroundColor3 = C.Accent, BackgroundTransparency = 1, Parent = btn }, { corner(2) })
	local txt = label({ Position = UDim2.fromOffset(16, 0), Size = UDim2.new(1, -20, 1, 0), Text = name,
		Font = FONT_BOLD, TextColor3 = C.SubText, Parent = btn })

	local page = create("ScrollingFrame", {
		Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false,
		ScrollBarThickness = 3, ScrollBarImageColor3 = C.Stroke, CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = self.pages,
	}, { padding(14, 6, 14, 30), list(10, Enum.FillDirection.Horizontal) })

	local function column()
		return create("Frame", { Size = UDim2.new(0.5, -5, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
			BackgroundTransparency = 1, Parent = page }, { list(10) })
	end
	tab.columns = { column(), column() }
	tab.button, tab.bar, tab.text, tab.page = btn, bar, txt, page

	btn.MouseButton1Click:Connect(function() self:SelectTab(tab) end)
	btn.MouseEnter:Connect(function()
		if self.activeTab ~= tab then tween(btn, 0.12, { BackgroundTransparency = 0.6 }) end
	end)
	btn.MouseLeave:Connect(function()
		if self.activeTab ~= tab then tween(btn, 0.12, { BackgroundTransparency = 1 }) end
	end)

	table.insert(self.tabs, tab)
	if not self.activeTab then self:SelectTab(tab) end
	return tab
end

function Hub:SelectTab(tab)
	for _, t in ipairs(self.tabs) do
		local on = t == tab
		t.page.Visible = on
		tween(t.button, 0.15, { BackgroundTransparency = on and 0 or 1 })
		tween(t.bar, 0.15, { BackgroundTransparency = on and 0 or 1 })
		tween(t.text, 0.15, { TextColor3 = on and C.Text or C.SubText })
	end
	self.activeTab = tab
	self.headerTitle.Text = tab.name
	self.headerSub.Text = tab.subtitle
	tab:_filter(self.searchBox.Text)
end

function Tab:_filter(query)
	query = string.lower(query or "")
	for _, e in ipairs(self.elements) do
		e.frame.Visible = query == "" or string.find(string.lower(e.name), query, 1, true) ~= nil
	end
end

-- side: 1 = left column, 2 = right column
function Tab:AddSection(title, side)
	local sec = setmetatable({ tab = self }, Section)

	local frame = create("Frame", {
		Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = C.Panel,
		Parent = self.columns[side or 1],
	}, { corner(10), stroke(C.Stroke, 1), list(0) })

	local head = create("TextButton", { Size = UDim2.new(1, 0, 0, 38), BackgroundTransparency = 1,
		Text = "", AutoButtonColor = false, LayoutOrder = 1, Parent = frame })
	label({ Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -44, 1, 0), Text = title,
		Font = FONT_BOLD, TextSize = 14, Parent = head })
	local arrow = label({ Position = UDim2.new(1, -30, 0, 0), Size = UDim2.fromOffset(18, 38), Text = ">",
		Font = FONT_BOLD, TextColor3 = C.SubText, Rotation = 90, TextXAlignment = Enum.TextXAlignment.Center,
		Parent = head })

	local content = create("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1, LayoutOrder = 2, Parent = frame }, { list(8), padding(12, 2, 12, 12) })

	local open = true
	head.MouseButton1Click:Connect(function()
		open = not open
		content.Visible = open
		tween(arrow, 0.15, { Rotation = open and 90 or 0 })
	end)

	sec.frame, sec.content = frame, content
	return sec
end

function Section:_row(name, height)
	local row = create("Frame", { Size = UDim2.new(1, 0, 0, height), BackgroundTransparency = 1,
		Parent = self.content })
	table.insert(self.tab.elements, { frame = row, name = name })
	return row
end

function Section:AddLabel(text)
	local row = self:_row(text, 18)
	local lbl = label({ Size = UDim2.fromScale(1, 1), Text = text, TextSize = 12, TextColor3 = C.SubText, Parent = row })
	return lbl
end

function Section:AddToggle(name, default, callback)
	local row = self:_row(name, 28)
	label({ Size = UDim2.new(1, -56, 1, 0), Text = name, Parent = row })

	local track = create("TextButton", { Size = UDim2.fromOffset(44, 22), Position = UDim2.new(1, -44, 0.5, -11),
		BackgroundColor3 = C.Off, Text = "", AutoButtonColor = false, Parent = row }, { corner(11) })
	local knob = create("Frame", { Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(3, 3),
		BackgroundColor3 = Color3.new(1, 1, 1), Parent = track }, { corner(8) })

	local state = default and true or false
	local function render(animate)
		local t = animate and 0.15 or 0
		tween(track, t, { BackgroundColor3 = state and C.Accent or C.Off })
		tween(knob, t, { Position = state and UDim2.fromOffset(25, 3) or UDim2.fromOffset(3, 3) })
	end
	render(false)

	local api = {}
	function api:Set(v, silent)
		state = v and true or false
		render(true)
		if not silent and callback then task.spawn(callback, state) end
	end
	function api:Get() return state end
	track.MouseButton1Click:Connect(function() api:Set(not state) end)
	return api
end

function Section:AddSlider(name, min, max, default, callback)
	local row = self:_row(name, 44)
	label({ Size = UDim2.new(1, -50, 0, 18), Text = name, Parent = row })
	local valueLabel = label({ Position = UDim2.new(1, -48, 0, 0), Size = UDim2.fromOffset(48, 18), Text = "",
		TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = C.SubText, Parent = row })

	local hit = create("TextButton", { Position = UDim2.fromOffset(0, 22), Size = UDim2.new(1, 0, 0, 20),
		BackgroundTransparency = 1, Text = "", AutoButtonColor = false, Parent = row })
	local bar = create("Frame", { Size = UDim2.new(1, 0, 0, 6), Position = UDim2.new(0, 0, 0.5, -3),
		BackgroundColor3 = C.Off, Parent = hit }, { corner(3) })
	local fill = create("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = C.Accent, Parent = bar },
		{ corner(3) })
	local knob = create("Frame", { Size = UDim2.fromOffset(16, 16), AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0, 0.5), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 2, Parent = bar },
		{ corner(8) })

	local value = default
	local api = {}
	function api:Set(v, silent)
		v = math.clamp(math.floor(v + 0.5), min, max)
		value = v
		local a = (v - min) / (max - min)
		fill.Size = UDim2.fromScale(a, 1)
		knob.Position = UDim2.fromScale(a, 0.5)
		valueLabel.Text = tostring(v)
		if not silent and callback then task.spawn(callback, v) end
	end
	function api:Get() return value end
	api:Set(default, true)

	local dragging = false
	local function fromX(x)
		local a = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
		api:Set(min + (max - min) * a)
	end
	hit.InputBegan:Connect(function(input)
		if isPress(input) then dragging = true; fromX(input.Position.X) end
	end)
	UIS.InputChanged:Connect(function(input)
		if dragging and isMove(input) then fromX(input.Position.X) end
	end)
	UIS.InputEnded:Connect(function(input)
		if isPress(input) then dragging = false end
	end)
	return api
end

function Section:AddDropdown(name, options, default, callback)
	local row = self:_row(name, 30)
	row.AutomaticSize = Enum.AutomaticSize.Y
	row.Size = UDim2.new(1, 0, 0, 30)

	label({ Size = UDim2.new(0.45, 0, 0, 30), Text = name, TextWrapped = true, Parent = row })
	local btn = create("TextButton", { Size = UDim2.new(0.55, -4, 0, 30), Position = UDim2.new(0.45, 4, 0, 0),
		BackgroundColor3 = C.Row, Text = "", AutoButtonColor = false, Parent = row }, { corner(8), stroke(C.Stroke, 1) })
	local selLabel = label({ Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -30, 1, 0),
		Text = default or options[1], TextTruncate = Enum.TextTruncate.AtEnd, Parent = btn })
	local arrow = label({ Position = UDim2.new(1, -22, 0, 0), Size = UDim2.fromOffset(14, 30), Text = ">",
		Font = FONT_BOLD, TextColor3 = C.SubText, Rotation = 90, TextXAlignment = Enum.TextXAlignment.Center,
		Parent = btn })

	local menu = create("Frame", { Position = UDim2.new(0, 0, 0, 34), Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = C.Row, Visible = false, Parent = row },
		{ corner(8), stroke(C.Stroke, 1), list(0), padding(4, 4, 4, 4) })
	-- keep row tall enough when the menu is open
	local spacer = create("Frame", { Size = UDim2.new(1, 0, 0, 0), Position = UDim2.fromOffset(0, 30),
		BackgroundTransparency = 1, Parent = row })

	local selected = default or options[1]
	local api = {}
	function api:Get() return selected end
	function api:Set(v, silent)
		selected = v
		selLabel.Text = v
		if not silent and callback then task.spawn(callback, v) end
	end

	for _, opt in ipairs(options) do
		local o = create("TextButton", { Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1,
			Text = opt, Font = FONT, TextSize = 13, TextColor3 = C.Text, AutoButtonColor = false,
			Parent = menu }, { corner(6) })
		o.MouseEnter:Connect(function() o.BackgroundTransparency = 0.7; o.BackgroundColor3 = C.Accent end)
		o.MouseLeave:Connect(function() o.BackgroundTransparency = 1 end)
		o.MouseButton1Click:Connect(function()
			api:Set(opt)
			menu.Visible = false
			spacer.Size = UDim2.new()
			tween(arrow, 0.12, { Rotation = 90 })
		end)
	end

	btn.MouseButton1Click:Connect(function()
		menu.Visible = not menu.Visible
		spacer.Size = menu.Visible and UDim2.new(1, 0, 0, #options * 26 + 12) or UDim2.new()
		tween(arrow, 0.12, { Rotation = menu.Visible and -90 or 90 })
	end)
	return api
end

function Section:AddButton(name, buttonText, callback)
	local row = self:_row(name, 30)
	label({ Size = UDim2.new(1, -90, 1, 0), Text = name, Parent = row })
	local b = create("TextButton", { Size = UDim2.fromOffset(78, 28), Position = UDim2.new(1, -78, 0.5, -14),
		BackgroundColor3 = C.Row, Text = buttonText or "Run", Font = FONT_BOLD, TextSize = 12,
		TextColor3 = C.Text, AutoButtonColor = false, Parent = row }, { corner(8), stroke(C.Stroke, 1) })
	b.MouseEnter:Connect(function() tween(b, 0.12, { BackgroundColor3 = C.AccentDk }) end)
	b.MouseLeave:Connect(function() tween(b, 0.12, { BackgroundColor3 = C.Row }) end)
	b.MouseButton1Click:Connect(function() if callback then task.spawn(callback) end end)
end

-- Row of selectable cards, like the style picker in the video
function Section:AddChoice(name, options, default, callback)
	local row = self:_row(name, 64)
	local holder = create("Frame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Parent = row },
		{ list(6, Enum.FillDirection.Horizontal) })
	local n = #options
	local buttons = {}
	local selected = default or options[1]
	local api = {}

	local function render()
		for opt, b in pairs(buttons) do
			local on = opt == selected
			tween(b, 0.12, { BackgroundColor3 = on and C.AccentDk or C.Row })
			b.UIStroke.Color = on and C.Accent or C.Stroke
		end
	end
	function api:Get() return selected end
	function api:Set(v, silent)
		selected = v
		render()
		if not silent and callback then task.spawn(callback, v) end
	end

	for _, opt in ipairs(options) do
		local b = create("TextButton", {
			Size = UDim2.new(1 / n, -6 * (n - 1) / n, 1, 0), BackgroundColor3 = C.Row, Text = opt,
			Font = FONT, TextSize = 11, TextColor3 = C.Text, AutoButtonColor = false, Parent = holder,
		}, { corner(8), stroke(C.Stroke, 1) })
		buttons[opt] = b
		b.MouseButton1Click:Connect(function() api:Set(opt) end)
	end
	render()
	return api
end

------------------------------------------------------------------------
-- AutoFarm only: the template tabs (Main, Visuals, Player, Settings) are removed.
local hub = Hub.new("Zesto Hub", "Auto farm controls")


-- AutoFarm tab
------------------------------------------------------------------------
local autoFarmTab = hub:AddTab("Auto Farm", "Coin collection controls")

local farmSection = autoFarmTab:AddSection("Auto Farm", 1)
local farmStatus = farmSection:AddLabel("Status: OFF")
local collectedLabel = farmSection:AddLabel("Collected: 0")
local timerLabel = farmSection:AddLabel("Time Active: 0s")
local rateLabel = farmSection:AddLabel("Estimated Coins/Hour: 0")

local comingSoonSection = autoFarmTab:AddSection("Coming Soon", 2)
comingSoonSection:AddLabel("Coming Soon")
farmSection:AddToggle("Return to Lobby at 50 / Bag Full", true, function(enabled)
    autoReturnToLobby = enabled
end)

local farmActive = false
local antiAFKEnabled = false
local farmSpeed = 15
local collected = 0
local farmStartTime = 0
local visitedCoins = {}
local autoReturnToLobby = true
local returnTriggered = false
local currentCharacter = player.Character or player.CharacterAdded:Wait()
local currentRoot = currentCharacter:WaitForChild("HumanoidRootPart")

local collectSound = Instance.new("Sound")
collectSound.SoundId = "rbxassetid://12221967"
collectSound.Volume = 1
collectSound.Parent = currentRoot

player.CharacterAdded:Connect(function(character)
    currentCharacter = character
    currentRoot = character:WaitForChild("HumanoidRootPart")
    collectSound.Parent = currentRoot
    visitedCoins = {}
end)

local function updateFarmStats()
    local elapsed = math.max(0, tick() - farmStartTime)
    timerLabel.Text = "Time Active: " .. math.floor(elapsed) .. "s"
    local rate = elapsed > 0 and math.floor((collected / elapsed) * 3600) or 0
    rateLabel.Text = "Estimated Coins/Hour: " .. rate
end

-- Find a clearly named Lobby destination in the current game world.
local function findLobbyCFrame()
    local preferredNames = {"LobbySpawn", "LobbySpawnLocation", "Lobby", "LobbyPoint"}
    for _, wanted in ipairs(preferredNames) do
        for _, object in ipairs(workspace:GetDescendants()) do
            if string.lower(object.Name) == string.lower(wanted) then
                if object:IsA("BasePart") then
                    return object.CFrame
                elseif object:IsA("Model") then
                    local part = object.PrimaryPart or object:FindFirstChildWhichIsA("BasePart", true)
                    if part then return part.CFrame end
                end
            end
        end
    end
    return nil
end

-- Some games expose the full-bag state as text in PlayerGui.
local function isCoinBagFull()
    local playerGui = player:FindFirstChildOfClass("PlayerGui")
    if not playerGui then return false end
    for _, object in ipairs(playerGui:GetDescendants()) do
        if object:IsA("TextLabel") or object:IsA("TextButton") or object:IsA("TextBox") then
            local message = string.lower(object.Text or "")
            if string.find(message, "coin bag full", 1, true) then
                return true
            end
        end
    end
    return false
end

local function returnToLobby(reason)
    if returnTriggered then return end
    returnTriggered = true
    farmActive = false
    farmStatus.Text = "Status: Returning to Lobby (" .. reason .. ")"

    local lobbyCFrame = findLobbyCFrame()
    if currentRoot and currentRoot.Parent and lobbyCFrame then
        currentRoot.CFrame = lobbyCFrame + Vector3.new(0, 4, 0)
        farmStatus.Text = "Status: Lobby reached - Auto Farm OFF"
    else
        farmStatus.Text = "Status: Auto Farm OFF - Lobby spawn not found"
    end
end

local function flyTo(position, speed)
    if not currentRoot or not currentRoot.Parent then return false end

    local distance = (position - currentRoot.Position).Magnitude
    if distance <= 0.1 then return true end

    local tweenInfo = TweenInfo.new(distance / math.max(speed, 1), Enum.EasingStyle.Linear)
    local movement = TweenService:Create(currentRoot, tweenInfo, {
        CFrame = CFrame.new(position)
    })
    movement:Play()

    local completed = false
    local connection
    connection = movement.Completed:Connect(function()
        completed = true
        if connection then connection:Disconnect() end
    end)

    while farmActive and not completed do
        task.wait()
    end

    if not farmActive then
        movement:Cancel()
        return false
    end
    return true
end

farmSection:AddSlider("Tween Speed", 10, 25, 15, function(value)
    farmSpeed = value
end)

farmSection:AddToggle("Anti-AFK", false, function(enabled)
    antiAFKEnabled = enabled
end)

player.Idled:Connect(function()
    if antiAFKEnabled then
        VirtualUser:Button2Down(Vector2.new(0, 0), workspace.CurrentCamera.CFrame)
        task.wait(1)
        VirtualUser:Button2Up(Vector2.new(0, 0), workspace.CurrentCamera.CFrame)
    end
end)

RunService.Stepped:Connect(function()
    if farmActive and currentCharacter then
        for _, object in ipairs(currentCharacter:GetDescendants()) do
            if object:IsA("BasePart") then
                object.CanCollide = false
            end
        end
    end
end)

farmSection:AddButton("Reset Counter", "Reset", function()
    collected = 0
    farmStartTime = tick()
    collectedLabel.Text = "Collected: 0"
    timerLabel.Text = "Time Active: 0s"
    rateLabel.Text = "Estimated Coins/Hour: 0"
end)

farmSection:AddToggle("Enable Auto Farm", false, function(enabled)
    farmActive = enabled
    farmStatus.Text = enabled and "Status: ON" or "Status: OFF"

    if not enabled then return end

    returnTriggered = false
    collected = 0
    farmStartTime = tick()
    visitedCoins = {}
    collectedLabel.Text = "Collected: 0"

    task.spawn(function()
        while farmActive do
            updateFarmStats()
            if autoReturnToLobby and isCoinBagFull() then
                returnToLobby("Coin Bag Full!")
                break
            end
            task.wait(0.25)
        end
    end)

    task.spawn(function()
        while farmActive do
            currentCharacter = player.Character or player.CharacterAdded:Wait()
            currentRoot = currentCharacter:FindFirstChild("HumanoidRootPart")

            if currentRoot then
                local nearestCoin
                local nearestDistance = math.huge

                for _, object in ipairs(workspace:GetDescendants()) do
                    if object:IsA("BasePart") and object.Name == "Coin_Server"
                        and not visitedCoins[object] then
                        local distance = (object.Position - currentRoot.Position).Magnitude
                        if distance < nearestDistance and distance < 250 then
                            nearestCoin = object
                            nearestDistance = distance
                        end
                    end
                end

                if nearestCoin and nearestCoin.Parent and nearestCoin:IsDescendantOf(workspace) then
                    local reached = flyTo(nearestCoin.Position, farmSpeed)
                    if reached and farmActive and nearestCoin.Parent
                        and nearestCoin:IsDescendantOf(workspace) then
                        visitedCoins[nearestCoin] = true
                        collected += 1
                        collectSound:Play()
                        collectedLabel.Text = "Collected: " .. collected
                        if autoReturnToLobby and collected >= 50 then
                            returnToLobby("50 coins")
                            break
                        end
                    end
                end
            end

            task.wait(0.1)
        end
    end)
end)
