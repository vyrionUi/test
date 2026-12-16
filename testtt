local VyrionUI = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/vyrionUi/VyrionUI.luau/refs/heads/main/UIvyrion"
))()

-- Christmas is both the library default and the immediately applied live theme.
pcall(function()
    VyrionUI:SetDefaultTheme("Christmas")
    VyrionUI:SetTheme("Christmas", true)
end)

_G.Setting = _G.Setting or {
    auto_farm = { false, "m_b2" },
    auto_kill_mob_near = { false, "m_b6" },
    auto_kill_all_boss = { false, "m_b9" },
    farm_kill_all_boss = { false, "m_b9" }, -- legacy compatibility
    main_tool = { "Mele", "m_b1" },
    mobdis = { false, "m_b3" },
    distancemob = { 200, "m_b4" },
    distance = { 8, "m_b5" },
    farm_distance = { 9, "farm_distance" }, -- Altura compartida de todos los métodos de farm (excepto Dungeon V2)
    auto_attack = { true, "auto_attack" },     -- M1 automático maestro
    auto_launch_skills = { false, "auto_launch_skills" },                     -- Auto Launch Skills (master)
    skills_combat = { { "Z", "X", "C", "V", "E" }, "skills_combat" },         -- Skills de Combat a lanzar
    skills_fruit  = { { "Z", "X", "C", "V", "E" }, "skills_fruit" },          -- Skills de Fruit a lanzar
    skills_sword  = { { "Z", "X" }, "skills_sword" },                         -- Skills de Sword a lanzar
    conquest = { false, "m_b7" },
    conquesthop = { false, "m_b8" },
    auto_reconnect = { false, "st_b12" },
    material = { "Material : Select", "ib_b1" }, -- Select material Farm
    farmmaterial = { false, "ib_mb" },           -- Start Farm Material
    auto_farm_candies = { false, "ib_candy" },   -- Start Farm Candy's
    dungeon_select = { "Normal", "d_b1" },        -- Dificultad del dungeon (Easy/Normal/Hard)
    dungeon2 = { false, "d_b3" },                 -- Auto Dungeon V2
    dungeon1 = { false, "dungeon1" },             -- Auto Dungeon V1 (TP rápido sobre MOB)
    dodgev2 = { false, "d_b4" },                  -- Auto Dodge V2
    lowheath = { 50 },                            -- % vida para auto-dash (R) dentro del dungeon
    auto_fish = { false, "fish_b1" },             -- Auto Fish toggle
    fish_cframe = { nil, "fish_cf" },             -- CFrame guardado del punto de pesca
    auto_serpent = { false, "f_b4" },             -- Auto Kill Serpent toggle
    serpent_sword = { "" },                       -- Nombre de la espada guardada para la fase de combate
    smart_afk_farming = { false, "smart_afk_farming" }, -- Smart Afk Farming Mode (prioridad de bosses/eventos)
}

_G.Setting.auto_attack = _G.Setting.auto_attack or { true, "auto_attack" }
_G.Setting.auto_launch_skills = _G.Setting.auto_launch_skills or { false, "auto_launch_skills" }
_G.Setting.skills_combat = _G.Setting.skills_combat or { { "Z", "X", "C", "V", "E" }, "skills_combat" }
_G.Setting.skills_fruit  = _G.Setting.skills_fruit  or { { "Z", "X", "C", "V", "E" }, "skills_fruit" }
_G.Setting.skills_sword  = _G.Setting.skills_sword  or { { "Z", "X" }, "skills_sword" }
_G.Setting.farm_distance = _G.Setting.farm_distance or { 9, "farm_distance" }
-- Config Tools Dungeon v1 (solo Auto Dungeon V1): orden de equipado + skills por tool.
_G.Setting.dungeon_tools = _G.Setting.dungeon_tools or { {}, "dungeon_tools" }
_G.Setting.dodgev1 = _G.Setting.dodgev1 or { true, "dodgev1" } -- Dodge de efectos para Auto Dungeon V1
_G.Setting.dungeon_skills_combat = _G.Setting.dungeon_skills_combat or { { "Z", "X", "C", "V", "E" }, "dungeon_skills_combat" }
_G.Setting.dungeon_skills_fruit  = _G.Setting.dungeon_skills_fruit  or { { "Z", "X", "C", "V", "E" }, "dungeon_skills_fruit" }
_G.Setting.dungeon_skills_sword  = _G.Setting.dungeon_skills_sword  or { { "Z", "X" }, "dungeon_skills_sword" }
_G.Setting.smart_afk_farming = _G.Setting.smart_afk_farming or { false, "smart_afk_farming" }
_G.Setting.stat_melee        = _G.Setting.stat_melee        or { false, "stat_melee" }
_G.Setting.stat_defense      = _G.Setting.stat_defense      or { false, "stat_defense" }
_G.Setting.stat_sword        = _G.Setting.stat_sword        or { false, "stat_sword" }
_G.Setting.stat_fruit        = _G.Setting.stat_fruit        or { false, "stat_fruit" }
_G.Setting.auto_buso         = _G.Setting.auto_buso         or { false, "auto_buso" }
_G.Setting.auto_ken          = _G.Setting.auto_ken          or { false, "auto_ken" }
_G.Setting.hide_game_notifs  = _G.Setting.hide_game_notifs  or { false, "hide_game_notifs" }
_G.Setting.auto_skull_king   = _G.Setting.auto_skull_king   or { false, "auto_skull_king" }
_G.Setting.auto_kill_king_samurai = _G.Setting.auto_kill_king_samurai or { false, "auto_kill_king_samurai" }
_G.Setting.auto_kill_ms_mother = _G.Setting.auto_kill_ms_mother or { false, "auto_kill_ms_mother" }
_G.Setting.auto_kill_depth_king = _G.Setting.auto_kill_depth_king or { false, "auto_kill_depth_king" }
_G.Setting.auto_kill_jack_lantern = _G.Setting.auto_kill_jack_lantern or { false, "auto_kill_jack_lantern" }
_G.Setting.auto_second_sea   = _G.Setting.auto_second_sea   or { false, "auto_second_sea" }
_G.Setting.auto_third_sea    = _G.Setting.auto_third_sea    or { false, "auto_third_sea" }
_G.Setting.auto_farm_dragon  = _G.Setting.auto_farm_dragon  or { false, "auto_farm_dragon" }
_G.Setting.dragon_orb_required = _G.Setting.dragon_orb_required or { 10, "dragon_orb_required" }

if type(_) ~= "function" then
    _ = function(flag)
        local setting = _G.Setting[flag]
        return setting and setting[1]
    end
end

if type(__) ~= "function" then
    __ = function(flag, value)
        _G.Setting[flag] = _G.Setting[flag] or {}
        _G.Setting[flag][1] = value
    end
end

local Window = VyrionUI:Window({
    Title = "🎄 VYRION  HUB 🎄",
    -- La librería usa Subtitle como tercer dato de identidad en algunas
    -- variantes de la píldora/loader. No dejarlo ausente evita mostrar "nil".
    Subtitle = "Christmas Edition",
})

local function notifyMissionChanged(modeName, targetName, targetLevel)
    pcall(function()
        Window:Notify({
            Title = "Vyrion Hub | Mission changed",
            Content = string.format("%s: %s lv %s", tostring(modeName), tostring(targetName), tostring(targetLevel)),
            Type = "Info", -- VyrionUI plays its built-in notification sound for Info.
            Icon = "target",
            Duration = 4,
        })
    end)
end

--========================================================--
-- VYRION | NOTIFICACIÓN CON SONIDO NATIVO DE VYRIONUI
-- VyrionUI ya incorpora su propio sonido de notificación
-- (rbxassetid://8784885431, Volume 0.65) y lo dispara internamente
-- en Window:Notify() cuando el Type es "Success", "Warning" o "Error".
-- Para "Info" usamos un Sound propio con el MISMO asset ID para que
-- el comportamiento sea idéntico al resto de notificaciones.
--========================================================--

-- ID oficial de VyrionUI (mismo que usa internamente la librería).
local VYRION_NOTIFY_SOUND_ID = "rbxassetid://8784885431"
local _notifySoundInst = nil

local function _getNotifySoundInst()
    if _notifySoundInst and _notifySoundInst.Parent then
        return _notifySoundInst
    end
    local ok, inst = pcall(function()
        local s = Instance.new("Sound")
        s.Name       = "VyrionHubNotify"
        s.SoundId    = VYRION_NOTIFY_SOUND_ID
        s.Volume     = 0.65  -- mismo volumen que la librería
        s.Parent     = game:GetService("SoundService")
        return s
    end)
    if ok then _notifySoundInst = inst end
    return _notifySoundInst
end
_getNotifySoundInst() -- precrea al arrancar

----------------------------------------------------------
-- Anti-spam de notificaciones del Material tab:
-- solo se dispara una notificación por ventana de tiempo.
----------------------------------------------------------
local NOTIFY_COOLDOWN       = 4   -- segundos entre notificaciones del mismo tipo
local _lastNotifyTime       = 0
local _lastNotifyContent    = ""

-- Toda notificación del hub pasa por aquí: toast + sonido VyrionUI original.
-- Para tipos que VyrionUI no sona por sí mismo (Info), el sonido se dispara manualmente.
local function notifyWithSound(opts)
    pcall(function()
        local t = os.clock()
        local content = tostring(opts.Content or "")
        local typ     = tostring(opts.Type or "Info")

        -- Anti-spam: descarta si el mismo contenido se envió hace menos de NOTIFY_COOLDOWN s.
        if content == _lastNotifyContent and (t - _lastNotifyTime) < NOTIFY_COOLDOWN then
            return
        end
        _lastNotifyTime    = t
        _lastNotifyContent = content

        -- Info no dispara sonido dentro de VyrionUI, así que lo hacemos aquí.
        if typ == "Info" then
            local snd = _getNotifySoundInst()
            if snd then
                snd.TimePosition = 0
                snd:Play()
            end
        end
        -- Success / Warning / Error ya disparan el sonido internamente en VyrionUI.
        Window:Notify(opts)
    end)
end

--========================================================--
-- TABS — VyrionUI ya genera la tab "Home" nativa con perfil,
-- FPS y ping. Solo creamos las nuestras a continuación.
--========================================================--

-- MAIN — farm level y conquista
local Main = Window:Tab({ Title = "Main", Icon = "sword" })

-- Timers compartidos entre la UI de Events y el lector de LocationMarkGUI.
local spawnTimeParagraphs = {}
local getLocationTimerCandidates = nil
local getSeaTimerText = nil

-- EVENTS — los tres mares. En First Sea solo muestra el timer del Serpent;
-- los toggles de eventos siguen siendo exclusivos de Second Sea y Third Sea.
local Events = nil
if game.PlaceId == 4520749081 or game.PlaceId == 6381829480 or game.PlaceId == 15759515082 then
    Events = Window:Tab({ Title = "Sea Events", Icon = "anchor" })
end

-- MATERIAL/ITEM
local MaterialTab = Window:Tab({ Title = "Material/Item", Icon = "package" })
-- Sub tabs (mismo patrón que Fish): Farm Material conserva todo el contenido actual.
local Material = MaterialTab:SubTab({ Title = "Farm Material", Icon = "package" })
local MaterialMelee = MaterialTab:SubTab({ Title = "Auto Get Melee", Icon = "sword" })

-- AUTO GET MELEE | Island Race's
MaterialMelee:Section("Island Race's")
MaterialMelee:Toggle({
    Title    = "Teleport Island Race",
    Flag     = "teleport_island_race",
    Default  = _("teleport_island_race") == true,
    Callback = function(value)
        __("teleport_island_race", value)
    end,
})

-- DUNGEON
local Dungeon = Window:Tab({ Title = "Dungeon", Icon = "shield" })

-- FISH
local Fish = Window:Tab({ Title = "Fish", Icon = "zap" })

-- SERVER — unirse a servidor por código
local Server = Window:Tab({ Title = "Server", Icon = "wifi" })

--========================================================--
-- SERVER | Unirse a servidor por código (Job ID)
-- Migrado de KingGaVY tab "Sever": textbox + botón Join.
-- También incluye Server Hop independiente de Conquest.
--========================================================--
do
    local TeleportService = game:GetService("TeleportService")
    local Players         = game:GetService("Players")

    Server:Section("JOIN SERVER")

    -- Textbox para el Job ID
    local serverCodeInput = ""

    Server:Input({
        Title       = "Server Code (Job ID)",
        Placeholder = "Paste the server code here...",
        Default     = "",
        Callback    = function(value)
            serverCodeInput = tostring(value or ""):gsub("%s+", "")
        end,
    })

    -- Botón JOIN
    Server:Button({
        Title    = "Join Server",
        Callback = function()
            if serverCodeInput == "" then
                notifyWithSound({
                    Title   = "Vyrion Hub | Server",
                    Content = "Enter a server code first!",
                    Type    = "Warning",
                    Icon    = "wifi",
                    Duration = 3,
                })
                return
            end
            notifyWithSound({
                Title   = "Vyrion Hub | Server",
                Content = "Joining server...",
                Type    = "Info",
                Icon    = "wifi",
                Duration = 3,
            })
            pcall(function()
                TeleportService:TeleportToPlaceInstance(
                    game.PlaceId,
                    serverCodeInput,
                    Players.LocalPlayer
                )
            end)
        end,
    })

    Server:Section("CURRENT SERVER")

    -- Info en vivo del servidor
    local liveServerPara = Server:Paragraph({
        Name    = "Server Info",
        Content = "Loading...",
    })

    -- Botón copiar Job ID
    Server:Button({
        Title    = "Copy My Server ID",
        Callback = function()
            pcall(function()
                local jobId = tostring(game.JobId)
                if setclipboard then
                    setclipboard(jobId)
                    notifyWithSound({
                        Title   = "Vyrion Hub | Server",
                        Content = "Server ID copied!",
                        Type    = "Success",
                        Icon    = "copy",
                        Duration = 3,
                    })
                else
                    notifyWithSound({
                        Title   = "Vyrion Hub | Server",
                        Content = "ID: " .. jobId,
                        Type    = "Info",
                        Icon    = "wifi",
                        Duration = 5,
                    })
                end
            end)
        end,
    })

    -- Actualizar info del servidor cada 5 s
    task.spawn(function()
        while task.wait(5) do
            pcall(function()
                local jobId    = tostring(game.JobId)
                local plrList  = Players:GetPlayers()
                local names    = {}
                for _, p in ipairs(plrList) do
                    table.insert(names, p.Name)
                end
                local text = string.format(
                    "Players (%d/%d): %s\nID: %s",
                    #plrList,
                    Players.MaxPlayers,
                    table.concat(names, ", "),
                    jobId:sub(1, 24) .. "..."
                )
                if liveServerPara then liveServerPara:Set(text) end
            end)
        end
    end)

    Server:Section("SERVER HOP")

    Server:Toggle({
        Title    = "Auto Server Hop",
        Flag     = "conquesthop",
        Default  = _("conquesthop") == true,
        Callback = function(value)
            __("conquesthop", value)
            notifyWithSound({
                Title   = "Vyrion Hub | Server",
                Content = value and "Server Hop enabled!" or "Server Hop disabled.",
                Type    = value and "Success" or "Warning",
                Icon    = "refresh-cw",
                Duration = 3,
            })
        end,
    })

    Server:Paragraph({
        Name    = "About Server Hop",
        Content = "Automatically hops to a new server when Conquest ends or no targets are found.",
    })
end

local FarmLevel = {
    ThirdSea = {
        { 4000, 4049, "Mon", "Kill 4 Deep Diver", 1674, 47, 1015 },
        { 4050, 4099, "Boss", "Kill Fugitive", 2888, 35, 993 },
        { 4100, 4149, "Mon", "Kill 4 Deep one Villager", 3299, 316, 671 },
        { 4150, 4199, "Mon", "Kill 6 Fishman Guardian", 1786, 66, 86 },
        { 4200, 4249, "Boss", "Kill The deep one", 2833, 35, 136 },
        { 4250, 4299, "Mon", "Kill Fishman King\'s Guard", 1934, 125, -457 },
        { 4300, 4324, "Mon", "Kill 5 Jungle Gorilla", 4215, 181, 9081 },
        { 4325, 4349, "Mon", "Kill 5 Wilderness Gorilla", 4865, 45, 9876, 4350 },
        { 4350, 4374, "Mon", "Kill 5 Jungle Ape", 5307, 45, 9640 },
        { 4375, 4399, "Boss", "Kill 1 Cyborg Gorilla", 5784, 45, 9463 },
        { 4400, 4449, "Boss", "Kill 1 Ripcurrent Raider", -506, 26, -8673 },
        { 4450, 4499, "Boss", "Kill 1 Tidal Warrior", -73, 96, -8404 },
        { 4500, 4549, "Boss", "Kill 1 Ocean Gladiator", -22, 44, -9066 },
        { 4550, 4599, "Mon", "Kill 4 Deepfire Combatant", -5174, 26, 171 },
        { 4600, 4649, "Boss", "Kill 1 Electro Abyss Warrior", -5230, 22, 964 },
        { 4650, 4699, "Boss", "Kill 1 Inferno Diver", -6044, 54, 467 },
        { 4700, 4749, "Boss", "Kill 1 Tempest Tidebreaker", -7296, 42, 469 },
        { 4750, 4799, "Boss", "Kill 1 Abyssal Swordsman", -8255, 186, 455 },
        { 4800, 4849, "Mon", "Kill 4 Rogue Prisoner", 10931, 78, 478 },
        { 4850, 4874, "Mon", "Kill 4 Prisoner Buccaneer", 11731, 125, 253 },
        { 4875, 4999, "Boss", "Kill 1 Prisoner of Gravity", 12436, 79, 1052 },
        { 5000, 5049, "Mon", "Kill 8 Obsidian Seeker", -7508, 126, 11785 },
        { 5050, 5149, "Mon", "Kill 8 Blackreach Scout", -8385, 50, 12539, 5100 },
        { 5150, 5199, "Boss", "Kill 1 Nightbound Explorer", -8497, 99, 11429 },
        { 5200, 5249, "Mon", "Kill 8 Ruinstep Nomad", -8947, 50, 13103 },
        { 5250, 5299, "Boss", "Kill 1 Ancient Wayfarer", -9066, 79, 11672 },
        { 5300, 5349, "Mon", "Kill 8 Depths Voyager", -10045, 50, 12243 },
        { 5350, 5399, "Boss", "Kill 1 Allosaurus", -10671, 186, 12076 },
        { 5400, math.huge, "Boss", "Kill 1 Spinosaurus", -10733, 176, 10285 },
    },
    SecondSea = {
        { 2250, 2299, "Mon", "Kill 4 Beast Pirates", -4114, 57, 113 },
        { 2300, 2349, "Mon", "Kill 4 Beast Swordman", -4092, 98, -268 },
        { 2350, 2399, "Boss", "Kill 1 Gazelle Man", -4363, 57, 252 },
        { 2400, 2449, "Mon", "Kill 4 Bandit Beast Pirates", -4344, 176, -1015 },
        { 2450, 2499, "Mon", "Kill 4 Powerful Beast Pirates", -4656, 136, -851 },
        { 2500, 2549, "Boss", "Kill 1 Violet Samurai", -4969, 105, -1007 },
        { 2550, 2599, "Boss", "Kill 1 Duke", -5434, 100, -228 },
        { 2600, 2649, "Boss", "Kill 1 Magician", -5048, 105, -154 },
        { 2650, 2699, "Boss", "Kill 1 Kitsune Samurai", -5452, 100, 16 },
        { 2700, 2749, "Mon", "Kill 4 Elite Beast Pirates", -4564, 73, 1380 },
        { 2750, 2799, "Boss", "Kill 1 Bear Man", -4438, 53, 775 },
        { 2800, 2849, "Boss", "Kill 1 Bean", -4018, 68, 904 },
        { 2850, 2899, "Boss", "Kill 1 Meji", -5302, 83, 1163 },
        { 2900, 2949, "Boss", "Kill 1 Petra", -5857, 80, 1308 },
        { 2950, 2999, "Boss", "Kill 1 Kappa", -4853, 109, 1926 },
        { 3000, 3049, "Boss", "Kill 1 Joey", -5287, 57, 2066 },
        { 3050, 3099, "Mon", "Kill 4 Skull Pirates", -6400, 78, 6907 },
        { 3100, 3124, "Boss", "Kill 1 Elite Skeleton", -5926, 98, 7183 },
        { 3125, 3149, "Boss", "Kill 1 Desert Thief", 1575, 53, 1513 },
        { 3150, 3174, "Boss", "Kill 1 Anubis", 1964, 48, 899 },
        { 3175, 3199, "Boss", "Kill 1 Pharaoh", 2048, 49, 1632 },
        { 3200, 3224, "Mon", "Kill 4 Chess Soldiers", -7, 77, 8164 },
        { 3225, 3249, "Boss", "Kill 1 Sunken Vessel", -986, 83, 8169 },
        { 3250, 3274, "Boss", "Kill 1 Biscuit Man", -1375, 202, 8860 },
        { 3275, 3299, "Boss", "Kill 1 Dough Master", 30370, 106, 93598 },
        { 3300, 3324, "Mon", "Kill 4 Azlan", -832, 69, -2860 },
        { 3325, 3399, "Mon", "Kill 4 The Volcano", -152, 173, -3579 },
        { 3400, 3424, "Mon", "Kill 4 Dark Beard Servant", -9156, 94, -4629 },
        { 3425, 3449, "Boss", "Kill 1 Supreme Swordman", -9647, 114, -4483 },
        { 3450, 3499, "Boss", "Kill 1 Sally", -9584, 135, -5374 },
        { 3500, 3524, "Mon", "Kill 5 Vice Admiral", -9993, 87, 421 },
        { 3525, 3549, "Boss", "Kill 1 Pondere", -10142, 100, 1298 },
        { 3550, 3599, "Boss", "Kill 1 Hefty", -10489, 84, 969 },
        { 3600, 3624, "Mon", "Kill 6 Fiore Gladiator", 5450, 133, -2782 },
        { 3625, 3649, "Mon", "Kill 6 Fiore Fighter", 5466, 87, -2559 },
        { 3650, 3674, "Mon", "Kill 7 Fiore Pirate", 6095, 134, -2905 },
        { 3675, 3699, "Boss", "Kill 1 Lomeo", 6487, 72, -2135 },
        { 3700, 3724, "Boss", "Kill 1 Prince Aria", 6785, 150, -3794 },
        { 3725, 3774, "Boss", "Kill 1 Devastate", 7632, 122, -2644 },
        { 3775, 3799, "Boss", "Kill 1 Floffy", 7865, 462, -2529 },
        { 3800, 3849, "Mon", "Kill 4 Dead Troupe", 9716, 93, -4292 },
        { 3850, 3974, "Mon", "Kill 4 Dead Troupe Captain", 10021, 102, -3947 },
        { 3975, math.huge, "Boss", "Kill 1 Ryu", 9927, 86, -4856 },
    },
    FirstSea = {
        { 1, 9, "Mon", "Kill 4 Soldiers", -1860, 50, -4489 },
        { 10, 19, "Mon", "Kill 5 Clown Pirates", -1860, 50, -4489 },
        { 20, 29, "Boss", "Kill 1 Smoky", -2065, 99, -4686 },
        { 30, 49, "Boss", "Kill 1 Tashi", -2270, 109, -4548 },
        { 50, 74, "Mon", "Kill 6 Clown Swordman", -764, 97, -3546 },
        { 75, 99, "Boss", "Kill 1 The Clown", -397, 114, -3436 },
        { 100, 119, "Mon", "Kill 4 Commander", -2122, 92, -2549 },
        { 120, 144, "Boss", "Kill 1 Captain", -2122, 92, -2549 },
        { 145, 179, "Boss", "Kill 1 The Barbaric", -2375, 139, -2419 },
        { 180, 199, "Mon", "Kill 4 Fighter Fishmans", -856, 52, -1422 },
        { 200, 229, "Boss", "Kill 1 Karate Fishman", -856, 52, -1422 },
        { 230, 249, "Boss", "Kill 1 Shark Man", -666, 56, -1493 },
        { 250, 299, "Mon", "Kill 4 Trainer Chef", -4217, 162, -2899 },
        { 300, 349, "Boss", "Kill 1 Dark Leg", -4217, 162, -2899 },
        { 350, 399, "Boss", "Kill 1 Dory", -4217, 162, -2899 },
        { 400, 449, "Mon", "Kill 5 Snow Soldier", -5310, 65, -1275 },
        { 450, 499, "Boss", "Kill 1 King Snow", -5519, 40, -1557 },
        { 500, 524, "Boss", "Kill 1 Little Dear", -5467, 55, -1104 },
        { 525, 574, "Boss", "Kill 1 Candle Man", -2956, 92, -602 }, -- BUG FIX: vive en Monster.Boss, no Monster.Mon
        { 575, 624, "Mon", "Kill 4 Sand Bandit", -2750, 73, -777 },
        { 625, 674, "Boss", "Kill 1 Bomb Man", -2956, 92, -602 },
        { 675, 724, "Mon", "Kill 4 Desert Marauder", -2750, 73, -777 },
        { 725, 799, "Boss", "Kill 1 King of Sand", -3021, 92, -545 },
        { 800, 849, "Mon", "Kill 4 Sky Soldier", -4589, 222, 1151 },
        { 850, 899, "Boss", "Kill 1 Ball Man", -4076, 433, 1344 },
        { 900, 949, "Mon", "Kill 4 Cloud Warrior", -4589, 222, 1151 },
        { 950, 999, "Boss", "Kill 1 Rumble Man", -4836.4, 506.9, 1120.3 },
        { 1000, 1049, "Mon", "Kill 4 Elite Soldiers", 1736.4, 68.2, 911.2 },
        { 1050, 1099, "Mon", "Kill 4 High-class Soldier", 1736.4, 68.2, 911.2 },
        { 1100, 1149, "Boss", "Kill 1 Leader", 1736.4, 68.2, 911.2 },
        { 1150, 1199, "Boss", "Kill 1 Pasta", 1736.4, 68.2, 911.2 },
        { 1200, 1249, "Mon", "Kill 4 Naval personnel", -1308, 69, 2148 },
        { 1250, 1299, "Boss", "Kill 1 Wolf", -1308, 69, 2148 },
        { 1300, 1349, "Boss", "Kill 1 Giraffe", -1204, 69, 2100 },
        { 1350, 1399, "Mon", "Kill 4 Nautical soldier", -1204, 69, 2100 },
        { 1400, 1449, "Mon", "Kill 4 Naval soldier", -1256, 167, 2585 },
        { 1450, 1499, "Boss", "Kill 1 Leo", -1256, 167, 2585 },
        { 1500, 1549, "Mon", "Kill 5 Zombies", -2789, 16, 4188 },
        { 1550, 1599, "Mon", "Kill 4 Elite Zombies", -2789, 16, 4188 },
        { 1600, 1649, "Mon", "Kill 4 Revenant", -2849, 20, 4319 },
        { 1650, 1699, "Boss", "Kill 1 Shadow Master", -2849, 20, 4319 },
        { 1700, 1749, "Mon", "Kill 4 New World Pirates", 2153, 109, -1587 },
        { 1750, 1799, "Mon", "Kill 4 Cutlass Pirates", 2391, 80, -1982 },
        { 1800, 1849, "Mon", "Kill 4 Rear Admirals", 2410, 109, -2228 },
        { 1850, 1924, "Boss", "Kill 1 True Karate Fishman", 2471, 103, -1938 },
        { 1925, 1999, "Boss", "Kill 1 Quake Woman", 2285, 49, -1908 },
        { 2000, 2049, "Mon", "Kill 4 Fishmans", -1743, 40, 6198 },
        { 2050, 2099, "Boss", "Kill 1 Combat Fishman", -1956, 55, 6236 },
        { 2100, 2149, "Boss", "Kill 1 Sword Fishman", -1635, 96, 6688 },
        { 2150, 2199, "Mon", "Kill 4 Soldier Fishman", -1801, 40, 6451 },
        { 2200, math.huge, "Boss", "Kill 1 Seasoned Fishman", -1801, 40, 6451 },
    },
}

local function resolveFarmLevel()
    local placeId = game.PlaceId
    local level = game.Players.LocalPlayer.PlayerStats.lvl.Value
    local sea
    if placeId == 15759515082 then
        sea = FarmLevel.ThirdSea
    elseif placeId == 6381829480 then
        sea = FarmLevel.SecondSea
    else
        sea = FarmLevel.FirstSea
    end
    for _, entry in ipairs(sea) do
        if level >= entry[1] and level <= entry[2] then
            return {
                Level = level,
                MobLevel = entry[8] or entry[1],
                MinLevel = entry[1],
                MaxLevel = entry[2],
                Folder = entry[3],
                Quest = entry[4],
                Position = Vector3.new(entry[5], entry[6], entry[7]),
            }
        end
    end
end

-- Prioridad de boss: mientras un boss (King Samurai / Ms. Mother) está vivo y
-- se está atacando, los demás farms no mueven al personaje ni cambian el objetivo.
_G.VyrionBossPriorityActive = function()
    return (_G.VyrionBossPriorityUntil or 0) > os.clock()
end
-- Suelta el objetivo de un boss al apagar su toggle: M1 y skills dejan de
-- apuntarle (los demás farms vuelven a fijar _G.pos_skill por su cuenta).
_G.VyrionReleaseAim = function()
    _G.pos_skill = nil
    _G.VyrionBossPos = nil
    _G.VyrionBossPriorityUntil = 0
    _G.VyrionFollowIsBoss = false
end

-- Objetivo de M1/skills: el boss mientras tiene prioridad, si no _G.pos_skill.
_G.VyrionAimTarget = function()
    if _G.VyrionBossPriorityActive() and typeof(_G.VyrionBossPos) == "CFrame" then
        return _G.VyrionBossPos
    end
    return _G.pos_skill
end

-- Compatibilidad con el motor original:
-- farm_tp90 recibía un CFrame y utilizaba su .Position.
-- Este adaptador admite tanto CFrame como Vector3.
local function farmTp90(destination)
    local player = game:GetService("Players").LocalPlayer
    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not root or not destination then
        return false
    end
    if _G.VyrionBossPriorityActive() and not _G.VyrionBossCall then
        return false
    end

    local position
    if typeof(destination) == "CFrame" then
        position = destination.Position
    elseif typeof(destination) == "Vector3" then
        position = destination
    else
        return false
    end

    root.CFrame = CFrame.new(position) * CFrame.Angles(math.rad(-90), 0, 0)
    return true
end

_G.FarmLevel = {
    Resolve = resolveFarmLevel,
    Teleport = farmTp90,
}

-- Altura compartida por todos los métodos de farm/ataque.
-- Auto Dungeon V2 conserva sus offsets propios y no consulta este valor.
local function getFarmDistanceOffset()
    local setting = _G.Setting and _G.Setting.farm_distance
    local value = setting and tonumber(setting[1])
    return math.clamp(value or 9, 9, 350)
end

-- Posición de farm directamente sobre el NPC.
-- Sigue su HRP en cada ciclo, incluyendo desplazamientos/knockback.
-- Se elimina el anti-hundimiento para no conservar una altura/posición vieja.
local function farmAboveCFrame(targetRoot)
    local pos = targetRoot.Position
    return CFrame.new(pos.X, pos.Y + getFarmDistanceOffset(), pos.Z)
end

local function isAutoAttackEnabled()
    local setting = _G.Setting and _G.Setting.auto_attack
    return setting and setting[1] == true
end

local function isAutoKillMobNearEnabled()
    local setting = _G.Setting and _G.Setting.auto_kill_mob_near
    return setting and setting[1] == true
end

local function isFarmKillAllBossEnabled()
    local setting = _G.Setting and (_G.Setting.auto_kill_all_boss or _G.Setting.farm_kill_all_boss)
    return setting and setting[1] == true
end

-- Start Farm Material (tab Material/Item). Prioridad: Kill all Boss / Kill
-- Mob Near > Farm Material > Farm Level.
local function isFarmMaterialToggleOn()
    local setting = _G.Setting and _G.Setting.farmmaterial
    return setting and setting[1] == true
end

local function isFarmMaterialEnabled()
    return isFarmMaterialToggleOn()
        and not isAutoKillMobNearEnabled()
        and not isFarmKillAllBossEnabled()
end

local function isAutoFarmLevelEnabled()
    local setting = _G.Setting and _G.Setting.auto_farm
    -- Los modos especializados tienen prioridad para evitar dos workers
    -- teletransportando al personaje a objetivos distintos.
    return setting and setting[1] == true
        and not isAutoKillMobNearEnabled()
        and not isFarmKillAllBossEnabled()
        and not isFarmMaterialEnabled()
end

local function getFarmRoot()
    local player = game:GetService("Players").LocalPlayer
    local character = player.Character
    return character and character:FindFirstChild("HumanoidRootPart")
end

local function getQuestMobName(quest)
    local text = tostring(quest or "")
    local count = tonumber(text:match("^Kill%s+(%d+)"))
    local name = text:gsub("^Kill%s+", ""):gsub("^%d+%s+", ""):gsub("%s+$", "")
    -- Solo se pasa a singular cuando la misión pide varios (p. ej. "Kill 4
    -- Clown Pirates" -> "Clown Pirate"). "Kill 1 Anubis" conserva su nombre:
    -- antes se recortaba a "Anubi" y nunca coincidía con el modelo.
    if count and count > 1 and #name > 1 and name:sub(-1):lower() == "s"
        and name:sub(-2):lower() ~= "ss" then
        name = name:sub(1, -2)
    end
    return name:lower()
end

local function normalizeFarmMobName(name)
    name = tostring(name or ""):lower()
    -- Elimina el nivel en formatos habituales del juego:
    -- "[Lv. 1850]", "Lv. 1850" y "(Level 1850)".
    name = name:gsub("%[?%s*lv%.?%s*%d+%s*%]?", "")
    name = name:gsub("%(%s*level%s*%d+%s*%)", "")
    name = name:gsub("%s+", " "):gsub("^%s+", ""):gsub("%s+$", "")
    name = name:gsub("[%[%]%(%)%p]", "")
    name = name:gsub("%s+", " "):gsub("^%s+", ""):gsub("%s+$", "")
    return name
end

local function extractFarmMobLevel(name)
    local text = tostring(name or "")
    local level = text:match("[Ll][Vv]%.?%s*(%d+)")
        or text:match("[Ll]evel%s*(%d+)")
    return level and tonumber(level) or nil
end

local function isMatchingFarmMob(target, mob)
    if not mob or not mob:IsA("Model") then
        return false
    end

    local humanoid = mob:FindFirstChildWhichIsA("Humanoid", true)
    if not humanoid or humanoid.Health <= 0 then
        return false
    end

    local expectedName = normalizeFarmMobName(getQuestMobName(target.Quest))
    local actualName = normalizeFarmMobName(mob.Name)
    local nameMatches = actualName == expectedName
    -- Anubis puede aparecer con un sufijo descriptivo en el nombre del modelo.
    if not nameMatches and expectedName == "anubis" then
        nameMatches = string.find(actualName, "anubis", 1, true) ~= nil
    end
    if expectedName == "" or not nameMatches then
        return false
    end

    -- Si el modelo expone su nivel, debe coincidir exactamente con el nivel
    -- asignado a la misión. Nunca aceptar un Karate Fishman Lv. 200 para
    -- una misión de True Karate Fishman Lv. 1850 (ni a la inversa).
    local actualLevel = extractFarmMobLevel(mob.Name)
    if actualLevel then
        local minLevel = tonumber(target.MinLevel)
        local maxLevel = tonumber(target.MaxLevel)
        local inMissionRange = minLevel and maxLevel
            and actualLevel >= minLevel and actualLevel <= maxLevel
        if actualLevel ~= tonumber(target.MobLevel) and not inMissionRange then
            return false
        end
    end

    return true
end

local function getFarmTargetFolder(target, monsterRoot)
    if not monsterRoot then
        return nil
    end
    local folderName = tostring(target.Folder or "Mon")
    return monsterRoot:FindFirstChild(folderName)
end

local function findFarmTarget(target, monsterRoot)
    -- Busca en la carpeta asignada por la tabla de misiones.
    local folder = getFarmTargetFolder(target, monsterRoot)

    if folder then
        for _, mob in ipairs(folder:GetChildren()) do
            if isMatchingFarmMob(target, mob) then
                return mob, folder
            end
        end
    end

    -- Fallback defensivo: si el mob no aparece en la carpeta asignada, busca
    -- en la carpeta alternativa (Boss ↔ Mon). Esto cubre casos como Candle Man
    -- que tiene la misión registrada como "Mon" pero vive en Monster.Boss,
    -- o futuros errores de datos en la tabla sin necesidad de tocarla.
    local assigned = tostring(target.Folder or "Mon")
    local fallbackName = (assigned == "Boss") and "Mon" or "Boss"
    local fallbackFolder = monsterRoot and monsterRoot:FindFirstChild(fallbackName)

    if fallbackFolder then
        for _, mob in ipairs(fallbackFolder:GetChildren()) do
            if isMatchingFarmMob(target, mob) then
                return mob, fallbackFolder
            end
        end
    end

    -- Algunos bosses (incluido Anubis en ciertos spawns) pueden estar dentro
    -- de subcarpetas en Monster.Boss/Monster.Mon. Busca modelos anidados sin
    -- depender de que estén como hijos directos.
    if monsterRoot then
        for _, descendant in ipairs(monsterRoot:GetDescendants()) do
            if descendant:IsA("Model") and isMatchingFarmMob(target, descendant) then
                return descendant, descendant.Parent
            end
        end
    end

    return nil, folder
end

--========================================================--
-- VYRION | TRACKER DE NPCs (DAÑO MANUAL)
-- No ejecuta M1 ni activa herramientas: solo observa HealthChanged.
--========================================================--

local farmMobTracker = {
    missionKey = nil,
    records = {},
    hitSequence = 0,
}

local function getFarmMobKey(target)
    return table.concat({
        tostring(target.Quest),
        tostring(target.MobLevel),
        tostring(target.Folder),
    }, "|")
end

local function getFarmMobRoot(mob)
    return mob and mob:FindFirstChild("HumanoidRootPart")
end

local function registerFarmMob(target, mob)
    local record = farmMobTracker.records[mob]
    if record then
        -- Detecta daño aunque el evento HealthChanged haya ocurrido entre ciclos.
        local humanoid = mob:FindFirstChildOfClass("Humanoid")
        if humanoid and humanoid.Health < record.lastHealth then
            record.hitOnce = true
            farmMobTracker.hitSequence += 1
            record.lastHitSequence = farmMobTracker.hitSequence
            record.lastHitAt = os.clock()
        end
        if humanoid then
            record.lastHealth = humanoid.Health
        end
        return record
    end

    local humanoid = mob:FindFirstChildOfClass("Humanoid")
    local mobRoot = getFarmMobRoot(mob)
    if not humanoid or not mobRoot or humanoid.Health <= 0 then
        return nil
    end

    record = {
        model = mob,
        humanoid = humanoid,
        hitOnce = false,
        lastHealth = humanoid.Health,
        lastHitSequence = 0,
        lastHitAt = 0,
        healthConnection = nil,
        ancestryConnection = nil,
    }
    farmMobTracker.records[mob] = record

    record.healthConnection = humanoid.HealthChanged:Connect(function(newHealth)
        if newHealth < record.lastHealth then
            record.hitOnce = true
            farmMobTracker.hitSequence += 1
            record.lastHitSequence = farmMobTracker.hitSequence
            record.lastHitAt = os.clock()
        end
        record.lastHealth = newHealth
    end)

    record.ancestryConnection = mob.AncestryChanged:Connect(function(_, parent)
        if parent == nil then
            if record.healthConnection then
                record.healthConnection:Disconnect()
            end
            if record.ancestryConnection then
                record.ancestryConnection:Disconnect()
            end
            farmMobTracker.records[mob] = nil
        end
    end)

    return record
end

local function collectFarmMobs(target, monsterRoot)
    local found = {}

    -- Busca en la carpeta asignada por la tabla y, si no hay resultados,
    -- en la carpeta alternativa (mismo fallback que findFarmTarget).
    local function searchFolder(folder)
        if not folder then return end
        for _, mob in ipairs(folder:GetChildren()) do
            if isMatchingFarmMob(target, mob) then
                local record = registerFarmMob(target, mob)
                local mobRoot = getFarmMobRoot(mob)
                if record and mobRoot then
                    table.insert(found, record)
                end
            end
        end
    end

    local assigned = tostring(target.Folder or "Mon")
    searchFolder(monsterRoot and monsterRoot:FindFirstChild(assigned))

    -- Fallback: si la carpeta asignada no tiene el mob, intenta la otra.
    if #found == 0 then
        local fallbackName = (assigned == "Boss") and "Mon" or "Boss"
        searchFolder(monsterRoot and monsterRoot:FindFirstChild(fallbackName))
    end

    -- Limpia registros de NPCs derrotados/desaparecidos.
    for mob, record in pairs(farmMobTracker.records) do
        if not mob.Parent or not record.humanoid.Parent or record.humanoid.Health <= 0 then
            if record.healthConnection then record.healthConnection:Disconnect() end
            if record.ancestryConnection then record.ancestryConnection:Disconnect() end
            farmMobTracker.records[mob] = nil
        end
    end

    return found
end

local function chooseFarmMob(target, monsterRoot)
    local missionKey = getFarmMobKey(target)
    if farmMobTracker.missionKey ~= missionKey then
        for mob, record in pairs(farmMobTracker.records) do
            if record.healthConnection then record.healthConnection:Disconnect() end
            if record.ancestryConnection then record.ancestryConnection:Disconnect() end
            farmMobTracker.records[mob] = nil
        end
        farmMobTracker.missionKey = missionKey
        farmMobTracker.hitSequence = 0
    end

    local records = collectFarmMobs(target, monsterRoot)
    if #records == 0 then
        return nil, "waiting", 0
    end

    local waitPosition = target.Position

    -- Fase 1: cualquier NPC nuevo/no golpeado tiene prioridad. Entre ellos,
    -- el más cercano al punto de espera se convierte en el siguiente objetivo.
    local pending, pendingDistance = nil, math.huge
    local pendingCount = 0

    for _, record in ipairs(records) do
        if not record.hitOnce then
            pendingCount += 1
            local mobRoot = getFarmMobRoot(record.model)
            if mobRoot then
                local d = (mobRoot.Position - waitPosition).Magnitude
                if d < pendingDistance then
                    pending = record
                    pendingDistance = d
                end
            end
        end
    end

    if pending then
        return pending.model, "first-hit", pendingCount
    end

    -- Fase 2: todos los NPCs actuales ya recibieron daño. Elegir menor vida;
    -- si empatan, gana el último que recibió daño manual.
    local best, bestHealth = nil, math.huge
    for _, record in ipairs(records) do
        local health = record.humanoid.Health
        if health > 0 then
            if health < bestHealth then
                best = record
                bestHealth = health
            elseif health == bestHealth and best
                and record.lastHitSequence > best.lastHitSequence then
                best = record
                bestHealth = health
            end
        end
    end

    return best and best.model or nil, "lowest-health", 0
end

local function resetFarmMobTracker()
    for mob, record in pairs(farmMobTracker.records) do
        if record.healthConnection then record.healthConnection:Disconnect() end
        if record.ancestryConnection then record.ancestryConnection:Disconnect() end
        farmMobTracker.records[mob] = nil
    end
    farmMobTracker.missionKey = nil
    farmMobTracker.hitSequence = 0
end

--========================================================--
-- VYRION | AUTO EQUIP + HOVER ESTABLE
-- Recuperado/adaptado del comportamiento de KinglegacyGAVY.
--========================================================--

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local TOOLTIP_BY_MODE = {
    ["Combat"] = "Combat",
    ["Mele"] = "Combat", -- compatibilidad con configuraciones anteriores
    ["Fruit"] = "Fruit Power",
    ["Sword"] = "Sword",
    ["Tool : Mele"] = "Combat",
    ["Tool : Combat"] = "Combat",
    ["Tool : Fruit"] = "Fruit Power",
    ["Tool : Sword"] = "Sword",
}

-- Selecciones del Dropdown (Combat/Sword/Fruit). Se conservan todas;
-- no se alternan automáticamente para el ataque M1.
_G.tool_rotation = _G.tool_rotation or {}
_G.tool_rotation_index = 1 -- compatibilidad con estados guardados antiguos

-- La rotación de 0.10 s se conserva para la selección/equipamiento usado
-- por los sistemas de skills. El Auto Attack M1 ignora el índice y consulta
-- todas las categorías seleccionadas mediante getSelectedM1Modes().
local function getSelectedToolTip()
    local selectedTools = _G.tool_rotation
    if type(selectedTools) == "table" and #selectedTools >= 1 then
        local idx = math.clamp(_G.tool_rotation_index or 1, 1, #selectedTools)
        return TOOLTIP_BY_MODE[tostring(selectedTools[idx])] or "Combat"
    end
    local setting = _G.Setting and _G.Setting.main_tool
    local selected = setting and setting[1] or "Mele"
    return TOOLTIP_BY_MODE[tostring(selected)] or "Combat"
end

-- Candado de skills: mientras Auto Launch Skills mantiene una tecla abajo, la
-- tool equipada no puede cambiar. Si la rotación cambia la tool entre "tecla
-- abajo" y "tecla arriba", la skill queda presionada y nunca se lanza.
-- Es un tiempo límite (no un booleano) para que nunca quede bloqueado.
local function isSkillKeyLocked()
    return os.clock() < (_G.VyrionSkillKeyLockUntil or 0)
end

-- Rotación original de 0.10 s: solo determina qué herramienta se equipa
-- para los sistemas que dependen de la herramienta activa; no filtra M1.
task.spawn(function()
    while true do
        task.wait(0.10)
        pcall(function()
            if isSkillKeyLocked() then return end
            local selectedTools = _G.tool_rotation
            if type(selectedTools) == "table" and #selectedTools > 1 then
                _G.tool_rotation_index = ((_G.tool_rotation_index or 1) % #selectedTools) + 1
            end
        end)
    end
end)

local function getSelectedM1Modes()
    local modes = { Combat = false, Sword = false, Fruit = false }
    local selectedTools = _G.tool_rotation
    if type(selectedTools) == "table" and #selectedTools > 0 then
        for _, selected in ipairs(selectedTools) do
            local tooltip = TOOLTIP_BY_MODE[tostring(selected)]
            if tooltip == "Combat" then modes.Combat = true end
            if tooltip == "Sword" then modes.Sword = true end
            if tooltip == "Fruit Power" then modes.Fruit = true end
        end
    else
        local setting = _G.Setting and _G.Setting.main_tool
        local selected = setting and setting[1] or "Mele"
        local tooltip = TOOLTIP_BY_MODE[tostring(selected)] or "Combat"
        if tooltip == "Combat" then modes.Combat = true end
        if tooltip == "Sword" then modes.Sword = true end
        if tooltip == "Fruit Power" then modes.Fruit = true end
    end
    if _G.no_use_v_fruit == true then modes.Fruit = false end
    return modes
end

local function findToolByTooltip(character, backpack, wantedTooltip)
    -- Combate de Serpent: la categoría Sword usa la espada guardada en
    -- Auto Serpent (en vez de la primera espada que aparezca).
    if wantedTooltip == "Sword" and _G.auto_serpent_combat == true then
        local savedSetting = _G.Setting and _G.Setting.serpent_sword
        local savedName = savedSetting and savedSetting[1]
        if type(savedName) == "string" and savedName ~= "" then
            local saved = (character and character:FindFirstChild(savedName))
                or (backpack and backpack:FindFirstChild(savedName))
            if saved and saved:IsA("Tool") and saved.ToolTip == "Sword" then
                return saved
            end
        end
    end

    local skipRod = (wantedTooltip == "Sword" and _G.auto_serpent_combat == true)

    -- Primero comprueba la herramienta ya equipada.
    if character then
        for _, item in ipairs(character:GetChildren()) do
            if item:IsA("Tool") and item.ToolTip == wantedTooltip
                and not (skipRod and item.Name == "Basic Rod") then
                return item
            end
        end
    end

    -- Si no está equipada, la busca en Backpack.
    if backpack then
        for _, item in ipairs(backpack:GetChildren()) do
            if item:IsA("Tool") and item.ToolTip == wantedTooltip
                and not (skipRod and item.Name == "Basic Rod") then
                return item
            end
        end
    end

    return nil
end

local function equipSelectedFarmTool()
    local character = LocalPlayer.Character
    if not character then
        return false
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid or humanoid.Health <= 0 then
        return false
    end

    -- Con una tecla de skill abajo no se cambia la tool equipada.
    if isSkillKeyLocked() then
        for _, item in ipairs(character:GetChildren()) do
            if item:IsA("Tool") then
                return true
            end
        end
    end

    local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
    local wantedTooltip = getSelectedToolTip()
    local tool = findToolByTooltip(character, backpack, wantedTooltip)

    if not tool then
        return false
    end

    if tool.Parent ~= character then
        local ok = pcall(function()
            humanoid:EquipTool(tool)
        end)
        return ok
    end

    return true
end

-- Forward declaration: updateFarmStatus se define más abajo pero CharacterAdded
-- la necesita al respawnear con Farm Level activo.
local updateFarmStatus

-- Espera a que Roblox reconstruya Character, Humanoid y Backpack tras morir.
local respawnEquipToken = 0
local function equipAfterRespawn(character)
    respawnEquipToken += 1
    local myToken = respawnEquipToken

    task.spawn(function()
        local humanoid = character:WaitForChild("Humanoid", 12)
        if not humanoid then
            return
        end

        local backpack = LocalPlayer:WaitForChild("Backpack", 12)
        if not backpack then
            return
        end

        -- La herramienta puede tardar un poco en volver al Backpack.
        for _ = 1, 40 do
            if myToken ~= respawnEquipToken or LocalPlayer.Character ~= character then
                return
            end

            if humanoid.Health <= 0 then
                return
            end

            if equipSelectedFarmTool() then
                return
            end

            task.wait(0.25)
        end
    end)
end

LocalPlayer.CharacterAdded:Connect(function(character)
    -- Tras morir, la ronda inteligente vuelve a empezar desde el primer NPC:
    -- cada enemigo vivo de la carpeta de la misión debe recibir otro primer golpe.
    if isAutoFarmLevelEnabled() then
        resetFarmMobTracker()
        updateFarmStatus(resolveFarmLevel(), true)
    end
    equipAfterRespawn(character)
end)
-- Solo reequipa al arrancar si ya hay algún modo de farm activo (evita
-- equipar la herramienta automáticamente al abrir la UI sin farm en curso).
if LocalPlayer.Character then
    if isAutoFarmLevelEnabled() or isAutoKillMobNearEnabled() or isFarmKillAllBossEnabled() or isFarmMaterialToggleOn() then
        task.defer(equipAfterRespawn, LocalPlayer.Character)
    end
end

-- Mismo principio que el BodyClip del original:
-- PlatformStand + BodyVelocity de fuerza alta y velocidad cero.
-- Se crea una sola vez por personaje y se elimina al apagar Auto Farm.
local function enableFarmHover(character)
    if not character then
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")
    if not humanoid or not root or humanoid.Health <= 0 then
        return
    end

    local bodyClip = root:FindFirstChild("BodyClip")
    if not bodyClip then
        bodyClip = Instance.new("BodyVelocity")
        bodyClip.Name = "BodyClip"
        bodyClip.Parent = root
    end
    bodyClip.MaxForce = Vector3.new(1e9, 1e9, 1e9)
    bodyClip.P = 1e6
    bodyClip.Velocity = Vector3.zero

    local farmGyro = root:FindFirstChild("FarmLevelGyro")
    if not farmGyro then
        farmGyro = Instance.new("BodyGyro")
        farmGyro.Name = "FarmLevelGyro"
        farmGyro.Parent = root
    end
    farmGyro.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
    farmGyro.P = 1e6
    farmGyro.D = 1e4
    farmGyro.CFrame = CFrame.new(root.Position) * CFrame.Angles(math.rad(-90), 0, 0)

    -- Conserva el comportamiento del BodyClip del script original.
    humanoid.PlatformStand = true
end

local function disableFarmHover(character)
    if not character then
        return
    end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")

    if root then
        local bodyClip = root:FindFirstChild("BodyClip")
        if bodyClip then
            bodyClip:Destroy()
        end
        local farmGyro = root:FindFirstChild("FarmLevelGyro")
        if farmGyro then
            farmGyro:Destroy()
        end
    end

    if humanoid then
        humanoid.PlatformStand = false
    end
end

local function releaseFarmCharacter()
    disableFarmHover(LocalPlayer.Character)
end

-- Estado en vivo del farmeo; el Paragraph se crea más abajo en Main.
local farmLevelStatus = nil
local farmStatusOverride = nil

-- Solo toca la UI cuando el texto cambia (antes se reescribía en cada ciclo).
local lastFarmStatusText = nil
local function pushFarmStatus(text)
    if not farmLevelStatus or text == lastFarmStatusText then return end
    lastFarmStatusText = text
    farmLevelStatus:Set(text)
end

local function setFarmStatus(text)
    farmStatusOverride = text
    pushFarmStatus(text)
end

local function getFarmStatusNpcName(target)
    local name = tostring(target.Quest or "Unknown")
    name = name:gsub("^Kill%s+", ""):gsub("^%d+%s+", "")
    name = name:gsub("%s+$", "")
    return name
end

function updateFarmStatus(target, searching)
    if not farmLevelStatus then
        return
    end

    if farmStatusOverride then
        pushFarmStatus(farmStatusOverride)
        return
    end

    if not isAutoFarmLevelEnabled() then
        pushFarmStatus("Everything is ready to start farming")
        return
    end

    if not target then
        pushFarmStatus("Searching for Farming NPC...")
        return
    end

    if searching then
        local targetType = tostring(target.Folder or "Mon") == "Boss" and "Boss" or "NPC"
        pushFarmStatus("Searching for Farming " .. targetType .. "...")
        return
    end

    pushFarmStatus(string.format(
        "Everything ready to start farming %s lv %s",
        getFarmStatusNpcName(target),
        tostring(target.MobLevel)
    ))
end

--========================================================--
-- VYRION | AUTO KILL MOB NEAR + FARM KILL ALL BOSS
-- No ejecuta M1: posiciona al jugador sobre el objetivo para el ataque manual.
--========================================================--

local function getCurrentSeaEntries()
    if game.PlaceId == 15759515082 then
        return FarmLevel.ThirdSea
    elseif game.PlaceId == 6381829480 then
        return FarmLevel.SecondSea
    end
    return FarmLevel.FirstSea
end

local function getTargetFromFarmEntry(entry)
    return {
        MobLevel = entry[8] or entry[1],
        MinLevel = entry[1],
        MaxLevel = entry[2],
        Folder = entry[3],
        Quest = entry[4],
        Position = Vector3.new(entry[5], entry[6], entry[7]),
    }
end

local function getMobLevelForStatus(mob, fallback)
    local fromName = extractFarmMobLevel(mob and mob.Name or "")
    if fromName then return fromName end

    if mob then
        local humanoid = mob:FindFirstChildOfClass("Humanoid")
        local attribute = mob:GetAttribute("Level") or mob:GetAttribute("Lv")
        if not tonumber(attribute) and humanoid then
            attribute = humanoid:GetAttribute("Level") or humanoid:GetAttribute("Lv")
        end
        if tonumber(attribute) then return tonumber(attribute) end
        for _, childName in ipairs({ "Level", "Lv", "lvl" }) do
            local value = mob:FindFirstChild(childName) or (humanoid and humanoid:FindFirstChild(childName))
            if value and (value:IsA("IntValue") or value:IsA("NumberValue")) then
                return tonumber(value.Value) or fallback or "?"
            end
        end
    end
    return fallback or "?"
end

local function getDisplayMobName(mob)
    local name = tostring(mob and mob.Name or "Unknown")
    name = name:gsub("%s*%[?%s*[Ll][Vv]%.?%s*%d+%s*%]?", "")
    name = name:gsub("%s*%(%s*[Ll]evel%s*%d+%s*%)", "")
    return name:gsub("%s+$", "")
end

local function findNearestNormalMob()
    local root = getFarmRoot()
    local monsterRoot = workspace:FindFirstChild("Monster")
    local folder = monsterRoot and monsterRoot:FindFirstChild("Mon")
    if not root or not folder then return nil end

    local best, bestDistance = nil, math.huge
    for _, mob in ipairs(folder:GetChildren()) do
        if mob:IsA("Model") then
            local humanoid = mob:FindFirstChildOfClass("Humanoid")
            local mobRoot = mob:FindFirstChild("HumanoidRootPart")
            if humanoid and humanoid.Health > 0 and mobRoot then
                local distance = (mobRoot.Position - root.Position).Magnitude
                if distance < bestDistance then
                    best, bestDistance = mob, distance
                end
            end
        end
    end
    return best
end

local function startAutoKillMobNearWorker()
    if _G.VyrionAutoKillMobNearWorker then return end
    _G.VyrionAutoKillMobNearWorker = true
    task.spawn(function()
        while true do
            if isAutoKillMobNearEnabled() and not isFarmKillAllBossEnabled() then
                local ok, err = pcall(function()
                    local character = LocalPlayer.Character
                    local root = getFarmRoot()
                    if not character or not root then return end
                    enableFarmHover(character)
                    equipSelectedFarmTool()

                    local mob = findNearestNormalMob()
                    if mob then
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                        if humanoid and humanoid.Health > 0 and mobRoot then
                            local level = getMobLevelForStatus(mob, "?")
                            setFarmStatus(string.format("Auto Kill Mob Near | Attacking %s lv %s", getDisplayMobName(mob), tostring(level)))
                            farmTp90(farmAboveCFrame(mobRoot))
                            _G.pos_skill = mobRoot.CFrame
                            _G.VyrionFarmWaitUntil = 0
                        end
                    else
                        _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        setFarmStatus("Auto Kill Mob Near | Searching for NPC in Monster.Mon...")
                    end
                end)
                if not ok then warn("[Vyrion AutoKillMobNear] " .. tostring(err)) end
            end
            task.wait(0.15)
        end
    end)
end

local function startFarmKillAllBossWorker()
    if _G.VyrionFarmKillAllBossWorker then return end
    _G.VyrionFarmKillAllBossWorker = true
    task.spawn(function()
        local seaEntries = nil
        local bossIndex = 1
        local currentBossWasSeen = false
        local currentBossName = nil
        local currentSeaPlace = nil
        local lastBossQuestRequest = 0
        local lastNotifiedBossKey = nil

        while true do
            if isFarmKillAllBossEnabled() then
                local ok, err = pcall(function()
                    local placeId = game.PlaceId
                    if currentSeaPlace ~= placeId then
                        currentSeaPlace = placeId
                        seaEntries = {}
                        for _, entry in ipairs(getCurrentSeaEntries()) do
                            if entry[3] == "Boss" then table.insert(seaEntries, entry) end
                        end
                        table.sort(seaEntries, function(a, b) return (a[8] or a[1]) < (b[8] or b[1]) end)
                        bossIndex, currentBossWasSeen, currentBossName = 1, false, nil
                        lastNotifiedBossKey = nil
                    end

                    local character = LocalPlayer.Character
                    local root = getFarmRoot()
                    if not character or not root then return end
                    enableFarmHover(character)
                    equipSelectedFarmTool()

                    local entry = seaEntries and seaEntries[bossIndex]
                    if not entry then
                        _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        setFarmStatus("Auto Kill all Boss | All bosses in this sea completed")
                        return
                    end

                    local target = getTargetFromFarmEntry(entry)
                    local expectedName = getQuestMobName(target.Quest)
                    local bossMissionKey = tostring(target.Quest) .. "|" .. tostring(target.MobLevel)
                    if lastNotifiedBossKey ~= bossMissionKey then
                        lastNotifiedBossKey = bossMissionKey
                        notifyMissionChanged("Auto Kill all Boss", getDisplayMobName({ Name = expectedName }), target.MobLevel)
                    end

                    -- Igual que Farm Level: solicita la misión del boss actual
                    -- para que el juego pueda generarlo cuando corresponda.
                    if os.clock() - lastBossQuestRequest >= 1 then
                        lastBossQuestRequest = os.clock()
                        pcall(function()
                            game:GetService("ReplicatedStorage")
                                :WaitForChild("Chest")
                                :WaitForChild("Remotes")
                                :WaitForChild("Functions")
                                :WaitForChild("Quest")
                                :InvokeServer("take", target.Quest)
                        end)
                    end

                    local monsterRoot = workspace:FindFirstChild("Monster")
                    local folder = monsterRoot and monsterRoot:FindFirstChild("Boss")
                    local boss = nil
                    if folder then
                        for _, candidate in ipairs(folder:GetChildren()) do
                            if isMatchingFarmMob(target, candidate) then
                                boss = candidate
                                break
                            end
                        end
                    end

                    if boss then
                        currentBossWasSeen = true
                        currentBossName = getDisplayMobName(boss)
                        local bossRoot = boss:FindFirstChild("HumanoidRootPart")
                        local humanoid = boss:FindFirstChildOfClass("Humanoid")
                        if bossRoot and humanoid and humanoid.Health > 0 then
                            setFarmStatus(string.format("Auto Kill all Boss | Attacking %s lv %s (%d/%d)", currentBossName, tostring(getMobLevelForStatus(boss, target.MobLevel)), bossIndex, #seaEntries))
                            farmTp90(farmAboveCFrame(bossRoot))
                            _G.pos_skill = bossRoot.CFrame
                            _G.VyrionFarmWaitUntil = 0
                        end
                    elseif currentBossWasSeen then
                        _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        -- Solo avanza cuando el boss que estaba presente desaparece/muere.
                        setFarmStatus(string.format("Auto Kill all Boss | %s defeated; searching next boss...", currentBossName or expectedName))
                        bossIndex += 1
                        currentBossWasSeen, currentBossName = false, nil
                        task.wait(0.35)
                    else
                        _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        setFarmStatus(string.format("Auto Kill all Boss | Searching for %s lv %s (%d/%d)...", expectedName, tostring(target.MobLevel), bossIndex, #seaEntries))
                        if (root.Position - target.Position).Magnitude > 12 then
                            farmTp90(target.Position)
                        end
                    end
                end)
                if not ok then warn("[Vyrion FarmKillAllBoss] " .. tostring(err)) end
            else
                -- Al apagarlo, la siguiente activación vuelve a comenzar por el boss menor.
                bossIndex, currentBossWasSeen, currentBossName, currentSeaPlace = 1, false, nil, nil
                lastNotifiedBossKey = nil
            end
            task.wait(0.15)
        end
    end)
end

startAutoKillMobNearWorker()
startFarmKillAllBossWorker()

-- Un único worker persistente: apagar y volver a encender el toggle no
-- crea workers duplicados ni depende de que una coroutine anterior siga viva.
local farmWorkerRunning = false
local function startFarmLevelWorker()
    if farmWorkerRunning then
        return
    end
    farmWorkerRunning = true

    task.spawn(function()
        local lastQuestRequest = 0
        local lastNotifiedFarmMissionKey = nil

        while true do
            local ok, err = pcall(function()
                if not isAutoFarmLevelEnabled() then
                    task.wait(0.15)
                    return
                end

                local target = resolveFarmLevel()
                if target then
                    local missionKey = tostring(target.Quest) .. "|" .. tostring(target.MobLevel)
                    if lastNotifiedFarmMissionKey ~= missionKey then
                        lastNotifiedFarmMissionKey = missionKey
                        notifyMissionChanged("Auto Farm Level", getFarmStatusNpcName(target), target.MobLevel)
                    end
                end
                local character = LocalPlayer.Character
                local root = getFarmRoot()
                if not target or not root or not character then
                    task.wait(0.25)
                    return
                end

                -- Reaplica el hover en cada respawn y recupera la herramienta
                -- seleccionada si el juego la devuelve al Backpack.
                enableFarmHover(character)
                equipSelectedFarmTool()

                -- Solicita/renueva la misión periódicamente, incluso cuando
                -- el boss todavía no está presente en Workspace.Monster.Boss.
                if os.clock() - lastQuestRequest >= 1 then
                    lastQuestRequest = os.clock()
                    pcall(function()
                        game:GetService("ReplicatedStorage")
                            :WaitForChild("Chest")
                            :WaitForChild("Remotes")
                            :WaitForChild("Functions")
                            :WaitForChild("Quest")
                            :InvokeServer("take", target.Quest)
                    end)
                end

                local monsterRoot = workspace:FindFirstChild("Monster")
                local waitPosition = target.Position

                -- PASO 1: buscar primero el NPC de la misión en la carpeta
                -- indicada y en las demás carpetas de Monster como respaldo.
                local mob, selectionMode, pendingCount = chooseFarmMob(target, monsterRoot)
                updateFarmStatus(target, mob == nil)

                if mob then
                    _G.VyrionFarmWaitUntil = 0
                    local humanoid = mob:FindFirstChildOfClass("Humanoid")
                    local mobRoot = mob:FindFirstChild("HumanoidRootPart")

                    -- No ataca automáticamente: se posiciona sobre el NPC para
                    -- que el jugador lo golpee manualmente. Cuando HealthChanged
                    -- confirma daño, el tracker pasa al siguiente pendiente.
                    if humanoid and humanoid.Health > 0 and mobRoot then
                        -- Farm Level es un método de ataque: usa la altura
                        -- compartida tanto para objetivos Boss como NPC.
                        -- Auto Kill Mob Near conserva su distancia independiente.
                        farmTp90(farmAboveCFrame(mobRoot))

                        if (mobRoot.Position - root.Position).Magnitude < 50 then
                            _G.pos_skill = mobRoot.CFrame
                        end
                    end
                else
                    _G.VyrionFarmWaitUntil = os.clock() + 0.75
                    -- Sin NPCs de la misión: ir al punto de espera y seguir
                    -- comprobando apariciones. Al aparecer uno, se registra
                    -- como pendiente y se prioriza automáticamente.
                    if (root.Position - waitPosition).Magnitude > 12 then
                        farmTp90(waitPosition)
                    end
                end

                task.wait(0.12)
            end)

            if not ok then
                warn("[Vyrion FarmLevel] Error recuperable: " .. tostring(err))
                task.wait(0.5)
            end
        end
    end)
end

startFarmLevelWorker()

-- Estabilización continua: contrarresta impulsos/giros de habilidades sin
-- anclar el personaje. Los teletransportes válidos del farm siguen funcionando.
local RunService = game:GetService("RunService")
RunService.Heartbeat:Connect(function()
    if not (isAutoFarmLevelEnabled() or isAutoKillMobNearEnabled() or isFarmKillAllBossEnabled() or isFarmMaterialEnabled()
        or (_G.VyrionSmartEvent ~= nil and _G.VyrionSmartEvent ~= "serpent")
        or _G.VyrionSecondSeaActive == true
        or _G.VyrionSkullKingActive == true
        or _G.VyrionSeaKingActive == true
        or _G.VyrionSamuraiActive == true) then
        return
    end

    local character = LocalPlayer.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not root or not humanoid or humanoid.Health <= 0 then
        return
    end

    local bodyClip = root:FindFirstChild("BodyClip")
    if bodyClip and bodyClip:IsA("BodyVelocity") then
        bodyClip.Velocity = Vector3.zero
        bodyClip.MaxForce = Vector3.new(1e9, 1e9, 1e9)
    end

    local farmGyro = root:FindFirstChild("FarmLevelGyro")
    if farmGyro and farmGyro:IsA("BodyGyro") then
        farmGyro.CFrame = CFrame.new(root.Position) * CFrame.Angles(math.rad(-90), 0, 0)
    end

    -- Neutraliza la velocidad residual de ataques/skills que lanzan al jugador.
    root.AssemblyLinearVelocity = Vector3.zero
    root.AssemblyAngularVelocity = Vector3.zero
end)

-- La selección de herramienta queda visualmente encima del toggle Farm Level.
_G.table_tool = { "Combat", "Sword", "Fruit" }

local savedFarmTool = tostring(_("main_tool") or "Combat")
if savedFarmTool == "Mele" or savedFarmTool == "Tool : Mele" then
    savedFarmTool = "Combat"
elseif savedFarmTool == "Tool : Sword" then
    savedFarmTool = "Sword"
elseif savedFarmTool == "Tool : Fruit" then
    savedFarmTool = "Fruit"
end
-- Select Tool fue movido a Settings > Config Farm

Main:Toggle({
    Title    = "Auto Farm Level",
    Flag     = "auto_farm",
    Default  = _("auto_farm"),
    Callback = function(value)
        __("auto_farm", value)
        if not value then
            if not isAutoKillMobNearEnabled() and not isFarmKillAllBossEnabled() then
                releaseFarmCharacter()
                resetFarmMobTracker()
                farmStatusOverride = nil
                updateFarmStatus(nil)
            end
        else
            farmStatusOverride = nil
            updateFarmStatus(resolveFarmLevel(), true)
            task.defer(function() equipSelectedFarmTool() end)
        end
    end,
})

--========================================================--
-- VYRION | AUTO THIRD SEA (Beta)  (solo visible en Second Sea)
-- Flujo:
--   1) TP a workspace.AllNPC["Jack Stones"] y revisión de materiales de
--      Heart of Sea leyendo el JSON de PlayerStats (el mismo del Auto Farm Candy)
--   2) Si falta algo: Pile of Bones se farmea con mobs; Sea King's Blood con el
--      evento Sea King (flag skhd). Craftea con CraftMaterial("Heart of Sea").
--   3) TP a X:-8056 Y:34 Z:3221 -> click -> PlayerGui["Summon Tentacle"].Dialogue.Accept
--   4) Mata todos los workspace.Monster.Boss.Tentacle y comprueba "Kraken's Cache".
--      Si no lo tiene repite todo el proceso.
--   5) TP a workspace.AllNPC["The Squid"] -> click -> PlayerGui["The Squid"].Dialogue.Accept
-- Siempre con el tp de combate a -90° y notificando cada paso.
--========================================================--
if game.PlaceId == 6381829480 then
do
    local HttpService       = game:GetService("HttpService")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local GuiService        = game:GetService("GuiService")
    local VIM               = game:GetService("VirtualInputManager")
    local LP                = game:GetService("Players").LocalPlayer

    local SECOND_SEA_PLACE = 6381829480
    local JACK_NPC         = "Jack Stones"
    local SQUID_NPC        = "The Squid"
    local SUMMON_SPOT      = Vector3.new(-8056, 34, 3221)
    local SUMMON_GUI       = "Summon Tentacle"
    local SQUID_GUI        = "The Squid"
    local CACHE_NAME       = "Kraken's Cache"
    local HEART_NAME       = "Heart of Sea"
    local TRAVEL_TIMEOUT   = 25
    local MAX_TRAVEL_TRIES = 3

    -- Cantidades necesarias por Heart of Sea (columna derecha de la receta).
    local REQUIRED = {
        { "Fresh Fish",         50 },
        { "Undead's Ooze",      10 },
        { "Log",                50 },
        { "Pile of Bones",      10 },
        { "Angellic's Feather", 15 },
        { "Sea King's Blood",    1 },
    }

    -- Fuentes de farm conocidas en Second Sea (las mismas del Farm Material).
    -- Fresh Fish, Undead's Ooze y Angellic's Feather solo tienen punto de farm en
    -- First Sea y Log no tiene ninguno: añade aquí { Levels, Spot } si sabes dónde.
    local MOB_SOURCES = {
        ["Pile of Bones"] = { Levels = { 3050 }, Spot = Vector3.new(-6400, 78, 6907) },
    }

    local PAUSE_FLAGS = {
        "auto_farm", "auto_kill_mob_near", "auto_kill_all_boss", "farm_kill_all_boss",
        "farmmaterial", "auto_farm_candies", "dungeon2", "dungeon1", "conquest", "conquesthop",
        "gs", "skhd", "smart_afk_farming",
    }

    local running     = false
    local runToken    = 0
    local pausedFlags = nil

    ----------------------------------------------------------
    -- UI
    ----------------------------------------------------------
    local statusPara = nil
    local lastStatus = nil
    local function setStatus(text)
        if text == lastStatus then return end
        lastStatus = text
        if statusPara then
            pcall(function() statusPara:Set(text) end)
        end
    end

    local function sn(content, typ)
        notifyWithSound({
            Title    = "Vyrion Hub | Auto Third Sea",
            Content  = content,
            Type     = typ or "Info",
            Icon     = "target",
            Duration = 4,
        })
    end

    ----------------------------------------------------------
    -- Helpers generales
    ----------------------------------------------------------
    local function alive(token)
        return running and token == runToken
    end

    local function getChar()
        local character = LP.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        local hum  = character and character:FindFirstChildOfClass("Humanoid")
        if character and root and hum and hum.Health > 0 then
            return character, root
        end
        return nil, nil
    end

    local function setFlag(flag, value)
        __(flag, value)
        if Events then
            pcall(function() Events:GetToggle(flag):Set(value, true) end)
        end
    end

    local function flagOn(flag)
        local setting = _G.Setting and _G.Setting[flag]
        return type(setting) == "table" and setting[1] == true
    end

    -- Parte atacable de un modelo vivo.
    local function getTargetPart(model)
        if not model then return nil end
        if model:IsA("BasePart") then return model end
        if not model:IsA("Model") then return nil end
        local humanoid = model:FindFirstChildOfClass("Humanoid")
        if humanoid and humanoid.Health <= 0 then return nil end
        return model:FindFirstChild("HumanoidRootPart")
            or model.PrimaryPart
            or model:FindFirstChildWhichIsA("BasePart", true)
    end

    ----------------------------------------------------------
    -- Materiales: JSON de PlayerStats (igual que Auto Farm Candy)
    ----------------------------------------------------------
    local function tryDecode(value)
        if type(value) ~= "string" or value == "" then return nil end
        local ok, data = pcall(function() return HttpService:JSONDecode(value) end)
        if ok and type(data) == "table" then return data end
        return nil
    end

    local function hasKnownKey(data)
        if type(data["Candy"]) == "number" then return true end
        for _, req in ipairs(REQUIRED) do
            if type(data[req[1]]) == "number" then return true end
        end
        return type(data[CACHE_NAME]) == "number"
    end

    local function readMaterialTable()
        local stats = LP:FindFirstChild("PlayerStats")
        if not stats then return nil end
        local preferred, others = {}, {}
        for _, obj in ipairs(stats:GetDescendants()) do
            if obj:IsA("StringValue") then
                local clean = string.lower((string.gsub(obj.Name, "#", "")))
                if string.find(clean, "material", 1, true) then
                    table.insert(preferred, obj)
                else
                    table.insert(others, obj)
                end
            end
        end
        for _, obj in ipairs(preferred) do
            local data = tryDecode(obj.Value)
            if data then return data end
        end
        for _, obj in ipairs(others) do
            local data = tryDecode(obj.Value)
            if data and hasKnownKey(data) then return data end
        end
        return nil
    end

    -- Respaldo si no hay JSON: lee el item de ScrollingFrameMaterial.
    local function readMaterialGui(name)
        local pg  = LP:FindFirstChild("PlayerGui")
        local gui = pg and pg:FindFirstChild("MainGui")
        local sf  = gui and gui:FindFirstChild("StarterFrame")
        local inv = sf and sf:FindFirstChild("Inventory_Frame")
        local scr = inv and inv:FindFirstChild("ScrollingFrameMaterial")
        local item = scr and scr:FindFirstChild(name)
        if not item then return 0 end
        for _, d in ipairs(item:GetDescendants()) do
            if d:IsA("TextLabel") or d:IsA("TextButton") then
                local n = tonumber(string.match(d.Text or "", "(%d+)"))
                if n then return n end
            end
        end
        return 1
    end

    local function getCount(name, data)
        if data then
            return tonumber(data[name]) or 0
        end
        return readMaterialGui(name)
    end

    local function getMissing(data)
        local missing = {}
        for _, req in ipairs(REQUIRED) do
            local have = getCount(req[1], data)
            if have < req[2] then
                table.insert(missing, { Name = req[1], Have = have, Need = req[2] })
            end
        end
        return missing
    end

    ----------------------------------------------------------
    -- NPCs, clicks y botones
    ----------------------------------------------------------
    local function getNpc(name)
        local folder = workspace:FindFirstChild("AllNPC")
        return folder and folder:FindFirstChild(name)
    end

    local function getNpcCFrame(name)
        local npc = getNpc(name)
        if not npc then return nil, nil end
        if npc:IsA("BasePart") then return npc.CFrame, npc end
        if npc:IsA("Model") then return npc:GetPivot(), npc end
        return nil, nil
    end

    local function fireInteract(inst)
        if inst:IsA("ClickDetector") and type(fireclickdetector) == "function" then
            pcall(fireclickdetector, inst)
        elseif inst:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
            pcall(fireproximityprompt, inst)
        end
    end

    local function vimClickWorld(position)
        pcall(function()
            local cam = workspace.CurrentCamera
            if not cam then return end
            local pos, onScreen = cam:WorldToViewportPoint(position)
            if onScreen then
                VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
                VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
            end
        end)
    end

    -- ClickDetector / ProximityPrompt cerca de un punto, ordenados por distancia.
    local function findInteractablesNear(position, radius)
        local found = {}
        for _, d in ipairs(workspace:GetDescendants()) do
            if d:IsA("ClickDetector") or d:IsA("ProximityPrompt") then
                local holder = d.Parent
                if holder and holder:IsA("Attachment") then holder = holder.Parent end
                local part = holder and (holder:IsA("BasePart") and holder
                    or holder:FindFirstChildWhichIsA("BasePart", true))
                if part then
                    local dist = (part.Position - position).Magnitude
                    if dist <= radius then
                        table.insert(found, { Inst = d, Part = part, Dist = dist })
                    end
                end
            end
        end
        table.sort(found, function(a, b) return a.Dist < b.Dist end)
        return found
    end

    local function getAcceptButton(guiName)
        local pg  = LP:FindFirstChild("PlayerGui")
        local gui = pg and pg:FindFirstChild(guiName)
        local dlg = gui and gui:FindFirstChild("Dialogue")
        return dlg and dlg:FindFirstChild("Accept")
    end

    local function isShown(obj)
        if not obj or not obj.Parent then return false end
        local cur = obj
        while cur do
            if cur:IsA("GuiObject") and not cur.Visible then return false end
            if cur:IsA("ScreenGui") and not cur.Enabled then return false end
            cur = cur.Parent
        end
        local pg = LP:FindFirstChild("PlayerGui")
        return pg ~= nil and obj:IsDescendantOf(pg)
    end

    local function fireAllConnections(button)
        for _, eventName in ipairs({ "MouseButton1Up", "MouseButton1Down", "MouseButton1Click", "Activated" }) do
            local ok, connections = pcall(getconnections, button[eventName])
            if ok and connections then
                for _, connection in ipairs(connections) do
                    pcall(function() connection:Fire() end)
                end
            end
        end
    end

    -- Centro actual del botón en coordenadas de viewport. Se relee cada vez porque
    -- la animación del diálogo mueve/escala el Accept mientras aparece.
    local function getButtonCenter(button)
        local pos = button.AbsolutePosition + button.AbsoluteSize / 2
        local sg  = button:FindFirstAncestorOfClass("ScreenGui")
        if sg and not sg.IgnoreGuiInset then
            pos = pos + GuiService:GetGuiInset()
        end
        return pos
    end

    -- Sigue al botón con el cursor mientras se anima y hace click cuando su
    -- posición se estabiliza (con un tope de 1.5 s). La posición se vuelve a leer
    -- justo antes de apretar para no clicar donde el botón ya no está.
    local function vimClickGui(button)
        pcall(function()
            local deadline = os.clock() + 1.5
            local last, stable = nil, 0
            while os.clock() < deadline and button.Parent and isShown(button) do
                local pos = getButtonCenter(button)
                VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
                if last and (pos - last).Magnitude < 1 then
                    stable = stable + 1
                else
                    stable = 0
                end
                last = pos
                if stable >= 3 then break end
                task.wait(0.03)
            end
            if not (button.Parent and isShown(button)) then return end

            local pos = getButtonCenter(button)
            VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
            task.wait(0.05)
            pos = getButtonCenter(button)
            VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
            VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
            task.wait(0.05)
            VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
        end)
    end

    -- Primero mueve el cursor sobre Accept y hace click; si la GUI sigue abierta,
    -- dispara las conexiones reales del botón como respaldo.
    local function pressAccept(button)
        vimClickGui(button)
        local t = os.clock()
        while os.clock() - t < 0.6 do
            if not isShown(button) then return end
            task.wait(0.1)
        end
        fireAllConnections(button)
        t = os.clock()
        while os.clock() - t < 0.8 do
            if not isShown(button) then return end
            task.wait(0.1)
        end
    end

    -- Tras el Accept, el LocalScript del diálogo espera un click/toque cualquiera
    -- ("continuar") y solo entonces dispara DelGui y se cierra. Se hace click sobre
    -- el propio diálogo cada 0.7 s hasta que se cierre (máx. 8 s).
    local function continueDialogue(guiName)
        local deadline  = os.clock() + 8
        local lastClick = 0
        task.wait(0.4)
        while os.clock() < deadline do
            local pg  = LP:FindFirstChild("PlayerGui")
            local gui = pg and pg:FindFirstChild(guiName)
            local dlg = gui and gui:FindFirstChild("Dialogue")
            if not (dlg and isShown(dlg)) then return true end
            if os.clock() - lastClick >= 0.7 then
                lastClick = os.clock()
                pcall(function()
                    local pos = getButtonCenter(dlg)
                    VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
                    VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
                    task.wait(0.05)
                    VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
                end)
            end
            task.wait(0.1)
        end
        return false
    end

    -- El juego marca ReplicatedStorage.TentacleSpawned mientras hay un Tentacle activo.
    local function tentacleSpawned()
        local v = ReplicatedStorage:GetAttribute("TentacleSpawned")
        return v ~= nil and v ~= false
    end

    -- Misma comprobación que usa el propio diálogo (_G.CheckMaterialClient del juego).
    -- Devuelve true/false, o nil si esa función no es accesible desde el executor.
    local function gameOwnsMaterial(name)
        local ok, result = pcall(function()
            local env = (type(getrenv) == "function" and getrenv()._G) or _G
            local fn = env and env.CheckMaterialClient
            if type(fn) == "function" then
                return fn(LP, name) and true or false
            end
            return nil
        end)
        if ok then return result end
        return nil
    end

    local function hasCache(data)
        return getCount(CACHE_NAME, data) > 0 or gameOwnsMaterial(CACHE_NAME) == true
    end

    -- Va al objetivo (-90°), hace click hasta que aparece la GUI y pulsa Accept.
    -- target = { Kind = "npc", Name = ... } o { Kind = "spot", Pos = Vector3 }
    local function talk(token, guiName, target)
        local deadline  = os.clock() + 25
        local lastClick = 0
        local nearby    = nil
        local lastScan  = -10
        _G.VyrionFarmWaitUntil = os.clock() + 0.75
        while alive(token) and os.clock() < deadline do
            local character, root = getChar()
            local pos, npc, npcPos = nil, nil, nil
            if target.Kind == "npc" then
                local cf, model = getNpcCFrame(target.Name)
                if cf then
                    npcPos = cf.Position
                    pos = cf.Position + Vector3.new(0, 3, 0)
                end
                npc = model
            else
                pos = target.Pos
            end

            if character and root and pos then
                enableFarmHover(character)
                if (root.Position - pos).Magnitude > 10 then
                    farmTp90(pos)
                end
                local btn = getAcceptButton(guiName)
                if btn and isShown(btn) then
                    pressAccept(btn)
                    continueDialogue(guiName)
                    return true
                end
                if os.clock() - lastClick >= 0.6 then
                    lastClick = os.clock()
                    if npc then
                        for _, d in ipairs(npc:GetDescendants()) do fireInteract(d) end
                        fireInteract(npc)
                        if npcPos then vimClickWorld(npcPos) end
                    else
                        if os.clock() - lastScan >= 3 then
                            lastScan = os.clock()
                            nearby = findInteractablesNear(SUMMON_SPOT, 40)
                        end
                        for index, item in ipairs(nearby or {}) do
                            if index > 3 then break end
                            if item.Inst.Parent then fireInteract(item.Inst) end
                        end
                        if nearby and nearby[1] and nearby[1].Part.Parent then
                            vimClickWorld(nearby[1].Part.Position)
                        end
                    end
                end
            else
                setStatus("Waiting for " .. (target.Name or "the summon spot") .. " to load...")
            end
            task.wait(0.15)
        end
        return false
    end

    -- TP a Jack Stones antes de craftear.
    local function goToJack(token)
        local deadline = os.clock() + 15
        while alive(token) and os.clock() < deadline do
            local character, root = getChar()
            local cf = getNpcCFrame(JACK_NPC)
            if character and root and cf then
                enableFarmHover(character)
                local pos = cf.Position + Vector3.new(0, 3, 0)
                if (root.Position - pos).Magnitude > 10 then
                    farmTp90(pos)
                end
                _G.VyrionFarmWaitUntil = os.clock() + 0.75
                task.wait(0.6)
                return true
            end
            setStatus("Waiting for Jack Stones to load...")
            task.wait(0.3)
        end
        return false
    end

    -- InvokeServer con tope de espera para que no cuelgue el flujo.
    local function craftHeartOfSea()
        local done = false
        task.spawn(function()
            pcall(function()
                ReplicatedStorage:WaitForChild("Chest")
                    :WaitForChild("Remotes")
                    :WaitForChild("Functions")
                    :WaitForChild("CraftMaterial")
                    :InvokeServer(HEART_NAME, "CraftingUI2", 1)
            end)
            done = true
        end)
        local t = os.clock()
        while not done and os.clock() - t < 6 do task.wait(0.1) end
    end

    ----------------------------------------------------------
    -- Farm de materiales faltantes
    ----------------------------------------------------------
    local function findMobByLevels(levels)
        local monsterRoot = workspace:FindFirstChild("Monster")
        if not monsterRoot then return nil end
        local _, root = getChar()
        local best, bestDist = nil, math.huge
        for _, level in ipairs(levels) do
            local needle = "Lv. " .. tostring(level) .. "]"
            for _, folder in ipairs(monsterRoot:GetChildren()) do
                if folder:IsA("Folder") then
                    for _, mob in ipairs(folder:GetChildren()) do
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        local mobRoot  = mob:FindFirstChild("HumanoidRootPart")
                        if humanoid and mobRoot and humanoid.Health > 0
                            and string.find(mob.Name, needle, 1, true) then
                            local dist = root and (root.Position - mobRoot.Position).Magnitude or 0
                            if dist < bestDist then
                                best, bestDist = mob, dist
                            end
                        end
                    end
                end
            end
        end
        return best
    end

    -- Farmea un material con mobs hasta llegar a la cantidad pedida.
    local function farmMaterialByMobs(token, name, need, source)
        _G.VyrionThirdSeaCombat = true
        sn("Farming " .. name .. " (" .. tostring(need) .. " needed)", "Info")
        local lastRead = 0
        local have = 0
        while alive(token) do
            if os.clock() - lastRead >= 1 then
                lastRead = os.clock()
                have = getCount(name, readMaterialTable())
                if have >= need then break end
            end
            local character, root = getChar()
            if character and root then
                enableFarmHover(character)
                equipSelectedFarmTool()
                local mob = findMobByLevels(source.Levels)
                local mobRoot = mob and mob:FindFirstChild("HumanoidRootPart")
                if mob and mobRoot then
                    setStatus(string.format("Farming %s %d/%d", name, have, need))
                    farmTp90(farmAboveCFrame(mobRoot))
                    _G.pos_skill = mobRoot.CFrame
                    _G.VyrionFarmWaitUntil = 0
                else
                    setStatus(string.format("Waiting for mobs of %s %d/%d", name, have, need))
                    _G.VyrionFarmWaitUntil = os.clock() + 0.75
                    if (root.Position - source.Spot).Magnitude > 12 then
                        farmTp90(source.Spot)
                    end
                end
            end
            task.wait(0.15)
        end
        _G.VyrionThirdSeaCombat = false
        return alive(token)
    end

    -- Sea King's Blood solo cae del Sea King: usa el evento Sea King existente.
    local function farmSeaKingBlood(token)
        _G.VyrionThirdSeaCombat = false
        sn("Sea King's Blood missing: starting Sea King event", "Info")
        local offSince = nil
        while alive(token) do
            local have = getCount("Sea King's Blood", readMaterialTable())
            if have >= 1 then break end
            if not flagOn("skhd") then
                offSince = offSince or os.clock()
                -- El evento se apaga solo al recoger el cofre: espera un poco por si
                -- el inventario aún no se actualizó y vuelve a encenderlo.
                if os.clock() - offSince >= 3 then
                    offSince = nil
                    setFlag("skhd", true)
                end
                setStatus("Waiting for Sea King's Blood to update...")
            else
                offSince = nil
                setStatus("Sea King's Blood 0/1 | Sea King event running")
            end
            task.wait(1)
        end
        setFlag("skhd", false)
        return alive(token)
    end

    ----------------------------------------------------------
    -- Tentacles
    ----------------------------------------------------------
    local function findTentacles()
        local list = {}
        local monster = workspace:FindFirstChild("Monster")
        local boss = monster and monster:FindFirstChild("Boss")
        if not boss then return list end
        for _, child in ipairs(boss:GetChildren()) do
            if string.find(string.lower(child.Name), "tentacle", 1, true) then
                local part = getTargetPart(child)
                if part then
                    table.insert(list, { Model = child, Part = part })
                end
            end
        end
        return list
    end

    -- Devuelve true si apareció al menos un Tentacle y se eliminaron todos.
    local function killTentacles(token)
        _G.VyrionThirdSeaCombat = true
        local waitStart = os.clock()
        local seenAny, lastSeen = false, 0
        while alive(token) do
            local character, root = getChar()
            local list = findTentacles()
            if #list > 0 then
                seenAny, lastSeen = true, os.clock()
                if character and root then
                    local best, bestDist = list[1], math.huge
                    for _, item in ipairs(list) do
                        local dist = (root.Position - item.Part.Position).Magnitude
                        if dist < bestDist then best, bestDist = item, dist end
                    end
                    enableFarmHover(character)
                    equipSelectedFarmTool()
                    farmTp90(farmAboveCFrame(best.Part))
                    _G.pos_skill = best.Part.CFrame
                    _G.VyrionFarmWaitUntil = 0
                    setStatus(string.format("Attacking Tentacle (%d left)", #list))
                end
            else
                _G.VyrionFarmWaitUntil = os.clock() + 0.75
                if seenAny then
                    setStatus("Tentacles cleared - confirming...")
                    -- Si el juego aún marca TentacleSpawned se espera más (máx. 30 s).
                    local limit = tentacleSpawned() and 30 or 4
                    if os.clock() - lastSeen >= limit then
                        _G.VyrionThirdSeaCombat = false
                        return true
                    end
                else
                    setStatus("Waiting for Tentacle to appear...")
                    local limit = tentacleSpawned() and 45 or 20
                    if os.clock() - waitStart >= limit then
                        _G.VyrionThirdSeaCombat = false
                        return false
                    end
                end
            end
            task.wait(0.15)
        end
        _G.VyrionThirdSeaCombat = false
        return false
    end

    ----------------------------------------------------------
    -- Pausa / restauración de los demás modos de farm
    ----------------------------------------------------------
    local function pauseOtherModes()
        if pausedFlags then return end
        pausedFlags = {}
        for _, flag in ipairs(PAUSE_FLAGS) do
            local setting = _G.Setting and _G.Setting[flag]
            if type(setting) == "table" and setting[1] == true then
                pausedFlags[flag] = true
                setting[1] = false
            end
        end
        _G.m_b7 = false
        _G.m_b8 = false
    end

    local function restoreOtherModes()
        if not pausedFlags then return end
        local skhdWasOn = pausedFlags.skhd == true
        for flag, desired in pairs(pausedFlags) do
            _G.Setting[flag] = _G.Setting[flag] or { false }
            _G.Setting[flag][1] = desired == true
        end
        pausedFlags = nil
        if skhdWasOn then pcall(setFlag, "skhd", true) end
        _G.m_b7 = _G.Setting.conquest and _G.Setting.conquest[1] == true or false
        _G.m_b8 = _G.Setting.conquesthop and _G.Setting.conquesthop[1] == true or false
    end

    local function stop()
        running  = false
        runToken = runToken + 1
        _G.VyrionThirdSeaCombat = false
        _G.VyrionFarmWaitUntil  = 0
        -- El Sea King lo enciende este módulo; se apaga y restoreOtherModes devuelve
        -- su estado original (si el usuario ya lo tenía encendido).
        if flagOn("skhd") then setFlag("skhd", false) end
        restoreOtherModes()
        pcall(releaseFarmCharacter)
        setStatus("Auto Third Sea is off")
    end

    local function finish(message, typ)
        sn(message, typ)
        stop()
        task.defer(function()
            pcall(function() Main:GetToggle("auto_third_sea"):Set(false, true) end)
        end)
        __("auto_third_sea", false)
    end

    ----------------------------------------------------------
    -- Flujo principal
    ----------------------------------------------------------
    local function start()
        if running then return end
        running  = true
        runToken = runToken + 1
        local token = runToken

        pauseOtherModes()
        task.defer(function() pcall(equipSelectedFarmTool) end)
        sn("Auto Third Sea (Beta) started", "Info")

        task.spawn(function()
            local ok, err = pcall(function()
                local craftFails   = 0
                local noTentacle   = 0
                local travelTries  = 0
                local startedAtJack = false
                local warnedNoSource = {}

                while alive(token) do
                    local character = getChar()
                    if not character then
                        setStatus("Waiting for your character...")
                        task.wait(0.5)
                    else
                        local data = readMaterialTable()

                        if hasCache(data) then
                            -- 5) Kraken's Cache listo: The Squid.
                            sn("Kraken's Cache obtained! Going to The Squid...", "Success")
                            setStatus("Talking to The Squid...")
                            if talk(token, SQUID_GUI, { Kind = "npc", Name = SQUID_NPC }) then
                                travelTries = travelTries + 1
                                sn("Teleporting to the Third Sea...", "Info")
                                setStatus("Teleporting to the Third Sea...")
                                local t = os.clock()
                                while alive(token) and game.PlaceId == SECOND_SEA_PLACE
                                    and os.clock() - t < TRAVEL_TIMEOUT do
                                    local char, root = getChar()
                                    if char and root then
                                        enableFarmHover(char)
                                        root.CFrame = CFrame.new(root.Position) * CFrame.Angles(math.rad(-90), 0, 0)
                                    end
                                    local btn = getAcceptButton(SQUID_GUI)
                                    if btn and isShown(btn) and os.clock() - t > 4 then
                                        pressAccept(btn)
                                    end
                                    task.wait(0.25)
                                end
                                if alive(token) and game.PlaceId == SECOND_SEA_PLACE then
                                    if travelTries >= MAX_TRAVEL_TRIES then
                                        finish("Could not travel to the Third Sea. Stopped.", "Error")
                                        return
                                    end
                                    sn("Still in the Second Sea. Trying again...", "Warning")
                                end
                            else
                                task.wait(0.5)
                            end
                        else
                            -- 1) Primero Jack Stones, luego revisar materiales.
                            if not startedAtJack then
                                startedAtJack = true
                                setStatus("Going to Jack Stones...")
                                goToJack(token)
                                data = readMaterialTable()
                            end

                            local ownedByGame = gameOwnsMaterial(HEART_NAME)
                            local heartOwned
                            if ownedByGame ~= nil then
                                heartOwned = ownedByGame
                            else
                                heartOwned = data and (tonumber(data[HEART_NAME]) or 0) > 0
                            end
                            local missing = heartOwned and {} or getMissing(data)

                            if #missing > 0 then
                                -- 2) Faltan materiales: primero los farmeables con mobs, el
                                -- Sea King's Blood al final (depende del evento).
                                local target = nil
                                for _, item in ipairs(missing) do
                                    if item.Name ~= "Sea King's Blood" then target = item; break end
                                end
                                if target then
                                    local source = MOB_SOURCES[target.Name]
                                    if source then
                                        farmMaterialByMobs(token, target.Name, target.Need, source)
                                        startedAtJack = false -- tras farmear vuelve a Jack
                                    else
                                        setStatus(string.format(
                                            "Missing %s %d/%d (no farm source in Second Sea)",
                                            target.Name, target.Have, target.Need))
                                        if not warnedNoSource[target.Name] then
                                            warnedNoSource[target.Name] = true
                                            sn(string.format("Missing %s %d/%d. Get it manually (no known farm source here)",
                                                target.Name, target.Have, target.Need), "Warning")
                                        end
                                        _G.VyrionFarmWaitUntil = os.clock() + 3
                                        task.wait(3)
                                    end
                                else
                                    farmSeaKingBlood(token)
                                    startedAtJack = false
                                end
                            else
                                -- Materiales completos: craftear en Jack Stones.
                                setStatus("Crafting Heart of Sea...")
                                goToJack(token)
                                local before = {}
                                if not heartOwned then
                                    for _, req in ipairs(REQUIRED) do
                                        before[req[1]] = getCount(req[1], readMaterialTable())
                                    end
                                    craftHeartOfSea()
                                    task.wait(1)
                                    local changed = false
                                    local after = readMaterialTable()
                                    for _, req in ipairs(REQUIRED) do
                                        if getCount(req[1], after) ~= before[req[1]] then
                                            changed = true
                                            break
                                        end
                                    end
                                    if not changed and after then
                                        craftFails = craftFails + 1
                                        if craftFails >= 3 then
                                            finish("Crafting Heart of Sea failed 3 times. Stopped.", "Error")
                                            return
                                        end
                                        sn("Craft did not change materials. Retrying...", "Warning")
                                        task.wait(1)
                                    else
                                        craftFails = 0
                                        sn("Heart of Sea crafted. Going to summon the Tentacle...", "Success")
                                    end
                                end

                                if craftFails == 0 and alive(token) then
                                    -- 3) Summon Tentacle
                                    setStatus("Summoning Tentacle...")
                                    local alreadySpawned = tentacleSpawned()
                                    local summoned = alreadySpawned
                                        or talk(token, SUMMON_GUI, { Kind = "spot", Pos = SUMMON_SPOT, Name = "the summon spot" })
                                    if summoned then
                                        sn(alreadySpawned and "Tentacle already spawned. Attacking..."
                                            or "Tentacle summoned. Attacking...", "Info")
                                        -- 4) Matar todos los Tentacle y comprobar el Cache.
                                        local killed = killTentacles(token)
                                        if killed then
                                            noTentacle = 0
                                            setStatus("Checking Kraken's Cache...")
                                            local t = os.clock()
                                            while alive(token) and os.clock() - t < 8 do
                                                if hasCache(readMaterialTable()) then break end
                                                task.wait(0.5)
                                            end
                                            if not hasCache(readMaterialTable()) and alive(token) then
                                                sn("No Kraken's Cache yet. Repeating the process...", "Warning")
                                                startedAtJack = false
                                            end
                                        else
                                            noTentacle = noTentacle + 1
                                            if noTentacle >= 3 then
                                                finish("No Tentacle appeared 3 times. Stopped.", "Error")
                                                return
                                            end
                                            sn("No Tentacle appeared. Repeating the process...", "Warning")
                                            startedAtJack = false
                                        end
                                    else
                                        task.wait(0.5)
                                    end
                                end
                            end
                        end
                    end
                    task.wait(0.15)
                end
            end)
            if not ok then
                warn("[Vyrion AutoThirdSea] " .. tostring(err))
                if token == runToken and running then
                    finish("Auto Third Sea stopped: unexpected error.", "Error")
                end
            end
        end)
    end

    Main:Toggle({
        Title    = "Auto Third Sea (Beta)",
        Flag     = "auto_third_sea",
        Default  = _("auto_third_sea") == true,
        Callback = function(value)
            __("auto_third_sea", value)
            if value then
                start()
            else
                if running then
                    sn("Auto Third Sea stopped", "Warning")
                end
                stop()
            end
        end,
    })

    statusPara = Main:Paragraph({
        Name    = "Status Third Sea",
        Content = "Auto Third Sea is off",
    })

    -- Si venía activado desde la config guardada, arranca al cargar.
    task.defer(function()
        if _("auto_third_sea") == true then start() end
    end)
end
end

Main:Toggle({
    Title    = "Auto Kill all Boss",
    Flag     = "auto_kill_all_boss",
    Default  = _("auto_kill_all_boss") or _("farm_kill_all_boss"),
    Callback = function(value)
        __("auto_kill_all_boss", value)
        __("farm_kill_all_boss", value)
        if value then
            farmStatusOverride = nil
            task.defer(function() equipSelectedFarmTool() end)
        elseif not isAutoKillMobNearEnabled() then
            farmStatusOverride = nil
            if isAutoFarmLevelEnabled() then updateFarmStatus(resolveFarmLevel(), true)
            else releaseFarmCharacter(); updateFarmStatus(nil) end
        end
    end,
})

farmLevelStatus = Main:Paragraph({
    Name    = "Status Farm",
    Content = "Everything is ready to start farming",
})

Main:Toggle({
    Title    = "Auto Kill Mob Near",
    Flag     = "auto_kill_mob_near",
    Default  = _("auto_kill_mob_near"),
    Callback = function(value)
        __("auto_kill_mob_near", value)
        if value then
            farmStatusOverride = nil
            task.defer(function() equipSelectedFarmTool() end)
        elseif not isFarmKillAllBossEnabled() then
            farmStatusOverride = nil
            if isAutoFarmLevelEnabled() then updateFarmStatus(resolveFarmLevel(), true)
            else releaseFarmCharacter(); updateFarmStatus(nil) end
        end
    end,
})

-- Refresca el estado inicial respetando la prioridad de los modos activos.
if isFarmKillAllBossEnabled() then
    setFarmStatus("Auto Kill all Boss | Initializing boss sequence...")
elseif isAutoKillMobNearEnabled() then
    setFarmStatus("Auto Kill Mob Near | Searching for NPC in Monster.Mon...")
else
    updateFarmStatus(resolveFarmLevel(), isAutoFarmLevelEnabled())
end

Main:Slider({
    Title    = "Distance",
    Min      = 200,
    Max      = 1000,
    Default  = _("distancemob"),
    Callback = function(value)
        __("distancemob", value)
    end,
})

--========================================================--
-- SEA KING / HYDRA | target resolver + Skull King-style orbit
-- Uses the existing workspace.SeaMonster.SeaKing spawn; never invokes a summon.
--========================================================--
local seaKingOrbitAngle = 0
local function resolveSeaKingTargetPart(target)
    local function getPart(model)
        if not model then return nil end
        if model:IsA("BasePart") then return model end
        if not model:IsA("Model") then return nil end
        local humanoid = model:FindFirstChildOfClass("Humanoid")
        if humanoid and humanoid.Health <= 0 then return nil end
        return model:FindFirstChild("HumanoidRootPart")
            or model.PrimaryPart
            or model:FindFirstChildWhichIsA("BasePart", true)
    end

    if not target then return nil end
    local direct = getPart(target)
    if direct then return direct end
    for _, descendant in ipairs(target:GetDescendants()) do
        if descendant:IsA("Model") then
            local part = getPart(descendant)
            if part then return part end
        end
    end
    return target:FindFirstChildWhichIsA("BasePart", true)
end

local function applySeaKingOrbit(targetPart, dt)
    local character = LocalPlayer.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not (targetPart and targetPart.Parent and root and humanoid and humanoid.Health > 0) then
        return false
    end

    humanoid.PlatformStand = true
    humanoid.AutoRotate = false
    root.Anchored = false
    seaKingOrbitAngle = seaKingOrbitAngle + ((tonumber(dt) or 0.1) * 2.5)
    local orbit = Vector3.new(math.cos(seaKingOrbitAngle) * 5, 0, math.sin(seaKingOrbitAngle) * 5)
    local position = targetPart.Position + orbit + Vector3.new(0, getFarmDistanceOffset(), 0)
    root.CFrame = CFrame.new(position) * CFrame.Angles(math.rad(-90), 0, 0)
    _G.pos_skill = targetPart.CFrame
    _G.VyrionFarmWaitUntil = 0
    _G.VyrionSeaKingActive = true
    return true
end

--========================================================--
-- EVENTS | UI PLACEHOLDERS
-- Estos toggles solo guardan su estado; todavía no ejecutan lógica.
-- La pestaña se crea únicamente en Second Sea y Third Sea.
--========================================================--
if Events then
    Events:Section("SPAWN TIME FOR EVENTS")

--========================================================--
-- EVENT TIMERS (tab Events): un Paragraph con icono + nombre + tiempo.
-- Usa la misma lógica del detector de LocationMarkGUI: escanea todos los
-- rbxassetid activos y muestra solo los que están activos ahora.
-- Requiere VYRIONUI_v6 (Paragraph con Items).
--========================================================--
do
    local RunService = game:GetService("RunService")
    local LP = game:GetService("Players").LocalPlayer

    -- Nombres fijos por ID de icono (Depth King, Jack, Serpent, Gosh Ship, etc.).
    local EVENT_NAMES = {
        ["88523269369843"]  = "Serpent",
        ["7788782004"]      = "Sk/Hydra",
        ["8620146789"]      = "Gosh Ship",
        ["17583135281"]     = "Kraken",
        ["7718456369"]      = "Jack On Lantern",
        ["126016485634121"] = "Depth King",
        ["118219452269050"] = "Galleon",
        ["104776755060269"] = "Abyssal Tyrant",
    }
    -- Orden de visualización de los eventos con ID fijo.
    local EVENT_ORDER = {
        "88523269369843", "7788782004", "8620146789", "17583135281",
        "7718456369", "126016485634121", "118219452269050", "104776755060269",
    }
    -- Los IDs de Sea Boss Event y Sea Galleon cambian entre spawns.
    -- El nombre visible se determina por los modelos de workspace.SeaMonster,
    -- no por el índice/orden en que aparezcan los iconos.
    local function getSeaMonsterKinds()
        local hasSeaBossEvent, hasSeaGalleon = false, false
        local seaMonster = workspace:FindFirstChild("SeaMonster")
        if not seaMonster then
            return hasSeaBossEvent, hasSeaGalleon
        end

        for _, obj in ipairs(seaMonster:GetChildren()) do
            local name = string.lower(obj.Name)
            if string.find(name, "galleon", 1, true) then
                if string.match(name, "boss%s*$") then
                    hasSeaBossEvent = true
                else
                    hasSeaGalleon = true
                end
            end
        end
        return hasSeaBossEvent, hasSeaGalleon
    end
    -- Brújula y otros iconos que no son eventos.
    local IGNORED_IDS = { ["85874026506238"] = true, ["15000587389"] = true }

    local function idDigits(image)
        return string.match(tostring(image), "(%d+)$")
    end

    -- Devuelve found = { [id] = { Image, Time } } y order = IDs en orden de aparición.
    local function scanActive()
        local found, order = {}, {}
        local pg = LP:FindFirstChildOfClass("PlayerGui")
        if not pg then return found, order end

        for _, marker in ipairs(pg:GetChildren()) do
            if marker.Name == "LocationMarkGUI" then
                for _, d in ipairs(marker:GetDescendants()) do
                    if (d:IsA("ImageLabel") or d:IsA("ImageButton"))
                        and d.Image ~= ""
                        and string.find(d.Image, "rbxassetid://", 1, true) then

                        local id = idDigits(d.Image)
                        if id and not IGNORED_IDS[id] then
                            local time = "Activo"
                            local parent = d.Parent
                            local tt = parent and parent:FindFirstChild("TimeText", true)
                            if not (tt and tt:IsA("TextLabel") and tt.Text ~= "") then
                                tt = d:FindFirstChild("TimeText", true)
                            end
                            if tt and tt:IsA("TextLabel") and tt.Text ~= "" then
                                time = tt.Text
                            end
                            if not found[id] then
                                found[id] = { Image = d.Image, Time = time }
                                table.insert(order, id)
                            elseif found[id].Time == "Activo" and time ~= "Activo" then
                                found[id].Time = time
                            end
                        end
                    end
                end
            end
        end
        return found, order
    end

    -- Devuelve items (para el Paragraph) y una clave estable de estructura
    -- (iconos + nombres, sin el tiempo) para saber cuándo cambió la lista.
    local function buildItems(found, order)
        local items, keyParts = {}, {}
        local function add(id, name)
            local info = found[id]
            if info then
                table.insert(items, {
                    Icon = info.Image,
                    Text = name .. ": " .. info.Time,
                })
                table.insert(keyParts, info.Image .. name)
            end
        end

        for _, id in ipairs(EVENT_ORDER) do
            add(id, EVENT_NAMES[id])
        end

        local unknown = {}
        for _, id in ipairs(order) do
            if found[id] and not EVENT_NAMES[id] then
                table.insert(unknown, id)
            end
        end

        local hasSeaBossEvent, hasSeaGalleon = getSeaMonsterKinds()

        -- Si ambos iconos están activos, se conserva el orden de sus filas
        -- (Sea Boss Event primero y Sea Galleon al final). Si solo hay uno,
        -- se identifica por el modelo activo: el sufijo "Boss" distingue
        -- Sea Boss Event de los modelos Galleon normales.
        if #unknown >= 2 then
            add(unknown[1], "Sea Boss Event")
            add(unknown[2], "Sea Galleon")
            for i = 3, #unknown do
                add(unknown[i], "Sea Event " .. i)
            end
        elseif #unknown == 1 then
            local fixedName
            if hasSeaGalleon and not hasSeaBossEvent then
                fixedName = "Sea Galleon"
            elseif hasSeaBossEvent and not hasSeaGalleon then
                fixedName = "Sea Boss Event"
            elseif hasSeaGalleon then
                -- Si ambos modelos existen pero solo hay un icono desconocido,
                -- prioriza Sea Galleon solo cuando el modelo normal está presente.
                fixedName = "Sea Galleon"
            elseif hasSeaBossEvent then
                fixedName = "Sea Boss Event"
            else
                fixedName = "Sea Boss Event"
            end
            add(unknown[1], fixedName)
        end

        if #items == 0 then
            items[1] = { Text = "No active events" }
            keyParts = { "none" }
        end
        return items, table.concat(keyParts, "|")
    end

    local timerPara = Events:Paragraph({
        Name = "Event Timers",
        Items = (buildItems({}, {})),
    })

    -- Reconstruir el Paragraph es costoso (destruye y crea filas con imágenes).
    -- Se reconstruye al cambiar la lista de eventos, o cada 5 s para refrescar
    -- los tiempos; no cada 0.5 s como antes.
    local TIME_REFRESH = 5
    local lastStructKey, lastSetAt = nil, 0
    local accumulator = 0
    RunService.Heartbeat:Connect(function(dt)
        accumulator += dt
        if accumulator < 0.5 then return end
        accumulator = 0

        local found, order = scanActive()
        local items, structKey = buildItems(found, order)
        local now = os.clock()

        if structKey ~= lastStructKey or now - lastSetAt >= TIME_REFRESH then
            lastStructKey = structKey
            lastSetAt = now
            pcall(function()
                timerPara:Set(items)
            end)
        end
    end)
end
    local function addEventToggle(title, settingKey)
        Events:Toggle({
            Title   = title,
            Flag    = settingKey,
            Default = _(settingKey) == true,
            Callback = function(value)
                __(settingKey, value)
            end,
        })
    end

    if game.PlaceId == 6381829480 then
        Events:Section("SECOND SEA")
        addEventToggle("Auto Kill Sea King / Hydra", "skhd")
        addEventToggle("Auto Kill Ghost Ship", "gs")

        local seaKingStatus = Events:Paragraph({
            Name = "Sea King / Hydra Status",
            Content = "Off",
        })
        local lastSeaKingStatus = nil
        local function setSeaKingEventStatus(value)
            if value == lastSeaKingStatus then return end
            lastSeaKingStatus = value
            pcall(function() seaKingStatus:Set(value) end)
        end
        _G.VyrionSetSeaKingStatus = setSeaKingEventStatus

        -- Cuando Smart AFK está apagado, este worker ejecuta el evento por sí
        -- solo. Si Smart AFK está encendido, su runner de eventos toma el control.
        local seaKingActive = false
        local seaKingLastEquip = 0
        local seaKingIslandTeleportDone = false
        local seaKingIslandTeleportRunning = false
        local seaKingRunService = game:GetService("RunService")

        -- Al activar el toggle, primero teletransportarse a la Legacy Island
        -- activa (el número final puede variar: Legacy Island1, 2, 3, 4...) y
        -- solo después empezar a buscar al Sea King.
        local function teleportToLegacyIslandOnStart()
            if seaKingIslandTeleportRunning or seaKingIslandTeleportDone then return end
            seaKingIslandTeleportRunning = true
            setSeaKingEventStatus("Searching for Legacy Island")

            task.spawn(function()
                local deadline = os.clock() + 25  -- ventana ampliada a 25 s
                local arrived  = false

                while os.clock() < deadline do
                    local islandFolder = workspace:FindFirstChild("Island")
                    local legacyIsland = nil

                    if islandFolder then
                        for _, island in ipairs(islandFolder:GetChildren()) do
                            -- Acepta Legacy Island1, Legacy Island2, … Legacy Island4, etc.
                            if island.Name:match("^Legacy Island%d+$") then
                                legacyIsland = island
                                break
                            end
                        end
                    end

                    local character = LocalPlayer.Character
                    local root = character and character:FindFirstChild("HumanoidRootPart")
                    if legacyIsland and root then
                        -- GetPivot puede fallar si el modelo no tiene PrimaryPart definido.
                        local ok, islandCFrame = pcall(function()
                            return legacyIsland:GetPivot()
                        end)
                        if not ok or typeof(islandCFrame) ~= "CFrame" then
                            task.wait(0.5)
                            continue  -- reintentar hasta encontrar un pivote válido
                        end

                        -- Offset +5 studs vertical para no quedar dentro de geometría.
                        local tpTarget = islandCFrame * CFrame.new(0, 5, 0)
                        setSeaKingEventStatus("Teleporting to " .. legacyIsland.Name)
                        root.CFrame = tpTarget
                        task.wait(0.4)

                        local currentCharacter = LocalPlayer.Character
                        local currentRoot = currentCharacter
                            and currentCharacter:FindFirstChild("HumanoidRootPart")
                        -- Verificación relajada a 30 studs: cubre modelos de isla grandes
                        -- cuyo pivote queda en el centro geométrico (a veces sobre el agua).
                        if currentRoot
                            and (currentRoot.Position - islandCFrame.Position).Magnitude <= 30 then
                            arrived = true
                            break
                        end
                    end
                    task.wait(0.5)
                end

                seaKingIslandTeleportDone = arrived
                seaKingIslandTeleportRunning = false

                if arrived then
                    setSeaKingEventStatus("Searching for Sea King")
                else
                    setSeaKingEventStatus("Legacy Island not found - retrying")
                end
            end)
        end

        -- Vigilante Sea King + cofre. Un único tick compartido con Smart Farming:
        --   1) Sea King visible  -> atacarlo (-90°, órbita). Tiene prioridad sobre el cofre.
        --   2) Sea King NO visible (muerte real o "falsa muerte") y ChestSpawner visible
        --      -> ir allí y quedarse con anti-empuje, vigilando al Sea King en cada
        --      tick; si reaparece se vuelve a atacar al instante.
        --   3) Cofre recogido (desaparece 1.5 s tras haber estado) -> fin del evento.
        -- Sin Smart: el toggle se apaga al recoger el cofre. Con Smart: se suelta el
        -- evento y el flag queda encendido para el siguiente spawn.
        local seaKingChestSeen   = false   -- ya llegamos al cofre en esta ronda
        local seaKingChestMissing = 0      -- segundos sin ver el cofre tras llegar
        local seaKingLostAt = nil          -- instante en que el Sea King dejó de verse
        local SEAKING_HIDE_GRACE = 3       -- s flotando en sitio antes de soltar al personaje
        local SEAKING_CHEST_WAIT = 12      -- Smart: s esperando que aparezca el cofre
        local SEAKING_CHEST_HOLD_MAX = 30  -- Smart: s máximos manteniéndose en el cofre
        local skPhase = false              -- true desde que hay Sea King hasta cerrar la fase
        local skChestSince = nil

        local function findLegacyChestSpawner()
            local islandFolder = workspace:FindFirstChild("Island")
            if not islandFolder then return nil end
            for _, islandModel in ipairs(islandFolder:GetChildren()) do
                if islandModel.Name:match("^Legacy Island%d+$") then
                    local spawner = islandModel:FindFirstChild("ChestSpawner")
                    if spawner then
                        local cf = nil
                        if spawner:IsA("BasePart") then
                            cf = spawner.CFrame
                        elseif spawner:IsA("Model") then
                            local part = spawner:FindFirstChild("RootPart")
                                or spawner.PrimaryPart
                                or spawner:FindFirstChildWhichIsA("BasePart", true)
                            if part then cf = part.CFrame end
                        end
                        if cf then return cf end
                    end
                end
            end
            return nil
        end

        local function skRelease()
            if seaKingActive then
                seaKingActive = false
                _G.VyrionSeaKingActive = false
                releaseFarmCharacter()
            end
        end

        local function finishSeaKingEvent(smartDriven)
            seaKingChestSeen, seaKingChestMissing = false, 0
            seaKingLostAt, skChestSince = nil, nil
            skPhase = false
            _G.VyrionFarmWaitUntil = 0
            skRelease()
            if smartDriven then
                setSeaKingEventStatus("Chest collected - Smart Farming resumes")
                return
            end
            __("skhd", false)
            pcall(function() Events:GetToggle("skhd"):Set(false, true) end)
            setSeaKingEventStatus("Off")
        end

        local function skTick(dt, smartDriven)
            dt = tonumber(dt) or 0.1
            local character = LocalPlayer.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            if not (root and humanoid and humanoid.Health > 0) then return end

            -- 1) Sea King visible: prioridad sobre el cofre.
            local seaMonster = workspace:FindFirstChild("SeaMonster")
            local seaKing = seaMonster and seaMonster:FindFirstChild("SeaKing")
            local targetPart = resolveSeaKingTargetPart(seaKing)
            if targetPart then
                seaKingLostAt, skChestSince = nil, nil
                seaKingChestSeen, seaKingChestMissing = false, 0 -- reapareció: cancela cofre/fin
                skPhase = true
                if applySeaKingOrbit(targetPart, dt) then
                    seaKingActive = true
                    setSeaKingEventStatus("Attacking Sea King")
                    if os.clock() - seaKingLastEquip >= 0.25 then
                        seaKingLastEquip = os.clock()
                        pcall(equipSelectedFarmTool)
                    end
                end
                return
            end

            -- Sea King no visible (muerte real o falsa).
            if skPhase and not seaKingLostAt then seaKingLostAt = os.clock() end

            -- 2) Cofre visible: ir y mantenerse con anti-empuje mientras se vigila al Sea King.
            local chestCF = findLegacyChestSpawner()
            if chestCF then
                skChestSince = skChestSince or os.clock()
                if smartDriven and skPhase and os.clock() - skChestSince >= SEAKING_CHEST_HOLD_MAX then
                    -- Smart no se queda para siempre en un cofre que no desaparece.
                    skPhase, seaKingLostAt, skChestSince = false, nil, nil
                    skRelease()
                    return
                end
                _G.VyrionFarmWaitUntil = os.clock() + 0.2   -- sin M1/skills mientras espera
                _G.VyrionSeaKingActive = false
                enableFarmHover(character)                   -- anti-empuje (PlatformStand + BodyVelocity)
                seaKingActive = true
                local hold = chestCF.Position + Vector3.new(0, 3, 0)
                if (root.Position - hold).Magnitude > 3 then
                    root.CFrame = CFrame.new(hold)
                end
                seaKingChestSeen, seaKingChestMissing = true, 0
                setSeaKingEventStatus("At ChestSpawner - watching for Sea King")
                return
            end
            skChestSince = nil

            -- 3) Cofre ya visitado y desaparecido: recogido. Esperar un instante (parpadeo).
            if seaKingChestSeen then
                seaKingChestMissing = seaKingChestMissing + dt
                if seaKingChestMissing >= 1.5 then
                    finishSeaKingEvent(smartDriven)
                    return
                end
                _G.VyrionFarmWaitUntil = os.clock() + 0.2
                setSeaKingEventStatus("Chest collected - waiting to confirm")
                return
            end

            -- Primer TP a la Legacy Island (solo sin Smart: Smart solo reacciona a eventos).
            if not smartDriven and not seaKingIslandTeleportDone then
                teleportToLegacyIslandOnStart()
                return
            end

            -- Falsa muerte / muerte real sin cofre todavía: flotar en sitio y esperar.
            if skPhase and seaKingLostAt then
                local waited = os.clock() - seaKingLostAt
                if smartDriven and waited >= SEAKING_CHEST_WAIT then
                    skPhase, seaKingLostAt = false, nil
                    skRelease()
                    setSeaKingEventStatus("Sea King gone - Smart Farming resumes")
                    return
                end
                if waited < SEAKING_HIDE_GRACE or smartDriven then
                    enableFarmHover(character)
                    seaKingActive = true
                    _G.VyrionFarmWaitUntil = os.clock() + 0.2
                    setSeaKingEventStatus("Sea King hidden - waiting for it or the chest")
                    return
                end
            end
            skRelease()
            _G.VyrionFarmWaitUntil = os.clock() + 0.75
            setSeaKingEventStatus("Waiting for Sea King / ChestSpawner")
        end

        -- Exports para Smart Farming: mantiene el evento mientras dura la fase
        -- (Sea King -> cofre) y ejecuta el mismo tick que el modo sin Smart.
        _G.VyrionSkDetect = function()
            if skPhase then return workspace end -- sentinela: fase en curso (cofre/espera)
            return nil
        end
        _G.VyrionSkTick = function(dt)
            pcall(skTick, dt, true)
        end

        seaKingRunService.Heartbeat:Connect(function(dt)
            local enabled = _G.Setting and _G.Setting.skhd and _G.Setting.skhd[1] == true
            local smartEnabled = _G.Setting and _G.Setting.smart_afk_farming
                and _G.Setting.smart_afk_farming[1] == true
            if not enabled or smartEnabled then
                if seaKingActive and not (smartEnabled and _G.VyrionSmartEvent == "skhd") then
                    skRelease()
                end
                if smartEnabled and enabled and not _G.VyrionSmartEvent then
                    _G.VyrionFarmWaitUntil = os.clock() + 0.35
                end
                if not enabled then
                    seaKingIslandTeleportDone = false
                    seaKingIslandTeleportRunning = false
                    seaKingChestSeen, seaKingChestMissing = false, 0
                    seaKingLostAt, skChestSince, skPhase = nil, nil, false
                    setSeaKingEventStatus("Off")
                end
                return
            end
            pcall(skTick, dt, false)
        end)
        -- Gosh Ship: workspace.GhostMonster["Ghost Ship"]. Sin Smart: este worker
        -- ataca con el mismo M1/skills/herramienta de Settings que el resto.
        local ghostStatus = Events:Paragraph({
            Name = "Ghost Ship Status",
            Content = "Off",
        })
        local lastGhostStatus = nil
        local function setGhostStatus(value)
            if value == lastGhostStatus then return end
            lastGhostStatus = value
            pcall(function() ghostStatus:Set(value) end)
        end
        local ghostActive = false
        local ghostLostAt = nil        -- gracia anti-"hide" del barco
        local GHOST_HIDE_GRACE = 3

        -- Ghost Ship: reproduce el recorrido de KingGaVY:
        -- workspace.Chest1..Chest6, RootPart.CFrame * CFrame.new(0, 5, 0).
        local CHEST_STEP_DELAY = 0.45  -- espera en cada cofre antes de pasar al siguiente
        local ghostChestRunning = false

        local function getGhostChestCFrame(chest)
            if not chest then return nil end
            if chest:IsA("BasePart") then return chest.CFrame end
            if chest:IsA("Model") then
                local rootPart = chest:FindFirstChild("RootPart")
                    or chest.PrimaryPart
                    or chest:FindFirstChildWhichIsA("BasePart", true)
                if rootPart then return rootPart.CFrame end
            end
            return nil
        end

        local function findNumberedChests()
            local list = {}
            -- Mantener el rango original Chest1 a Chest6 y el orden numérico.
            for index = 1, 6 do
                local chest = workspace:FindFirstChild("Chest" .. index)
                local chestCFrame = chest and getGhostChestCFrame(chest)
                if chest and chestCFrame then
                    table.insert(list, {
                        Obj = chest,
                        Index = index,
                        CFrame = chestCFrame,
                    })
                end
            end
            return list
        end

        local function collectGhostChests()
            if ghostChestRunning then return end
            ghostChestRunning = true
            setGhostStatus("Collecting chests")

            local visited = {}
            local attempts = {}
            local idleSince = nil

            while true do
                -- Si el usuario apaga Auto Kill Ghost Ship, dejar de teletransportarse.
                if not (_G.Setting and _G.Setting.gs and _G.Setting.gs[1] == true) then
                    break
                end
                local character = LocalPlayer.Character
                local root = character and character:FindFirstChild("HumanoidRootPart")
                local chests = findNumberedChests()
                local nextChest = nil

                for _, chestData in ipairs(chests) do
                    if not visited[chestData.Obj]
                        and (attempts[chestData.Obj] or 0) < 3 then
                        nextChest = chestData
                        break
                    end
                end

                if nextChest and not root then
                    -- Murió/reapareciendo: esperar al personaje sin gastar el tiempo de inactividad.
                    idleSince = nil
                    task.wait(0.5)
                elseif nextChest and root then
                    idleSince = nil
                    local targetCFrame = nextChest.CFrame * CFrame.new(0, 5, 0)
                    attempts[nextChest.Obj] = (attempts[nextChest.Obj] or 0) + 1

                    root.CFrame = targetCFrame
                    task.wait(CHEST_STEP_DELAY)

                    -- Solo marcarlo visitado después de comprobar el TP
                    -- o si el cofre desapareció del Workspace.
                    local currentRoot = LocalPlayer.Character
                        and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                    local chestStillExists = nextChest.Obj.Parent == workspace
                    local arrived = currentRoot
                        and (currentRoot.Position - targetCFrame.Position).Magnitude <= 10

                    if not chestStillExists or arrived then
                        visited[nextChest.Obj] = true
                    elseif attempts[nextChest.Obj] >= 3 then
                        visited[nextChest.Obj] = true
                    end
                else
                    idleSince = idleSince or os.clock()
                    if os.clock() - idleSince >= 8 then break end
                    task.wait(0.5)
                end
            end

            releaseFarmCharacter()
            local gsOn = _G.Setting and _G.Setting.gs and _G.Setting.gs[1] == true
            setGhostStatus(gsOn and "Waiting for Ghost Ship" or "Off")
            ghostChestRunning = false
        end
        _G.VyrionCollectGhostChests = collectGhostChests

        task.spawn(function()
            while true do
                task.wait(0.15)
                local enabled = _G.Setting and _G.Setting.gs and _G.Setting.gs[1] == true
                local smartEnabled = _G.Setting and _G.Setting.smart_afk_farming
                    and _G.Setting.smart_afk_farming[1] == true
                if enabled and not smartEnabled then
                    local ghostFolder = workspace:FindFirstChild("GhostMonster")
                    local ship = ghostFolder and ghostFolder:FindFirstChild("Ghost Ship")
                    local shipHumanoid = ship and ship:FindFirstChildOfClass("Humanoid")
                    -- El modelo del barco puede quedarse en Workspace después de morir.
                    -- No volver a perseguir su RootPart si su Humanoid ya tiene 0 HP.
                    local shipAlive = ship and ship.Parent
                        and (not shipHumanoid or shipHumanoid.Health > 0)
                    local part = shipAlive and resolveSeaKingTargetPart(ship) or nil
                    local character = LocalPlayer.Character
                    local root = character and character:FindFirstChild("HumanoidRootPart")
                    local chestList = findNumberedChests()

                    if #chestList > 0 and not part then
                        -- El barco ya no está (desapareció o murió): cofres 1x1.
                        ghostLostAt = nil
                        if ghostActive then
                            ghostActive = false
                            releaseFarmCharacter()
                        end
                        if not ghostChestRunning then
                            task.spawn(collectGhostChests)
                        end
                        _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        setGhostStatus("Collecting chests")
                    elseif part and part.Parent and root then
                        ghostLostAt = nil
                        ghostActive = true
                        enableFarmHover(character)
                        equipSelectedFarmTool()
                        farmTp90(farmAboveCFrame(part))
                        _G.pos_skill = part.CFrame
                        _G.VyrionFarmWaitUntil = 0
                        setGhostStatus("Attacking Ghost Ship")
                    else
                        if ghostActive then
                            -- Puede ser un ocultamiento breve: flotar 3 s antes de soltarlo.
                            ghostLostAt = ghostLostAt or os.clock()
                            if os.clock() - ghostLostAt < GHOST_HIDE_GRACE then
                                if character then enableFarmHover(character) end
                                _G.VyrionFarmWaitUntil = os.clock() + 0.2
                                setGhostStatus("Ghost Ship hidden - waiting")
                            else
                                ghostActive = false
                                ghostLostAt = nil
                                releaseFarmCharacter()
                                _G.VyrionFarmWaitUntil = os.clock() + 0.75
                                setGhostStatus("Waiting for Ghost Ship / chests")
                            end
                        else
                            ghostLostAt = nil
                            _G.VyrionFarmWaitUntil = os.clock() + 0.75
                            setGhostStatus("Waiting for Ghost Ship")
                        end
                    end
                else
                    ghostLostAt = nil
                    if ghostActive then
                        ghostActive = false
                        releaseFarmCharacter()
                    end
                    setGhostStatus("Off")
                end
            end
        end)
    elseif game.PlaceId == 15759515082 then
        Events:Section("THIRD SEA")
        addEventToggle("Auto Kill Galleon", "ship")
        addEventToggle("Auto Boss Event", "seaevent")
        addEventToggle("Auto Kill Pteranodon", "pteranodon")
        addEventToggle("Auto Kill Lord of Saber", "lord_saber")
        addEventToggle("Auto Kill Depth King", "auto_kill_depth_king")

        -- Auto Boss Event: Kraken (workspace.Monster.Boss.FuryTentacle) y los monstruos
        -- de workspace.SeaMonster (menos Galleon). En KingGaVY era un Stepped sobre el
        -- flag "seaevent"; en Vyrion el toggle existía pero sin ningún worker.
        -- Mismo ataque que King Samurai / Ms. Mother: -90° encima del objetivo, con
        -- prioridad sobre otros farms y M1/skills de Settings sobre _G.pos_skill.
        -- Con Smart Farming encendido lo toma su runner (eventos Kraken / Sea Monster).
        local seaEventStatus = Events:Paragraph({
            Name    = "Boss Event Status",
            Content = "Off",
        })
        local lastSeaEventStatus = nil
        local function setSeaEventStatus(text)
            if text == lastSeaEventStatus then return end
            lastSeaEventStatus = text
            pcall(function() seaEventStatus:Set(text) end)
        end

        local function seaEventRoot(model)
            if not model or not model.Parent then return nil end
            local hum = model:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health <= 0 then return nil end
            return model:FindFirstChild("HumanoidRootPart")
                or model.PrimaryPart
                or model:FindFirstChildWhichIsA("BasePart", true)
        end

        local function findSeaEventTarget()
            local monster = workspace:FindFirstChild("Monster")
            local bossFolder = monster and monster:FindFirstChild("Boss")
            local kraken = bossFolder and bossFolder:FindFirstChild("FuryTentacle")
            local krakenPart = seaEventRoot(kraken)
            if krakenPart then return kraken, krakenPart, "Kraken" end

            local sea = workspace:FindFirstChild("SeaMonster")
            if sea then
                for _, obj in ipairs(sea:GetChildren()) do
                    local lname = string.lower(obj.Name)
                    if not (string.find(lname, "galleon", 1, true) or string.find(lname, "galeon", 1, true)) then
                        local part = seaEventRoot(obj)
                        if part then return obj, part, obj.Name end
                    end
                end
            end
            return nil, nil, nil
        end

        task.spawn(function()
            local attacking = false
            local function stopAttack()
                if not attacking then return end
                attacking = false
                _G.VyrionFollowIsBoss = false
                _G.VyrionBossPriorityUntil = 0
                releaseFarmCharacter()
                if _G.VyrionReleaseAim then pcall(_G.VyrionReleaseAim) end
            end

            while true do
                task.wait(0.15)
                local on = _("seaevent") == true
                local smartOn = _("smart_afk_farming") == true
                if on and not smartOn then
                    local character = LocalPlayer.Character
                    local root = character and character:FindFirstChild("HumanoidRootPart")
                    local model, part, label = findSeaEventTarget()
                    if root and model and part then
                        attacking = true
                        _G.VyrionBossPriorityUntil = os.clock() + 0.4
                        _G.VyrionBossPos = part.CFrame
                        _G.VyrionFollowIsBoss = true
                        enableFarmHover(character)
                        equipSelectedFarmTool()
                        _G.VyrionBossCall = true
                        farmTp90(farmAboveCFrame(part))
                        _G.VyrionBossCall = false
                        _G.pos_skill = part.CFrame
                        _G.VyrionFarmWaitUntil = 0
                        setSeaEventStatus("Attacking " .. tostring(label))
                    else
                        stopAttack()
                        _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        setSeaEventStatus("Waiting for Kraken / sea monster...")
                    end
                else
                    stopAttack()
                    setSeaEventStatus(on and "Smart Farming is handling it" or "Off")
                end
            end
        end)

        -- Auto Kill Galleon independiente: cuando Smart Farming está apagado,
        -- persigue únicamente los modelos Galleon exactos de workspace.SeaMonster.
        -- Usa el arma elegida, la altura/slider de Farm y los toggles globales
        -- de M1/skills de Settings mediante _G.pos_skill.
        local galleonStatus = Events:Paragraph({
            Name = "Galleon Status",
            Content = "Off",
        })
        local lastGalleonStatus = nil
        local function setGalleonStatus(value)
            if value == lastGalleonStatus then return end
            lastGalleonStatus = value
            pcall(function() galleonStatus:Set(value) end)
        end

        local GALLEON_BOSS_NAMES = {
            ["Whale Galleon Boss"] = true,
            ["Ghost Galleon Boss"] = true,
            ["Kraken Galleon Boss"] = true,
            ["Shark Galleon Boss"] = true,
            ["Royal Galleon Boss"] = true,
        }
        local function findStandaloneGalleon()
            local sea = workspace:FindFirstChild("SeaMonster")
            if not sea then return nil, nil, nil end
            for name in pairs(GALLEON_BOSS_NAMES) do
                local model = sea:FindFirstChild(name)
                if model and model:IsA("Model") then
                    local hum = model:FindFirstChildOfClass("Humanoid")
                    local part = seaEventRoot(model)
                    if part and (not hum or hum.Health > 0) then
                        return model, part, name
                    end
                end
            end
            return nil, nil, nil
        end

        -- Estabilizador dedicado: Galleon puede empujar al personaje por colisión.
        -- BodyPosition corrige continuamente la posición aérea relativa al boss.
        local function enableGalleonFlight(character, targetPart)
            local root = character and character:FindFirstChild("HumanoidRootPart")
            if not root or not targetPart or not targetPart.Parent then return end
            local bodyClip = root:FindFirstChild("BodyClip")
            if bodyClip and bodyClip:IsA("BodyVelocity") then
                bodyClip.MaxForce = Vector3.zero
                bodyClip.Velocity = Vector3.zero
            end
            local hold = root:FindFirstChild("GalleonFlightHold")
            if not hold then
                hold = Instance.new("BodyPosition")
                hold.Name = "GalleonFlightHold"
                hold.Parent = root
            end
            hold.MaxForce = Vector3.new(1e9, 1e9, 1e9)
            hold.P = 1e6
            hold.D = 1e5
            hold.Position = targetPart.Position + Vector3.new(0, getFarmDistanceOffset(), 0)
            local gyro = root:FindFirstChild("FarmLevelGyro")
            if gyro and gyro:IsA("BodyGyro") then
                gyro.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
                gyro.P = 1e6
                gyro.D = 1e5
                gyro.CFrame = CFrame.new(root.Position) * CFrame.Angles(math.rad(-90), 0, 0)
            end
        end

        local function disableGalleonFlight(character)
            local root = character and character:FindFirstChild("HumanoidRootPart")
            local hold = root and root:FindFirstChild("GalleonFlightHold")
            if hold then hold:Destroy() end
        end
        _G.VyrionEnableGalleonFlight = enableGalleonFlight
        _G.VyrionDisableGalleonFlight = disableGalleonFlight

        -- Estos cuatro eventos siempre pueden interrumpir Galleon, incluso
        -- cuando Smart Farming está apagado. Los demás farms quedan por debajo.
        local function hasHigherPriorityGalleonTarget()
            if _("auto_serpent") == true then
                local areas = workspace:FindFirstChild("Areas")
                if areas and areas:FindFirstChild("SerpentLocation") then return true end
            end

            if _("auto_kill_jack_lantern") == true then
                local monster = workspace:FindFirstChild("Monster")
                local bosses = monster and monster:FindFirstChild("Boss")
                if bosses then
                    for _, boss in ipairs(bosses:GetChildren()) do
                        local name = string.lower(boss.Name)
                        if (string.find(name, "jack o lantern", 1, true)
                            or string.find(name, "jack o' lantern", 1, true))
                            and seaEventRoot(boss) then
                            return true
                        end
                    end
                end
            end

            if _("auto_kill_depth_king") == true and type(_G.VyrionDkDetect) == "function" then
                local ok, target = pcall(_G.VyrionDkDetect)
                if ok and target then return true end
            end

            if _("seaevent") == true then
                local model, part = findSeaEventTarget()
                if model and part then return true end
            end
            return false
        end

        task.spawn(function()
            local attacking = false
            local function stopGalleon()
                if attacking then
                    attacking = false
                    _G.VyrionFollowIsBoss = false
                    _G.VyrionBossPriorityUntil = 0
                    disableGalleonFlight(LocalPlayer.Character)
                    releaseFarmCharacter()
                    if _G.VyrionReleaseAim then pcall(_G.VyrionReleaseAim) end
                end
            end

            while true do
                task.wait(0.15)
                local enabled = _("ship") == true
                local smartOn = _("smart_afk_farming") == true
                local higherPriority = enabled and not smartOn and hasHigherPriorityGalleonTarget()
                if enabled and not smartOn and not higherPriority then
                    local character = LocalPlayer.Character
                    local root = character and character:FindFirstChild("HumanoidRootPart")
                    local model, part, label = findStandaloneGalleon()
                    if root and model and part then
                        attacking = true
                        _G.VyrionBossPriorityUntil = os.clock() + 0.4
                        _G.VyrionBossPos = part.CFrame
                        _G.VyrionFollowIsBoss = true
                        enableFarmHover(character)
                        enableGalleonFlight(character, part)
                        equipSelectedFarmTool()
                        _G.VyrionBossCall = true
                        farmTp90(farmAboveCFrame(part))
                        enableGalleonFlight(character, part) -- reafirma la posición tras el TP
                        _G.VyrionBossCall = false
                        _G.pos_skill = part.CFrame
                        _G.VyrionFarmWaitUntil = 0
                        setGalleonStatus("Attacking " .. tostring(label))
                    else
                        stopGalleon()
                        _G.VyrionFarmWaitUntil = os.clock() + 0.5
                        setGalleonStatus(enabled and "Searching for Galleon Boss..." or "Off")
                    end
                else
                    stopGalleon()
                    if not enabled then
                        setGalleonStatus("Off")
                    elseif smartOn then
                        setGalleonStatus("Smart Farming is handling it")
                    else
                        setGalleonStatus("Waiting for higher-priority event")
                    end
                end
            end
        end)
    end

end

--========================================================--
-- VYRION | AUTO KILL DEPTH KING (Third Sea, tab Events)
-- Misma lógica que Sea King con cofre:
--   1) Si workspace.Monster.Boss["Depth King"] existe, lo ataca con -90°
--      y M1/skills de Settings (igual que Auto Boss Event).
--   2) Si el cofre (DEPTH_KING_CHEST_NAME) está visible y NO hay Depth King
--      vivo, va allí y espera (buscándolo en la carpeta en cada tick: si
--      reaparece tras una falsa muerte, vuelve a atacarlo). Cuando se recoge
--      el cofre, el toggle se apaga (como Sea King).
--   3) Si no aparece el Depth King, TP a workspace.Island["Gate of Behemoth N"]
--      (N cambia siempre, se busca por patrón) y espera allí.
-- Smart Farming tiene prioridad: si tiene un evento activo, este worker espera.
--========================================================--
do
    if Events and game.PlaceId == 15759515082 then
        local RunService  = game:GetService("RunService")
        local LocalPlayer = game:GetService("Players").LocalPlayer

        local DEPTH_KING_NAME = "Depth King"
        -- PENDIENTE: nombre exacto del cofre del Depth King (se completa después).
        -- Cofre: workspace.Island["Gate of Behemoth N"].Map.ChestPoint (N aleatorio).
        local GATE_PATTERN = "^Gate of Behemoth%s*%d+$"
        local GATE_RADIUS  = 30   -- studs para considerar que ya estamos en el gate
        local HIDE_GRACE   = 3    -- s para confirmar que no fue solo un ocultamiento
        local DK_HEIGHT    = 30   -- altura fija sobre el Depth King (ignora el slider farm_distance)

        local dkStatus = Events:Paragraph({ Name = "Depth King Status", Content = "Off" })
        local lastDkStatus = nil
        local function setDkStatus(text)
            if text == lastDkStatus then return end
            lastDkStatus = text
            pcall(function() dkStatus:Set(text) end)
        end

        local function dkEnabled()
            local s = _G.Setting and _G.Setting.auto_kill_depth_king
            return s and s[1] == true
        end

        local function dkRoot(model)
            if not model or not model.Parent then return nil end
            local hum = model:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health <= 0 then return nil end
            return model:FindFirstChild("HumanoidRootPart")
                or model.PrimaryPart
                or model:FindFirstChildWhichIsA("BasePart", true)
        end

        -- workspace.Monster.Boss["Depth King"]
        local function findDepthKing()
            local monster = workspace:FindFirstChild("Monster")
            local folder  = monster and monster:FindFirstChild("Boss")
            local boss    = folder and folder:FindFirstChild(DEPTH_KING_NAME)
            local part    = dkRoot(boss)
            if part then return boss, part end
            return nil, nil
        end

        -- Posición de ataque fija: 30 studs encima del boss, sin usar farm_distance.
        local function dkAboveCFrame(targetRoot)
            local pos = targetRoot.Position
            return CFrame.new(pos.X, pos.Y + DK_HEIGHT, pos.Z)
        end

        local function findDepthKingChest()
            local islands = workspace:FindFirstChild("Island")
            if not islands then return nil end
            for _, island in ipairs(islands:GetChildren()) do
                if island.Name:match(GATE_PATTERN) then
                    local map   = island:FindFirstChild("Map")
                    local chest = map and map:FindFirstChild("ChestPoint")
                    if chest then
                        if chest:IsA("BasePart") then return chest end
                        return chest:FindFirstChild("RootPart")
                            or chest.PrimaryPart
                            or chest:FindFirstChildWhichIsA("BasePart", true)
                    end
                end
            end
            return nil
        end

        -- workspace.Island["Gate of Behemoth N"] (N variable)
        local function findGateBehemoth()
            local islands = workspace:FindFirstChild("Island")
            if not islands then return nil end
            for _, island in ipairs(islands:GetChildren()) do
                if island.Name:match(GATE_PATTERN) then
                    local ok, cf = pcall(function() return island:GetPivot() end)
                    if ok and typeof(cf) == "CFrame" then return cf end
                end
            end
            return nil
        end

        local chestSeen, chestMissing = false, 0
        local bossActive, lostAt, lastEquip = false, nil, 0
        -- true desde que aparece el Depth King hasta que se recoge el cofre.
        -- Smart Farming usa esta fase para no soltar el evento al morir el boss.
        local dkPhase = false

        local function releaseDepthKing()
            bossActive = false
            _G.VyrionFollowIsBoss = false
            _G.VyrionBossPriorityUntil = 0
            releaseFarmCharacter()
            if _G.VyrionReleaseAim then pcall(_G.VyrionReleaseAim) end
        end

        local function finishDepthKing()
            chestSeen, chestMissing = false, 0
            dkPhase = false
            releaseDepthKing()
            _G.VyrionFarmWaitUntil = 0
            __("auto_kill_depth_king", false)
            pcall(function() Events:GetToggle("auto_kill_depth_king"):Set(false, true) end)
            setDkStatus("Off")
        end

        local function dkTick(dt)
            local character = LocalPlayer.Character
            local root      = character and character:FindFirstChild("HumanoidRootPart")
            local humanoid  = character and character:FindFirstChildOfClass("Humanoid")
            if not (root and humanoid and humanoid.Health > 0) then return end

            -- 1) Depth King vivo en workspace.Monster.Boss: SIEMPRE tiene prioridad,
            -- incluso con el cofre visible. Así, tras una falsa muerte (aparece el
            -- cofre pero el boss sigue/vuelve a la carpeta) se vuelve a atacar.
            local chest = findDepthKingChest()
            local _, bossPart = findDepthKing()
            if bossPart then
                lostAt = nil
                bossActive = true
                dkPhase = true
                chestSeen, chestMissing = false, 0 -- el cofre era falso: reinicia su confirmación
                _G.VyrionBossPriorityUntil = os.clock() + 0.4
                _G.VyrionBossPos = bossPart.CFrame
                _G.VyrionFollowIsBoss = true
                enableFarmHover(character)
                if os.clock() - lastEquip >= 0.25 then
                    lastEquip = os.clock()
                    equipSelectedFarmTool()
                end
                _G.VyrionBossCall = true
                farmTp90(dkAboveCFrame(bossPart))
                _G.VyrionBossCall = false
                _G.pos_skill = bossPart.CFrame
                _G.VyrionFarmWaitUntil = 0
                setDkStatus(chest and "Attacking Depth King (false death)" or "Attacking Depth King")
                return
            end

            -- 2) Sin boss vivo y cofre visible: va al cofre y espera, mientras
            -- cada tick sigue buscando al Depth King en la carpeta (paso 1).
            if chest then
                dkPhase = true
                bossActive = false
                _G.VyrionFollowIsBoss = false
                _G.VyrionBossPriorityUntil = 0
                enableFarmHover(character)
                _G.VyrionFarmWaitUntil = os.clock() + 0.2
                root.CFrame = CFrame.new(chest.Position + Vector3.new(0, 3, 0))
                chestSeen, chestMissing = true, 0
                setDkStatus("At chest - searching Depth King")
                return
            end
            if chestSeen then
                chestMissing = chestMissing + dt
                if chestMissing >= 1.5 then
                    finishDepthKing()
                    return
                end
                _G.VyrionFarmWaitUntil = os.clock() + 0.2
                setDkStatus("Chest collected - waiting to confirm")
                return
            end

            -- Boss oculto un instante: esperar la gracia antes de soltarlo.
            if bossActive then
                lostAt = lostAt or os.clock()
                if os.clock() - lostAt < HIDE_GRACE then
                    enableFarmHover(character)
                    _G.VyrionFarmWaitUntil = os.clock() + 0.2
                    setDkStatus("Depth King hidden - waiting")
                    return
                end
                releaseDepthKing()
            end
            lostAt = nil

            -- 3) No aparece: TP a Gate of Behemoth N y esperar allí.
            _G.VyrionFarmWaitUntil = os.clock() + 0.75
            local gateCF = findGateBehemoth()
            if not gateCF then
                setDkStatus("Gate of Behemoth not found - waiting")
                return
            end
            if (root.Position - gateCF.Position).Magnitude > GATE_RADIUS then
                root.CFrame = gateCF * CFrame.new(0, 5, 0)
                setDkStatus("Teleporting to Gate of Behemoth")
            else
                setDkStatus("Waiting for Depth King")
            end
        end

        -- Exports para Smart Farming: detección de la fase completa del Depth King
        -- (boss -> cofre) y un tick que Smart puede ejecutar mientras tiene prioridad.
        _G.VyrionDkDetect = function()
            local boss = findDepthKing()
            if boss then return boss end
            local chest = findDepthKingChest()
            if chest then return chest end
            if dkPhase then return workspace end -- sentinela: fase en curso (gate/cofre)
            return nil
        end
        _G.VyrionDkTick = function(dt)
            pcall(dkTick, dt)
        end

        RunService.Heartbeat:Connect(function(dt)
            dt = tonumber(dt) or 0.1
            if not dkEnabled() then
                if bossActive then releaseDepthKing() end
                chestSeen, chestMissing, lostAt = false, 0, nil
                dkPhase = false
                setDkStatus("Off")
                return
            end
            -- Smart Farming ocupado con otro evento: no competimos por el personaje.
            if _G.VyrionSmartEvent ~= nil then
                if bossActive then releaseDepthKing() end
                setDkStatus("Smart Farming is handling it")
                return
            end
            pcall(dkTick, dt)
        end)
    end
end


--========================================================--
-- MATERIAL/ITEM | FARM MATERIAL
-- Migrado de KinglegacyGAVY (material() + Stepped de _G.ib_mb).
-- Flags originales conservados: "material" (dropdown) y "farmmaterial" (toggle).
-- Comportamiento original: se queda en el punto de espera de la zona y, cuando
-- aparece un mob "Lv. N]" de la lista del material, se coloca encima de él
-- (offset = Setting.distance), marca _G.check / _G.pos_skill si queda a < 50
-- studs, y NO ejecuta M1 (el golpe lo da el jugador).
--========================================================--
do
    local PLACE_FIRST = 4520749081
    local PLACE_SECOND = 6381829480
    local PLACE_THIRD = 15759515082

    local function v(x, y, z)
        return Vector3.new(x, y, z)
    end

    -- { nombre original, { niveles de mob }, punto de espera }
    -- Position = nil -> se toma de la tabla FarmLevel (el original no lo definía
    -- para Iron y Essence of Fire y reutilizaba la posición del material anterior).
    local MATERIALS = {
        [PLACE_THIRD] = {
            { "Sea Artifact", { 4000 }, v(1674, 47, 1015) },
            { "Shark's Fin", { 4150 }, v(1786, 66, 86) },
            { "Leather", { 4325 }, v(4865, 45, 9876) },
            { "Shark's Canine", { 4450, 4400 }, v(-506, 26, -8673) },
            { "Coral", { 4050 }, v(2888, 35, 993) },
            { "Pearl", { 4050 }, v(2888, 35, 993) },
        },
        [PLACE_SECOND] = {
            { "Iron", { 2250, 2400, 2450 }, nil },
            { "Rusted Scrap", { 2250, 2400, 2450 }, v(-4114, 57, 113) },
            { "Carrot", { 2450 }, v(-4572, 162, -838) },
            { "Samurai Badage", { 2500, 2650 }, v(-4969, 105, -1007) },
            { "Bread Crumbs", { 3200 }, v(-7, 77, 8164) },
            { "Ice Cystal", { 3300 }, v(-832, 69, -2860) },
            { "Magma Cystal", { 3325 }, v(-152, 173, -3579) },
            { "Essence of Fire", { 3200 }, nil },
            { "Lost Ruby", { 3175 }, v(2048, 49, 1632) },
            { "Pile of Bones", { 3050 }, v(-6400, 78, 6907) },
            { "Dragon's Orb", { 3100 }, v(-5926, 98, 7183) },
            { "Lucidus's Totem", { 3550, 3500 }, v(-9993, 87, 421) },
            { "Dark Beard's Totem", { 3425, 3450, 3400 }, v(-9647, 114, -4483) },
        },
        [PLACE_FIRST] = {
            { "Rusted Scrap", { 50, 400, 1000, 1050 }, v(-764, 97, -3546) },
            { "Fresh Fish", { 180 }, v(-856, 52, -1422) },
            { "Leather", { 100 }, v(-2122, 92, -2549) },
            { "Thief's rag", { 675, 575 }, v(-2750, 73, -777) },
            { "Angellic's Feather", { 800, 900 }, v(-4589, 222, 1151) },
            { "Gunpowder", { 1200, 1400, 1350 }, v(-1308, 69, 2148) },
            { "Undead's Ooze", { 1500 }, v(-2789, 16, 4188) },
            { "Twilight's Orb", { 1650 }, v(-2849, 20, 4319) },
            { "Shark's Canine", { 2200 }, v(-1801, 40, 6451) },
        },
    }

    ----------------------------------------------------------
    -- Datos derivados de FarmLevel (nombre/tipo para el texto)
    ----------------------------------------------------------
    local function findFarmLevelEntry(level)
        local seaEntries = getCurrentSeaEntries()
        for _, e in ipairs(seaEntries) do
            if (e[8] or e[1]) == level then
                return e
            end
        end
        for _, e in ipairs(seaEntries) do
            if level >= e[1] and level <= e[2] then
                return e
            end
        end
        return nil
    end

    -- "Kill 4 Skull Pirates" -> "Skull Pirate" | "Kill 1 Duke" -> "Duke"
    local function plainQuestName(quest)
        local text = tostring(quest or "")
        local count = tonumber(text:match("^Kill%s+(%d+)"))
        local name = text:gsub("^Kill%s+", ""):gsub("^%d+%s+", ""):gsub("%s+$", "")
        if count and count > 1 and #name > 1 and name:sub(-1) == "s" and name:sub(-2) ~= "ss" then
            name = name:sub(1, -2)
        end
        return name
    end

    -- El nivel real del modelo puede diferir del inicio del rango de la misión
    -- (ej. Leather: rango 4325, mob Lv. 4350). Se aceptan ambos niveles.
    local function expandLevels(levels)
        local result, seen = {}, {}
        local function add(level)
            if level and not seen[level] then
                seen[level] = true
                table.insert(result, level)
            end
        end
        for _, level in ipairs(levels) do
            add(level)
            for _, e in ipairs(getCurrentSeaEntries()) do
                if e[1] == level and e[8] then
                    add(e[8])
                end
            end
        end
        return result
    end

    local entries, byName, options = {}, {}, {}
    for _, raw in ipairs(MATERIALS[game.PlaceId] or {}) do
        local position = raw[3]
        if not position then
            local e = findFarmLevelEntry(raw[2][1])
            if e then
                position = Vector3.new(e[5], e[6], e[7])
            end
        end
        local entry = {
            Name = raw[1],
            BaseLevel = raw[2][1],
            Levels = expandLevels(raw[2]),
            Position = position,
        }
        table.insert(entries, entry)
        byName[entry.Name] = entry
        table.insert(options, entry.Name)
    end

    ----------------------------------------------------------
    -- Estado
    ----------------------------------------------------------
    local selectedName = nil
    local savedMaterial = _("material")
    if type(savedMaterial) == "string" and byName[savedMaterial] then
        selectedName = savedMaterial -- ignora "Material : Select" o materiales de otro sea
    end

    local materialStatus = nil
    local farmToggle = nil
    local lastStatusText = nil
    local lastTargetKey = nil
    local pendingNotify = false
    local stickyMob = nil

    local function getSelectedEntry()
        return selectedName and byName[selectedName] or nil
    end

    local function idleStatusText()
        local entry = getSelectedEntry()
        if not entry then
            return "Waiting for Item Material to farm"
        end
        return string.format("Selected %s waiting for activation", entry.Name)
    end

    local function setMaterialStatus(text)
        -- Si Auto Farm Candies está activo, el worker de Candy escribe el mismo Paragraph.
        local candySetting = _G.Setting and _G.Setting.auto_farm_candies
        if candySetting and candySetting[1] == true then
            lastStatusText = text
            return
        end
        local full = text .. (_G.VyrionCandyLine and _G.VyrionCandyLine() or "")
        if full == lastStatusText then return end
        lastStatusText = full
        if materialStatus then
            pcall(function() materialStatus:Set(full) end)
        end
    end

    -- Anti-spam local del tab Material/Ítem: aunque notifyWithSound ya filtra
    -- globalmente, aquí añadimos un cooldown por contenido específico del tab
    -- para evitar notificaciones duplicadas en cambios rápidos de objetivo.
    local _matLastNotifyText = ""
    local _matLastNotifyTime = 0
    local MAT_NOTIFY_COOLDOWN = 4 -- segundos

    local function notifyMaterial(text, kind)
        local t = os.clock()
        -- Warnings siempre pasan (son acciones explícitas del usuario).
        local isWarning = (kind == "Warning" or kind == "Error")
        if not isWarning and text == _matLastNotifyText and (t - _matLastNotifyTime) < MAT_NOTIFY_COOLDOWN then
            return
        end
        _matLastNotifyText = text
        _matLastNotifyTime = t
        notifyWithSound({
            Title   = "Vyrion Hub | Material",
            Content = text,
            Type    = kind or "Info",
            Icon    = "target",
            Duration = 4,
        })
    end

    ----------------------------------------------------------
    -- Búsqueda del objetivo (misma regla del original: "Lv. N]" en
    -- cualquier carpeta de workspace.Monster, con vida > 0)
    ----------------------------------------------------------
    -- Objetivos fijos en Second Sea. Si el mob no aparece, espera en su punto.
    local SPECIAL_MATERIAL_TARGETS = {
        ["Rusted Scrap"] = { Mob = "Powerful Beast Pirate [Lv. 2450]", Wait = v(-4580, 152, -818) },
        ["Iron"]         = { Mob = "Beast Pirate [Lv. 2250]",          Wait = v(-4129, 79, -88) },
        ["Carrot"]       = { Mob = "Beast Pirate [Lv. 2250]",          Wait = v(-4129, 79, -88) },
    }

    local function findSpecialMaterialTarget(entry)
        if game.PlaceId ~= PLACE_SECOND then return nil end
        local cfg = SPECIAL_MATERIAL_TARGETS[entry.Name]
        if not cfg then return nil end
        local monster = workspace:FindFirstChild("Monster")
        local mon     = monster and monster:FindFirstChild("Mon")
        local mob     = mon and mon:FindFirstChild(cfg.Mob)
        local hum     = mob and mob:FindFirstChildOfClass("Humanoid")
        local mobRoot = mob and mob:FindFirstChild("HumanoidRootPart")
        if mob and hum and mobRoot and hum.Health > 0 then
            return { Mob = mob, Folder = "Mon", Level = tonumber(string.match(cfg.Mob, "Lv%. (%d+)")), Wait = cfg.Wait }
        end
        return { Wait = cfg.Wait }
    end

    local function findMaterialMob(levels)
        local monsterRoot = workspace:FindFirstChild("Monster")
        if not monsterRoot then
            return nil
        end

        local candidates = {}
        for _, level in ipairs(levels) do
            local needle = "Lv. " .. tostring(level) .. "]"
            for _, folder in ipairs(monsterRoot:GetChildren()) do
                if folder:IsA("Folder") then
                    for _, mob in ipairs(folder:GetChildren()) do
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                        if humanoid and mobRoot and humanoid.Health > 0
                            and string.find(mob.Name, needle, 1, true) then
                            table.insert(candidates, { Mob = mob, Folder = folder.Name, Level = level })
                        end
                    end
                end
            end
        end

        if #candidates == 0 then
            return nil
        end
        -- Mantiene el objetivo actual mientras siga vivo (no salta a otro
        -- mob recién aparecido a mitad de pelea); si no, el último encontrado
        -- (igual que el bucle original).
        if stickyMob then
            for _, candidate in ipairs(candidates) do
                if candidate.Mob == stickyMob then
                    return candidate
                end
            end
        end
        return candidates[#candidates]
    end

    ----------------------------------------------------------
    -- Un ciclo del farmeo
    ----------------------------------------------------------
    local function stepMaterialFarm()
        local entry = getSelectedEntry()

        if not entry or not isFarmMaterialToggleOn() then
            stickyMob, lastTargetKey = nil, nil
            setMaterialStatus(idleStatusText())
            return
        end

        if not isFarmMaterialEnabled() then
            -- Auto Kill all Boss / Auto Kill Mob Near tienen prioridad.
            stickyMob = nil
            setMaterialStatus(string.format("Paused %s | another farm mode is running", entry.Name))
            return
        end

        local character = LocalPlayer.Character
        local root = getFarmRoot()
        if not character or not root then
            return
        end

        enableFarmHover(character)
        equipSelectedFarmTool()
        _G.check = false

        local special = findSpecialMaterialTarget(entry)
        local found
        if special then
            found = special.Mob and special or nil
        else
            found = findMaterialMob(entry.Levels)
        end
        local waitPos = (special and special.Wait) or entry.Position
        if found then
            _G.VyrionFarmWaitUntil = 0
            local mob = found.Mob
            local mobRoot = mob:FindFirstChild("HumanoidRootPart")
            stickyMob = mob

            local targetType = found.Folder == "Boss" and "Boss" or "NPC"
            local mobName = getDisplayMobName(mob)
            local mobLevel = getMobLevelForStatus(mob, found.Level)
            local text = string.format("Farming %s %s | %s lv %s", targetType, entry.Name, mobName, tostring(mobLevel))
            setMaterialStatus(text)

            local key = table.concat({ targetType, entry.Name, mobName, tostring(mobLevel) }, "|")
            if pendingNotify or key ~= lastTargetKey then
                pendingNotify = false
                lastTargetKey = key
                notifyMaterial(text)
            end

            if mobRoot then
                -- Mismo método que Auto Farm Level: -90° sobre el mob y M1/skills de Settings.
                farmTp90(farmAboveCFrame(mobRoot))
                _G.check = true
                _G.pos_skill = mobRoot.CFrame
            end
        else
            stickyMob = nil
            _G.VyrionFarmWaitUntil = os.clock() + 0.75
            local info = findFarmLevelEntry(entry.BaseLevel)
            local targetType = (info and info[3] == "Boss") and "Boss" or "NPC"
            local mobName = info and plainQuestName(info[4]) or "Unknown"
            local text = string.format("Searching %s %s | %s lv %s...", targetType, entry.Name, mobName, tostring(entry.BaseLevel))
            setMaterialStatus(text)

            if pendingNotify then
                pendingNotify = false
                notifyMaterial(text)
            end

            -- Punto de espera de la zona (original: tp constante a MX,MY,MZ).
            if waitPos and (root.Position - waitPos).Magnitude > 12 then
                farmTp90(waitPos)
            end
        end
    end

    ----------------------------------------------------------
    -- UI (dropdown arriba, toggle, y debajo el Status en vivo)
    ----------------------------------------------------------
    Material:Section("FARM MATERIAL")

    Material:Dropdown({
        Title     = "Select material Farm",
        Options   = options,
        Default   = selectedName,
        AllowNone = false,
        Callback  = function(value)
            if type(value) ~= "string" or not byName[value] then
                return
            end
            selectedName = value
            __("material", value)
            stickyMob, lastTargetKey = nil, nil

            if isFarmMaterialToggleOn() then
                -- Cambio en caliente: el worker publica "Farming ..." y notifica.
                pendingNotify = true
            else
                local text = idleStatusText()
                setMaterialStatus(text)
                notifyMaterial(text)
            end
        end,
    })

    farmToggle = Material:Toggle({
        Title    = "Start Farm Material",
        Flag     = "farmmaterial",
        Default  = _("farmmaterial") == true,
        Callback = function(value)
            __("farmmaterial", value)
            if value then
                if not getSelectedEntry() then
                    -- Sin material elegido no hay nada que farmear.
                    __("farmmaterial", false)
                    setMaterialStatus(idleStatusText())
                    notifyMaterial("Select a material to farm first", "Warning")
                    task.defer(function()
                        if farmToggle then
                            farmToggle:Set(false, true)
                        end
                    end)
                    return
                end
                stickyMob, lastTargetKey = nil, nil
                pendingNotify = true -- el worker publica "Farming ..." y notifica
                task.defer(function() equipSelectedFarmTool() end)
            else
                stickyMob, lastTargetKey, pendingNotify = nil, nil, false
                _G.check = false
                if not (isAutoFarmLevelEnabled() or isAutoKillMobNearEnabled() or isFarmKillAllBossEnabled()) then
                    releaseFarmCharacter()
                end
                local text = idleStatusText()
                setMaterialStatus(text)
                notifyMaterial(text)
            end
        end,
    })

    materialStatus = Material:Paragraph({
        Name    = "Status Material",
        Content = lastStatusText or idleStatusText(),
    })
    lastStatusText = lastStatusText or idleStatusText()

    ----------------------------------------------------------
    -- Worker único (un token invalida workers de ejecuciones anteriores)
    ----------------------------------------------------------
    _G.VyrionMaterialWorkerToken = (tonumber(_G.VyrionMaterialWorkerToken) or 0) + 1
    local workerToken = _G.VyrionMaterialWorkerToken

    task.spawn(function()
        while _G.VyrionMaterialWorkerToken == workerToken do
            local ok, err = pcall(stepMaterialFarm)
            if not ok then
                warn("[Vyrion FarmMaterial] Error recuperable: " .. tostring(err))
                task.wait(0.5)
            end
            task.wait(isFarmMaterialEnabled() and 0.1 or 0.15)
        end
    end)
end

--========================================================--
-- MATERIAL/ITEM | AUTO FARM CANDIES
-- Busca NPCs en workspace.Monster.Mon con nombres como:
--   "Zombie [Lv. 1500]", "Elite Zombie [Lv. 1550]"
-- Verifica daño real antes de cambiar de objetivo.
-- Sin límite por PlaceId. Punto de espera: X:-2752 Y:39 Z:4111
--========================================================--
do
    local CANDY_WAIT_POS  = Vector3.new(-2752, 39, 4111)
    -- Second Sea: Skull Pirates (coordenadas de Farm Level, rango 3050-3099).
    local SKULL_PIRATE_WAIT = Vector3.new(-6400, 78, 6907)
    local CANDY_SECOND_SEA  = 6381829480
    local function activeWaitPos()
        if game.PlaceId == CANDY_SECOND_SEA then return SKULL_PIRATE_WAIT end
        return CANDY_WAIT_POS
    end
    local function findSkullPirateMobs()
        local monster = workspace:FindFirstChild("Monster")
        local mon     = monster and monster:FindFirstChild("Mon")
        local out = {}
        if mon then
            for _, m in ipairs(mon:GetChildren()) do
                if string.find(m.Name, "Skull Pirate", 1, true)
                    and m:FindFirstChildOfClass("Humanoid")
                    and m:FindFirstChild("HumanoidRootPart") then
                    table.insert(out, m)
                end
            end
        end
        return out
    end
    local CANDY_NPC_NAMES = { "Zombie", "Elite Zombie" }
    local CANDY_POLL      = 0.12

    ----------------------------------------------------------
    -- Estado del farm inteligente
    --
    -- candyRecords: tabla con un registro por NPC activo.
    --   .model       → referencia al Model
    --   .humanoid    → referencia al Humanoid
    --   .hitByLocal  → bool: el LocalPlayer ya le infligió daño confirmado
    --   .lastHp      → último HP conocido al momento de registrar daño
    --   .conn        → conexión HealthChanged para verificar daño del LocalPlayer
    --
    -- candyCurrentTarget → Model al que el farm apunta ahora.
    -- candyLastHit       → último Model al que el LocalPlayer le hizo daño (para desempate).
    ----------------------------------------------------------
    local candyStatus        = nil
    local candyLastStatus    = ""
    local candyRecords       = {}   -- { [model] = record }
    local candyCurrentTarget = nil
    local candyLastHit       = nil  -- último npc dañado por el LocalPlayer (desempate)

    local function isCandyFarmEnabled()
        local s = _G.Setting and _G.Setting.auto_farm_candies
        return s and s[1] == true
    end

    local candyBaseText = ""
    local candySuffix   = ""   -- " | Candies: N (+S)" añadido al status

    -- Contador de Caramelos del inventario y avisos cada 40.
    local CANDY_NOTIFY_STEP = 40
    local candyCountActive  = false
    local candyLastCount    = nil
    local candySession      = 0
    local candyNotifiedStep = 0

    local function setCandyStatus(text)
        candyBaseText = text
        local full = text .. candySuffix
        if full == candyLastStatus then return end
        candyLastStatus = full
        if candyStatus then
            pcall(function() candyStatus:Set(full) end)
        end
    end

    -- Cantidad de Candy: PlayerStats.Candy (fuente principal). Si no existe,
    -- respaldo: número del item "Candy" en Inventory_Frame.ScrollingFrameMaterial.
    -- Cantidad de Candy: el inventario de materiales es un StringValue con JSON
    -- (p. ej. {"Candy":5,"Rusted Scrap":253,...}). En Dex el objeto puede aparecer
    -- como "#Material", así que no se busca por nombre exacto: se revisan todos los
    -- StringValue de PlayerStats y se usa el que tenga la clave "Candy".
    -- Los que se llaman como material tienen prioridad.
    local HttpService = game:GetService("HttpService")
    local candyDiagShown = false

    local function decodeCandyJson(value)
        if type(value) ~= "string" or value == "" then return nil end
        local ok, data = pcall(function()
            return HttpService:JSONDecode(value)
        end)
        if ok and type(data) == "table" and type(data["Candy"]) == "number" then
            return data["Candy"]
        end
        return nil
    end

    local function readCandyCount()
        local stats = LocalPlayer:FindFirstChild("PlayerStats")
        if not stats then return nil end

        -- 1) StringValue con nombre parecido a "Material" (quita el "#" si lo tiene).
        local preferred, others = {}, {}
        for _, obj in ipairs(stats:GetDescendants()) do
            if obj:IsA("StringValue") then
                local clean = string.lower((string.gsub(obj.Name, "#", "")))
                if string.find(clean, "material", 1, true) then
                    table.insert(preferred, obj)
                else
                    table.insert(others, obj)
                end
            end
        end
        for _, list in ipairs({ preferred, others }) do
            for _, obj in ipairs(list) do
                local n = decodeCandyJson(obj.Value)
                if n then return n end
            end
        end

        -- 2) Respaldo: valor numérico llamado "Candy".
        local candy = stats:FindFirstChild("Candy", true)
        if candy and candy:IsA("ValueBase") and type(candy.Value) == "number" then
            return candy.Value
        end

        -- Diagnóstico (una sola vez): nombres de lo que hay en PlayerStats.
        if not candyDiagShown then
            candyDiagShown = true
            local names = {}
            for _, c in ipairs(stats:GetChildren()) do
                table.insert(names, c.Name .. " (" .. c.ClassName .. ")")
            end
            warn("[Vyrion Candy] No JSON con 'Candy' en PlayerStats. Hijos: " .. table.concat(names, ", "))
        end
        return nil
    end

    -- Exportado para Farm Material (Status) y Auto Farm Skull King (200 Candy).
    _G.VyrionReadCandy = readCandyCount
    _G.VyrionCandyLine = function()
        local n = readCandyCount()
        if n == nil then return " | You have: not found" end
        return string.format(" | You have: %d Candy's 🍬", n)
    end

    local function notifyCandyStart()
        notifyWithSound({
            Title    = "Vyrion Hub | Auto Farm Candies",
            Content  = "Getting Started with Candie Farming",
            Type     = "Success",
            Icon     = "star",
            Duration = 4,
        })
    end

    -- Se llama en cada ciclo del worker: actualiza el contador en el status y
    -- notifica solo cada 40 Caramelos ganados desde que se activó el farm.
    local function updateCandyCounter()
        if not (candyCountActive and isCandyFarmEnabled()) then
            candySuffix = ""
            return
        end
        local cur = readCandyCount()
        if cur == nil then
            candySuffix = " | You have: not found"
            setCandyStatus(candyBaseText)
            return
        end
        if candyLastCount and cur > candyLastCount then
            candySession = candySession + (cur - candyLastCount)
        end
        candyLastCount = cur -- si baja (se gastó), solo se re-toma la base

        local step = math.floor(candySession / CANDY_NOTIFY_STEP)
        while step > candyNotifiedStep do
            candyNotifiedStep = candyNotifiedStep + 1
            notifyWithSound({
                Title    = "Vyrion Hub | Auto Farm Candies",
                Content  = string.format("%d Candies collected (session +%d)",
                    candyNotifiedStep * CANDY_NOTIFY_STEP, candySession),
                Type     = "Success",
                Icon     = "star",
                Duration = 4,
            })
        end

        candySuffix = string.format(" | You have: %d Candy's 🍬", cur)
        setCandyStatus(candyBaseText)
    end


    ----------------------------------------------------------
    -- Notify: solo se dispara cuando el TARGET cambia.
    -- Mientras el farm está en el mismo NPC, NO vuelve a notificar.
    ----------------------------------------------------------
    ----------------------------------------------------------
    -- Busca NPCs en TODAS las carpetas de workspace.Monster
    ----------------------------------------------------------
    local function findCandyMobs()
        local monsterRoot = workspace:FindFirstChild("Monster")
        if not monsterRoot then return {} end
        local found = {}
        for _, folder in ipairs(monsterRoot:GetChildren()) do
            if folder:IsA("Folder") then
                for _, mob in ipairs(folder:GetChildren()) do
                    if mob:IsA("Model") then
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        local mobRoot  = mob:FindFirstChild("HumanoidRootPart")
                        if humanoid and humanoid.Health > 0 and mobRoot then
                            local lower = mob.Name:lower()
                            for _, pat in ipairs(CANDY_NPC_NAMES) do
                                if lower:find(pat:lower(), 1, true) then
                                    table.insert(found, mob)
                                    break
                                end
                            end
                        end
                    end
                end
            end
        end
        return found
    end

    ----------------------------------------------------------
    -- Registra un NPC en candyRecords y conecta HealthChanged
    -- para verificar que fue el LocalPlayer quien infligió daño.
    -- Roblox no expone DamageDealer en el cliente, así que usamos
    -- el método indirecto estándar: comparar la posición del atacante
    -- más cercano en el momento del hit.
    ----------------------------------------------------------
    local function registerCandyMob(mob)
        if candyRecords[mob] then return end
        local humanoid = mob:FindFirstChildOfClass("Humanoid")
        if not humanoid then return end

        local record = {
            model     = mob,
            humanoid  = humanoid,
            hitByLocal = false,
            lastHp    = humanoid.Health,
            conn      = nil,
        }

        -- HealthChanged se dispara cada vez que el HP baja.
        -- En el cliente solo vemos que bajó; para confirmar que fue
        -- el LocalPlayer medimos si el personaje local está a ≤ 50 studs
        -- del NPC cuando el evento llega (el golpe ya llegó al servidor).
        record.conn = humanoid.HealthChanged:Connect(function(newHp)
            if newHp >= record.lastHp then
                record.lastHp = newHp
                return  -- curación, ignorar
            end
            -- HP bajó → verificar proximidad del LocalPlayer
            local localRoot = getFarmRoot()
            local mobRoot   = mob:FindFirstChild("HumanoidRootPart")
            if localRoot and mobRoot
                and (mobRoot.Position - localRoot.Position).Magnitude <= 55 then
                -- Consideramos que fue el LocalPlayer
                record.hitByLocal = true
                record.lastHp     = newHp
                candyLastHit      = mob
            else
                record.lastHp = newHp
            end
        end)

        -- Limpiar registro cuando el NPC muere o sale del workspace
        local ancestryConn
        ancestryConn = mob.AncestryChanged:Connect(function()
            if not mob:IsDescendantOf(workspace) then
                if record.conn then record.conn:Disconnect() end
                ancestryConn:Disconnect()
                candyRecords[mob] = nil
                if candyCurrentTarget == mob then candyCurrentTarget = nil end
                if candyLastHit      == mob then candyLastHit = nil end
            end
        end)
        humanoid.Died:Connect(function()
            if record.conn then record.conn:Disconnect() end
            candyRecords[mob] = nil
            if candyCurrentTarget == mob then candyCurrentTarget = nil end
            if candyLastHit      == mob then candyLastHit = nil end
        end)

        candyRecords[mob] = record
    end

    ----------------------------------------------------------
    -- Limpia registros de NPCs que ya no están en la lista activa
    ----------------------------------------------------------
    local function pruneRecords(activeMobs)
        local activeSet = {}
        for _, m in ipairs(activeMobs) do activeSet[m] = true end
        for mob, record in pairs(candyRecords) do
            if not activeSet[mob] then
                if record.conn then record.conn:Disconnect() end
                candyRecords[mob] = nil
            end
        end
    end

    ----------------------------------------------------------
    -- LÓGICA DE SELECCIÓN DE OBJETIVO
    --
    -- Fase A — aún quedan NPCs que el LocalPlayer NO ha golpeado:
    --   → ir al más cercano al punto de espera CANDY_WAIT_POS
    --     (simula el flujo de "primero barrer el spawn").
    --
    -- Fase B — todos ya fueron golpeados al menos una vez:
    --   → quedarse con el de menor HP.
    --   → si todos tienen el mismo HP → quedarse con candyLastHit.
    ----------------------------------------------------------
    local function chooseCandyTarget(activeMobs)
        -- Fase A: NPCs pendientes (nunca golpeados por el LocalPlayer)
        local pending, pendingDist = nil, math.huge
        for _, mob in ipairs(activeMobs) do
            local record = candyRecords[mob]
            if record and not record.hitByLocal then
                local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                if mobRoot then
                    local d = (mobRoot.Position - activeWaitPos()).Magnitude
                    if d < pendingDist then
                        pending, pendingDist = mob, d
                    end
                end
            end
        end
        if pending then return pending end

        -- Fase B: todos golpeados → menor HP; empate → candyLastHit
        local best, bestHp = nil, math.huge
        for _, mob in ipairs(activeMobs) do
            local humanoid = mob:FindFirstChildOfClass("Humanoid")
            if humanoid and humanoid.Health > 0 then
                local hp = humanoid.Health
                if hp < bestHp then
                    best, bestHp = mob, hp
                elseif hp == bestHp and mob == candyLastHit then
                    best = mob  -- desempate: quedarse con el último golpeado
                end
            end
        end
        return best
    end

    ----------------------------------------------------------
    -- Paso del worker
    ----------------------------------------------------------
    local function runCandyFarmStep()
        local character = LocalPlayer.Character
        local root = getFarmRoot()
        if not character or not root then return end

        enableFarmHover(character)
        equipSelectedFarmTool()
        _G.check = false

        local mobs = (game.PlaceId == CANDY_SECOND_SEA) and findSkullPirateMobs() or findCandyMobs()

        -- Registrar NPCs nuevos y limpiar los que ya no existen
        for _, mob in ipairs(mobs) do registerCandyMob(mob) end
        pruneRecords(mobs)

        if #mobs == 0 then
            _G.VyrionFarmWaitUntil = os.clock() + 0.75
            candyCurrentTarget = nil
            setCandyStatus("No Candy NPCs found — waiting at spawn point...")
            if (root.Position - activeWaitPos()).Magnitude > 12 then
                farmTp90(activeWaitPos())
            end
            return
        end

        -- Limpiar objetivo actual si ya murió o salió
        if candyCurrentTarget then
            local h = candyCurrentTarget:FindFirstChildOfClass("Humanoid")
            if not h or h.Health <= 0 or not candyCurrentTarget:IsDescendantOf(workspace) then
                candyCurrentTarget = nil
            end
        end

        local target = chooseCandyTarget(mobs)
        if target then candyCurrentTarget = target end

        local mob = candyCurrentTarget
        local mobRoot = mob and mob:FindFirstChild("HumanoidRootPart")

        if mob and mobRoot then
            _G.VyrionFarmWaitUntil = 0
            local humanoid = mob:FindFirstChildOfClass("Humanoid")
            local npcName  = getDisplayMobName(mob)
            local npcLevel = getMobLevelForStatus(mob, "?")
            local hpPct    = humanoid
                and math.floor((humanoid.Health / math.max(humanoid.MaxHealth, 1)) * 100)
                or 0

            -- Contar pendientes para el status
            local pendingCount = 0
            for _, m in ipairs(mobs) do
                local r = candyRecords[m]
                if r and not r.hitByLocal then pendingCount += 1 end
            end

            local phase = pendingCount > 0
                and string.format("Phase A — %d pending", pendingCount)
                or  "Phase B — lowest HP"

            local statusText = string.format(
                "[%s] → %s lv %s | HP %d%%",
                phase, npcName, tostring(npcLevel), hpPct
            )
            setCandyStatus(statusText)

            -- Auto Farm Candies también usa Farm distancie.
            farmTp90(farmAboveCFrame(mobRoot))
            if (mobRoot.Position - root.Position).Magnitude < 50 then
                _G.check = true
                _G.pos_skill = mobRoot.CFrame
            end
        else
            setCandyStatus(string.format("Found %d NPCs — selecting target...", #mobs))
        end
    end

    local function stepCandyFarm()
        if not isCandyFarmEnabled() then
            setCandyStatus("Waiting to start...")
            return
        end
        runCandyFarmStep()
    end

    -- Exportado para Auto Farm Skull King (sin 200 Candy): usa exactamente el mismo
    -- TP a NPCs (findCandyMobs / chooseCandyTarget / farmAboveCFrame) que el candy farm,
    -- sin depender del toggle Start Farm Candy's.
    _G.VyrionCandyStepFor = function()
        local ok, err = pcall(runCandyFarmStep)
        if not ok then
            warn("[Vyrion CandyFarm] Step (Skull King): " .. tostring(err))
        end
        return ok
    end

    ----------------------------------------------------------
    -- UI
    ----------------------------------------------------------
    Material:Section("AUTO FARM CANDIES")

    Material:Toggle({
        Title    = "Start Farm Candy's",
        Flag     = "auto_farm_candies",
        Default  = _("auto_farm_candies") == true,
        Callback = function(value)
            __("auto_farm_candies", value)
            -- Limpiar estado al togglear
            candyCurrentTarget      = nil
            candyLastHit            = nil
            candyCountActive        = value == true
            candyLastCount          = nil
            candySession            = 0
            candyNotifiedStep       = 0
            candySuffix             = ""
            for mob, record in pairs(candyRecords) do
                if record.conn then record.conn:Disconnect() end
                candyRecords[mob] = nil
            end

            if value then
                setCandyStatus("Auto Farm Candies started!")
                notifyCandyStart()
                task.defer(function() equipSelectedFarmTool() end)
            else
                setCandyStatus("Auto Farm Candies stopped.")
                notifyWithSound({
                    Title = "Vyrion Hub | Auto Farm Candies",
                    Content = "Auto Farm Candies stopped.",
                    Type = "Warning", Icon = "star", Duration = 4,
                })
                _G.check = false
                if not (isAutoFarmLevelEnabled() or isAutoKillMobNearEnabled()
                    or isFarmKillAllBossEnabled() or isFarmMaterialToggleOn()) then
                    releaseFarmCharacter()
                end
            end
        end,
    })

    candyStatus = Material:Paragraph({
        Name    = "Status Candy Farm",
        Content = "Waiting to start...",
    })

    ----------------------------------------------------------
    -- Worker único
    ----------------------------------------------------------
    _G.VyrionCandyWorkerToken = (tonumber(_G.VyrionCandyWorkerToken) or 0) + 1
    local candyToken = _G.VyrionCandyWorkerToken

    task.spawn(function()
        while _G.VyrionCandyWorkerToken == candyToken do
            pcall(updateCandyCounter)
            local ok, err = pcall(stepCandyFarm)
            if not ok then
                warn("[Vyrion CandyFarm] Error: " .. tostring(err))
                task.wait(0.5)
            end
            task.wait(isCandyFarmEnabled() and CANDY_POLL or 0.2)
        end
    end)

    ----------------------------------------------------------
    -- Heartbeat: estabilización -90° mientras Candy esté activo
    ----------------------------------------------------------
    RunService.Heartbeat:Connect(function()
        if not isCandyFarmEnabled() then return end
        local character = LocalPlayer.Character
        local root      = character and character:FindFirstChild("HumanoidRootPart")
        local humanoid  = character and character:FindFirstChildOfClass("Humanoid")
        if not root or not humanoid or humanoid.Health <= 0 then return end
        local bodyClip = root:FindFirstChild("BodyClip")
        if bodyClip and bodyClip:IsA("BodyVelocity") then
            bodyClip.Velocity  = Vector3.zero
            bodyClip.MaxForce  = Vector3.new(1e9, 1e9, 1e9)
        end
        local farmGyro = root:FindFirstChild("FarmLevelGyro")
        if farmGyro and farmGyro:IsA("BodyGyro") then
            farmGyro.CFrame = CFrame.new(root.Position) * CFrame.Angles(math.rad(-90), 0, 0)
        end
        root.AssemblyLinearVelocity  = Vector3.zero
        root.AssemblyAngularVelocity = Vector3.zero
    end)

    ----------------------------------------------------------
    -- Respawn: resetear registros para la nueva vida
    ----------------------------------------------------------
    LocalPlayer.CharacterAdded:Connect(function()
        candyCurrentTarget = nil
        candyLastHit       = nil
        for mob, record in pairs(candyRecords) do
            if record.conn then record.conn:Disconnect() end
            candyRecords[mob] = nil
        end
        if isCandyFarmEnabled() then
            setCandyStatus("Respawned — resuming Candy Farm...")
        end
    end)
end

--========================================================--
-- VYRION | AUTO ATTACK (M1) PARA MÉTODOS DE FARM GENERALES
-- Reproduce el patrón SkillAction de KingGaVY para las categorías elegidas en
-- Select Tool, disparando sobre la tool equipada aunque la rotación la cambie.
-- Solo ataca si Auto Attack y un modo de farm general
-- están activos y existe un MouseHit válido en _G.pos_skill.
-- Dungeon V2 mantiene su propio click() y Serpent conserva su loop propio;
-- ambos también respetan el interruptor maestro Auto Attack.
--========================================================--
local function isGeneralFarmModeActive()
    local settings = _G.Setting or {}
    local function enabled(flag)
        local value = settings[flag]
        return type(value) == "table" and value[1] == true
    end
    return enabled("auto_farm")
        or enabled("auto_kill_all_boss")
        or enabled("farm_kill_all_boss")
        or enabled("auto_kill_mob_near")
        or enabled("auto_skull_king")
        or enabled("auto_kill_king_samurai")
        -- Depth King y Jack o' Lantern usan el M1 y las skills de Settings.
        or enabled("auto_kill_depth_king")
        or enabled("auto_kill_jack_lantern")
        or enabled("auto_farm_dragon")
        or enabled("farmmaterial")
        or enabled("auto_farm_candies")
        or enabled("skhd")
        or enabled("gs")
        or enabled("seaevent")
        -- Auto Kill Galleon comparte Auto Attack y Auto Launch Skills de Settings.
        or enabled("ship")
        -- Smart Farming: evento prioritario con runner propio (no Serpent).
        or (_G.VyrionSmartEvent ~= nil and _G.VyrionSmartEvent ~= "serpent")
        -- Serpent: M1 y skills obedecen Settings solo durante la fase de combate.
        or _G.auto_serpent_combat == true
        -- Auto Second Sea: M1 y skills sobre _G.pos_skill (con pausa por VyrionFarmWaitUntil).
        or _G.VyrionSecondSeaCombat == true
        -- Auto Third Sea: M1 y skills sobre _G.pos_skill (farm de materiales y Tentacles).
        or _G.VyrionThirdSeaCombat == true
end

-- Mismo patrón que el click() del Dungeon V2: se dispara desde un evento por
-- frame, con límite por tiempo (no esperando a que termine la invocación
-- anterior) y leyendo la tool equipada en el momento. Así el M1 no se frena
-- cuando la rotación de 0.10 s cambia la tool equipada.
--   * Solo manda el prefijo que corresponde al ToolTip de la tool equipada
--     (Combat = FS_, Sword = SW_, Fruit Power = DF_) en vez de los tres.
--   * Cada InvokeServer va en su propio hilo; un tope por tool evita acumular
--     solicitudes si el servidor tarda en responder.
--   * Al detectar que cambió la tool equipada dispara de inmediato, sin
--     esperar al siguiente intervalo.
do
    local RunServiceM1 = game:GetService("RunService")
    local M1_INTERVAL = 0.06        -- ritmo de M1 (antes 0.12)
    local M1_MAX_INFLIGHT = 2       -- M1 en vuelo POR TOOL (una tool lenta no frena a las otras)
    local m1InFlight = {}
    local lastToolSwitch = 0

    local M1_PREFIX_BY_TOOLTIP = {
        ["Combat"]      = { prefix = "FS_", mode = "Combat" },
        ["Sword"]       = { prefix = "SW_", mode = "Sword" },
        ["Fruit Power"] = { prefix = "DF_", mode = "Fruit" },
    }

    local skillActionRemote = nil
    task.spawn(function()
        skillActionRemote = game:GetService("ReplicatedStorage")
            :WaitForChild("Chest"):WaitForChild("Remotes")
            :WaitForChild("Functions"):WaitForChild("SkillAction")
    end)

    local lastFireByTool = {}
    local lastEquippedTool = nil

    -- M1 sin aimbot: MouseHit = punto al frente de la cámara (lo que el jugador
    -- estaría mirando), no la posición del mob. Así el golpe no se dirige solo.
    _G.VyrionNaturalAimCF = function()
        local cam = workspace.CurrentCamera
        if cam then
            return cam.CFrame * CFrame.new(0, 0, -50)
        end
        local character = game:GetService("Players").LocalPlayer.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if root then
            return root.CFrame * CFrame.new(0, 0, -10)
        end
        return CFrame.new()
    end

    RunServiceM1.Heartbeat:Connect(function()
        if not skillActionRemote then return end
        -- Sin M1 mientras el farm está en el punto de espera (VyrionFarmWaitUntil).
        if not (isAutoAttackEnabled() and isGeneralFarmModeActive())
            or os.clock() < (_G.VyrionFarmWaitUntil or 0) then
            return
        end

        local targetCF = _G.VyrionAimTarget()
        if typeof(targetCF) ~= "CFrame" then return end

        local character = LocalPlayer.Character
        if not character then return end

        -- Una tool por categoría marcada en Select Tool (Combat / Sword / Fruit).
        -- Todas reciben su M1 en el mismo frame, sin cambiar la tool equipada.
        local modes = getSelectedM1Modes()
        local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
        local wanted = {}
        for mode, tip in pairs({ Combat = "Combat", Sword = "Sword", Fruit = "Fruit Power" }) do
            if modes[mode] then
                local tool = findToolByTooltip(character, backpack, tip)
                if tool then table.insert(wanted, tool) end
            end
        end

        -- El M1 NO espera al Down de las skills (antes se frenaba aquí).

        for _, tool in ipairs(wanted) do
            local info = M1_PREFIX_BY_TOOLTIP[tool.ToolTip]
            if info then
                local now = os.clock()
                local key = tool.Name
                local last = lastFireByTool[key] or 0
                if (now - last) >= M1_INTERVAL and (m1InFlight[key] or 0) < M1_MAX_INFLIGHT then
                    lastFireByTool[key] = now
                    local remoteName = info.prefix .. key .. "_M1"
                    m1InFlight[key] = (m1InFlight[key] or 0) + 1
        task.spawn(function()
            local t0 = os.clock()
            local root = character:FindFirstChild("HumanoidRootPart")
            local beforePos = root and root.Position
            local sentAt = os.clock()

            -- Cada fruta se clasifica por separado. "Dash" significa que el
            -- propio M1 desplaza el root hacia el cursor; esos M1 no reciben
            -- MouseHit forzado porque el farm ya coloca al jugador a -90°.
            local dashCache = _G.VyrionM1DashCache
            if type(dashCache) ~= "table" then
                dashCache = {}
                _G.VyrionM1DashCache = dashCache
            end
            local dashState = dashCache[key] -- true/false = clasificación terminada

            local ok, err = pcall(function()
                if dashState == true then
                    skillActionRemote:InvokeServer(remoteName, {})
                else
                    skillActionRemote:InvokeServer(remoteName, { MouseHit = _G.VyrionNaturalAimCF() })
                end
            end)

            -- Detecta desplazamiento propio del M1 sin confundirlo con un TP
            -- grande del farm. Se requieren dos muestras positivas antes de
            -- marcar la fruta como Dash; una muestra negativa no la degrada.
            if dashState ~= true and dashState ~= false and ok and beforePos then
                task.wait(0.22)
                local currentCharacter = LocalPlayer.Character
                local currentRoot = currentCharacter and currentCharacter:FindFirstChild("HumanoidRootPart")
                if currentRoot and currentCharacter == character
                    and os.clock() - sentAt < 1.0
                    and os.clock() >= (_G.VyrionFarmWaitUntil or 0) then
                    local delta = (currentRoot.Position - beforePos).Magnitude
                    -- Ignora TPs grandes; acumula varias muestras para no
                    -- clasificar como estacionaria una animación que tardó.
                    if delta <= 10 then
                        local sample = dashCache[key]
                        if type(sample) ~= "table" then
                            sample = { positive = 0, total = 0 }
                            dashCache[key] = sample
                        end
                        sample.total = sample.total + 1
                        if delta >= 1.8 then
                            sample.positive = sample.positive + 1
                        end

                        if sample.positive >= 2 then
                            dashCache[key] = true
                            if _G.VyrionSkillDebug then
                                print("[Vyrion] M1 auto-detectado como Dash: " .. key)
                            end
                        elseif sample.total >= 4 then
                            dashCache[key] = false
                            if _G.VyrionSkillDebug then
                                print("[Vyrion] M1 auto-detectado como Normal: " .. key)
                            end
                        end
                    end
                end
            end

            if _G.VyrionSkillDebug then
                local dt = os.clock() - t0
                if dt > 0.3 then
                    print(string.format("[Vyrion] M1 %s tardó %.2fs (ok=%s, err=%s)",
                        remoteName, dt, tostring(ok), tostring(err)))
                end
            end
            m1InFlight[key] = math.max(0, (m1InFlight[key] or 1) - 1)
        end)
                end
            end
        end
    end)
end

--========================================================--
-- VYRION | AIMBOT DE SKILLS (idéntico al de KingGaVY)
-- Hook sobre SkillAction:InvokeServer: cuando se envía una skill con
-- Type == "Up", su MouseHit se reemplaza por _G.pos_skill (el objetivo exacto
-- del farm), igual que el __namecall original de KingGaVY.
-- No toca el M1 (el M1 conserva su propia mira) y ya NO fuerza _G.MouseHit
-- cada frame mientras se mantiene una skill: la mira solo se fija en el Up.
-- Solo actúa durante los modos de farm generales. Auto Dungeon V2 dentro de la
-- raid queda fuera a propósito y conserva su comportamiento actual.
--========================================================--
do
    local AIMBOT_MAX_DISTANCE = 400 -- mismo límite que usaba KingGaVY

    -- MouseHit = objetivo exacto (sin recorte de alcance), como KingGaVY.
    _G.VyrionAimHit = function()
        local target = _G.VyrionAimTarget()
        if typeof(target) ~= "CFrame" then return nil end
        return target
    end

    -- Se reasigna en cada ejecución para que el hook (que se instala una sola
    -- vez) siempre llame a la versión más reciente.
    _G.VyrionAimbotShouldAim = function()
        if not isGeneralFarmModeActive() then return false end

        -- Dungeon V2 dentro de la raid: no se toca.
        local dungeonSetting = _G.Setting and _G.Setting.dungeon2
        if dungeonSetting and dungeonSetting[1] == true and _G.inraid then
            return false
        end

        local target = _G.VyrionAimTarget()
        if typeof(target) ~= "CFrame" then return false end

        local character = LocalPlayer.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if not root then return false end

        -- Evita apuntar a un objetivo viejo que quedó lejos.
        return (target.Position - root.Position).Magnitude < AIMBOT_MAX_DISTANCE
    end

    -- APAGADO por defecto. El worker de Auto Launch Skills ya manda el Up con
    -- MouseHit = _G.VyrionAimTarget() (= _G.pos_skill), que es exactamente lo
    -- que hacía el hook de KingGaVY, así que el hook es redundante.
    -- En V68 el hook se activó por defecto y llamaba métodos de Instance
    -- (FindFirstChild, etc.) DENTRO del __namecall: eso provocó
    -- "C stack overflow" y congeló notificaciones/UI. Ahora, si se activa
    -- (_G.VyrionAimbotDisabled = false ANTES de ejecutar), el hook no llama a
    -- nada del juego: solo lee un valor precalculado por Heartbeat.
    if _G.VyrionAimbotDisabled == nil then
        _G.VyrionAimbotDisabled = true
    end

    -- Valor precalculado fuera del hook.
    _G.VyrionAimbotHit = nil
    if not _G.VyrionAimbotBeat then
        _G.VyrionAimbotBeat = game:GetService("RunService").Heartbeat:Connect(function()
            if _G.VyrionAimbotDisabled == true then
                _G.VyrionAimbotHit = nil
                return
            end
            local ok, should = pcall(_G.VyrionAimbotShouldAim)
            _G.VyrionAimbotHit = (ok and should and _G.VyrionAimHit and _G.VyrionAimHit()) or nil
        end)
    end

    if not _G.VyrionAimbotHooked and _G.VyrionAimbotDisabled ~= true then
        local hooked = pcall(function()
            local mt = getrawmetatable(game)
            local oldNamecall = mt.__namecall
            setreadonly(mt, false)
            mt.__namecall = newcclosure(function(self, ...)
                if getnamecallmethod() == "InvokeServer" and tostring(self) == "SkillAction" then
                    local hit = _G.VyrionAimbotHit
                    if hit ~= nil then
                        local args = table.pack(...)
                        local data = args[2]
                        if typeof(data) == "table" and data.Type == "Up" then
                            data.MouseHit = hit
                        end
                        return oldNamecall(self, unpack(args, 1, args.n))
                    end
                end
                return oldNamecall(self, ...)
            end)
        end)
        if hooked then
            _G.VyrionAimbotHooked = true
        end
    end

    -- Si una versión anterior dejó el bind de "mantener la mira", se quita.
    pcall(function()
        game:GetService("RunService"):UnbindFromRenderStep("VyrionHoldAim")
    end)
end

--========================================================--
-- DUNGEON | AUTO DUNGEON V2 + AUTO DODGE V2
-- Migrado 1:1 desde KinglegacyGAVY (bloque "Dungeon V2" + "Setting Dungeon").
-- Solo se migra lo pedido: Dropdown de dificultad (Easy/Normal/Hard, default
-- Normal), toggle "Auto Dungeon V2" y toggle "Auto Dodge V2". NO se migra
-- Auto Dungeon V1 (Easy/Nomal clásico) ni el resto de "Setting Dungeon"
-- (No Use V Fruit, Remove Effects) que no fueron solicitados.
--========================================================--
do
    ----------------------------------------------------------
    -- Helpers (idénticos al original: distance, click M1, keyboard,
    -- tp plano, tp de combate con -90°, opez, ken, simulador de click
    -- de botón de UI del juego vía getconnections/firesignal).
    ----------------------------------------------------------
    local function distance(position)
        local character = LocalPlayer.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if not root then return math.huge end
        return (position - root.Position).Magnitude
    end

    -- M1 idéntico al original: dispara FS_/SW_/DF_<ToolName>_M1 sobre
    -- cualquier Tool equipada actualmente, con MouseHit = _G.pos_skill.
    local lastM1Click = 0
    local function click()
        if not isAutoAttackEnabled() then return end
        local now = os.clock()
        if now - lastM1Click < 0.06 then return end
        lastM1Click = now
        local character = LocalPlayer.Character
        if not character then return end
        local modes = getSelectedM1Modes()
        for _, item in ipairs(character:GetChildren()) do
            if item:IsA("Tool") then
                local skillAction = game:GetService("ReplicatedStorage")
                    :WaitForChild("Chest"):WaitForChild("Remotes")
                    :WaitForChild("Functions"):WaitForChild("SkillAction")
                if modes.Combat then
                    pcall(function() skillAction:InvokeServer("FS_" .. item.Name .. "_M1", { MouseHit = _G.VyrionNaturalAimCF() }) end)
                end
                if modes.Sword then
                    pcall(function() skillAction:InvokeServer("SW_" .. item.Name .. "_M1", { MouseHit = _G.VyrionNaturalAimCF() }) end)
                end
                if modes.Fruit then
                    pcall(function() skillAction:InvokeServer("DF_" .. item.Name .. "_M1", { MouseHit = _G.VyrionNaturalAimCF() }) end)
                end
            end
        end
    end

    local function keyboard(key)
        game:GetService("VirtualInputManager"):SendKeyEvent(true, key, false, game)
        task.wait(0.025)
        game:GetService("VirtualInputManager"):SendKeyEvent(false, key, false, game)
        task.wait(0.025)
    end

    local function tp(cframe)
        local character = LocalPlayer.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if root then root.CFrame = cframe end
    end

    -- Mismo tp de combate que Farm Level: encima del objetivo + -90°.
    local function combatTp(targetCFrame)
        local character = LocalPlayer.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if root then
            root.CFrame = CFrame.new(targetCFrame.Position) * CFrame.Angles(math.rad(-90), 0, 0)
        end
    end

    local function ken()
        local ok, services = pcall(function()
            return workspace.PlayerCharacters[LocalPlayer.Name].Services
        end)
        if ok and services and services.KenOpen.Value == false then
            game:GetService("ReplicatedStorage").Chest.Remotes.Functions.KenEvent:InvokeServer()
        end
    end

    -- Abre/cierra el portal Ope (Op-Op no Mi) hacia la sala de combate.
    local function opez()
        local skillAction = game:GetService("ReplicatedStorage").Chest.Remotes.Functions.SkillAction
        pcall(function()
            skillAction:InvokeServer("DF_OpOp_Z", {
                Type = "Down",
                MouseHit = CFrame.new(2173.1943359375, 32.32448959350586, 1239.6748046875) * CFrame.Angles(-0, -0, -0),
            })
        end)
        pcall(function()
            skillAction:InvokeServer("DF_OpOp_Z", {
                Type = "Up",
                MouseHit = CFrame.new(2258.1875, 57.05387878417969, 1145.2451171875) * CFrame.Angles(-0, -0, -0),
            })
        end)
    end

    -- Simula el click del jugador sobre un botón de la UI del juego
    -- (idéntico al "vu192" original: dispara las conexiones reales del botón).
    local function fireAllConnections(button)
        for _, eventName in ipairs({ "MouseButton1Up", "MouseButton1Down", "MouseButton1Click", "Activated" }) do
            local ok, connections = pcall(getconnections, button[eventName])
            if ok and connections then
                for _, connection in ipairs(connections) do
                    pcall(function() connection:Fire() end)
                end
            end
        end
    end

    ----------------------------------------------------------
    -- DUNGEON STATUS | Monitor en tiempo real
    -- Lee directamente las propiedades Text de:
    -- workspace.Dungeon.BillboardGui.Time
    -- workspace.Dungeon.BillboardGui.TextLabel
    -- No calcula ni inventa el tiempo: muestra el valor real del juego.
    ----------------------------------------------------------
    Dungeon:Section("DUNGEON STATUS")

    local dungeonStatusPara = Dungeon:Paragraph({
        Name    = "Dungeon Status",
        Content = "0/6\nN/A",
    })

    local function readDungeonText(childName)
        local ok, result = pcall(function()
            local dungeon = workspace:FindFirstChild("Dungeon")
            if not dungeon then return "N/A" end

            local billboard = dungeon:FindFirstChild("BillboardGui")
            if not billboard then return "N/A" end

            local textObject = billboard:FindFirstChild(childName)
            if textObject and (
                textObject:IsA("TextLabel")
                or textObject:IsA("TextBox")
                or textObject:IsA("TextButton")
            ) then
                local value = textObject.Text
                return value ~= "" and value or "N/A"
            end

            return "N/A"
        end)

        return ok and tostring(result) or "N/A"
    end

    local lastDungeonStatusText = nil
    task.spawn(function()
        while task.wait(0.2) do
            local timeText = readDungeonText("Time")
            local playersText = readDungeonText("TextLabel")

            -- Formato compacto: jugadores arriba y tiempo abajo, sin separador " | ".
            local content = string.format("%s\n%s", playersText, timeText)

            if content ~= lastDungeonStatusText then
                lastDungeonStatusText = content
                pcall(function()
                    dungeonStatusPara:Set(content)
                end)
            end
        end
    end)

    ----------------------------------------------------------
    -- CONFIG TOOLS DUNGEON V1 | tools y skills usadas SOLO por Auto Dungeon V1.
    -- El ORDEN en que se eligen las tools en "Select Your Tools" es el orden
    -- de equipado: Combat -> Sword -> Fruit equipa y lanza en ese orden.
    -- Usa los mismos ToolTips que Settings (Combat / Fruit Power / Sword).
    -- Sin tools elegidas se conserva el comportamiento anterior.
    ----------------------------------------------------------
    local DT = {
        order = {},            -- nombres elegidos, en orden de selección
        casting = false,       -- true mientras una ronda de skills rota tools
        castOrder = { "Z", "X", "C", "E", "V" },
        skillFlags = {
            ["Combat"]      = "dungeon_skills_combat",
            ["Fruit Power"] = "dungeon_skills_fruit",
            ["Sword"]       = "dungeon_skills_sword",
        },
        validKeys = {
            ["Combat"]      = { Z = true, X = true, C = true, V = true, E = true },
            ["Fruit Power"] = { Z = true, X = true, C = true, V = true, E = true },
            ["Sword"]       = { Z = true, X = true },
        },
        validTools = { Combat = true, Fruit = true, Sword = true },
        prefix = { ["Combat"] = "FS_", ["Fruit Power"] = "DF_", ["Sword"] = "SW_" },
        settingsFlags = { ["Combat"] = "skills_combat", ["Fruit Power"] = "skills_fruit", ["Sword"] = "skills_sword" },
    }

    function DT.normalize(value)
        local list = {}
        if type(value) == "table" then
            if #value > 0 then
                for _i, entry in ipairs(value) do
                    if type(entry) == "string" then list[#list + 1] = entry end
                end
            else
                for key, entry in pairs(value) do
                    if type(entry) == "string" then
                        list[#list + 1] = entry
                    elseif entry == true and type(key) == "string" then
                        list[#list + 1] = key
                    end
                end
            end
        elseif type(value) == "string" then
            list[1] = value
        end
        return list
    end

    function DT.copy(list)
        local out = {}
        for _i, v in ipairs(list) do out[#out + 1] = v end
        return out
    end

    -- Conserva el orden de selección aunque el dropdown devuelva la tabla en
    -- otro orden: lo deseleccionado se quita y lo nuevo se agrega al final.
    function DT.setOrder(value)
        local incoming = DT.normalize(value)
        local pending = {}
        for _i, name in ipairs(incoming) do
            if DT.validTools[name] then pending[name] = true end
        end
        local newOrder = {}
        for _i, name in ipairs(DT.order) do
            if pending[name] then
                newOrder[#newOrder + 1] = name
                pending[name] = nil
            end
        end
        for _i, name in ipairs(incoming) do
            if pending[name] then
                newOrder[#newOrder + 1] = name
                pending[name] = nil
            end
        end
        DT.order = newOrder
        __("dungeon_tools", DT.copy(newOrder))
    end

    DT.setOrder(_("dungeon_tools"))

    -- ToolTips en orden de equipado (sin repetidos). Si no hay tools elegidas
    -- en esta sección, usa las de Settings (segundo valor = true).
    function DT.tooltips()
        local tips, seen = {}, {}
        for _i, name in ipairs(DT.order) do
            local tip = TOOLTIP_BY_MODE[name]
            if tip and not seen[tip] then
                seen[tip] = true
                tips[#tips + 1] = tip
            end
        end
        if #tips > 0 then return tips, false end
        local modes = getSelectedM1Modes()
        if modes.Combat then tips[#tips + 1] = "Combat" end
        if modes.Fruit then tips[#tips + 1] = "Fruit Power" end
        if modes.Sword then tips[#tips + 1] = "Sword" end
        return tips, true
    end

    -- Solo Auto Dungeon V1 dentro de la raid.
    function DT.active()
        return _("dungeon1") == true and (_G.inraid and true or false)
    end

    -- Teclas para esa tool, en el orden de lanzamiento de KingGaVY.
    function DT.keys(tip, useSettings)
        local flag = useSettings and DT.settingsFlags[tip] or DT.skillFlags[tip]
        local selected = {}
        for _i, key in ipairs(DT.normalize(_(flag))) do
            selected[key] = true
        end
        local keys = {}
        for _i, key in ipairs(DT.castOrder) do
            if selected[key] and DT.validKeys[tip][key]
                and not (tip == "Fruit Power" and key == "V" and _G.no_use_v_fruit == true) then
                keys[#keys + 1] = key
            end
        end
        return keys
    end

    function DT.equip(tool)
        local character = LocalPlayer.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        if not (humanoid and humanoid.Health > 0) then return false end
        if tool.Parent == character then return true end
        pcall(function() humanoid:EquipTool(tool) end)
        local t0 = os.clock()
        while tool.Parent ~= character and os.clock() - t0 < 0.15 do
            task.wait()
        end
        if tool.Parent ~= character then return false end
        task.wait(0.04)
        return true
    end

    -- Fuera de las rondas de skills deja equipada la PRIMERA tool de la lista.
    function DT.equipFirst()
        local tips = DT.tooltips()
        if #tips == 0 then
            return equipSelectedFarmTool()
        end
        if DT.casting then return true end
        local character = LocalPlayer.Character
        local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
        local tool = character and findToolByTooltip(character, backpack, tips[1])
        if not tool then return false end
        return DT.equip(tool)
    end

    ----------------------------------------------------------
    -- UI: Dropdown de dificultad + los dos toggles pedidos
    ----------------------------------------------------------
    Dungeon:Section("🏰 Dungeon v1-v2")

    local selectedDifficulty = _("dungeon_select")
    if type(selectedDifficulty) ~= "string" or selectedDifficulty == "" then
        selectedDifficulty = "Normal"
    end

    Dungeon:Dropdown({
        Title     = "Select Difficulty",
        Options   = { "Normal", "Easy", "Hard" },
        Default   = selectedDifficulty,
        AllowNone = false,
        Callback  = function(value)
            if type(value) ~= "string" then return end
            selectedDifficulty = value
            __("dungeon_select", value)
        end,
    })

    Dungeon:Toggle({
        Title    = "Auto Dungeon V1",
        Flag     = "dungeon1",
        Default  = _("dungeon1") == true,
        Callback = function(value)
            __("dungeon1", value)
        end,
    })

    Dungeon:Toggle({
        Title    = "Auto Dungeon V2",
        Flag     = "dungeon2",
        Default  = _("dungeon2") == true,
        Callback = function(value)
            __("dungeon2", value)
        end,
    })

    Dungeon:Toggle({
        Title    = "Dodge V2",
        Flag     = "dodgev2",
        Default  = _("dodgev2") == true,
        Callback = function(value)
            __("dodgev2", value)
        end,
    })

    Dungeon:Toggle({
        Title    = "Dodge V1",
        Flag     = "dodgev1",
        Default  = _("dodgev1") ~= false,
        Callback = function(value)
            __("dodgev1", value == true)
        end,
    })

    ----------------------------------------------------------
    -- UI: Config Tools Dungeon v1
    ----------------------------------------------------------
    Dungeon:Section("Config Tools Dungeon v1")

    Dungeon:Dropdown({
        Title    = "Select Your Tools",
        Flag     = "dungeon_tools",
        Options  = { "Combat", "Fruit", "Sword" },
        Default  = DT.copy(DT.order),
        Multi    = true,
        Callback = function(value)
            DT.setOrder(value)
            task.defer(function() pcall(DT.equipFirst) end)
        end,
    })

    local function dungeonSkillList(flag, fallback)
        local saved = _(flag)
        if type(saved) == "table" then return DT.copy(saved) end
        return DT.copy(fallback)
    end

    Dungeon:Dropdown({
        Title    = "Skills Configuration Combat",
        Flag     = "dungeon_skills_combat",
        Options  = { "Z", "X", "C", "V", "E" },
        Default  = dungeonSkillList("dungeon_skills_combat", { "Z", "X", "C", "V", "E" }),
        Multi    = true,
        Callback = function(value)
            __("dungeon_skills_combat", DT.normalize(value))
        end,
    })

    Dungeon:Dropdown({
        Title    = "Skills Configuration Fruit",
        Flag     = "dungeon_skills_fruit",
        Options  = { "Z", "X", "C", "V", "E" },
        Default  = dungeonSkillList("dungeon_skills_fruit", { "Z", "X", "C", "V", "E" }),
        Multi    = true,
        Callback = function(value)
            __("dungeon_skills_fruit", DT.normalize(value))
        end,
    })

    Dungeon:Dropdown({
        Title    = "Skills Configuration Sword",
        Flag     = "dungeon_skills_sword",
        Options  = { "Z", "X" },
        Default  = dungeonSkillList("dungeon_skills_sword", { "Z", "X" }),
        Multi    = true,
        Callback = function(value)
            __("dungeon_skills_sword", DT.normalize(value))
        end,
    })

    ----------------------------------------------------------
    -- Detección de sala (DungeonUI) + selección de dificultad en el
    -- menú del propio juego (ChooseMap) + failsafe de posición por Sea.
    ----------------------------------------------------------
    RunService.Stepped:Connect(function()
        -- Mismo TP al lobby y selección de dificultad para V1 y V2.
        if not (_("dungeon2") or _("dungeon1")) then return end

        local plg = LocalPlayer.PlayerGui
        if plg:FindFirstChild("DungeonUI") then
            _G.inraid = true
            return
        end
        _G.inraid = false

        -- Mismo failsafe de posición por Sea que el original, por si el
        -- teleport propio del juego al salir de la sala falla.
        if game.PlaceId == 4520749081 then
            tp(CFrame.new(-4610, 33, -6009))
        elseif game.PlaceId == 6381829480 then
            tp(CFrame.new(-2428, 57, -1566))
        elseif game.PlaceId == 15759515082 then
            tp(CFrame.new(10960, 133, 1250))
        end

        -- Simula el click sobre el botón de dificultad elegido en el menú
        -- ChooseMap del propio juego (antes: string.sub(d_b1.Text, 11)).
        local chooseMap = plg:FindFirstChild("ChooseMap")
        local mapButton = chooseMap
            and chooseMap:FindFirstChild("ChooseMapFrame")
            and chooseMap.ChooseMapFrame:FindFirstChild("MapFrame")
            and chooseMap.ChooseMapFrame.MapFrame:FindFirstChild(selectedDifficulty)
        if mapButton then
            fireAllConnections(mapButton)
        end
    end)

    ----------------------------------------------------------
    -- Auto-dash (R) con poca vida, igual al original (_G.Setting.lowheath).
    ----------------------------------------------------------
    local dungeonV2HealthClock = 0
    task.spawn(function()
        while task.wait(0.1) do
            pcall(function()
                if not (_("dungeon2") and _G.inraid) then return end
                local character = LocalPlayer.Character
                local humanoid = character and character:FindFirstChildOfClass("Humanoid")
                if not humanoid or humanoid.MaxHealth <= 0 then return end

                local now = os.clock()
                local threshold = humanoid.MaxHealth * (tonumber(_("lowheath")) or 50) / 100
                if humanoid.Health <= threshold and now - dungeonV2HealthClock >= 1 then
                    dungeonV2HealthClock = now
                    keyboard("R")
                end
            end)
        end
    end)

    ----------------------------------------------------------
    -- Detección de boss de dungeon (Gravity/Ice/Flame/Dark Warden, Crab)
    ----------------------------------------------------------
    local table_boss_dungeon = { "Gravity Warden", "Ice Warden", "Flame Warden", "Dark Warden", "Crab" }

    RunService.Stepped:Connect(function()
        if _("dungeon2") and _G.inraid then
            _G.boss_dungeon = false
            local mobFolder = workspace:FindFirstChild("MOB")
            if mobFolder then
                for _, mob in ipairs(mobFolder:GetChildren()) do
                    for _, bossName in ipairs(table_boss_dungeon) do
                        if string.find(mob.Name, bossName) then
                            _G.boss_dungeon = true
                        end
                    end
                end
            end
        end
    end)

    ----------------------------------------------------------
    -- Ken (habilidad especial) automático: idéntico al original.
    ----------------------------------------------------------
    task.spawn(function()
        while task.wait(0.5) do
            pcall(function()
                if _("dungeon2") and _G.inraid then
                    if _G.dungeon_ken then
                        ken()
                    else
                        local ok, kenOpen = pcall(function()
                            return workspace.PlayerCharacters[LocalPlayer.Name].Services.KenOpen.Value
                        end)
                        if ok and kenOpen == true then
                            keyboard("Y")
                        end
                    end
                end
            end)
        end
    end)

    ----------------------------------------------------------
    -- Detección de peligros: bolas/gravedad/"warning" (idéntico al original,
    -- más_distance y gravity_distance comparten estado con el bloque de
    -- targeting de bosses de abajo).
    ----------------------------------------------------------
    local moreDistance = 0
    local gravityDistance = 0

    RunService.Stepped:Connect(function()
        if _("dungeon2") and _G.inraid then
            _G.ball = false
            _G.gravity = false

            local effectsFolder = workspace:FindFirstChild("Effects")
            if effectsFolder then
                for _, effect in ipairs(effectsFolder:GetChildren()) do
                    local part = effect:FindFirstChildWhichIsA("BasePart")
                    if part then
                        if (string.find(effect.Name, "ball") or string.find(effect.Name, "Ball"))
                            and distance(part.Position) < 300 then
                            _G.ball = true
                        end
                        if (string.find(effect.Name, "Gravity") or string.find(effect.Name, "gravity")
                            or string.find(effect.Name, "Meteo") or string.find(effect.Name, "meteo"))
                            and distance(part.Position) < 300 then
                            _G.gravity = true
                        end
                    end
                end

                if effectsFolder:FindFirstChild("warning") then
                    moreDistance = 250
                    _G.warning = true
                else
                    moreDistance = 0
                    _G.warning = false
                end
            end

            gravityDistance = _G.gravity and 230 or 0
        end
    end)

    ----------------------------------------------------------
    -- Posicionamiento sobre cada boss de dungeon (idéntico al original,
    -- incluida la repetición de Ice/Gravity Warden dentro del for de MOB:
    -- en el original esas dos comprobaciones no dependen del mob de la
    -- iteración y se repiten una vez por cada hijo de MOB; se conserva
    -- igual para no alterar el comportamiento exacto).
    ----------------------------------------------------------
    RunService.Stepped:Connect(function()
        _G.dungeon_ken = false
        if _("dungeon2") and _G.inraid then
            local mobFolder = workspace:FindFirstChild("MOB")
            if not mobFolder then return end

            for _, mob in ipairs(mobFolder:GetChildren()) do
                if _G.boss_dungeon then
                    local mobRoot = mob:FindFirstChild("HumanoidRootPart")

                    if mobRoot and string.find(mob.Name, "Dark Warden") then
                        if _G.ball then
                            combatTp(mobRoot.CFrame * CFrame.new(0, 200, 0))
                        else
                            combatTp(mobRoot.CFrame * CFrame.new(0, 11, 0))
                            _G.pos_skill = mobRoot.CFrame
                        end
                    end

                    if mobRoot and string.find(mob.Name, "Flame Warden") then
                        if _G.ball then
                            combatTp(mobRoot.CFrame * CFrame.new(70, 200, 0))
                        else
                            combatTp(mobRoot.CFrame * CFrame.new(0, 11, 0))
                            _G.pos_skill = mobRoot.CFrame
                        end
                    end

                    local iceWarden = mobFolder:FindFirstChild("Ice Warden [Lv. 5000]")
                    local iceHumanoid = iceWarden and iceWarden:FindFirstChildOfClass("Humanoid")
                    if iceWarden and iceHumanoid and iceHumanoid.Health > 0 then
                        local iceRoot = iceWarden:FindFirstChild("HumanoidRootPart")
                        if iceRoot then
                            combatTp(iceRoot.CFrame * CFrame.new(0, 11, 0))
                            _G.pos_skill = iceRoot.CFrame
                            _G.dungeon_ken = true
                        end
                    end

                    local gravityWarden = mobFolder:FindFirstChild("Gravity Warden [Lv. 4000]")
                    local gravityHumanoid = gravityWarden and gravityWarden:FindFirstChildOfClass("Humanoid")
                    if gravityWarden and gravityHumanoid and gravityHumanoid.Health > 0 then
                        local gravityRoot = gravityWarden:FindFirstChild("HumanoidRootPart")
                        if gravityRoot then
                            combatTp(gravityRoot.CFrame * CFrame.new(0, 11 + gravityDistance, gravityDistance))
                            _G.pos_skill = gravityRoot.CFrame
                            _G.dungeon_ken = true
                        end
                    end

                    if mobRoot and string.find(mob.Name, "Craberno") then
                        combatTp(mobRoot.CFrame * CFrame.new(0, 11 + moreDistance, 0))
                        _G.pos_skill = mobRoot.CFrame
                        _G.dungeon_ken = true
                    end

                    if mobRoot and string.find(mob.Name, "Chaos Crab") then
                        combatTp(mobRoot.CFrame * CFrame.new(0, 11, 0))
                        _G.pos_skill = mobRoot.CFrame
                        _G.dungeon_ken = true

                        if _G.warning then
                            local islandFolder = workspace:FindFirstChild("Island")
                            if islandFolder then
                                for _, island in ipairs(islandFolder:GetChildren()) do
                                    if string.find(island.Name, "(Real)") then
                                        local elevator = island:FindFirstChild("Elevator")
                                        local meshPart = elevator and elevator:FindFirstChild("MeshPart")
                                        if meshPart then
                                            tp(meshPart.CFrame * CFrame.new(0, 280, 0))
                                        end
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
    end)

    ----------------------------------------------------------
    -- Auto Dodge V2 OFF (y sin boss): teletransporte aleatorio sobre cada
    -- mob vivo, acercándose más si está dentro del radio del OpeRoom.
    ----------------------------------------------------------
    local function randomDodgeOffset()
        local options = { -70, 70 }
        return options[math.random(1, #options)]
    end

    task.spawn(function()
        while task.wait() do
            pcall(function()
                if _("dungeon2") and _G.inraid and _("dodgev2") ~= true and _G.boss_dungeon == false then
                    local mobFolder = workspace:FindFirstChild("MOB")
                    if not mobFolder then return end

                    for _, mob in ipairs(mobFolder:GetChildren()) do
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                        if mob.ClassName == "Model" and humanoid and mobRoot and humanoid.Health > 0 then
                            tp(mobRoot.CFrame * CFrame.new(randomDodgeOffset(), 100, randomDodgeOffset()))

                            local opeRoom = workspace:FindFirstChild("OpeRoom" .. LocalPlayer.Name)
                            if opeRoom and (mobRoot.Position - opeRoom.Position).Magnitude < 350 then
                                tp(mobRoot.CFrame * CFrame.new(randomDodgeOffset(), 90, randomDodgeOffset()))
                                _G.pos_skill = mobRoot.CFrame
                            end
                            task.wait(0.1)
                        end
                    end
                end
            end)
        end
    end)

    ----------------------------------------------------------
    -- Auto Dodge V2 ON (y sin boss): órbita circular alrededor del
    -- elevador de la isla "(Real)", idéntico al original.
    ----------------------------------------------------------
    local dodgeAngle = 0
    local dodgeRadius = 150

    RunService.Stepped:Connect(function()
        if _("dungeon2") and _G.inraid and _("dodgev2") == true and _G.boss_dungeon == false then
            local islandFolder = workspace:FindFirstChild("Island")
            if not islandFolder then return end

            for _, island in ipairs(islandFolder:GetChildren()) do
                if string.find(island.Name, "(Real)") then
                    local elevator = island:FindFirstChild("Elevator")
                    local meshPart = elevator and elevator:FindFirstChild("MeshPart")
                    if meshPart then
                        dodgeAngle = dodgeAngle + 10
                        local center = meshPart.Position
                        local y = center.Y + 100
                        local x = center.X + math.cos(math.rad(dodgeAngle)) * dodgeRadius
                        local z = center.Z + math.sin(math.rad(dodgeAngle)) * dodgeRadius
                        local character = LocalPlayer.Character
                        local root = character and character:FindFirstChild("HumanoidRootPart")
                        if root then
                            root.CFrame = CFrame.new(x, y, z)
                        end
                    end
                end
            end
        end
    end)

    ----------------------------------------------------------
    -- Sin boss: actualiza _G.pos_skill al mob vivo más cercano dentro del
    -- OpeRoom, sin importar el modo de dodge (idéntico al original).
    ----------------------------------------------------------
    task.spawn(function()
        while task.wait() do
            pcall(function()
                if _("dungeon2") and _G.inraid and _G.boss_dungeon == false then
                    local mobFolder = workspace:FindFirstChild("MOB")
                    local opeRoom = workspace:FindFirstChild("OpeRoom" .. LocalPlayer.Name)
                    if not mobFolder or not opeRoom then return end

                    for _, mob in ipairs(mobFolder:GetChildren()) do
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                        if mob.ClassName == "Model" and humanoid and mobRoot and humanoid.Health > 0
                            and (mobRoot.Position - opeRoom.Position).Magnitude < 350 then
                            _G.pos_skill = mobRoot.CFrame
                        end
                    end
                end
            end)
        end
    end)

    ----------------------------------------------------------
    -- Casteo de skills (Z/X/C/E/V) + M1 + manejo del portal Ope + prioridad
    -- de Chaos Crab, idéntico al original.
    ----------------------------------------------------------
    local function dungeonSkillKeys()
        local keys = { "Z", "X", "C", "E" }
        if not (_G.no_use_v_fruit == true) then
            table.insert(keys, "V")
        end
        return keys
    end

    local dungeonV2SkillBusy = false
    local dungeonV2SkillQueued = false
    local function dungeonV2CastSkills(force)
        if dungeonV2SkillBusy then
            dungeonV2SkillQueued = true
            return
        end
        dungeonV2SkillBusy = true
        task.spawn(function()
            repeat
                dungeonV2SkillQueued = false
                local mobFolder = workspace:FindFirstChild("MOB")
                if _G.inraid and (force or not _G.warning) and mobFolder and #mobFolder:GetChildren() > 0 then
                    for _, key in ipairs(dungeonSkillKeys()) do
                        keyboard(key)
                    end
                end
            until not dungeonV2SkillQueued
            dungeonV2SkillBusy = false
        end)
    end

    local dungeonV2AttackClock = 0
    RunService.Stepped:Connect(function()
        if not (_("dungeon2") and _G.inraid) then return end

        local now = os.clock()
        if now - dungeonV2AttackClock < 0.08 then return end
        dungeonV2AttackClock = now

        local mobFolder = workspace:FindFirstChild("MOB")

        -- Prioridad absoluta: Chaos Crab, igual al original.
        local chaosCrab = nil
        if mobFolder then
            for _, mob in ipairs(mobFolder:GetChildren()) do
                local humanoid = mob:FindFirstChildOfClass("Humanoid")
                local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                if string.find(mob.Name, "Chaos Crab") and humanoid and mobRoot and humanoid.Health > 0 then
                    chaosCrab = mob
                    break
                end
            end
        end

        if chaosCrab then
            local crabRoot = chaosCrab:FindFirstChild("HumanoidRootPart")
            if crabRoot then
                combatTp(crabRoot.CFrame * CFrame.new(0, 11, 0))
                _G.pos_skill = crabRoot.CFrame
                click()
                dungeonV2CastSkills(true)
            end
            return
        end

        local opeRoom = workspace:FindFirstChild("OpeRoom" .. LocalPlayer.Name)

        if _G.warning then
            if opeRoom and distance(opeRoom.Position) > 200 then
                opez()
            end
            return
        end

        if opeRoom then
            if distance(opeRoom.Position) >= 350 then
                _G.inop = false
                opez()
            else
                _G.inop = true
                click()
                dungeonV2CastSkills()
            end
        else
            opez()
        end
    end)

    ----------------------------------------------------------
    -- AUTO DUNGEON V1 | TP ultrarrápido sobre cada NPC de workspace.MOB.
    -- Un hilo hace solo el TP (cambia de NPC cada ~0.03 s o al morir) y deja
    -- al personaje fijo -90° sobre el NPC. M1 y skills van en hilos propios,
    -- igual que Auto Attack / Auto Launch Skills de Settings, pero siempre
    -- activos en V1 y con las tools de "Config Tools Dungeon v1":
    --   * M1: todas las tools elegidas a la vez (FS_/SW_/DF_<Tool>_M1);
    --     Combat y Sword con aimbot (MouseHit = NPC actual), Fruit con mira
    --     natural como en Settings.
    --   * Skills: ronda por tools en el orden elegido; cada tecla es
    --     SkillAction Down -> 0.025 s -> Up (timing de keyboard()).
    -- Fuera de la sala usa el mismo TP al lobby y selección de dificultad
    -- que V2 (Stepped de arriba).
    ----------------------------------------------------------
    local DUNGEON_V1_TP_INTERVAL = 0.03   -- segundos máx. sobre un NPC (≈2 frames); sube si no registra daño
    local DUNGEON_V1_HEIGHT = 11          -- studs sobre el NPC
    local V1_M1_INTERVAL = 0.06           -- ritmo de M1 por tool (igual que Settings)
    local V1_M1_MAX_INFLIGHT = 2          -- M1 en vuelo por tool
    local V1_SKILL_HOLD = 0.025           -- Down -> Up (keyboard de KingGaVY)
    local V1_SKILL_GAP = 0.025            -- pausa entre teclas
    local dungeonV1Index = 0
    local dungeonV1Hovering = false
    local dungeonV1CurrentRoot = nil      -- HumanoidRootPart del NPC que se está atacando
    local dungeonV1LastHold = nil         -- última posición válida (se mantiene si el NPC muere)
    local dungeonV1LastAim = nil          -- último CFrame del NPC (aimbot)
    local dungeonV1Remote = nil           -- SkillAction

    task.spawn(function()
        dungeonV1Remote = game:GetService("ReplicatedStorage")
            :WaitForChild("Chest"):WaitForChild("Remotes")
            :WaitForChild("Functions"):WaitForChild("SkillAction")
    end)

    -- Movedores externos que usan las skills/knockback para empujar al jugador.
    local DUNGEON_V1_MOVERS = {
        BodyVelocity = true, BodyPosition = true, BodyForce = true, BodyThrust = true,
        BodyAngularVelocity = true, LinearVelocity = true, AngularVelocity = true,
        VectorForce = true, AlignPosition = true, AlignOrientation = true, BodyGyro = true,
    }

    ----------------------------------------------------------
    -- DODGE V1 | Esquiva los efectos de workspace.Effects que sean del boss
    -- (o NPC) que se está atacando, igual que Dodge V2: sube al Elevator de
    -- la isla "(Real)" (+280 studs) y espera ahí; al terminar el efecto
    -- vuelve sobre el NPC. Mientras esquiva pausa M1 y skills.
    --
    -- Un efecto cuenta como "del boss" si NO es propio ni de otro jugador
    -- (nombre de jugador/tool en el nombre del efecto o atributo Owner/Player/
    -- User/Caster) y además:
    --   * su nombre coincide con DODGE_KEYWORDS o con el nombre de un NPC vivo, o
    --   * (DODGE_ANY_EFFECT) tiene tamaño >= DODGE_MIN_EXTENT y nace a menos de
    --     DODGE_BOSS_RADIUS de un NPC vivo de workspace.MOB.
    -- Seguridad: si lleva más de DODGE_MAX_CONTINUOUS s esquivando seguidos,
    -- suelta esos efectos y descansa DODGE_COOLDOWN s para no quedarse
    -- atrapado en el elevator por efectos que no eran peligrosos.
    -- Depuración: _G.VyrionDodgeDebug = true imprime cada efecto detectado.
    ----------------------------------------------------------
    local DODGE_ELEVATOR_HEIGHT = 280    -- igual que Dodge V2 (Chaos Crab)
    local DODGE_BOSS_RADIUS = 150        -- origen del efecto a menos de esto de un NPC vivo
    local DODGE_RANGE = 250              -- idem para efectos reconocidos por nombre
    local DODGE_MIN_EXTENT = 4           -- ignora efectos diminutos (chispas, partículas)
    local DODGE_MAX_AGE = 8              -- s máx. esquivando el mismo efecto
    local DODGE_NIL_MAX_AGE = 3          -- idem para instancias sin Parent
    local DODGE_RELEASE_DELAY = 0.35     -- s extra en el elevator tras desaparecer el efecto
    local DODGE_MAX_CONTINUOUS = 6       -- s máx. seguidos esquivando
    local DODGE_COOLDOWN = 1.5           -- s sin esquivar tras llegar al máximo
    local DODGE_ANY_EFFECT = true        -- true: cualquier efecto nacido junto al boss
    local DODGE_SCAN = 0.05              -- s entre escaneos
    local DODGE_KEYWORDS = {
        "warning", "ball", "gravity", "meteo", "pull", "dark", "fire", "absor",
        "turret", "gunner", "icepath", "icefrozen",
    }
    local DODGE_IGNORE = {}                      -- nombres (parciales, minúsculas) a no esquivar
    local DODGE_NIL = { IceFrozen = "MeshPart" } -- instancias sin Parent (getnilinstances)

    local dungeonV1Dodging = false   -- true mientras se esquiva (pausa M1/skills)
    local dungeonV1DodgeHold = nil   -- CFrame de espera sobre el elevator
    local dodgeSeen = setmetatable({}, { __mode = "k" })
    local dodgeLogged = setmetatable({}, { __mode = "k" })
    local dodgeForeignNames, dodgeForeignAt = {}, 0
    local PlayersService = game:GetService("Players")

    local function dodgeMatches(name)
        local lname = string.lower(name)
        for _i, ignore in ipairs(DODGE_IGNORE) do
            if string.find(lname, ignore, 1, true) then return false end
        end
        for _i, keyword in ipairs(DODGE_KEYWORDS) do
            if string.find(lname, keyword, 1, true) then return true end
        end
        return false
    end

    local function dodgeNormalize(name)
        local text = string.lower(name)
        text = string.gsub(text, "%b[]", "")
        text = string.gsub(text, "[^%a]", "")
        return text
    end

    -- Nombres de jugadores y de sus tools: los efectos que los contienen son
    -- propios o de otros jugadores, nunca del boss.
    local function dodgeRefreshForeign(now)
        if now - dodgeForeignAt < 1 then return end
        dodgeForeignAt = now
        local names = {}
        local function add(text)
            text = string.lower(tostring(text))
            if #text >= 3 then names[#names + 1] = text end
        end
        for _i, plr in ipairs(PlayersService:GetPlayers()) do
            add(plr.Name)
            add(plr.DisplayName)
            local char = plr.Character
            if char then
                for _j, child in ipairs(char:GetChildren()) do
                    if child:IsA("Tool") then add(child.Name) end
                end
            end
            if plr == LocalPlayer then
                local backpack = plr:FindFirstChildOfClass("Backpack")
                if backpack then
                    for _j, child in ipairs(backpack:GetChildren()) do
                        if child:IsA("Tool") then add(child.Name) end
                    end
                end
            end
        end
        dodgeForeignNames = names
    end

    local function dodgeIsForeign(inst)
        local lname = string.lower(inst.Name)
        for _i, name in ipairs(dodgeForeignNames) do
            if string.find(lname, name, 1, true) then return true end
        end
        for _i, attr in ipairs({ "Owner", "Player", "User", "Caster" }) do
            local value = inst:GetAttribute(attr)
            if value ~= nil then
                local text = tostring(value)
                for _j, plr in ipairs(PlayersService:GetPlayers()) do
                    if text == plr.Name or text == tostring(plr.UserId) then
                        return true
                    end
                end
            end
        end
        return false
    end

    -- Centro y tamaño de un efecto (BasePart, Model o Folder con partes).
    local function dodgeZoneOf(inst)
        local position, extent
        if inst:IsA("BasePart") then
            position = inst.Position
            local size = inst.Size
            extent = math.max(size.X, size.Y, size.Z)
        elseif inst:IsA("Model") then
            local ok, cf, size = pcall(function() return inst:GetBoundingBox() end)
            if ok and cf then
                position = cf.Position
                extent = math.max(size.X, size.Y, size.Z)
            end
        else
            local part = inst:FindFirstChildWhichIsA("BasePart", true)
            if part then
                position = part.Position
                local size = part.Size
                extent = math.max(size.X, size.Y, size.Z)
            end
        end
        return position, extent
    end

    -- Elevator de la isla "(Real)", igual que Dodge V2.
    local function dodgeFindElevator()
        local islandFolder = workspace:FindFirstChild("Island")
        if not islandFolder then return nil end
        for _i, island in ipairs(islandFolder:GetChildren()) do
            if string.find(island.Name, "(Real)") then
                local elevator = island:FindFirstChild("Elevator")
                local meshPart = elevator and elevator:FindFirstChild("MeshPart")
                if meshPart then return meshPart end
            end
        end
        return nil
    end

    task.spawn(function()
        local nilCache, lastNilScan = {}, 0
        local dodgeStart, lastSeen, blockedUntil = nil, 0, 0
        while true do
            task.wait(DODGE_SCAN)
            local now = os.clock()
            local want, hits = false, {}
            local enabled = dungeonV1Hovering and DT.active() and _("dodgev1") ~= false

            if enabled then
                pcall(function()
                    dodgeRefreshForeign(now)

                    -- NPC vivos que se están atacando (origen de los efectos del boss).
                    local mobRoots, mobNames = {}, {}
                    local mobFolder = workspace:FindFirstChild("MOB")
                    if mobFolder then
                        for _i, mob in ipairs(mobFolder:GetChildren()) do
                            local humanoid = mob:FindFirstChildOfClass("Humanoid")
                            local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                            if humanoid and mobRoot and humanoid.Health > 0 then
                                mobRoots[#mobRoots + 1] = mobRoot.Position
                                local normalized = dodgeNormalize(mob.Name)
                                if #normalized >= 4 then mobNames[#mobNames + 1] = normalized end
                            end
                        end
                    end
                    if #mobRoots == 0 then return end

                    local function nearestMob(position)
                        local best = math.huge
                        for _i, mobPosition in ipairs(mobRoots) do
                            local d = (position - mobPosition).Magnitude
                            if d < best then best = d end
                        end
                        return best
                    end

                    local function consider(inst, maxAge, label)
                        local first = dodgeSeen[inst]
                        if not first then
                            first = now
                            dodgeSeen[inst] = now
                        end
                        if now - first > maxAge then return end
                        if dodgeIsForeign(inst) then return end
                        local position, extent = dodgeZoneOf(inst)
                        if not position then return end

                        local nearest = nearestMob(position)
                        local byName = dodgeMatches(inst.Name)
                        if not byName then
                            local normalized = dodgeNormalize(inst.Name)
                            for _i, mobName in ipairs(mobNames) do
                                if string.find(normalized, mobName, 1, true) then
                                    byName = true
                                    break
                                end
                            end
                        end

                        local isBossEffect = false
                        if byName then
                            isBossEffect = nearest <= DODGE_RANGE
                        elseif DODGE_ANY_EFFECT and (extent or 0) >= DODGE_MIN_EXTENT then
                            isBossEffect = nearest <= DODGE_BOSS_RADIUS
                        end

                        if isBossEffect then
                            want = true
                            hits[#hits + 1] = inst
                            if _G.VyrionDodgeDebug and not dodgeLogged[inst] then
                                dodgeLogged[inst] = true
                                print(string.format("[Vyrion DodgeV1] %s: %s (%s) dist=%.0f size=%.0f",
                                    label, inst.Name, inst.ClassName, nearest, extent or 0))
                            end
                        end
                    end

                    local effects = workspace:FindFirstChild("Effects")
                    if effects then
                        for _i, inst in ipairs(effects:GetChildren()) do
                            consider(inst, DODGE_MAX_AGE, "Effects")
                        end
                    end

                    -- Instancias sin Parent (equivalente a getNil(name, class)).
                    if type(getnilinstances) == "function" and now - lastNilScan >= 0.25 then
                        lastNilScan = now
                        nilCache = {}
                        local okNil, list = pcall(getnilinstances)
                        if okNil and type(list) == "table" then
                            for _i, inst in ipairs(list) do
                                local okInst, matches = pcall(function()
                                    local class = DODGE_NIL[inst.Name]
                                    return class ~= nil and inst.ClassName == class
                                end)
                                if okInst and matches then
                                    nilCache[#nilCache + 1] = inst
                                end
                            end
                        end
                    end
                    for _i, inst in ipairs(nilCache) do
                        consider(inst, DODGE_NIL_MAX_AGE, "nil")
                    end
                end)
            else
                dodgeStart = nil
            end

            -- Estado: esquivar mientras haya efecto + pequeña espera al terminar.
            if want then
                lastSeen = now
                dodgeStart = dodgeStart or now
            elseif dodgeStart and now - lastSeen > DODGE_RELEASE_DELAY then
                dodgeStart = nil
            end

            local active = false
            if dodgeStart then
                if now - dodgeStart > DODGE_MAX_CONTINUOUS then
                    for _i, inst in ipairs(hits) do
                        dodgeSeen[inst] = now - 1e6 -- efecto "gastado": ya no cuenta
                    end
                    dodgeStart = nil
                    blockedUntil = now + DODGE_COOLDOWN
                else
                    active = true
                end
            end
            if now < blockedUntil then active = false end

            local hold = nil
            if active then
                local meshPart = dodgeFindElevator()
                if meshPart then
                    local top = meshPart.CFrame * CFrame.new(0, DODGE_ELEVATOR_HEIGHT, 0)
                    hold = CFrame.new(top.Position) * CFrame.Angles(math.rad(-90), 0, 0)
                else
                    active = false
                end
            end
            dungeonV1DodgeHold = hold
            dungeonV1Dodging = active
        end
    end)

    -- Posición de vuelo: encima del NPC, orientación -90° fija.
    -- (Debe declararse ANTES de usarla en los eventos de abajo.)
    local function dungeonV1HoldCFrame(mobRoot)
        return CFrame.new(mobRoot.Position + Vector3.new(0, DUNGEON_V1_HEIGHT, 0))
            * CFrame.Angles(math.rad(-90), 0, 0)
    end

    -- Objetivo del aimbot: el NPC sobre el que se está en este momento.
    local function dungeonV1Aim()
        local root = dungeonV1CurrentRoot
        if root and root.Parent then
            dungeonV1LastAim = root.CFrame
        end
        return dungeonV1LastAim
    end

    -- Anti-empuje: se ejecuta en Stepped (antes de la física), Heartbeat y
    -- RenderStepped (después). Anula velocidad, borra movedores ajenos,
    -- quita colisión y devuelve al personaje a la posición fija sobre el NPC.
    local function dungeonV1Lock()
        if not (dungeonV1Hovering and _("dungeon1") and _G.inraid) then return end
        local char = LocalPlayer.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not (root and hum and hum.Health > 0) then return end

        local target = dungeonV1CurrentRoot
        if target and target.Parent then
            dungeonV1LastHold = dungeonV1HoldCFrame(target)
        end
        local hold = dungeonV1LastHold
        if dungeonV1Dodging and dungeonV1DodgeHold then
            hold = dungeonV1DodgeHold -- Dodge V1: esperar sobre el elevator
        end
        if not hold then return end

        -- Borra cualquier fuerza ajena que intente mover al personaje.
        for _i, child in ipairs(root:GetChildren()) do
            if DUNGEON_V1_MOVERS[child.ClassName]
                and child.Name ~= "BodyClip" and child.Name ~= "FarmLevelGyro" then
                child:Destroy()
            end
        end
        if not root:FindFirstChild("BodyClip") then
            enableFarmHover(char)
        end

        -- Sin colisión: los NPC/skills no pueden empujar por contacto.
        for _i, part in ipairs(char:GetChildren()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end

        root.AssemblyLinearVelocity = Vector3.zero
        root.AssemblyAngularVelocity = Vector3.zero
        root.CFrame = hold
        hum.AutoRotate = false
        hum.PlatformStand = true
        local gyro = root:FindFirstChild("FarmLevelGyro")
        if gyro then gyro.CFrame = hold end
        local bodyClip = root:FindFirstChild("BodyClip")
        if bodyClip then bodyClip.Velocity = Vector3.zero end
    end

    RunService.Stepped:Connect(dungeonV1Lock)
    RunService.Heartbeat:Connect(dungeonV1Lock)
    RunService.RenderStepped:Connect(dungeonV1Lock)

    ----------------------------------------------------------
    -- M1 de V1 (como el Auto Attack de Settings, siempre activo en V1).
    -- Todas las tools elegidas reciben su M1 en el mismo frame.
    ----------------------------------------------------------
    local v1M1InFlight = {}
    local v1M1LastFire = {}
    RunService.Heartbeat:Connect(function()
        if not (dungeonV1Hovering and DT.active()) or dungeonV1Dodging then return end
        local remote = dungeonV1Remote
        if not remote then return end
        local aim = dungeonV1Aim()
        if not aim then return end
        local character = LocalPlayer.Character
        if not character then return end
        local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")

        local tips = DT.tooltips()
        for _i, tip in ipairs(tips) do
            local prefix = DT.prefix[tip]
            if prefix and not (tip == "Fruit Power" and _G.no_use_v_fruit == true) then
                local tool = findToolByTooltip(character, backpack, tip)
                if tool then
                    local key = tool.Name
                    local now = os.clock()
                    if (now - (v1M1LastFire[key] or 0)) >= V1_M1_INTERVAL
                        and (v1M1InFlight[key] or 0) < V1_M1_MAX_INFLIGHT then
                        v1M1LastFire[key] = now
                        v1M1InFlight[key] = (v1M1InFlight[key] or 0) + 1
                        local remoteName = prefix .. key .. "_M1"
                        -- Combat y Sword: aimbot al NPC. Fruit: mira natural (Settings).
                        local hit = (tip == "Fruit Power") and _G.VyrionNaturalAimCF() or aim
                        local dashCache = _G.VyrionM1DashCache
                        local isDash = type(dashCache) == "table" and dashCache[key] == true
                        task.spawn(function()
                            pcall(function()
                                if tip == "Fruit Power" and isDash then
                                    remote:InvokeServer(remoteName, {})
                                else
                                    remote:InvokeServer(remoteName, { MouseHit = hit })
                                end
                            end)
                            v1M1InFlight[key] = math.max(0, (v1M1InFlight[key] or 1) - 1)
                        end)
                    end
                end
            end
        end
    end)

    ----------------------------------------------------------
    -- Skills de V1 (SkillAction Down/Up con timing de keyboard(), como
    -- Auto Launch Skills de Settings). Equipa cada tool en el orden elegido
    -- y lanza sus teclas con MouseHit = NPC actual.
    ----------------------------------------------------------
    local function dungeonV1Fire(name, kind, aim)
        task.spawn(function()
            local remote = dungeonV1Remote
            if not remote then return end
            pcall(function()
                remote:InvokeServer(name, { Type = kind, MouseHit = aim })
            end)
        end)
    end

    local function dungeonV1CastKey(tool, prefix, key)
        local aim = dungeonV1Aim()
        if not aim then return false end
        local name = prefix .. tool.Name .. "_" .. key
        dungeonV1Fire(name, "Down", aim)
        task.wait(V1_SKILL_HOLD)
        dungeonV1Fire(name, "Up", dungeonV1Aim() or aim)
        task.wait(V1_SKILL_GAP)
        return true
    end

    local function dungeonV1SkillRound()
        if not dungeonV1Remote or _G.warning then return end
        local tips, useSettings = DT.tooltips()
        DT.casting = true
        for _i, tip in ipairs(tips) do
            if not (dungeonV1Hovering and DT.active()) or dungeonV1Dodging then break end
            local keys = DT.keys(tip, useSettings)
            if #keys > 0 then
                local character = LocalPlayer.Character
                local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
                local tool = character and findToolByTooltip(character, backpack, tip)
                if tool and DT.equip(tool) then
                    for _j, key in ipairs(keys) do
                        if not (dungeonV1Hovering and DT.active())
                            or dungeonV1Dodging
                            or tool.Parent ~= LocalPlayer.Character then
                            break
                        end
                        dungeonV1CastKey(tool, DT.prefix[tip], key)
                    end
                end
            end
        end
        DT.casting = false
    end

    task.spawn(function()
        while true do
            if dungeonV1Hovering and DT.active() and not dungeonV1Dodging then
                pcall(dungeonV1SkillRound)
                DT.casting = false
            end
            task.wait()
        end
    end)

    local function dungeonV1Targets()
        local list = {}
        local mobFolder = workspace:FindFirstChild("MOB")
        if not mobFolder then return list end
        for _i, mob in ipairs(mobFolder:GetChildren()) do
            local humanoid = mob:FindFirstChildOfClass("Humanoid")
            local mobRoot = mob:FindFirstChild("HumanoidRootPart")
            if humanoid and mobRoot and humanoid.Health > 0 then
                table.insert(list, mob)
            end
        end
        return list
    end

    local function dungeonV1Restore()
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if hum then hum.AutoRotate = true end
        pcall(releaseFarmCharacter)
    end

    -- Hilo de TP: solo cambia de NPC y mantiene _G.pos_skill; el ataque va en
    -- los hilos de M1 y skills de arriba.
    task.spawn(function()
        while true do
            if not (_("dungeon1") and _G.inraid) then
                dungeonV1Index = 0
                if dungeonV1Hovering then
                    dungeonV1Hovering = false
                    dungeonV1CurrentRoot = nil
                    dungeonV1LastHold = nil
                    dungeonV1LastAim = nil
                    dungeonV1Dodging = false
                    dungeonV1DodgeHold = nil
                    dungeonV1Restore()
                end
                task.wait(0.2)
            else
                local ok, err = pcall(function()
                    local list = dungeonV1Targets()
                    if #list == 0 then
                        task.wait(0.05)
                        return
                    end
                    dungeonV1Index = (dungeonV1Index % #list) + 1
                    local mob = list[dungeonV1Index]
                    local mobRoot = mob:FindFirstChild("HumanoidRootPart")
                    local character = LocalPlayer.Character
                    if not (mobRoot and character) then
                        task.wait()
                        return
                    end

                    -- TP instantáneo al NPC y bloqueo en el mismo frame.
                    dungeonV1CurrentRoot = mobRoot
                    dungeonV1Hovering = true
                    enableFarmHover(character)
                    dungeonV1Lock()
                    _G.pos_skill = mobRoot.CFrame

                    local dwellStart = os.clock()
                    repeat
                        task.wait() -- 1 frame
                        local humanoid = mob:FindFirstChildOfClass("Humanoid")
                        if not (mob.Parent and mobRoot.Parent and humanoid and humanoid.Health > 0) then
                            break -- NPC muerto: pasar al siguiente sin esperar
                        end
                        _G.pos_skill = mobRoot.CFrame
                    until os.clock() - dwellStart >= DUNGEON_V1_TP_INTERVAL
                        or not (_("dungeon1") and _G.inraid)
                end)
                if not ok then
                    warn("[Vyrion DungeonV1] " .. tostring(err))
                    task.wait(0.1)
                end
            end
        end
    end)

    ----------------------------------------------------------
    -- Oculta los números de daño sobre la barra de vida del boss mientras
    -- el dungeon está activo, idéntico al original.
    ----------------------------------------------------------
    local dungeonHealthBarClock = 0
    RunService.Stepped:Connect(function()
        local now = os.clock()
        if now - dungeonHealthBarClock < 0.2 then return end
        dungeonHealthBarClock = now

        local ok, frames = pcall(function()
            return LocalPlayer.PlayerGui.MainGui.StarterFrame.BossesHealthBar.Frames
        end)
        if not ok or not frames then return end

        for _i, frame in ipairs(frames:GetChildren()) do
            if frame.ClassName == "Frame" then
                local hpFrame = frame:FindFirstChild("HPFrame")
                local damages = hpFrame and hpFrame:FindFirstChild("Damages")
                if damages then
                    damages.Visible = not _("dungeon2")
                end
            end
        end
    end)

    ----------------------------------------------------------
    -- Reequipa la herramienta elegida mientras se combate dentro del
    -- OpeRoom (reemplaza el ciclo "Sword"/"Combat" original por la
    -- herramienta que el usuario ya tiene seleccionada en Main).
    ----------------------------------------------------------
    task.spawn(function()
        while task.wait(0.1) do
            pcall(function()
                if _("dungeon2") and _G.inop and _G.inraid then
                    equipSelectedFarmTool()
                elseif _("dungeon1") and _G.inraid then
                    DT.equipFirst()
                end
            end)
        end
    end)
end

--========================================================--
-- VYRION | AUTO SECOND SEA  (solo visible en First Sea)
-- Flujo:
--   1) TP al NPC workspace.AllNPC.Traveler -> click -> PlayerGui.Traveler.Dialogue.Accept
--   2) TP a X:-1861.5 Y:124.2 Z:6753.6 y espera a
--      workspace.Monster.Boss["Seasoned Fishman [Lv. 2200]"]; lo mata hasta
--      que aparezca "Map" en LocalPlayer.PlayerStats.Material
--   3) Vuelve al Traveler -> click -> Accept -> viaje al Second Sea
--      (siempre con el tp de combate a -90°) y notifica cada paso.
-- Mientras corre pausa los demás modos de farm y los devuelve al terminar.
--========================================================--
if game.PlaceId == 4520749081 then
do
    local Players           = game:GetService("Players")
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local GuiService        = game:GetService("GuiService")
    local VIM               = game:GetService("VirtualInputManager")
    local LP                = Players.LocalPlayer

    local FIRST_SEA_PLACE = 4520749081
    local BOSS_SPOT       = Vector3.new(-1861.5, 124.2, 6753.6)
    local BOSS_FULL_NAME  = "Seasoned Fishman [Lv. 2200]"
    local BOSS_PREFIX     = "Seasoned Fishman"
    local BOSS_QUEST      = "Kill 1 Seasoned Fishman"
    local TRAVEL_TIMEOUT  = 25   -- s esperando el cambio de Sea tras el Accept final
    local MAX_TRAVEL_TRIES = 3

    local PAUSE_FLAGS = {
        "auto_farm", "auto_kill_mob_near", "auto_kill_all_boss", "farm_kill_all_boss",
        "farmmaterial", "auto_farm_candies", "dungeon2", "dungeon1", "conquest", "conquesthop",
    }

    local running  = false
    local runToken = 0
    local pausedFlags = nil

    ----------------------------------------------------------
    -- UI
    ----------------------------------------------------------
    Main:Section("SECOND SEA")

    local statusPara = Main:Paragraph({
        Name    = "Status Second Sea",
        Content = "Auto Second Sea is off",
    })
    local lastStatus = nil
    local function setStatus(text)
        if text == lastStatus then return end
        lastStatus = text
        pcall(function() statusPara:Set(text) end)
    end

    local function sn(content, typ)
        notifyWithSound({
            Title    = "Vyrion Hub | Auto Second Sea",
            Content  = content,
            Type     = typ or "Info",
            Icon     = "target",
            Duration = 4,
        })
    end

    ----------------------------------------------------------
    -- Helpers
    ----------------------------------------------------------
    local function alive(token)
        return running and token == runToken
    end

    local function getChar()
        local character = LP.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        local hum  = character and character:FindFirstChildOfClass("Humanoid")
        if character and root and hum and hum.Health > 0 then
            return character, root
        end
        return nil, nil
    end

    -- Map se detecta en la GUI del inventario de materiales:
    -- PlayerGui.MainGui.StarterFrame.Inventory_Frame.ScrollingFrameMaterial.Map
    local MAP_GUI_PATH = { "MainGui", "StarterFrame", "Inventory_Frame", "ScrollingFrameMaterial", "Map" }

    local function hasMap()
        local node = LP:FindFirstChild("PlayerGui")
        for _, name in ipairs(MAP_GUI_PATH) do
            if not node then return false end
            node = node:FindFirstChild(name)
        end
        return node ~= nil
    end

    local function getTraveler()
        local folder = workspace:FindFirstChild("AllNPC")
        return folder and folder:FindFirstChild("Traveler")
    end

    local function getTravelerCFrame()
        local npc = getTraveler()
        if not npc then return nil, nil end
        if npc:IsA("BasePart") then return npc.CFrame, npc end
        if npc:IsA("Model") then return npc:GetPivot(), npc end
        return nil, nil
    end

    local function findBoss()
        local monster = workspace:FindFirstChild("Monster")
        local folder  = monster and monster:FindFirstChild("Boss")
        if not folder then return nil end
        local exact = folder:FindFirstChild(BOSS_FULL_NAME)
        if exact then return exact end
        for _, child in ipairs(folder:GetChildren()) do
            if string.find(child.Name, BOSS_PREFIX, 1, true) then
                return child
            end
        end
        return nil
    end

    -- Click sobre el NPC: ClickDetector / ProximityPrompt y, de respaldo,
    -- un click real del mouse sobre su posición en pantalla.
    local function clickTraveler(npc, npcCF)
        for _, d in ipairs(npc:GetDescendants()) do
            if d:IsA("ClickDetector") and type(fireclickdetector) == "function" then
                pcall(fireclickdetector, d)
            elseif d:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
                pcall(fireproximityprompt, d)
            end
        end
        if npc:IsA("ClickDetector") and type(fireclickdetector) == "function" then
            pcall(fireclickdetector, npc)
        end
        pcall(function()
            local cam = workspace.CurrentCamera
            if not cam then return end
            local pos, onScreen = cam:WorldToViewportPoint(npcCF.Position)
            if onScreen then
                VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
                VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
            end
        end)
    end

    local function getAcceptButton()
        local pg  = LP:FindFirstChild("PlayerGui")
        local gui = pg and pg:FindFirstChild("Traveler")
        local dlg = gui and gui:FindFirstChild("Dialogue")
        return dlg and dlg:FindFirstChild("Accept")
    end

    -- Visible de verdad: todos sus ancestros Visible/Enabled.
    local function isShown(obj)
        if not obj or not obj.Parent then return false end
        local cur = obj
        while cur do
            if cur:IsA("GuiObject") and not cur.Visible then return false end
            if cur:IsA("ScreenGui") and not cur.Enabled then return false end
            cur = cur.Parent
        end
        local pg = LP:FindFirstChild("PlayerGui")
        return pg ~= nil and obj:IsDescendantOf(pg)
    end

    -- Dispara las señales del botón directamente. Como no pasa por el input de
    -- la GUI, un overlay no puede tapar este disparo. Usa firesignal si el
    -- executor lo trae; si no, cae a getconnections.
    local ACCEPT_EVENTS = { "MouseButton1Click", "MouseButton1Down", "MouseButton1Up", "Activated" }

    local function fireButtonSignals(button)
        for _, eventName in ipairs(ACCEPT_EVENTS) do
            local okSig, signal = pcall(function() return button[eventName] end)
            if okSig and typeof(signal) == "RBXScriptSignal" then
                if type(firesignal) == "function" then
                    pcall(firesignal, signal)
                elseif type(getconnections) == "function" then
                    local okConn, conns = pcall(getconnections, signal)
                    if okConn and conns then
                        for _, c in ipairs(conns) do
                            pcall(function() c:Fire() end)
                        end
                    end
                end
            end
        end
    end

    -- Diagnóstico: ¿hay otro GUI interactivo encima del centro del botón?
    -- Devuelve ese objeto (o nil si el botón está libre).
    local function findBlocker(button)
        local pg = LP:FindFirstChild("PlayerGui")
        if not pg then return nil end
        local center = button.AbsolutePosition + button.AbsoluteSize / 2
        local ok, list = pcall(function()
            return pg:GetGuiObjectsAtPosition(center.X, center.Y)
        end)
        if not ok or not list then return nil end
        for _, obj in ipairs(list) do
            if obj == button or obj:IsDescendantOf(button) or button:IsDescendantOf(obj) then
                return nil
            end
            if obj:IsA("GuiObject") and obj.Active then
                return obj
            end
        end
        return nil
    end

    -- Centro actual del botón en coordenadas de viewport. Se relee cada vez porque
    -- la animación del diálogo mueve/escala el Accept mientras aparece.
    local function getButtonCenter(button)
        local pos = button.AbsolutePosition + button.AbsoluteSize / 2
        local sg  = button:FindFirstAncestorOfClass("ScreenGui")
        if sg and not sg.IgnoreGuiInset then
            pos = pos + GuiService:GetGuiInset()
        end
        return pos
    end

    -- Sigue al botón con el cursor mientras se anima y hace click cuando su
    -- posición se estabiliza (con un tope de 1.5 s). La posición se vuelve a leer
    -- justo antes de apretar para no clicar donde el botón ya no está.
    local function vimClickGui(button)
        pcall(function()
            local deadline = os.clock() + 1.5
            local last, stable = nil, 0
            while os.clock() < deadline and button.Parent and isShown(button) do
                local pos = getButtonCenter(button)
                VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
                if last and (pos - last).Magnitude < 1 then
                    stable = stable + 1
                else
                    stable = 0
                end
                last = pos
                if stable >= 3 then break end
                task.wait(0.03)
            end
            if not (button.Parent and isShown(button)) then return end

            local pos = getButtonCenter(button)
            VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
            task.wait(0.05)
            pos = getButtonCenter(button)
            VIM:SendMouseMoveEvent(pos.X, pos.Y, game)
            VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
            task.wait(0.05)
            VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
        end)
    end

    -- Pulsa Accept y VERIFICA que la GUI se cierre. Devuelve true solo si el
    -- click fue aceptado; si sigue abierta, reintenta (hasta 3 veces).
    -- Primero el cursor se mueve sobre Accept y hace click; si la GUI sigue
    -- abierta, dispara las señales del botón como respaldo.
    local function pressAccept(button)
        for attempt = 1, 3 do
            if not isShown(button) then return true end

            if attempt == 1 then
                local blocker = findBlocker(button)
                if blocker then
                    warn("[Vyrion AutoSecondSea] Accept tapado por: " .. blocker:GetFullName())
                end
            end

            vimClickGui(button)
            local t = os.clock()
            while os.clock() - t < 0.6 do
                if not isShown(button) then return true end
                task.wait(0.1)
            end

            fireButtonSignals(button)
            t = os.clock()
            while os.clock() - t < 0.5 do
                if not isShown(button) then return true end
                task.wait(0.1)
            end
            task.wait(0.3)
        end
        return not isShown(button)
    end

    -- TP al Traveler (-90°), click hasta que aparezca la GUI y pulsa Accept.
    -- Solo devuelve true cuando el Accept se confirmó (la GUI se cerró).
    local function talkToTraveler(token)
        local deadline  = os.clock() + 20
        local lastClick = 0

        while alive(token) and os.clock() < deadline do
            local character, root = getChar()
            local npcCF, npc = getTravelerCFrame()
            if character and root and npcCF then
                enableFarmHover(character)
                if (root.Position - npcCF.Position).Magnitude > 10 then
                    farmTp90(npcCF.Position + Vector3.new(0, 3, 0))
                end
                local btn = getAcceptButton()
                if btn and isShown(btn) then
                    -- Asegura estar cerca del NPC antes del click (el server valida distancia).
                    if (root.Position - npcCF.Position).Magnitude > 6 then
                        farmTp90(npcCF.Position + Vector3.new(0, 3, 0))
                    end
                    if pressAccept(btn) then
                        return true
                    end
                    setStatus("Accept click rejected, retrying...")
                    lastClick = 0 -- vuelve a abrir el diálogo con el NPC
                elseif os.clock() - lastClick >= 0.6 then
                    lastClick = os.clock()
                    clickTraveler(npc, npcCF)
                end
            else
                setStatus("Waiting for the Traveler NPC to load...")
            end
            task.wait(0.15)
        end
        return false
    end

    -- Entrega del Map: pulsa Accept en el Traveler hasta que el Map ya no esté
    -- en el inventario (PlayerGui...ScrollingFrameMaterial.Map).
    local function turnInMap(token)
        local deadline = os.clock() + 60
        while alive(token) and hasMap() and os.clock() < deadline do
            setStatus("Map obtained. Talking to the Traveler...")
            if not talkToTraveler(token) then
                task.wait(0.5)
            end
            task.wait(1)
        end
        return not hasMap()
    end

    -- Elite Pirate: workspace.AllNPC["Elite Pirate"] → click en pantalla →
    -- PlayerGui["Elite Pirate"].Dialogue.Accept → pulsar.
    local function getElitePirate()
        local folder = workspace:FindFirstChild("AllNPC")
        return folder and folder:FindFirstChild("Elite Pirate")
    end

    local function getElitePirateAccept()
        local pg  = LP:FindFirstChild("PlayerGui")
        local gui = pg and pg:FindFirstChild("Elite Pirate")
        local dlg = gui and gui:FindFirstChild("Dialogue")
        return dlg and dlg:FindFirstChild("Accept")
    end

    local function acceptElitePirate(token)
        local deadline  = os.clock() + 30
        local lastClick = 0
        while alive(token) and os.clock() < deadline do
            local character, root = getChar()
            local npc = getElitePirate()
            local npcCF = nil
            if npc then
                if npc:IsA("BasePart") then npcCF = npc.CFrame
                elseif npc:IsA("Model") then npcCF = npc:GetPivot() end
            end
            if character and root and npcCF then
                enableFarmHover(character)
                if (root.Position - npcCF.Position).Magnitude > 10 then
                    farmTp90(npcCF.Position + Vector3.new(0, 3, 0))
                end
                local btn = getElitePirateAccept()
                if btn and isShown(btn) then
                    if (root.Position - npcCF.Position).Magnitude > 6 then
                        farmTp90(npcCF.Position + Vector3.new(0, 3, 0))
                    end
                    if pressAccept(btn) then return true end
                    setStatus("Elite Pirate Accept rejected, retrying...")
                    lastClick = 0
                elseif os.clock() - lastClick >= 0.6 then
                    lastClick = os.clock()
                    setStatus("Clicking Elite Pirate...")
                    clickTraveler(npc, npcCF) -- click en la pantalla sobre el NPC
                end
            else
                setStatus("Waiting for Elite Pirate to load...")
            end
            task.wait(0.15)
        end
        return false
    end

    -- Espera el boss en el punto fijo y lo mata hasta que llegue el Map.
    local function bossPhase(token)
        local lastQuest = 0
        local lastFight = nil
        while alive(token) do
            if hasMap() then return true end
            local character, root = getChar()
            if character and root then
                enableFarmHover(character)
                equipSelectedFarmTool()

                if os.clock() - lastQuest >= 1 then
                    lastQuest = os.clock()
                    task.spawn(function()
                        pcall(function()
                            ReplicatedStorage:WaitForChild("Chest")
                                :WaitForChild("Remotes")
                                :WaitForChild("Functions")
                                :WaitForChild("Quest")
                                :InvokeServer("take", BOSS_QUEST)
                        end)
                    end)
                end

                local boss     = findBoss()
                local bossRoot = boss and boss:FindFirstChild("HumanoidRootPart")
                local bossHum  = boss and boss:FindFirstChildOfClass("Humanoid")
                if boss and bossRoot and bossHum and bossHum.Health > 0 then
                    if lastFight ~= boss then
                        lastFight = boss
                        sn("Seasoned Fishman appeared! Attacking...", "Info")
                    end
                    setStatus("Attacking Seasoned Fishman lv 2200...")
                    farmTp90(farmAboveCFrame(bossRoot))
                    _G.pos_skill = bossRoot.CFrame
                    _G.VyrionFarmWaitUntil = 0
                else
                    _G.VyrionFarmWaitUntil = os.clock() + 0.75
                    setStatus("Waiting for Seasoned Fishman [Lv. 2200] to spawn...")
                    if (root.Position - BOSS_SPOT).Magnitude > 12 then
                        farmTp90(BOSS_SPOT)
                    end
                end
            end
            task.wait(0.15)
        end
        return false
    end

    ----------------------------------------------------------
    -- Pausa / restauración de los demás modos de farm
    ----------------------------------------------------------
    local function pauseOtherModes()
        if pausedFlags then return end
        pausedFlags = {}
        for _, flag in ipairs(PAUSE_FLAGS) do
            local setting = _G.Setting and _G.Setting[flag]
            if type(setting) == "table" and setting[1] == true then
                pausedFlags[flag] = true
                setting[1] = false
            end
        end
        _G.m_b7 = false
        _G.m_b8 = false
        _G.__VyrionCurrentConquestFlag = nil
    end

    local function restoreOtherModes()
        if not pausedFlags then return end
        for flag, desired in pairs(pausedFlags) do
            _G.Setting[flag] = _G.Setting[flag] or { false }
            _G.Setting[flag][1] = desired == true
        end
        pausedFlags = nil
        _G.m_b7 = _G.Setting.conquest and _G.Setting.conquest[1] == true or false
        _G.m_b8 = _G.Setting.conquesthop and _G.Setting.conquesthop[1] == true or false
    end

    local function stop()
        running  = false
        runToken = runToken + 1
        _G.VyrionSecondSeaActive = false
        _G.VyrionSecondSeaCombat = false
        _G.VyrionFarmWaitUntil   = 0
        restoreOtherModes()
        pcall(releaseFarmCharacter)
        setStatus("Auto Second Sea is off")
    end

    local function finish(message, typ)
        sn(message, typ)
        stop()
        task.defer(function()
            pcall(function() Main:GetToggle("auto_second_sea"):Set(false, true) end)
        end)
        __("auto_second_sea", false)
    end

    ----------------------------------------------------------
    -- Flujo principal
    ----------------------------------------------------------
    local function start()
        if running then return end
        running  = true
        runToken = runToken + 1
        local token = runToken

        pauseOtherModes()
        _G.VyrionSecondSeaActive = true
        _G.VyrionSecondSeaCombat = true -- habilita M1 + skills de Settings sobre _G.pos_skill
        task.defer(function() pcall(equipSelectedFarmTool) end)
        sn("Auto Second Sea started", "Info")

        task.spawn(function()
            local ok, err = pcall(function()
                local questAccepted = false
                local notifiedMap   = false
                local mapTurnedIn   = false
                local travelTries   = 0

                while alive(token) do
                    local character = getChar()
                    if not character then
                        setStatus("Waiting for your character...")
                        task.wait(0.5)
                    elseif mapTurnedIn then
                        -- Map entregado → Elite Pirate → viaje al Second Sea.
                        if acceptElitePirate(token) then
                            sn("Elite Pirate accepted. Teleporting to the Second Sea...", "Info")
                            setStatus("Teleporting to the Second Sea...")
                            local t = os.clock()
                            local _, travelRoot = getChar()
                            local hoverPos = travelRoot and (travelRoot.Position + Vector3.new(0, 4, 0))
                            while alive(token) and game.PlaceId == FIRST_SEA_PLACE
                                and os.clock() - t < TRAVEL_TIMEOUT do
                                local char, root = getChar()
                                if char and root and hoverPos then
                                    enableFarmHover(char)
                                    farmTp90(hoverPos)
                                end
                                task.wait(0.25)
                            end
                            if alive(token) and game.PlaceId == FIRST_SEA_PLACE then
                                travelTries = travelTries + 1
                                if travelTries >= MAX_TRAVEL_TRIES then
                                    finish("Could not travel to the Second Sea. Stopped.", "Error")
                                    return
                                end
                                mapTurnedIn = false -- reintenta todo el flujo
                                sn("Still in the First Sea. Trying again...", "Warning")
                            end
                        else
                            task.wait(0.5)
                        end
                    elseif hasMap() then
                        if not notifiedMap then
                            notifiedMap = true
                            sn("Map obtained! Returning to the Traveler...", "Success")
                        end
                        if turnInMap(token) then
                            mapTurnedIn = true
                            sn("Map delivered. Going to the Elite Pirate...", "Info")
                        end
                    elseif not questAccepted then
                        setStatus("Talking to the Traveler (accepting quest)...")
                        if talkToTraveler(token) then
                            questAccepted = true
                            if alive(token) then
                                sn("Quest accepted. Going to the boss spot...", "Info")
                            end
                        else
                            task.wait(0.5)
                        end
                    else
                        bossPhase(token)
                    end
                    task.wait(0.15)
                end
            end)
            if not ok then
                warn("[Vyrion AutoSecondSea] " .. tostring(err))
                if token == runToken and running then
                    finish("Auto Second Sea stopped: unexpected error.", "Error")
                end
            end
        end)
    end

    Main:Toggle({
        Title    = "Auto Second Sea",
        Flag     = "auto_second_sea",
        Default  = _("auto_second_sea") == true,
        Callback = function(value)
            __("auto_second_sea", value)
            if value then
                start()
            else
                if running then
                    sn("Auto Second Sea stopped", "Warning")
                end
                stop()
            end
        end,
    })

    -- Si venía activado desde la config guardada, arranca al cargar.
    task.defer(function()
        if _("auto_second_sea") == true then start() end
    end)
end
end

Main:Section("CONQUEST")

Main:Toggle({
    Title    = "Auto Farm Conquest",
    Default  = _("conquest"),
    Callback = function(value)
        __("conquest", value)
        _G.m_b7 = value == true
        if not value then
            _G.__VyrionCurrentConquestFlag = nil
            pcall(function()
                local character = game.Players.LocalPlayer.Character
                local root = character and character:FindFirstChild("HumanoidRootPart")
                if root then root.Anchored = false end
            end)
        end
    end,
})

Main:Toggle({
    Title    = "Auto Conquest Hop",
    Default  = _("conquesthop"),
    Callback = function(value)
        __("conquesthop", value)
        _G.m_b8 = value == true
    end,
})

-- Initialize the legacy engine flags from VyrionUI's persisted settings.
_G.m_b7 = _G.Setting.conquest and _G.Setting.conquest[1] == true or false
_G.m_b8 = _G.Setting.conquesthop and _G.Setting.conquesthop[1] == true or false

Main:Toggle({
    Title    = "Auto Reconnect",
    Default  = _("auto_reconnect"),
    Callback = function(value)
        __("auto_reconnect", value)
    end,
})

-- Recovered Auto Conquest engine (adapted to VyrionUI settings/toggles).
--========================================================--
-- VYRION | AUTO CONQUEST ENGINE
-- Flag state: workspace.FlagConquest.<Flag>.Beam.BillboardGui.TextLabel
-- <ON COOLDOWN> = skip flag
-- <NONE> = capture and wait for Popup "Flag captured!"
-- Player <= 5 studs = abandon current flag immediately
--========================================================--
do
    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local TeleportService = game:GetService("TeleportService")
    local LocalPlayer = Players.LocalPlayer

    local CONQUEST_PLAYER_DISTANCE = 5
    local CONQUEST_POLL = 0.04
    local CONQUEST_HOP_RETRIES = 5
    local CONQUEST_HOP_WAIT = 2
    local CONQUEST_HOP_START_DELAY = 3
    local CONQUEST_MAX_DISTANCE = 4
    local CONQUEST_HOVER_HEIGHT = 2.5
    local conquestTargetPosition = nil

    local function getCharacterRoot(player)
        local character = player and player.Character
        return character and character:FindFirstChild("HumanoidRootPart")
    end

    local function getFlagLabel(flag)
        local beam = flag and flag:FindFirstChild("Beam")
        local billboard = beam and beam:FindFirstChild("BillboardGui")
        return billboard and billboard:FindFirstChild("TextLabel")
    end

    local function flagIsCooldown(flag)
        local label = getFlagLabel(flag)
        if not label then return false end
        local ok, text = pcall(function() return tostring(label.Text or "") end)
        return ok and string.find(string.upper(text), "ON COOLDOWN", 1, true) ~= nil
    end

    local function getFlags()
        local folder = workspace:FindFirstChild("FlagConquest")
        if not folder then return {} end
        local flags = {}
        for _, flag in ipairs(folder:GetChildren()) do
            if string.match(flag.Name, "^FlagConquest%d+$") then
                table.insert(flags, flag)
            end
        end
        table.sort(flags, function(a, b)
            return (tonumber(string.match(a.Name, "%d+")) or math.huge) <
                   (tonumber(string.match(b.Name, "%d+")) or math.huge)
        end)
        return flags
    end

    local function playerWithinFiveStuds()
        local localRoot = getCharacterRoot(LocalPlayer)
        if not localRoot then return false end
        for _, player in ipairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then
                local root = getCharacterRoot(player)
                if root and (root.Position - localRoot.Position).Magnitude <= CONQUEST_PLAYER_DISTANCE then
                    return true
                end
            end
        end
        return false
    end

    -- Returns true when the character is outside the active capture area.
    -- The capture area is taken directly from Beam.Size, e.g. 25,1,25.
    local function isOutsideFlagBeam(flag)
        local root = getCharacterRoot(LocalPlayer)
        local beam = flag and flag:FindFirstChild("Beam")
        if not root or not beam or not beam:IsA("BasePart") then return true end

        local size = beam.Size
        local localPos = beam.CFrame:PointToObjectSpace(root.Position)
        local halfX = math.max(math.abs(size.X) / 2, 2)
        local halfZ = math.max(math.abs(size.Z) / 2, 2)
        local vertical = math.max(math.abs(size.Y) / 2 + 6, 8)

        return math.abs(localPos.X) > halfX
            or math.abs(localPos.Z) > halfZ
            or math.abs(localPos.Y) > vertical
    end

    -- Mantiene el personaje cerca del centro de la zona sin anclarlo.
    -- La corrección es gradual para evitar que la posición visual se desincronice.
    local function maintainFlagPosition()
        local root = getCharacterRoot(LocalPlayer)
        local target = conquestTargetPosition
        if not root or not target then return end

        local offset = target - root.Position
        local distance = offset.Magnitude
        if distance > CONQUEST_MAX_DISTANCE then
            local correction = offset.Unit * math.min((distance - 2.5) * 3, 18)
            local current = root.AssemblyLinearVelocity
            root.AssemblyLinearVelocity = Vector3.new(
                correction.X,
                math.clamp(current.Y + math.clamp(offset.Y * 2, -8, 8), -12, 12),
                correction.Z
            )
        end
    end

    local function antiPush()
        -- Sin Anchor: únicamente corrige la deriva cuando supera el margen.
        maintainFlagPosition()
    end

    local function releaseAnchor()
        -- Compatibilidad con las llamadas antiguas; ya no se ancla el personaje.
        local root = getCharacterRoot(LocalPlayer)
        if root then
            pcall(function() root.Anchored = false end)
        end
        conquestTargetPosition = nil
    end

    local function notifyConquest(title, content)
        pcall(function()
            Window:Notify({
                Title = title,
                Content = content,
                Type = "Info", -- Info reproduce el Notify Sound integrado de VyrionUI.
                Icon = "flag",
                Duration = 3,
            })
        end)
    end

    local function refreshConquestAfterTeleport()
        -- Refresh the toggle immediately after each TP: OFF -> wait 2s -> ON.
        -- If the user disabled Conquest during the wait, do not turn it back on.
        if not _G.m_b7 then return true end

        _G.m_b7 = false
        releaseAnchor()

        task.wait(2)

        if not (_G.Setting.conquest and _G.Setting.conquest[1] == true) then
            return false
        end

        _G.m_b7 = true
        return true
    end

    local function teleportToFlag(flag)
        local root = getCharacterRoot(LocalPlayer)
        if not root or not flag then return false end
        local part = flag:FindFirstChildWhichIsA("BasePart", true)
        if not part then return false end

        -- Re-check the flag immediately before every teleport.
        if flagIsCooldown(flag) then return false end

        pcall(function() root.Anchored = false end)

        -- Put the character at a natural standing height over the flag floor.
        local targetPosition = part.Position + Vector3.new(0, CONQUEST_HOVER_HEIGHT, 0)
        pcall(function()
            local params = RaycastParams.new()
            params.FilterType = Enum.RaycastFilterType.Exclude
            params.FilterDescendantsInstances = {flag, LocalPlayer.Character}
            local rayOrigin = part.Position + Vector3.new(0, 100, 0)
            local hit = workspace:Raycast(rayOrigin, Vector3.new(0, -200, 0), params)
            if hit then
                targetPosition = hit.Position + Vector3.new(0, CONQUEST_HOVER_HEIGHT, 0)
            end
        end)

        root.CFrame = CFrame.new(targetPosition)
        conquestTargetPosition = targetPosition

        -- Force the requested toggle refresh after the TP.
        return refreshConquestAfterTeleport()
    end

    local function popupVisible()
        local playerGui = LocalPlayer:FindFirstChild("PlayerGui")
        local popup = playerGui and playerGui:FindFirstChild("Popup")
        local frame = popup and popup:FindFirstChild("Frame")
        local captured = frame and frame:FindFirstChild("Flag captured!")
        if not captured then return false end
        local okVisible, visible = pcall(function() return captured.Visible end)
        if okVisible and visible then return true end
        local okText, text = pcall(function() return tostring(captured.Text or "") end)
        return okText and string.find(string.lower(text), "flag captured!", 1, true) ~= nil
    end

    local function waitForCaptureOrPlayer()
        -- Require the popup to become hidden first, so an old "Flag captured!"
        -- notification cannot be mistaken for the current flag.
        while _G.m_b7 and popupVisible() do
            if playerWithinFiveStuds() then return "PLAYER" end
            antiPush()
            task.wait(CONQUEST_POLL)
        end

        -- Stay on this flag until a fresh "Flag captured!" popup appears,
        -- or another player gets within 5 studs. No capture timeout is used.
        while _G.m_b7 do
            if playerWithinFiveStuds() then return "PLAYER" end
            if popupVisible() then return "CAPTURED" end

            -- If the player is pushed/teleported outside the Beam.Size capture
            -- area, immediately return to the same flag. This also fixes the
            -- first capture after entering a new server.
            if isOutsideFlagBeam(_G.__VyrionCurrentConquestFlag) then
                local currentFlag = _G.__VyrionCurrentConquestFlag
                if currentFlag and not flagIsCooldown(currentFlag) then
                    teleportToFlag(currentFlag)
                end
            end

            antiPush()
            task.wait(CONQUEST_POLL)
        end
        return "OFF"
    end

    local function flagIsNone(flag)
        local label = getFlagLabel(flag)
        if not label then return true end
        local ok, text = pcall(function() return tostring(label.Text or "") end)
        if not ok then return true end
        text = string.upper(text)
        return string.find(text, "<NONE>", 1, true) ~= nil
            or string.match(text, "^%s*NONE%s*$") ~= nil
    end

    local function flagsReadyForHop()
        local flags = getFlags()
        if #flags == 0 then return false end
        -- Never hop while a flag is still <NONE>; give the server time to
        -- finish replicating its conquest state first.
        for _, flag in ipairs(flags) do
            if flagIsNone(flag) then return false end
            if not flagIsCooldown(flag) then return false end
        end
        return true
    end

    local function allFlagsOnCooldown()
        return flagsReadyForHop()
    end

    -- Conquest uses the exact same Server Hop entry point as the Teleport tab.
    -- The Teleport tab runs this external hop routine, so Conquest reuses it
    -- instead of maintaining a second Roblox server-list implementation.
    local function teleportTabServerHop()
        local ok, hop = pcall(function()
            return loadstring(game:HttpGet("https://raw.githubusercontent.com/NTTTTTTTT/Main/main/Svv"))
        end)
        if not ok or type(hop) ~= "function" then
            return false
        end
        return pcall(hop)
    end

    local conquestHopBusy = false
    local function conquestServerHop()
        if conquestHopBusy or not _G.m_b8 then return false end
        conquestHopBusy = true

        -- Never attempt a hop while any flag is still <NONE>.
        if not _G.m_b7 or not flagsReadyForHop() then
            conquestHopBusy = false
            return false
        end

        -- Aviso audible y cuenta regresiva antes de cambiar de servidor.
        notifyConquest("Auto Conquest", "Todas las flags están en cooldown. Server Hop en 3 segundos.")
        for remaining = CONQUEST_HOP_START_DELAY, 1, -1 do
            if not _G.m_b7 or not _G.m_b8 then
                conquestHopBusy = false
                return false
            end
            task.wait(1)
        end
        if not _G.m_b7 or not _G.m_b8 or not flagsReadyForHop() then
            conquestHopBusy = false
            return false
        end

        -- Five attempts using the exact Server Hop logic from Teleport.
        -- If the first call does not leave the server, retry the same routine.
        for attempt = 1, CONQUEST_HOP_RETRIES do
            if not _G.m_b7 or not _G.m_b8 then break end
            if not flagsReadyForHop() then break end

            teleportTabServerHop()

            if attempt < CONQUEST_HOP_RETRIES then
                task.wait(CONQUEST_HOP_WAIT)
            end
        end

        conquestHopBusy = false
        return false
    end

    local function runConquest()
        while _G.m_b7 do
            local flags = getFlags()
            local foundAvailable = false

            for _, flag in ipairs(flags) do
                if not _G.m_b7 then break end

                -- Check ON COOLDOWN immediately before every teleport.
                if not flagIsCooldown(flag) then
                    foundAvailable = true

                    -- Check once more just before the actual teleport.
                    if not flagIsCooldown(flag) and not playerWithinFiveStuds() then
                        _G.__VyrionCurrentConquestFlag = flag
                        local flagNumber = tonumber(string.match(flag.Name, "%d+")) or 0
                        notifyConquest("Auto Conquest", string.format("Flag %d/%d · Capturando", flagNumber, #flags))
                        if teleportToFlag(flag) then
                            local result = waitForCaptureOrPlayer()
                            _G.__VyrionCurrentConquestFlag = nil
                            conquestTargetPosition = nil
                            if result == "OFF" then return end
                            -- CAPTURED or PLAYER: continue to the next flag.
                        else
                            _G.__VyrionCurrentConquestFlag = nil
                            conquestTargetPosition = nil
                        end
                    end
                end
            end

            -- If every flag currently says ON COOLDOWN, hop only when Auto Hop Conquest is enabled.
            if not foundAvailable and _G.m_b8 then
                conquestServerHop()
            else
                task.wait(0.05)
            end
        end
    end

    RunService.Heartbeat:Connect(function()
        if _G.m_b7 then
            antiPush()
        else
            releaseAnchor()
        end
    end)

    pcall(function()
        TeleportService.TeleportInitFailed:Connect(function()
            if _G.m_b7 then
                task.spawn(function()
                    task.wait(1)
                    if _G.m_b8 and allFlagsOnCooldown() then
                        conquestServerHop()
                    else
                        pcall(function() TeleportService:Teleport(game.PlaceId, LocalPlayer) end)
                    end
                end)
            end
        end)
    end)

    task.spawn(function()
        while task.wait(0.1) do
            if _G.m_b7 and not _G.__VyrionConquestRunning then
                _G.__VyrionConquestRunning = true
                task.spawn(function()
                    pcall(runConquest)
                    _G.__VyrionConquestRunning = false
                end)
            end
        end
    end)

    -- After a Server Hop/rejoin, wait for FlagConquest to replicate and then
    -- make sure Auto Conquest starts on an available flag.
    task.spawn(function()
        while task.wait(0.5) do
            if _G.m_b7 then
                local flags = getFlags()
                if #flags > 0 and not _G.__VyrionCurrentConquestFlag then
                    for _, flag in ipairs(flags) do
                        if _G.m_b7 and not flagIsCooldown(flag) then
                            if isOutsideFlagBeam(flag) then
                                teleportToFlag(flag)
                            end
                            break
                        end
                    end
                end
            end
        end
    end)
end

--========================================================--
-- FISH | AUTO FISH
-- Lógica completa migrada de KinglegacyGAVY:
--   • Al activar: equipa Basic Rod (ToolTip=="Sword", nombre "Basic Rod").
--     Primero EquipTool si está en Backpack; si no, EtcFunction al server.
--   • TP anti-empuje al CFrame guardado. Sin Anchor: BodyVelocity + BodyGyro
--     fijan la posición; si el personaje se aleja > 2 studs vuelve al instante.
--   • 1.5 s después de llegar lanza SW_Basic Rod_M1 (Charge=100).
--   • Detecta mordida por FishingBar (getnilinstances + jerarquía normal).
--     FishingBar se estira al 100% del FishingBackground en cada frame.
--   • Detecta pez capturado por workspace.Effects.<NombrePez>.StarParticle.
--     Si el efecto aparece → reejcuta SkillAction inmediatamente + notifica.
--     Si la carpeta del pez NO tiene StarParticle → warn de fallo de pesca.
--   • Timeout 25 s sin mordida → reintenta el cast.
--========================================================--
do
    local Players    = game:GetService("Players")
    local RS         = game:GetService("ReplicatedStorage")
    local RunService = game:GetService("RunService")
    local LocalPlayer = Players.LocalPlayer

    -- ── CFrame guardado ──────────────────────────────────────────────────────
    local function loadSavedCFrame()
        local raw = _G.Setting.fish_cframe and _G.Setting.fish_cframe[1]
        if type(raw) == "table" and #raw == 12 then
            local ok, cf = pcall(function()
                return CFrame.new(
                    raw[1],  raw[2],  raw[3],
                    raw[4],  raw[5],  raw[6],
                    raw[7],  raw[8],  raw[9],
                    raw[10], raw[11], raw[12]
                )
            end)
            if ok then return cf end
        end
        return nil
    end

    local function saveCFrame(cf)
        if typeof(cf) ~= "CFrame" then return end
        local c = { cf:GetComponents() }
        __("fish_cframe", c)
    end

    local function cframeToLabel(cf)
        if not cf then return "CFrame : (none)" end
        local p = cf.Position
        return string.format("CFrame : %.1f, %.1f, %.1f", p.X, p.Y, p.Z)
    end

    local fishCFrame  = loadSavedCFrame()
    local fishActive  = false

    -- ── Control externo (Auto Serpent) ───────────────────────────────────────
    -- Auto Serpent reutiliza TODA la lógica de pesca (equipar caña, anti-empuje,
    -- mordida, captura, recast) a través de _G.VyrionSerpentFish.start/stop.
    -- Mientras está activo ignora el toggle/CFrame de Auto Fish y pesca sobre
    -- el Whirlpool. Si el Serpent está en combate, el Auto Fish normal se
    -- suprime (_G.auto_serpent_suppress_fish) para no pelear por el personaje.
    local externalFish   = false
    local externalFishCF = nil
    local externalAimCF  = nil

    local function fishRunning()
        if externalFish then return true end
        return fishActive and _G.auto_serpent_suppress_fish ~= true
    end

    local function fishTargetCF()
        if externalFish and externalFishCF then return externalFishCF end
        return fishCFrame
    end

    local fishCFrameBtn   = nil
    local fishCFramePara  = nil
    local fishStatusPara  = nil

    local lastFishStatusText = nil
    local function setFishStatus(text)
        if not fishStatusPara or text == lastFishStatusText then return end
        lastFishStatusText = text
        fishStatusPara:Set(text)
    end

    local function updateCFrameDisplay()
        local label = cframeToLabel(fishCFrame)
        if fishCFrameBtn  then fishCFrameBtn:SetText(label)  end
        if fishCFramePara then fishCFramePara:Set(label)      end
    end

    -- ── Helpers de personaje ─────────────────────────────────────────────────
    local function getFishRoot()
        local character = LocalPlayer.Character
        return character and character:FindFirstChild("HumanoidRootPart")
    end

    -- ── Equipo de Basic Rod (igual que Auto Serpent equipa Basic Rod) ─────────
    -- Basic Rod tiene ToolTip == "Sword" y nombre exacto "Basic Rod".
    -- 1) Si ya está equipado → no hacer nada.
    -- 2) Si está en Backpack → EquipTool local.
    -- 3) Si no existe → EtcFunction al server para pedirlo.
    local function isFishRodEquipped()
        local character = LocalPlayer.Character
        local tool = character and character:FindFirstChild("Basic Rod")
        return tool and tool:IsA("Tool") or false
    end

    local function equipFishRod()
        if isFishRodEquipped() then return end
        local character = LocalPlayer.Character
        local humanoid  = character and character:FindFirstChildOfClass("Humanoid")
        local backpack  = LocalPlayer:FindFirstChild("Backpack")

        if backpack and humanoid then
            local rod = backpack:FindFirstChild("Basic Rod")
            if rod and rod:IsA("Tool") then
                humanoid:EquipTool(rod)
                return
            end
        end

        -- No está en Backpack: pedirlo al server con EtcFunction.
        pcall(function()
            RS:WaitForChild("Chest"):WaitForChild("Remotes")
              :WaitForChild("Functions"):WaitForChild("EtcFunction")
              :InvokeServer("EquipWeapon", { WeaponName = "Basic Rod", Type = "Primary" })
        end)
    end

    -- ── Anti-empuje sin Anchor ───────────────────────────────────────────────
    -- BodyVelocity + BodyGyro fijan el personaje al CFrame de pesca.
    -- Si se aleja > 2 studs → TP inmediato. Sin root.Anchored.
    local fishBodyVel  = nil
    local fishBodyGyro = nil

    local function ensureFishAntiPush(root, targetCF)
        if not root or not targetCF then return end

        if not fishBodyVel or not fishBodyVel.Parent then
            fishBodyVel          = Instance.new("BodyVelocity")
            fishBodyVel.Name     = "FishBodyVel"
            fishBodyVel.MaxForce = Vector3.new(1e9, 1e9, 1e9)
            fishBodyVel.P        = 1e5
            fishBodyVel.Velocity = Vector3.zero
            fishBodyVel.Parent   = root
        else
            fishBodyVel.Velocity = Vector3.zero
            fishBodyVel.MaxForce = Vector3.new(1e9, 1e9, 1e9)
        end

        if not fishBodyGyro or not fishBodyGyro.Parent then
            fishBodyGyro           = Instance.new("BodyGyro")
            fishBodyGyro.Name      = "FishBodyGyro"
            fishBodyGyro.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
            fishBodyGyro.P         = 1e5
            fishBodyGyro.D         = 500
            fishBodyGyro.CFrame    = targetCF
            fishBodyGyro.Parent    = root
        else
            fishBodyGyro.CFrame    = targetCF
            fishBodyGyro.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
        end

        if (root.Position - targetCF.Position).Magnitude > 2 then
            root.CFrame = targetCF
        end
    end

    local function removeFishAntiPush()
        if fishBodyVel  and fishBodyVel.Parent  then fishBodyVel:Destroy()  end
        if fishBodyGyro and fishBodyGyro.Parent then fishBodyGyro:Destroy() end
        fishBodyVel  = nil
        fishBodyGyro = nil
    end

    -- ── Cast de caña (SW_Basic Rod_M1, Charge=100 — idéntico a KingGaVY) ─────
    local function castRod(cf)
        local aim = (externalFish and externalAimCF) or (cf * CFrame.new(0, 0, 5))
        pcall(function()
            RS:WaitForChild("Chest")
              :WaitForChild("Remotes")
              :WaitForChild("Functions")
              :WaitForChild("SkillAction")
              :InvokeServer("SW_Basic Rod_M1", {
                  MouseHit = aim,
                  Charge   = 100,
              })
        end)
    end

    local function catchFish()
        pcall(function()
            RS:WaitForChild("Chest")
              :WaitForChild("Remotes")
              :WaitForChild("Functions")
              :WaitForChild("SkillAction")
              :InvokeServer("fishing_catch", {})
        end)
    end

    -- ── FishingBackground / FishingBar tracking ───────────────────────────────
    local function getNilInst(name, class)
        if type(getnilinstances) ~= "function" then return nil end
        for _, obj in next, getnilinstances() do
            if obj.ClassName == class and obj.Name == name then return obj end
        end
        return nil
    end

    local function getFishingObjects()
        local playerGui = LocalPlayer:FindFirstChild("PlayerGui")
        if not playerGui then return nil, nil, nil end

        local fishingUI  = playerGui:FindFirstChild("FishingUI")
        local background = fishingUI and fishingUI:FindFirstChild("FishingBackground", true)
        if not background then
            background = playerGui:FindFirstChild("FishingBackground", true)
        end
        if not background or not background:IsA("GuiObject") then return nil, nil, nil end

        local fishLabel = background:FindFirstChild("FishLabel", true)

        local currentBar = background:FindFirstChild("FishingBar", true)
        local fishingBar = nil
        if currentBar and currentBar:IsA("GuiObject") then
            fishingBar = currentBar
        else
            local nilBar = getNilInst("FishingBar", "Frame")
            if nilBar and nilBar:IsA("GuiObject") then fishingBar = nilBar end
        end

        return fishLabel, fishingBar, background
    end

    local function stretchFishingBar(bar, bg)
        if not bar or not bg then return end
        if bar.Parent ~= bg then return end
        local bgW = bg.AbsoluteSize.X
        if bgW <= 0 then return end
        if math.abs(bar.AbsoluteSize.X - bgW) > 0.5
            or bar.Size.X.Scale ~= 1 or bar.Size.X.Offset ~= 0 then
            bar.Size = UDim2.new(1, 0, bar.Size.Y.Scale, bar.Size.Y.Offset)
        end
    end

    -- ── Detección de mordida por FishingBar ──────────────────────────────────
    local lastBarRef           = nil
    local stretchUntil         = 0
    local biteDetected         = false
    local barWasPresentLastFrame = false

    -- ── Detección de captura por workspace.Effects.<Pez>.StarParticle ────────
    -- El nombre de la carpeta cambia con cada pez (p. ej. "Pebblefish").
    -- Si aparece StarParticle → pez capturado con éxito → recast inmediato.
    -- Si la carpeta del pez NO tiene StarParticle → fallo de pesca (warn).
    local fishCaptureDetected = false
    local lastEffectChildName = nil

    local function checkEffectsForCapture()
        local effectsFolder = workspace:FindFirstChild("Effects")
        if not effectsFolder then return end

        for _, child in ipairs(effectsFolder:GetChildren()) do
            -- Cualquier carpeta/modelo nuevo distinto al último visto puede
            -- ser el efecto de pez. Comprobamos si tiene StarParticle.
            if child.Name ~= lastEffectChildName then
                -- Es un objeto nuevo en Effects; verificar si es de pez.
                local starParticle = child:FindFirstChild("StarParticle", true)
                    or child:FindFirstChildWhichIsA("ParticleEmitter", true)
                if starParticle then
                    -- Pez capturado con éxito.
                    lastEffectChildName = child.Name
                    fishCaptureDetected = true
                    return
                else
                    -- Nuevo objeto en Effects pero sin StarParticle → fallo.
                    local hasHum = child:FindFirstChildOfClass("Humanoid") ~= nil
                    if not hasHum then
                        -- Solo warn si parece un efecto de pesca (no un NPC).
                        lastEffectChildName = child.Name
                        warn("[Vyrion AutoFish] Fishing failed — no StarParticle in Effects." .. child.Name)
                        fishCaptureDetected = true  -- recast anyway
                    end
                end
            end
        end
    end

    RunService.RenderStepped:Connect(function()
        if not fishRunning() then
            lastBarRef           = nil
            barWasPresentLastFrame = false
            if fishBodyVel or fishBodyGyro then removeFishAntiPush() end
            return
        end

        -- FishingBar stretch + mordida.
        local _, fishingBar, background = getFishingObjects()
        if background then
            if fishingBar ~= lastBarRef then
                lastBarRef   = fishingBar
                stretchUntil = os.clock() + 1.25
            end

            if fishingBar then
                stretchFishingBar(fishingBar, background)
                if os.clock() < stretchUntil then
                    stretchFishingBar(fishingBar, background)
                end
                local barW = fishingBar.AbsoluteSize.X
                if barW > 0 and not barWasPresentLastFrame then
                    biteDetected         = true
                    barWasPresentLastFrame = true
                elseif barW <= 0 then
                    barWasPresentLastFrame = false
                end
            else
                barWasPresentLastFrame = false
            end
        end

        -- Efecto de captura en workspace.Effects.
        if fishRunning() then
            pcall(checkEffectsForCapture)
        end

        -- Anti-empuje continuo.
        local root = getFishRoot()
        if root and fishTargetCF() then
            ensureFishAntiPush(root, fishTargetCF())
        end
    end)

    -- ── API para Auto Serpent ────────────────────────────────────────────────
    local function resetFishDetection()
        biteDetected           = false
        barWasPresentLastFrame = false
        fishCaptureDetected    = false
        lastEffectChildName    = nil
        lastBarRef             = nil
    end

    _G.VyrionSerpentFish = {
        -- cf = posición de vuelo (4 studs sobre el Whirlpool), aimCF = destino del cast.
        start = function(cf, aimCF)
            if not externalFish then
                externalFish = true
                resetFishDetection()
            end
            externalFishCF = cf
            externalAimCF  = aimCF
        end,
        stop = function()
            if not externalFish then return end
            externalFish   = false
            externalFishCF = nil
            externalAimCF  = nil
            resetFishDetection()
            removeFishAntiPush()
        end,
    }

    -- ── Worker ────────────────────────────────────────────────────────────────
    _G.VyrionFishWorkerToken = (tonumber(_G.VyrionFishWorkerToken) or 0) + 1
    local fishToken = _G.VyrionFishWorkerToken

    task.spawn(function()
        local CAST_TIMEOUT = 25   -- seg máximo esperando mordida

        while _G.VyrionFishWorkerToken == fishToken do
            if not fishRunning() then
                task.wait(0.2)
            else
                local ok, err = pcall(function()
                    local character = LocalPlayer.Character
                    local root = getFishRoot()
                    if not character or not root then return end
                    local humanoid = character:FindFirstChildOfClass("Humanoid")
                    if not humanoid or humanoid.Health <= 0 then return end

                    if not fishTargetCF() then
                        setFishStatus("Auto Fish | No CFrame set — capture one first")
                        task.wait(0.5)
                        return
                    end

                    -- Paso 1: equipa Basic Rod si no está en mano.
                    if not isFishRodEquipped() then
                        setFishStatus("Auto Fish | Equipping Basic Rod...")
                        equipFishRod()
                        -- Espera hasta 3 s a que aparezca en el personaje.
                        for _ = 1, 30 do
                            task.wait(0.1)
                            if isFishRodEquipped() then break end
                        end
                        if not isFishRodEquipped() then
                            setFishStatus("Auto Fish | Basic Rod not found — retrying...")
                            task.wait(1)
                            return
                        end
                    end

                    -- Paso 2: TP + anti-empuje. Espera 1.5 s antes de castear.
                    root.CFrame = fishTargetCF()
                    ensureFishAntiPush(root, fishTargetCF())
                    setFishStatus("Auto Fish | Positioning... (1.5s)")
                    task.wait(1.5)
                    if not fishRunning() then return end

                    -- Paso 3: lanzar caña.
                    biteDetected         = false
                    barWasPresentLastFrame = false
                    fishCaptureDetected  = false
                    setFishStatus("Auto Fish | Casting rod...")
                    castRod(fishTargetCF())
                    local castTime = os.clock()

                    -- Paso 4: esperar mordida (FishingBar) o captura directa
                    --         (workspace.Effects StarParticle).
                    local timedOut = false
                    while fishRunning() do
                        if fishCaptureDetected then
                            -- El efecto de captura ya apareció → recast directo.
                            fishCaptureDetected = false
                            biteDetected        = false
                            barWasPresentLastFrame = false
                            setFishStatus("Auto Fish | Fish caught via Effect! Recasting...")
                            notifyWithSound({
                                Title    = "Vyrion Hub | Auto Fish",
                                Content  = "Fish caught! Recasting...",
                                Type     = "Success",
                                Icon     = "fish",
                                Duration = 3,
                            })
                            -- Re-ejecuta SkillAction inmediatamente al ver el efecto.
                            castRod(fishTargetCF())
                            castTime = os.clock()
                            -- Continúa el bucle esperando la siguiente mordida.
                            task.wait(0.1)
                        elseif biteDetected then
                            biteDetected = false
                            break
                        elseif os.clock() - castTime > CAST_TIMEOUT then
                            timedOut = true
                            break
                        else
                            setFishStatus(string.format(
                                "Auto Fish | Waiting for bite... (%.0fs)",
                                os.clock() - castTime
                            ))
                            task.wait(0.1)
                        end
                    end

                    if timedOut then
                        setFishStatus("Auto Fish | Timeout — recasting...")
                        return
                    end
                    if not fishRunning() then return end

                    -- Paso 5: FishingBar → mordida detectada → recoger.
                    setFishStatus("Auto Fish | Fish on! Catching...")
                    notifyWithSound({
                        Title    = "Vyrion Hub | Auto Fish",
                        Content  = "Fish caught! Recasting...",
                        Type     = "Success",
                        Icon     = "fish",
                        Duration = 3,
                    })
                    catchFish()
                    biteDetected         = false
                    barWasPresentLastFrame = false
                    fishCaptureDetected  = false
                    task.wait(0.5)
                end)

                if not ok then
                    warn("[Vyrion AutoFish] Error: " .. tostring(err))
                    task.wait(1)
                end
            end
        end

        removeFishAntiPush()
    end)

    -- ── UI ────────────────────────────────────────────────────────────────────
    local FishSubAuto = Fish:SubTab({ Title = "Auto Fish", Icon = "fish" })
    FishSubAuto:Section("AUTO FISH")

    fishCFrameBtn = FishSubAuto:Button({
        Title    = cframeToLabel(fishCFrame),
        Callback = function(btn)
            local root = getFishRoot()
            if root then
                fishCFrame = root.CFrame
                saveCFrame(fishCFrame)
                local label = cframeToLabel(fishCFrame)
                if btn and btn.SetText then btn:SetText(label) end
                updateCFrameDisplay()
                notifyWithSound({
                    Title    = "Vyrion Hub | Auto Fish",
                    Content  = "Fishing spot saved: " .. label,
                    Type     = "Info",
                    Icon     = "map-pin",
                    Duration = 3,
                })
            else
                notifyWithSound({
                    Title    = "Vyrion Hub | Auto Fish",
                    Content  = "Character not found — try again",
                    Type     = "Warning",
                    Icon     = "alert-triangle",
                    Duration = 3,
                })
            end
        end,
    })

    fishCFramePara = FishSubAuto:Paragraph({
        Name    = "Saved CFrame",
        Content = cframeToLabel(fishCFrame),
    })

    FishSubAuto:Toggle({
        Title    = "Auto Fish",
        Flag     = "auto_fish",
        Default  = _("auto_fish") == true,
        Callback = function(value)
            __("auto_fish", value)
            fishActive = value
            if value then
                if not fishCFrame then
                    __("auto_fish", false)
                    fishActive = false
                    setFishStatus("Auto Fish | Set a fishing spot first!")
                    notifyWithSound({
                        Title    = "Vyrion Hub | Auto Fish",
                        Content  = "Capture a CFrame first with the button above",
                        Type     = "Warning",
                        Icon     = "alert-triangle",
                        Duration = 4,
                    })
                    task.defer(function()
                        pcall(function() Fish:GetToggle("auto_fish"):Set(false, true) end)
                    end)
                    return
                end
                -- Al activar: equipa Basic Rod inmediatamente.
                biteDetected         = false
                barWasPresentLastFrame = false
                fishCaptureDetected  = false
                lastEffectChildName  = nil
                task.defer(function()
                    if fishActive then equipFishRod() end
                end)
                setFishStatus("Auto Fish | Starting — equipping Basic Rod...")
                notifyWithSound({
                    Title    = "Vyrion Hub | Auto Fish",
                    Content  = "Auto Fish started!",
                    Type     = "Info",
                    Icon     = "fish",
                    Duration = 3,
                })
            else
                fishActive = false
                removeFishAntiPush()
                setFishStatus("Auto Fish | Stopped")
                notifyWithSound({
                    Title    = "Vyrion Hub | Auto Fish",
                    Content  = "Auto Fish stopped",
                    Type     = "Warning",
                    Icon     = "fish",
                    Duration = 3,
                })
            end
        end,
    })

    fishStatusPara = FishSubAuto:Paragraph({
        Name    = "Status Fish",
        Content = "Auto Fish | Ready",
    })

    -- Smart Farming: pausa/reanuda Auto Fish cuando aparece un boss/evento.
    -- No toca el toggle ni el flag: solo detiene el worker y lo retoma después.
    local fishPausedBySmart = false
    _G.VyrionSmartPauseFish = function(paused)
        if paused then
            if fishActive then
                fishPausedBySmart = true
                fishActive = false
                removeFishAntiPush()
                setFishStatus("Auto Fish | Paused (priority event)")
            end
        elseif fishPausedBySmart then
            fishPausedBySmart = false
            if _("auto_fish") == true and fishCFrame then
                biteDetected           = false
                barWasPresentLastFrame = false
                fishCaptureDetected    = false
                lastEffectChildName    = nil
                fishActive = true
                setFishStatus("Auto Fish | Resuming...")
                task.defer(function()
                    if fishActive then equipFishRod() end
                end)
            end
        end
    end

    -- Sincroniza al arrancar.
    fishActive = _("auto_fish") == true
    if fishActive and not fishCFrame then
        fishActive = false
        __("auto_fish", false)
        setFishStatus("Auto Fish | No CFrame saved — set one and re-enable")
    elseif fishActive then
        setFishStatus("Auto Fish | Starting...")
    end

    ----------------------------------------------------------
    -- RESPAWN FIX: cuando el jugador muere y reaparece con
    -- Auto Fish activo, resetea el estado de mordida y
    -- re-equipa la Basic Rod automáticamente.
    ----------------------------------------------------------
    LocalPlayer.CharacterAdded:Connect(function(character)
        -- Espera a que el personaje cargue completamente.
        local humanoid = character:WaitForChild("Humanoid", 10)
        local root     = character:WaitForChild("HumanoidRootPart", 10)
        if not humanoid or not root then return end

        if not fishRunning() then return end

        -- Limpia flags de estado sucios de la vida anterior.
        biteDetected           = false
        barWasPresentLastFrame = false
        fishCaptureDetected    = false
        lastEffectChildName    = nil
        lastBarRef             = nil

        setFishStatus("Auto Fish | Respawned — equipping Basic Rod...")
        notifyWithSound({
            Title    = "Vyrion Hub | Auto Fish",
            Content  = "Respawned — re-equipping Basic Rod...",
            Type     = "Info",
            Icon     = "fish",
            Duration = 3,
        })

        -- Espera 2 s para que el inventario termine de restaurarse.
        task.wait(2)
        if not fishRunning() then return end

        -- Intenta equipar la Basic Rod hasta 5 veces (cada 0.8 s).
        for attempt = 1, 5 do
            if not fishRunning() then break end
            equipFishRod()
            task.wait(0.8)
            if isFishRodEquipped() then
                setFishStatus("Auto Fish | Basic Rod equipped — resuming...")
                break
            end
            if attempt == 5 then
                setFishStatus("Auto Fish | Basic Rod not found after respawn — retrying in worker...")
            end
        end
    end)
end


--========================================================--
-- FISH > AUTO SERPENT
-- Migrado 1:1 desde KinglegacyGAVY (bloque "FISH > AUTO SERPENT").
--
-- Fases del loop (Heartbeat):
--   1. SerpentWhirlpool presente → fase PESCA.
--      • Equipa Basic Rod (EquipTool si ya está en Backpack, EtcFunction
--        solo si no existe en ningún lado).
--      • TP al CFrame del whirlpool cada frame.
--      • Dispara SW_Basic Rod_M1 con Charge=100.
--   2. Serpent vivo (Monster.Boss.Serpent) → fase COMBATE.
--      • Equipa la espada guardada (ToolTip=="Sword").
--      • Orbita 40 studs alrededor del Serpent sin Anchor (TweenService).
--      • Actualiza _G.pos_skill al CFrame del Serpent en cada frame.
--      • El loop de ataque (task.spawn 0.035 s) dispara M1/FS/DF mientras
--        _G.auto_serpent_combat sea true.
--   3. Ninguno presente → idle, PlatformStand=false, AutoRotate=true.
--
-- UI (sub-tab "Auto Serpent" dentro de la tab Fish):
--   • Button  "Auto Equip Tool | <sword>" → guarda la espada actual con SetText.
--   • Paragraph "Saved Sword"             → muestra la espada en vivo.
--   • Toggle  "Auto Kill Serpent"         → activa/desactiva todo.
--   • Paragraph "Status Serpent"          → estado en vivo (fase actual).
--========================================================--
do
    local Players    = game:GetService("Players")
    local RS         = game:GetService("ReplicatedStorage")
    local RunService = game:GetService("RunService")
    local TweenSvc   = game:GetService("TweenService")
    local LocalPlayer = Players.LocalPlayer

    -- ── Estado global (igual que el original) ────────────────────────────────
    _G.auto_serpent_angle       = _G.auto_serpent_angle or 0
    _G.auto_serpent_combat      = false
    _G.auto_serpent_anchored    = false
    _G.auto_serpent_tween       = nil
    _G.auto_serpent_tween_clock = 0
    _G.auto_serpent_fish_cf     = nil
    _G.auto_serpent_equipped    = nil

    -- ── Helpers (idénticos al original) ──────────────────────────────────────

    -- Busca una espada (ToolTip=="Sword") primero en el personaje, luego en Backpack
    -- por nombre guardado, y finalmente cualquiera en Backpack.
    local function getSerpentSword()
        local character = LocalPlayer.Character
        local backpack  = LocalPlayer:FindFirstChild("Backpack")

        if character then
            for _, tool in ipairs(character:GetChildren()) do
                if tool:IsA("Tool") and tool.ToolTip == "Sword" and tool.Name ~= "Basic Rod" then
                    return tool
                end
            end
        end

        local savedName = _("serpent_sword")
        if backpack and savedName and savedName ~= "" then
            local saved = backpack:FindFirstChild(savedName)
            if saved and saved:IsA("Tool") and saved.ToolTip == "Sword" then
                return saved
            end
        end

        if backpack then
            for _, tool in ipairs(backpack:GetChildren()) do
                if tool:IsA("Tool") and tool.ToolTip == "Sword" and tool.Name ~= "Basic Rod" then
                    return tool
                end
            end
        end
        return nil
    end

    local function isToolEquipped(weaponName)
        local character = LocalPlayer.Character
        local tool = character and character:FindFirstChild(weaponName)
        return tool and tool:IsA("Tool") or false
    end

    -- Equipa una herramienta por nombre: primero EquipTool si está en Backpack,
    -- solo llama EtcFunction si no existe en ningún lado (idéntico al original).
    local function equipWeaponEtc(weaponName)
        if not weaponName or weaponName == "" then return end
        local character = LocalPlayer.Character
        local humanoid  = character and character:FindFirstChildOfClass("Humanoid")
        local backpack  = LocalPlayer:FindFirstChild("Backpack")

        if isToolEquipped(weaponName) then return end

        if backpack and humanoid then
            local backpackTool = backpack:FindFirstChild(weaponName)
            if backpackTool and backpackTool:IsA("Tool") then
                humanoid:EquipTool(backpackTool)
                return
            end
        end

        pcall(function()
            RS:WaitForChild("Chest"):WaitForChild("Remotes")
              :WaitForChild("Functions"):WaitForChild("EtcFunction")
              :InvokeServer("EquipWeapon", { WeaponName = weaponName, Type = "Primary" })
        end)
    end

    -- Referencias a widgets UI (asignadas al crear la UI más abajo).
    local serpentSwordBtn  = nil   -- Button → label actualizado con SetText
    local serpentSwordPara = nil   -- Paragraph → espada guardada en vivo
    local serpentStatusPara = nil  -- Paragraph → fase actual en vivo

    local lastSerpentStatus = nil
    local function setSerpentStatus(text)
        if not serpentStatusPara or text == lastSerpentStatus then return end
        lastSerpentStatus = text
        serpentStatusPara:Set(text)
    end

    local function swordLabel(name)
        if not name or name == "" then return "Auto Equip Tool | ...." end
        return "Auto Equip Tool | " .. name
    end

    local function updateSwordDisplay(name)
        if serpentSwordBtn  then serpentSwordBtn:SetText(swordLabel(name))   end
        if serpentSwordPara then serpentSwordPara:Set(swordLabel(name))       end
    end

    -- Guarda la espada actual y actualiza la UI si se pide.
    local function saveCurrentSerpentSword(updateUI)
        local sword = getSerpentSword()
        if not sword then return nil end
        __("serpent_sword", sword.Name)
        if updateUI then updateSwordDisplay(sword.Name) end
        return sword.Name
    end

    -- ── M1 y skills de Serpent ───────────────────────────────────────────────
    -- Ya no hay loop propio: durante la fase de combate (_G.auto_serpent_combat)
    -- el Auto Attack general y Auto Launch Skills trabajan con lo configurado en
    -- Settings > Config Farm (Auto Attack, Select Tool, Auto Launch Skills y las
    -- teclas de Combat / Fruit / Sword). La espada guardada se usa para Sword.

    -- ── Loop de posición/estado (Heartbeat) ──────────────────────────────────
    -- Fases (con el toggle activo):
    --   • Whirlpool y SIN Serpent → vuela 4 studs sobre el Whirlpool, equipa
    --     Basic Rod y ejecuta la lógica completa de Auto Fish ahí.
    --   • Serpent vivo → equipa la espada guardada y pasa a combate; M1, skills
    --     y herramienta siguen lo configurado en Settings (tooltip prioritario).
    --   • Nada presente → "Not Spawn" (también con el toggle apagado).
    local function releaseCharacter(humanoid, root)
        if _G.auto_serpent_tween then
            pcall(function() _G.auto_serpent_tween:Cancel() end)
            _G.auto_serpent_tween = nil
        end
        if root then root.Anchored = false end
        _G.auto_serpent_anchored = false
        if humanoid then
            pcall(function() humanoid.PlatformStand = false end)
            pcall(function() humanoid.AutoRotate    = true  end)
        end
    end

    local function stopSerpentFish()
        local drv = _G.VyrionSerpentFish
        if drv then drv.stop() end
    end

    local serpentIdleAcc = 0
    RunService.Heartbeat:Connect(function(dt)
        if not _("auto_serpent") then
            serpentIdleAcc += dt
            if serpentIdleAcc < 0.25 then return end
            serpentIdleAcc = 0
        end
        pcall(function()
            local character = LocalPlayer.Character
            local humanoid  = character and character:FindFirstChildOfClass("Humanoid")
            local root      = character and character:FindFirstChild("HumanoidRootPart")

            -- Estado del evento (independiente del toggle).
            -- Whirlpool: workspace.Effects.SerpentWhirlpool (ruta actual); respaldo workspace.SerpentWhirlpool.
            local effects     = workspace:FindFirstChild("Effects")
            local whirlpool   = (effects and effects:FindFirstChild("SerpentWhirlpool"))
                or workspace:FindFirstChild("SerpentWhirlpool")
            local monster     = workspace:FindFirstChild("Monster")
            local bossFolder  = monster and monster:FindFirstChild("Boss")
            local serpent     = bossFolder and bossFolder:FindFirstChild("Serpent")
            local serpentHum  = serpent and serpent:FindFirstChildOfClass("Humanoid")
            local serpentRoot = serpent and serpent:FindFirstChild("HumanoidRootPart")
            local serpentAlive = (serpentHum and serpentRoot and serpentHum.Health > 0) and true or false
            local spawned = (whirlpool ~= nil) or serpentAlive

            -- ── Toggle apagado: solo informa el estado ──────────────────────
            if not _("auto_serpent") then
                stopSerpentFish()
                _G.auto_serpent_suppress_fish = false
                _G.auto_serpent_combat = false
                if _G.auto_serpent_tween then
                    pcall(function() _G.auto_serpent_tween:Cancel() end)
                    _G.auto_serpent_tween = nil
                end
                if not spawned then
                    setSerpentStatus("Auto Kill Serpent | Not Spawn")
                elseif serpentAlive then
                    setSerpentStatus("Auto Kill Serpent | Off (Serpent spawned)")
                else
                    setSerpentStatus("Auto Kill Serpent | Off (Whirlpool spawned)")
                end
                return
            end

            if not humanoid or not root then return end

            -- ── Nada spawneado ──────────────────────────────────────────────
            if not spawned then
                local last = _G.VyrionSerpentLast
                if last then
                    -- Serpent desaparece al morir: ir a la última posición donde estuvo y
                    -- quedarse 1.5 s ahí. Si no reaparece en ese tiempo, se olvida la
                    -- posición y ya no se vuelve a ella.
                    if (root.Position - last).Magnitude > 12 then
                        setSerpentStatus("Auto Kill Serpent | Not Spawn | Going to last Serpent position")
                        farmTp90(last + Vector3.new(0, 4, 0))
                        _G.VyrionSerpentArriveAt = nil
                    else
                        _G.VyrionSerpentArriveAt = _G.VyrionSerpentArriveAt or os.clock()
                        if os.clock() - _G.VyrionSerpentArriveAt >= 1.5 then
                            _G.VyrionSerpentLast = nil
                            _G.VyrionSerpentArriveAt = nil
                            setSerpentStatus("Auto Kill Serpent | Not Spawn")
                        else
                            setSerpentStatus("Auto Kill Serpent | Not Spawn | Waiting at last Serpent position")
                        end
                    end
                else
                    setSerpentStatus("Auto Kill Serpent | Not Spawn")
                end
                stopSerpentFish()
                _G.auto_serpent_suppress_fish = false
                _G.auto_serpent_combat = false
                if _G.auto_serpent_took_control then
                    _G.auto_serpent_took_control = false
                    releaseCharacter(humanoid, root)
                end
                return
            end

            -- A partir de aquí el evento está activo: Auto Fish normal en pausa.
            _G.auto_serpent_suppress_fish = true
            _G.auto_serpent_took_control  = true

            -- ── FASE COMBATE: Serpent vivo (tiene prioridad sobre la pesca) ──
            if serpentAlive then
                _G.VyrionSerpentLast = serpentRoot.Position
                _G.VyrionSerpentArriveAt = nil
                setSerpentStatus(whirlpool
                    and "Auto Kill Serpent | Serpent + Whirlpool"
                    or  "Auto Kill Serpent | Serpent")
                stopSerpentFish()

                local swordName = _("serpent_sword")
                if not swordName or swordName == "" then
                    swordName = saveCurrentSerpentSword(true)
                end

                -- Al entrar en combate: primero equipa la espada guardada con el
                -- botón (suelta la caña). Después manda el tooltip de Settings.
                if not _G.auto_serpent_combat then
                    _G.auto_serpent_sword_until = os.clock() + 0.8
                    releaseCharacter(humanoid, root)
                end
                if os.clock() < (_G.auto_serpent_sword_until or 0) then
                    equipWeaponEtc(swordName)
                else
                    -- Tool según Settings (Select Tool + rotación): Combat / Fruit /
                    -- Sword. Para Sword se usa la espada guardada (findToolByTooltip).
                    equipSelectedFarmTool()
                end

                _G.auto_serpent_equipped = swordName
                _G.auto_serpent_combat   = true

                -- Speed boost del Serpent (idéntico al original).
                serpentHum.WalkSpeed = 300

                -- Órbita suave sin Anchor: radio 40, PlatformStand activo.
                _G.auto_serpent_anchored = false
                humanoid.PlatformStand   = true
                humanoid.AutoRotate      = false
                root.Anchored            = false

                _G.auto_serpent_angle = (_G.auto_serpent_angle or 0) + (dt * 2.5)
                local angle  = _G.auto_serpent_angle
                local orbit  = Vector3.new(math.cos(angle) * 40, 0, math.sin(angle) * 40)
                local target = serpentRoot.Position + orbit + Vector3.new(0, getFarmDistanceOffset(), 0)
                root.CFrame  = CFrame.new(target) * CFrame.Angles(math.rad(-90), 0, 0)

                -- Mantiene el objetivo de ataque actualizado.
                _G.pos_skill = serpentRoot.CFrame
                return
            end

            -- ── FASE PESCA: Whirlpool sin Serpent ───────────────────────────
            setSerpentStatus("Auto Kill Serpent | Whirlpool (fishing)")

            -- Si venía de combate, devuelve el control del humanoide.
            if _G.auto_serpent_combat then
                _G.auto_serpent_combat = false
                releaseCharacter(humanoid, root)
            end

            -- Guarda la espada antes de equipar la caña (si aún no está guardada).
            if not _("serpent_sword") or _("serpent_sword") == "" then
                saveCurrentSerpentSword(true)
            end

            -- Geometría real del Whirlpool: centro, radio horizontal y superficie superior.
            local whirlCF, whirlHalf, whirlTopY
            do
                local cf, size
                if whirlpool:IsA("BasePart") then
                    cf, size = whirlpool.CFrame, whirlpool.Size
                elseif whirlpool:IsA("Model") then
                    cf, size = whirlpool:GetBoundingBox()
                elseif whirlpool:IsA("Attachment") then
                    cf, size = whirlpool.WorldCFrame, Vector3.new(10, 0, 10)
                else
                    local part = whirlpool:FindFirstChildWhichIsA("BasePart", true)
                    if part then cf, size = part.CFrame, part.Size end
                end
                if cf and size then
                    whirlCF   = cf
                    whirlHalf = math.max(size.X, size.Z) / 2
                    whirlTopY = cf.Position.Y + size.Y / 2
                end
            end

            local drv = _G.VyrionSerpentFish
            if whirlCF and drv then
                -- Se para sobre la superficie del agua, en el BORDE del Whirlpool (detrás,
                -- mismo lado que antes), a 3 studs de altura, mirando a su centro en horizontal.
                local EDGE_FACTOR = 0.9   -- 90% del radio: queda sobre el agua, no en el vacío
                local STAND_HEIGHT = 3    -- studs sobre la superficie
                local back = whirlCF:VectorToWorldSpace(Vector3.new(0, 0, 1))
                back = Vector3.new(back.X, 0, back.Z)
                if back.Magnitude < 0.001 then back = Vector3.new(0, 0, 1) end
                back = back.Unit

                local center   = whirlCF.Position
                local standY   = whirlTopY + STAND_HEIGHT
                local standPos = Vector3.new(center.X, standY, center.Z) + back * ((whirlHalf or 5) * EDGE_FACTOR)
                local lookAt   = Vector3.new(center.X, standY, center.Z)
                local hoverCF  = CFrame.lookAt(standPos, lookAt)
                drv.start(hoverCF, whirlCF)
            end
        end)
    end)

    -- ── UI ────────────────────────────────────────────────────────────────────
    local FishSubSerpent = Fish:SubTab({ Title = "Auto Serpent", Icon = "sword" })

    FishSubSerpent:Section("AUTO SERPENT")

    -- Botón "Auto Equip Tool | <sword>": captura la espada equipada/en mochila
    -- y actualiza su propio label con SetText (patrón f_f3/f_b3 del original).
    local savedSwordName = _("serpent_sword")
    serpentSwordBtn = FishSubSerpent:Button({
        Title    = swordLabel(savedSwordName),
        Callback = function(btn)
            local name = saveCurrentSerpentSword(false)
            if name and name ~= "" then
                if btn and btn.SetText then btn:SetText(swordLabel(name)) end
                updateSwordDisplay(name)
                notifyWithSound({
                    Title   = "Vyrion Hub | Auto Serpent",
                    Content = "Sword saved: " .. name,
                    Type    = "Info",
                    Icon    = "sword",
                    Duration = 3,
                })
            else
                notifyWithSound({
                    Title   = "Vyrion Hub | Auto Serpent",
                    Content = "No sword found — equip one first",
                    Type    = "Warning",
                    Icon    = "alert-triangle",
                    Duration = 3,
                })
            end
        end,
    })

    -- Paragraph que refleja la espada guardada en vivo.
    serpentSwordPara = FishSubSerpent:Paragraph({
        Name    = "Saved Sword",
        Content = swordLabel(savedSwordName),
    })

    -- Toggle "Auto Kill Serpent".
    FishSubSerpent:Toggle({
        Title    = "Auto Kill Serpent",
        Flag     = "auto_serpent",
        Default  = _("auto_serpent") == true,
        Callback = function(value)
            __("auto_serpent", value)
            if not value then
                -- Reset completo al apagar (idéntico al original).
                _G.auto_serpent_equipped    = nil
                _G.auto_serpent_anchored    = false
                _G.auto_serpent_angle       = 0
                _G.auto_serpent_tween_clock = 0
                _G.auto_serpent_fish_cf     = nil
                _G.auto_serpent_combat      = false
                _G.auto_serpent_suppress_fish = false
                stopSerpentFish()
                if _G.auto_serpent_tween then
                    pcall(function() _G.auto_serpent_tween:Cancel() end)
                    _G.auto_serpent_tween = nil
                end
                local character = LocalPlayer.Character
                local root      = character and character:FindFirstChild("HumanoidRootPart")
                local humanoid  = character and character:FindFirstChildOfClass("Humanoid")
                if root     then root.Anchored = false end
                if humanoid then
                    humanoid.PlatformStand = false
                    humanoid.AutoRotate    = true
                end
                -- Restaura el label de la espada guardada.
                local name = _("serpent_sword")
                updateSwordDisplay(name and name ~= "" and name or nil)
                setSerpentStatus("Auto Kill Serpent | Off")
                notifyWithSound({
                    Title   = "Vyrion Hub | Auto Serpent",
                    Content = "Auto Kill Serpent stopped",
                    Type    = "Warning",
                    Icon    = "sword",
                    Duration = 3,
                })
            else
                setSerpentStatus("Auto Kill Serpent | Starting...")
                notifyWithSound({
                    Title   = "Vyrion Hub | Auto Serpent",
                    Content = "Auto Kill Serpent started!",
                    Type    = "Info",
                    Icon    = "sword",
                    Duration = 3,
                })
            end
        end,
    })

    -- Paragraph de estado en vivo (fase: Whirlpool / Serpent / Not Spawn / Off).
    serpentStatusPara = FishSubSerpent:Paragraph({
        Name    = "Status Serpent",
        Content = "Auto Kill Serpent | Not Spawn",
    })
end


--========================================================--
-- STAT/BOSS
-- Migrado de KingGaVY: tab "Stat" (Mele / Defense / Sword / Fruit).
-- Cada toggle dispara StatsFrame.RemoteEvent:FireServer(<stat>, 1) mientras
-- esté activo (igual que el original, que lo hacía en cada frame).
-- Sub tabs: "Stats" y "Auto Farm Boss" (esta última aún sin funciones).
--========================================================--
do
    local Players    = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local LocalPlayer = Players.LocalPlayer

    local StatBoss = Window:Tab({ Title = "Stat/Boss", Icon = "skull" })

    -- Sub tab 1: Stats
    local StatSub = StatBoss:SubTab({ Title = "Stats", Icon = "trending-up" })
    StatSub:Section("Auto Up Statistics")

    local STATS = {
        { title = "Melee",   flag = "stat_melee",   remote = "Melee"   },
        { title = "Defense", flag = "stat_defense", remote = "Defense" },
        { title = "Sword",   flag = "stat_sword",   remote = "Sword"   },
        { title = "Fruit",   flag = "stat_fruit",   remote = "Fruit"   },
    }

    for i, info in ipairs(STATS) do
        StatSub:Toggle({
            Title    = "Auto Up " .. info.title,
            Flag     = info.flag,
            Default  = _(info.flag) == true,
            Callback = function(value)
                __(info.flag, value)
            end,
        })
    end

    -- HAKI & CLEAN UI
    StatSub:Section("Haki & Clean UI")

    do
        local Players     = game:GetService("Players")
        local RS          = game:GetService("ReplicatedStorage")
        local RunService  = game:GetService("RunService")
        local LP          = Players.LocalPlayer

        local function getServices()
            local ok, services = pcall(function()
                return workspace.PlayerCharacters[LP.Name].Services
            end)
            return ok and services or nil
        end

        -- Ambos remotes son interruptores (toggle). Con la replicación lenta
        -- (mucho lag), re-disparar cada segundo los apaga y enciende en bucle
        -- y regenera su VFX. Por eso hay un enfriamiento de 4 s entre disparos.
        local HAKI_RETRY = 4
        local lastBuso, lastKen, kenBusy = 0, 0, false

        -- Buso (Armament Haki): se activa cuando Haki.Value == 0.
        local function buso()
            if os.clock() - lastBuso < HAKI_RETRY then return end
            local services = getServices()
            if services and services:FindFirstChild("Haki") and services.Haki.Value == 0 then
                lastBuso = os.clock()
                RS.Chest.Remotes.Events.Armament:FireServer()
            end
        end

        -- Ken (Observation Haki): se activa cuando KenOpen.Value == false.
        local function ken()
            if kenBusy or os.clock() - lastKen < HAKI_RETRY then return end
            local services = getServices()
            if services and services:FindFirstChild("KenOpen") and services.KenOpen.Value == false then
                lastKen, kenBusy = os.clock(), true
                task.spawn(function()
                    pcall(function() RS.Chest.Remotes.Functions.KenEvent:InvokeServer() end)
                    kenBusy = false
                end)
            end
        end

        StatSub:Toggle({
            Title    = "Auto Haki (Buso)",
            Flag     = "auto_buso",
            Default  = _("auto_buso") == true,
            Callback = function(value)
                __("auto_buso", value)
            end,
        })

        StatSub:Toggle({
            Title    = "Auto Ken",
            Flag     = "auto_ken",
            Default  = _("auto_ken") == true,
            Callback = function(value)
                __("auto_ken", value)
            end,
        })

        StatSub:Toggle({
            Title    = "Hide Game Notifications",
            Flag     = "hide_game_notifs",
            Default  = _("hide_game_notifs") == true,
            Callback = function(value)
                __("hide_game_notifs", value)
            end,
        })

        task.spawn(function()
            while task.wait(1) do
                if _("auto_buso") == true then pcall(buso) end
                if _("auto_ken") == true then pcall(ken) end
            end
        end)

        -- Oculta PlayerGui.Popup.Frame (avisos de drops/eventos del juego).
        -- Al apagar el toggle se restaura una sola vez.
        local popupHiddenByUs = false
        RunService.Stepped:Connect(function()
            if _("hide_game_notifs") ~= true and not popupHiddenByUs then return end
            pcall(function()
                local pg    = LP:FindFirstChild("PlayerGui")
                local popup = pg and pg:FindFirstChild("Popup")
                local frame = popup and popup:FindFirstChild("Frame")
                if not frame then return end
                if _("hide_game_notifs") == true then
                    frame.Visible = false
                    popupHiddenByUs = true
                elseif popupHiddenByUs then
                    frame.Visible = true
                    popupHiddenByUs = false
                end
            end)
        end)
    end

    local statRemote = nil
    local function getStatRemote()
        if statRemote and statRemote.Parent then return statRemote end
        local ok, remote = pcall(function()
            return LocalPlayer.PlayerGui.MainGui.StarterFrame.StatsFrame.RemoteEvent
        end)
        statRemote = ok and remote or nil
        return statRemote
    end

    RunService.Heartbeat:Connect(function()
        for i, info in ipairs(STATS) do
            if _(info.flag) == true then
                local remote = getStatRemote()
                if remote then
                    pcall(function() remote:FireServer(info.remote, 1) end)
                end
            end
        end
    end)

    -- Sub tab 2: Auto Farm Boss (estructura lista, sin funciones todavía)
    local BossSub = StatBoss:SubTab({ Title = "Auto Farm Boss", Icon = "skull" })
    local samuraiStatusPara, skStatusPara = nil, nil
    if game.PlaceId == 6381829480 then
    -- ── Auto Farm Boss: King Samurai ────────────────────────────────────────
    BossSub:Section("Auto Farm Boss")
    samuraiStatusPara = BossSub:Paragraph({
        Name    = "State of the Boss",
        Content = "Off",
    })
    BossSub:Toggle({
        Title    = "Auto Kill King Samurai",
        Flag     = "auto_kill_king_samurai",
        Default  = _("auto_kill_king_samurai") == true,
        Callback = function(value)
            __("auto_kill_king_samurai", value)
        end,
    })
    BossSub:Toggle({
        Title    = "Auto Kill Ms. Mother",
        Flag     = "auto_kill_ms_mother",
        Default  = _("auto_kill_ms_mother") == true,
        Callback = function(value)
            __("auto_kill_ms_mother", value)
        end,
    })

    -- ── Skull King Farm ─────────────────────────────────────────────────────
    BossSub:Section("Skull King Farm")
    BossSub:Paragraph({
        Name    = "Auto Farm Skull King",
        Content = "Kill and summon automatically",
    })
    BossSub:Toggle({
        Title    = "Auto Farm Skull King",
        Flag     = "auto_skull_king",
        Default  = _("auto_skull_king") == true,
        Callback = function(value)
            __("auto_skull_king", value)
        end,
    })
    skStatusPara = BossSub:Paragraph({
        Name    = "Skull King Status",
        Content = "Skull King | Off",
    })

    -- ── Auto Farm Dragon ────────────────────────────────────────────────────
    BossSub:Section("Auto Farm Dragon")

--========================================================--
-- AUTO FARM DRAGON (Second Sea) | sub tab Boss > Auto Farm Boss
-- Flujo:
--   1) Revisa "Dragon's Orb" (mismo JSON de PlayerStats que Auto Farm Candy,
--      con respaldo en Inventory_Frame.ScrollingFrameMaterial["Dragon's Orb"]).
--   2) Si falta, farmea workspace.Monster.Boss["Elite Skeleton [Lv. 3100]"]
--      hasta la cantidad del dropdown/slider (min 1, max 1000).
--   3) Con la cantidad lista, busca workspace.Monster.Boss["Dragon [Lv. 5000]"].
--      Si no está, TP a workspace.AllNPC.SummonDragon, hace click en el NPC y
--      pulsa Accept + el "continuar" del diálogo (mismo patrón de Summon
--      Tentacle/The Squid: no se encontró el remote exacto de invocación en
--      los RemoteFunctions compartidos, así que se invoca por diálogo).
--   4) Ataca al Dragon con -90° y una altura FIJA de 10 studs (ignora el
--      slider Farm distancie), respetando Tools/Auto Attack/Auto Launch
--      Skills de Settings igual que los demás bosses.
--========================================================--
do
    if game.PlaceId == 6381829480 then
        local RunServiceDragon = game:GetService("RunService")
        local HttpServiceDragon = game:GetService("HttpService")
        local LocalPlayerDragon = game:GetService("Players").LocalPlayer
        local ReplicatedStorageDragon = game:GetService("ReplicatedStorage")
        local GuiServiceDragon = game:GetService("GuiService")
        local VIMDragon = game:GetService("VirtualInputManager")

        local ELITE_SKELETON_WAIT = Vector3.new(-5926, 98, 7183)
        local ELITE_SKELETON_LEVELS = { 3100 }
        local DRAGON_NAME = "Dragon"
        local DRAGON_HEIGHT = 10   -- altura fija sobre el Dragon (ignora el slider farm_distance)
        local SUMMON_NPC_NAME = "SummonDragon"
        local HIDE_GRACE = 3

        dragonStatusPara = BossSub:Paragraph({ Name = "Dragon Status", Content = "Off" })
        local lastDragonStatus = nil
        local function setDragonStatus(text)
            if text == lastDragonStatus then return end
            lastDragonStatus = text
            pcall(function() dragonStatusPara:Set(text) end)
        end

        ----------------------------------------------------------
        -- Dragon's Orb: mismo JSON que Auto Farm Candy + respaldo de GUI.
        ----------------------------------------------------------
        local function tryDecodeDragonJson(value)
            if type(value) ~= "string" or value == "" then return nil end
            local ok, data = pcall(function() return HttpServiceDragon:JSONDecode(value) end)
            if ok and type(data) == "table" then return data end
            return nil
        end

        local function readDragonMaterialTable()
            local stats = LocalPlayerDragon:FindFirstChild("PlayerStats")
            if not stats then return nil end
            local preferred, others = {}, {}
            for _, obj in ipairs(stats:GetDescendants()) do
                if obj:IsA("StringValue") then
                    local clean = string.lower((string.gsub(obj.Name, "#", "")))
                    if string.find(clean, "material", 1, true) then
                        table.insert(preferred, obj)
                    else
                        table.insert(others, obj)
                    end
                end
            end
            for _, list in ipairs({ preferred, others }) do
                for _, obj in ipairs(list) do
                    local data = tryDecodeDragonJson(obj.Value)
                    if data then return data end
                end
            end
            return nil
        end

        -- Respaldo: item de ScrollingFrameMaterial["Dragon's Orb"].
        local function readDragonOrbFromGui()
            local pg  = LocalPlayerDragon:FindFirstChild("PlayerGui")
            local gui = pg and pg:FindFirstChild("MainGui")
            local sf  = gui and gui:FindFirstChild("StarterFrame")
            local inv = sf and sf:FindFirstChild("Inventory_Frame")
            local scr = inv and inv:FindFirstChild("ScrollingFrameMaterial")
            local item = scr and scr:FindFirstChild("Dragon's Orb")
            if not item then return 0 end
            for _, d in ipairs(item:GetDescendants()) do
                if d:IsA("TextLabel") or d:IsA("TextButton") then
                    local n = tonumber(string.match(d.Text or "", "(%d+)"))
                    if n then return n end
                end
            end
            return 1
        end

        local function getDragonOrbCount()
            local data = readDragonMaterialTable()
            if data and type(data["Dragon's Orb"]) == "number" then
                return data["Dragon's Orb"]
            end
            return readDragonOrbFromGui()
        end

        local function getDragonOrbRequired()
            local setting = _G.Setting and _G.Setting.dragon_orb_required
            local value = setting and tonumber(setting[1])
            return math.clamp(math.floor(value or 10), 1, 1000)
        end

        ----------------------------------------------------------
        -- Elite Skeleton [Lv. 3100] (farm normal: altura del slider farm_distance).
        ----------------------------------------------------------
        local function findMobByLevelsDragon(levels)
            local monsterRoot = workspace:FindFirstChild("Monster")
            if not monsterRoot then return nil end
            local character = LocalPlayerDragon.Character
            local myRoot = character and character:FindFirstChild("HumanoidRootPart")
            local best, bestDist = nil, math.huge
            for _, level in ipairs(levels) do
                local needle = "Lv. " .. tostring(level) .. "]"
                for _, folder in ipairs(monsterRoot:GetChildren()) do
                    if folder:IsA("Folder") then
                        for _, mob in ipairs(folder:GetChildren()) do
                            local humanoid = mob:FindFirstChildOfClass("Humanoid")
                            local mobRoot  = mob:FindFirstChild("HumanoidRootPart")
                            if humanoid and mobRoot and humanoid.Health > 0
                                and string.find(mob.Name, needle, 1, true) then
                                local dist = myRoot and (myRoot.Position - mobRoot.Position).Magnitude or 0
                                if dist < bestDist then
                                    best, bestDist = mob, dist
                                end
                            end
                        end
                    end
                end
            end
            return best
        end

        ----------------------------------------------------------
        -- Dragon [Lv. 5000] + punto de invocación.
        ----------------------------------------------------------
        local function dragonRootFlexible(m)
            if not m or not m.Parent then return nil end
            local hum = m:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health <= 0 then return nil end
            return m:FindFirstChild("HumanoidRootPart")
                or m.PrimaryPart
                or m:FindFirstChildWhichIsA("BasePart", true)
        end

        local function findDragonBoss()
            local monster = workspace:FindFirstChild("Monster")
            local folder  = monster and monster:FindFirstChild("Boss")
            if not folder then return nil end
            local exact = folder:FindFirstChild(DRAGON_NAME .. " [Lv. 5000]")
            if exact and dragonRootFlexible(exact) then return exact, dragonRootFlexible(exact) end
            for _, m in ipairs(folder:GetChildren()) do
                if string.find(m.Name, DRAGON_NAME, 1, true) then
                    local part = dragonRootFlexible(m)
                    if part then return m, part end
                end
            end
            return nil, nil
        end

        local function findSummonDragonNpc()
            local folder = workspace:FindFirstChild("AllNPC")
            return folder and folder:FindFirstChild(SUMMON_NPC_NAME)
        end

        local function getNpcCFrameDragon(npc)
            if not npc then return nil end
            if npc:IsA("BasePart") then return npc.CFrame end
            if npc:IsA("Model") then
                local ok, cf = pcall(function() return npc:GetPivot() end)
                if ok then return cf end
            end
            return nil
        end

        -- Altura fija de 10 studs: no usa farmAboveCFrame (ese usa el slider).
        local function dragonAboveCFrame(targetRoot)
            local pos = targetRoot.Position
            return CFrame.new(pos.X, pos.Y + DRAGON_HEIGHT, pos.Z)
        end

        ----------------------------------------------------------
        -- Invocación: click en SummonDragon + Accept + "continuar" del diálogo.
        -- No se encontró un remote exacto de invocación (CheckQuest/EtcFunction
        -- solo leen datos), así que se usa el mismo patrón de diálogo que
        -- Summon Tentacle / The Squid.
        ----------------------------------------------------------
        local function isShownDragon(obj)
            if not obj or not obj.Parent then return false end
            local cur = obj
            while cur do
                if cur:IsA("GuiObject") and not cur.Visible then return false end
                if cur:IsA("ScreenGui") and not cur.Enabled then return false end
                cur = cur.Parent
            end
            local pg = LocalPlayerDragon:FindFirstChild("PlayerGui")
            return pg ~= nil and obj:IsDescendantOf(pg)
        end

        local function getButtonCenterDragon(button)
            local pos = button.AbsolutePosition + button.AbsoluteSize / 2
            local sg  = button:FindFirstAncestorOfClass("ScreenGui")
            if sg and not sg.IgnoreGuiInset then
                pos = pos + GuiServiceDragon:GetGuiInset()
            end
            return pos
        end

        -- Sigue al botón mientras se anima (igual que Accept de los otros diálogos).
        local function vimClickGuiDragon(button)
            pcall(function()
                local deadline = os.clock() + 1.5
                local last, stable = nil, 0
                while os.clock() < deadline and button.Parent and isShownDragon(button) do
                    local pos = getButtonCenterDragon(button)
                    VIMDragon:SendMouseMoveEvent(pos.X, pos.Y, game)
                    if last and (pos - last).Magnitude < 1 then stable += 1 else stable = 0 end
                    last = pos
                    if stable >= 3 then break end
                    task.wait(0.03)
                end
                if not (button.Parent and isShownDragon(button)) then return end
                local pos = getButtonCenterDragon(button)
                VIMDragon:SendMouseMoveEvent(pos.X, pos.Y, game)
                task.wait(0.05)
                pos = getButtonCenterDragon(button)
                VIMDragon:SendMouseMoveEvent(pos.X, pos.Y, game)
                VIMDragon:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
                task.wait(0.05)
                VIMDragon:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
            end)
        end

        local function fireAllConnectionsDragon(button)
            for _, eventName in ipairs({ "MouseButton1Up", "MouseButton1Down", "MouseButton1Click", "Activated" }) do
                local ok, connections = pcall(getconnections, button[eventName])
                if ok and connections then
                    for _, connection in ipairs(connections) do
                        pcall(function() connection:Fire() end)
                    end
                end
            end
        end

        -- Busca cualquier botón "Accept" visible dentro de un "Dialogue" en PlayerGui.
        local function findAnyAcceptButton()
            local pg = LocalPlayerDragon:FindFirstChild("PlayerGui")
            if not pg then return nil end
            for _, gui in ipairs(pg:GetChildren()) do
                local dlg = gui:FindFirstChild("Dialogue")
                local btn = dlg and dlg:FindFirstChild("Accept")
                if btn and isShownDragon(btn) then return btn, dlg end
            end
            return nil, nil
        end

        local function pressAcceptDragon(button)
            vimClickGuiDragon(button)
            local t = os.clock()
            while os.clock() - t < 0.6 do
                if not isShownDragon(button) then return end
                task.wait(0.1)
            end
            fireAllConnectionsDragon(button)
        end

        -- Tras Accept, el diálogo pide un click de "continuar" antes de cerrarse
        -- (mismo comportamiento que Summon Tentacle / The Squid).
        local function continueDragonDialogue(dlg)
            local deadline = os.clock() + 8
            local lastClick = 0
            task.wait(0.4)
            while os.clock() < deadline do
                if not isShownDragon(dlg) then return true end
                if os.clock() - lastClick >= 0.7 then
                    lastClick = os.clock()
                    pcall(function()
                        local pos = getButtonCenterDragon(dlg)
                        VIMDragon:SendMouseMoveEvent(pos.X, pos.Y, game)
                        VIMDragon:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
                        task.wait(0.05)
                        VIMDragon:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
                    end)
                end
                task.wait(0.1)
            end
            return false
        end

        local function fireInteractDragon(inst)
            if inst:IsA("ClickDetector") and type(fireclickdetector) == "function" then
                pcall(fireclickdetector, inst)
            elseif inst:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
                pcall(fireproximityprompt, inst)
            end
        end

        local function vimClickWorldDragon(position)
            pcall(function()
                local cam = workspace.CurrentCamera
                if not cam then return end
                local pos, onScreen = cam:WorldToViewportPoint(position)
                if onScreen then
                    VIMDragon:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
                    VIMDragon:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
                end
            end)
        end

        -- TP al NPC (-90°), click hasta que salga Accept, Accept + continuar.
        local function summonDragon(token, isAlive)
            local deadline  = os.clock() + 25
            local lastClick = 0
            _G.VyrionFarmWaitUntil = os.clock() + 0.75
            while isAlive(token) and os.clock() < deadline do
                local npc = findSummonDragonNpc()
                local npcCF = npc and getNpcCFrameDragon(npc)
                local character = LocalPlayerDragon.Character
                local root = character and character:FindFirstChild("HumanoidRootPart")
                if character and root and npcCF then
                    enableFarmHover(character)
                    local pos = npcCF.Position + Vector3.new(0, 3, 0)
                    if (root.Position - pos).Magnitude > 10 then
                        farmTp90(pos)
                    end
                    local btn, dlg = findAnyAcceptButton()
                    if btn then
                        pressAcceptDragon(btn)
                        if dlg then continueDragonDialogue(dlg) end
                        return true
                    end
                    if os.clock() - lastClick >= 0.6 then
                        lastClick = os.clock()
                        for _, d in ipairs(npc:GetDescendants()) do fireInteractDragon(d) end
                        fireInteractDragon(npc)
                        vimClickWorldDragon(npcCF.Position)
                    end
                else
                    setDragonStatus("Waiting for SummonDragon NPC to load...")
                end
                task.wait(0.15)
            end
            return false
        end

        ----------------------------------------------------------
        -- Flujo principal.
        ----------------------------------------------------------
        local running, runToken = false, 0
        local function isAliveDragon(token) return running and token == runToken end

        local dragonActive, lastEquipDragon, lostAtDragon = false, 0, nil
        local function releaseDragonBoss()
            if dragonActive then
                dragonActive = false
                _G.VyrionFollowIsBoss = false
                _G.VyrionBossPriorityUntil = 0
                releaseFarmCharacter()
                if _G.VyrionReleaseAim then pcall(_G.VyrionReleaseAim) end
            end
        end

        local function stopDragon()
            running = false
            runToken += 1
            releaseDragonBoss()
            _G.VyrionFarmWaitUntil = 0
            setDragonStatus("Off")
        end

        local function dragonLoop(token)
            while isAliveDragon(token) do
                local character = LocalPlayerDragon.Character
                local root = character and character:FindFirstChild("HumanoidRootPart")
                local humanoid = character and character:FindFirstChildOfClass("Humanoid")
                if not (root and humanoid and humanoid.Health > 0) then
                    setDragonStatus("Waiting for your character...")
                    task.wait(0.5)
                else
                    local _, dragonPart = findDragonBoss()
                    if dragonPart then
                        lostAtDragon = nil
                        dragonActive = true
                        _G.VyrionBossPriorityUntil = os.clock() + 0.4
                        _G.VyrionBossPos = dragonPart.CFrame
                        _G.VyrionFollowIsBoss = true
                        enableFarmHover(character)
                        if os.clock() - lastEquipDragon >= 0.25 then
                            lastEquipDragon = os.clock()
                            equipSelectedFarmTool()
                        end
                        _G.VyrionBossCall = true
                        farmTp90(dragonAboveCFrame(dragonPart))
                        _G.VyrionBossCall = false
                        _G.pos_skill = dragonPart.CFrame
                        _G.VyrionFarmWaitUntil = 0
                        setDragonStatus("Attacking Dragon")
                    else
                        -- Dragon ya no está en workspace.Monster.Boss: sin espera, soltarlo
                        -- y pasar de inmediato a farmear el Elite Skeleton o a invocar.
                        if dragonActive then
                            releaseDragonBoss()
                        end
                        lostAtDragon = nil

                        do
                        local need = getDragonOrbRequired()
                        local have = getDragonOrbCount()
                        if have < need then
                            local mob = findMobByLevelsDragon(ELITE_SKELETON_LEVELS)
                            local mobRoot = mob and mob:FindFirstChild("HumanoidRootPart")
                            if mobRoot then
                                enableFarmHover(character)
                                equipSelectedFarmTool()
                                farmTp90(farmAboveCFrame(mobRoot))
                                _G.pos_skill = mobRoot.CFrame
                                _G.VyrionFarmWaitUntil = 0
                                setDragonStatus(string.format("Farming Elite Skeleton %d/%d", have, need))
                            else
                                _G.VyrionFarmWaitUntil = os.clock() + 0.75
                                if (root.Position - ELITE_SKELETON_WAIT).Magnitude > 12 then
                                    farmTp90(ELITE_SKELETON_WAIT)
                                end
                                setDragonStatus(string.format("Waiting for Elite Skeleton %d/%d", have, need))
                            end
                        else
                            setDragonStatus("Summoning Dragon...")
                            summonDragon(token, isAliveDragon)
                        end
                        end
                    end
                end
                task.wait(0.15)
            end
        end

        local function startDragon()
            if running then return end
            running = true
            runToken += 1
            local token = runToken
            task.defer(function() pcall(equipSelectedFarmTool) end)
            task.spawn(function()
                local ok, err = pcall(dragonLoop, token)
                if not ok then
                    warn("[Vyrion AutoFarmDragon] " .. tostring(err))
                    if token == runToken and running then stopDragon() end
                end
            end)
        end

        BossSub:Toggle({
            Title    = "Auto Farm Dragon",
            Flag     = "auto_farm_dragon",
            Default  = _("auto_farm_dragon") == true,
            Callback = function(value)
                __("auto_farm_dragon", value)
                if value then startDragon() else stopDragon() end
            end,
        })

        do
            local savedDragonAmount = getDragonOrbRequired()
            BossSub:Slider({
                Title     = "Dragon's Orb Needed",
                Flag      = "dragon_orb_required",
                Default   = savedDragonAmount,
                Min       = 1,
                Max       = 1000,
                Increment = 1,
                Callback  = function(value)
                    __("dragon_orb_required", math.clamp(math.floor(tonumber(value) or 1), 1, 1000))
                end,
            })

            local dragonAmountOptions = {}
            for i = 1, 1000 do dragonAmountOptions[i] = tostring(i) end
            BossSub:Dropdown({
                Title     = "Dragon's Orb Needed (exact)",
                Options   = dragonAmountOptions,
                Default   = tostring(savedDragonAmount),
                AllowNone = false,
                Callback  = function(value)
                    local n = tonumber(value)
                    if n then
                        __("dragon_orb_required", math.clamp(math.floor(n), 1, 1000))
                    end
                end,
            })
        end

        if _("auto_farm_dragon") == true then
            task.defer(startDragon)
        end
    end
end

    elseif game.PlaceId == 15759515082 then
        BossSub:Section("Auto Farm Boss")
        samuraiStatusPara = BossSub:Paragraph({ Name = "State of the Boss", Content = "Off" })
        BossSub:Toggle({
            Title    = "Auto Kill Jack On Lantern",
            Flag     = "auto_kill_jack_lantern",
            Default  = _("auto_kill_jack_lantern") == true,
            Callback = function(value)
                __("auto_kill_jack_lantern", value)
            end,
        })
    end

    -- Cada evento crea un LocationLabel; los nombres se repiten, así que
    -- se recorren todos los TimeText y se asocia cada uno con su LocationLabel
    -- ancestro más cercano. El tiempo real es la propiedad Text de TimeText.
    -- Identificadores de icono (Properties > Image) de cada evento.
    local EVENT_IMAGE_IDS = {
        seaKing   = "7788782004",
        serpent   = "88523269369843",
        ghostShip = "8620146789",
    }
    local EVENT_BY_ID = {
        ["7788782004"]   = "Sea King / Hydra",
        ["88523269369843"] = "Serpent",
        ["8620146789"]   = "Ghost Ship",
    }

    -- Ruta corta desde LocationMarkGUI para distinguir cada TimeText en diagnóstico.
    local function shortPath(inst, gui)
        local parts, node = {}, inst
        while node and node ~= gui do
            table.insert(parts, 1, node.Name)
            node = node.Parent
        end
        return table.concat(parts, " > ")
    end

    -- Por cada TimeText busca el contenedor más cercano que tenga un icono de evento.
    -- Si un contenedor tiene más de un TimeText se detiene, para no mezclar eventos.
    -- Cada LocationMarkGUI (mismo nombre, varios en PlayerGui) tiene su rbxid en
    -- Image y su TimeText dentro de LocationLabel. Se usa el rbxid de propiedades
    -- para saber de qué evento es cada tiempo.
    getLocationTimerCandidates = function()
        local results = {}
        local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
        if not pg then return results end

        for _, marker in ipairs(pg:GetChildren()) do
            if marker.Name == "LocationMarkGUI" then
                local image = nil
                if marker:IsA("ImageLabel") or marker:IsA("ImageButton") then
                    image = marker.Image
                end
                if not image or image == "" then
                    for _, d in ipairs(marker:GetDescendants()) do
                        if (d:IsA("ImageLabel") or d:IsA("ImageButton")) and d.Image ~= "" then
                            image = d.Image
                            break
                        end
                    end
                end
                local rbxid = image and string.match(tostring(image), "%d+") or nil

                local timeText = nil
                local loc = marker:FindFirstChild("LocationLabel", true)
                if loc then timeText = loc:FindFirstChild("TimeText") end
                if not timeText then timeText = marker:FindFirstChild("TimeText", true) end

                results[#results + 1] = {
                    label  = timeText,
                    text   = (timeText and timeText.Text ~= "") and timeText.Text or "--",
                    images = rbxid or "",
                    event  = (rbxid and EVENT_BY_ID[rbxid]) or "UNKNOWN (rbxid no reconocido)",
                    path   = marker:GetFullName(),
                }
            end
        end
        return results
    end

    -- Tiempo de un evento: solo el TimeText cuyo marcador tiene el icono de ese evento.
    getSeaTimerText = function(eventKey)
        local wantedId = EVENT_IMAGE_IDS[eventKey]
        if not wantedId then return "--" end

        local candidates = getLocationTimerCandidates and getLocationTimerCandidates() or {}
        for _, item in ipairs(candidates) do
            if item.images ~= "" and string.find(item.images, wantedId, 1, true) then
                return item.text ~= "" and item.text or "--"
            end
        end
        return "not found"
    end

    local lastSkStatus = nil
    -- Un solo status para ambos bosses: muestra los que están activos.
    local bossStates = {}
    local lastBossState = nil
    local function setBossState(id, text)
        bossStates[id] = text
        local parts = {}
        for _, key in ipairs({ "samurai", "mother", "jack" }) do
            if bossStates[key] then table.insert(parts, bossStates[key]) end
        end
        local final = (#parts > 0) and table.concat(parts, " | ") or "Off"
        if final ~= lastBossState then
            lastBossState = final
            pcall(function() samuraiStatusPara:Set(final) end)
        end
    end
    local function setSkStatus(text)
        if text == lastSkStatus then return end
        lastSkStatus = text
        pcall(function() skStatusPara:Set(text) end)
    end

    local SKULL_ORBIT_R   = 5      -- radio del giro alrededor del Skull King
    local SKULL_SUMMON_NPC = "SummonSkullKing"

    local function getCFrameOf(inst)
        if not inst then return nil end
        if inst:IsA("BasePart") then return inst.CFrame end
        if inst:IsA("Model") then return inst:GetPivot() end
        return nil
    end

    -- Devuelve la HumanoidRootPart del mob si está vivo, o nil.
    local function aliveRoot(mob)
        local hum  = mob and mob:FindFirstChildOfClass("Humanoid")
        local root = mob and mob:FindFirstChild("HumanoidRootPart")
        if hum and root and hum.Health > 0 then return root end
        return nil
    end

    local function getSkullKing()
        local sea = workspace:FindFirstChild("SeaMonster")
        return sea and sea:FindFirstChild("Skull King")
    end

    local function getSummonNpc()
        local folder = workspace:FindFirstChild("AllNPC")
        return folder and folder:FindFirstChild(SKULL_SUMMON_NPC)
    end

    -- King Samurai y Ms. Mother: -90° + mismo M1/skills que Auto Farm Level.
    -- Sin coordenadas de espera: si no está, solo espera. No dependen de Smart
    -- Farming; si Smart lo está atacando (VyrionSmartEvent) este worker no compite.
    local BOSS_TOGGLES = {
        { id = "samurai", flag = "auto_kill_king_samurai", name = "King Samurai", keywords = { "king samurai" } },
        { id = "mother",  flag = "auto_kill_ms_mother",    name = "Ms. Mother",   keywords = { "ms. mother", "ms mother" } },
        { id = "jack", flag = "auto_kill_jack_lantern", name = "Jack On Lantern", keywords = { "jack o lantern", "jack o' lantern" } },
    }

    -- Raíz flexible del boss: algunos bosses (ej. Jack o' Lantern) no tienen
    -- HumanoidRootPart o Humanoid, así que se usa PrimaryPart o cualquier BasePart.
    local function bossRootFlexible(m)
        if not m or not m.Parent then return nil end
        local hum = m:FindFirstChildOfClass("Humanoid")
        if hum and hum.Health <= 0 then return nil end
        return m:FindFirstChild("HumanoidRootPart")
            or m.PrimaryPart
            or m:FindFirstChildWhichIsA("BasePart", true)
    end

    local function findBossByKeywords(keywords)
        local monster = workspace:FindFirstChild("Monster")
        local folder = monster and monster:FindFirstChild("Boss")
        if not folder then return nil end
        for _, m in ipairs(folder:GetChildren()) do
            local lname = string.lower(m.Name)
            for _, kw in ipairs(keywords) do
                if string.find(lname, kw, 1, true) and bossRootFlexible(m) then
                    return m
                end
            end
        end
        return nil
    end

    for _i, bt in ipairs(BOSS_TOGGLES) do
        task.spawn(function()
            local attacking = false
            while true do
                task.wait(0.15)
                if _(bt.flag) == true then
                    if _G.VyrionSmartEvent ~= bt.id then
                        local character = LocalPlayer.Character
                        local root = character and character:FindFirstChild("HumanoidRootPart")
                        local bossModel = findBossByKeywords(bt.keywords)
                        local bossRoot = bossModel and bossRootFlexible(bossModel)
                        if root and bossRoot then
                            attacking = true
                            if bt.id == "samurai" then _G.VyrionSamuraiActive = true end
                            _G.VyrionBossPriorityUntil = os.clock() + 0.4
                            _G.VyrionBossPos = bossRoot.CFrame
                            _G.VyrionFollowIsBoss = true
                            enableFarmHover(character)
                            equipSelectedFarmTool()
                            _G.VyrionBossCall = true
                            farmTp90(farmAboveCFrame(bossRoot))
                            _G.VyrionBossCall = false
                            _G.pos_skill = bossRoot.CFrame
                            _G.VyrionFarmWaitUntil = 0
                            setBossState(bt.id, bt.name .. " | Attacking")
                        else
                            if attacking then
                                attacking = false
                                _G.VyrionFollowIsBoss = false
                                if bt.id == "samurai" then _G.VyrionSamuraiActive = false end
                            end
                            setBossState(bt.id, bt.name .. " | Waiting for boss...")
                            _G.VyrionFarmWaitUntil = os.clock() + 0.75
                        end
                    end
                else
                    if attacking then
                        attacking = false
                        _G.VyrionFollowIsBoss = false
                        _G.VyrionBossPriorityUntil = 0
                        if bt.id == "samurai" then _G.VyrionSamuraiActive = false end
                        releaseFarmCharacter()
                        _G.VyrionReleaseAim()
                    end
                    setBossState(bt.id, nil)
                end
            end
        end)
    end

    -- Skull King: giro de 5 studs con -90° (como Auto Kill Serpent) y M1/skills de Settings.
    local SKULL_PIRATE_WAIT = Vector3.new(-6400, 78, 6907)  -- Farm Level Second Sea
    local function findSkullPirateRoot()
        local monster = workspace:FindFirstChild("Monster")
        local mon     = monster and monster:FindFirstChild("Mon")
        if not mon then return nil end
        for _, m in ipairs(mon:GetChildren()) do
            if string.find(m.Name, "Skull Pirate", 1, true) then
                local r = aliveRoot(m)
                if r then return r end
            end
        end
        return nil
    end

    -- Sin 200 Candy: farmea Skull Pirates (mismo ataque -90° + M1/skills de Settings).
    local function farmSkullPirates(character, root)
        enableFarmHover(character)
        equipSelectedFarmTool()
        local pirateRoot = findSkullPirateRoot()
        if pirateRoot then
            _G.VyrionFarmWaitUntil = 0
            farmTp90(farmAboveCFrame(pirateRoot))
            _G.pos_skill = pirateRoot.CFrame
        elseif (root.Position - SKULL_PIRATE_WAIT).Magnitude > 12 then
            farmTp90(SKULL_PIRATE_WAIT)
        end
    end

    local skOrbitActive = false
    local skOrbitAngle  = 0
    local lastSummon    = 0
    RunService.Heartbeat:Connect(function(dt)
        if not skOrbitActive then return end
        pcall(function()
            local character = LocalPlayer.Character
            local root      = character and character:FindFirstChild("HumanoidRootPart")
            local hum       = character and character:FindFirstChildOfClass("Humanoid")
            local bossRoot  = aliveRoot(getSkullKing())
            if not (root and hum and bossRoot) then return end
            hum.PlatformStand = true
            hum.AutoRotate    = false
            root.Anchored     = false
            skOrbitAngle = skOrbitAngle + dt * 2.5
            local orbit  = Vector3.new(math.cos(skOrbitAngle) * SKULL_ORBIT_R, 0, math.sin(skOrbitAngle) * SKULL_ORBIT_R)
            local target = bossRoot.Position + orbit + Vector3.new(0, getFarmDistanceOffset(), 0)
            root.CFrame  = CFrame.new(target) * CFrame.Angles(math.rad(-90), 0, 0)
        end)
    end)

    task.spawn(function()
        while true do
            task.wait(0.15)
            if _("auto_skull_king") == true then
                _G.VyrionSkullKingActive = true
                local character = LocalPlayer.Character
                local root      = character and character:FindFirstChild("HumanoidRootPart")
                local bossRoot  = aliveRoot(getSkullKing())

                if root and bossRoot then
                    skOrbitActive = true
                    equipSelectedFarmTool()
                    _G.pos_skill = bossRoot.CFrame
                    _G.VyrionFarmWaitUntil = 0
                    setSkStatus("Attacking Skull King | orbit " .. SKULL_ORBIT_R .. " studs")
                else
                    skOrbitActive = false
                    _G.VyrionFarmWaitUntil = os.clock() + 0.75
                    local candy = (_G.VyrionReadCandy and _G.VyrionReadCandy()) or 0
                    local summonCF = getCFrameOf(getSummonNpc())
                    if candy < 200 then
                        setSkStatus(string.format("Need Candy %d/200 | farming NPCs", candy))
                        if root and character then
                            local farmed = _G.VyrionCandyStepFor and _G.VyrionCandyStepFor()
                            if not farmed then
                                farmSkullPirates(character, root)
                            end
                        end
                    elseif summonCF and root then
                        -- Summon: teleport al NPC SummonSkullKing y pedir el spawn.
                        if (root.Position - summonCF.Position).Magnitude > 8 then
                            root.CFrame = CFrame.new(summonCF.Position + Vector3.new(0, 3, 0))
                        end
                        if os.clock() - lastSummon >= 3 then
                            lastSummon = os.clock()
                            setSkStatus("Summoning Skull King...")
                            task.spawn(function()
                                pcall(function()
                                    game:GetService("ReplicatedStorage").Chest.Remotes.Functions.EtcFunction
                                        :InvokeServer("SpawnSkullKing")
                                end)
                            end)
                        else
                            setSkStatus("Waiting for Skull King | summon sent")
                        end
                    else
                        setSkStatus("Waiting | SummonSkullKing not found in AllNPC")
                    end
                end
            else
                skOrbitActive = false
                if _G.VyrionSkullKingActive then
                    _G.VyrionSkullKingActive = false
                    releaseFarmCharacter()
                    _G.VyrionReleaseAim()
                end
                setSkStatus("Skull King | Off")
            end
        end
    end)
end


--========================================================--
-- TELEPORT
-- Migrado de KingGaVY tab "Teleport": Teleport Island, Teleport NPC y Rejoin.
-- Igual que el original, el toggle mantiene al personaje en el destino
-- mientras esté activo. (Server Hop ya está en la tab Server.)
--========================================================--
do
    local Players         = game:GetService("Players")
    local RunService      = game:GetService("RunService")
    local TeleportService = game:GetService("TeleportService")
    local LocalPlayer     = Players.LocalPlayer

    local Teleport = Window:Tab({ Title = "Teleport", Icon = "map-pin" })

    -- Coordenadas por mar (x, y, z) — índice = número de isla del original.
    local ISLANDS_BY_PLACE = {
        [4520749081] = {      -- Sea 1
            { -2107, 17, -4067 }, { -875, 24, -3190 }, { -850, 24, -1288 },
            { -2280, 24, -2783 }, { -3920, 15, -2848 }, { -5268, 28, -1417 },
            { -2688, 16, -885 },  { -4212, 369, 1178 }, { 1298, 18, 919 },
            { -1245, 16, 1803 },  { -2527, 16, 3697 },  { -1778, 40, 6028 },
        },
        [6381829480] = {      -- Sea 2
            { -3496, 33, 175 },   { -780, 29, 7422 },   { -638, 48, -2170 },
            { 1016, 14, 885 },    { -5936, 85, 6813 },  { -9595, 38, 964 },
            { -9408, 1, -4315 },  { 9371, 72, -4193 },
        },
        [15759515082] = {     -- Sea 3
            { 2182, 35, 1310 },   { 10657, 109, 1237 }, { 3879, 45, 8642 },
            { -927, 17, -7685 },  { -4465, 22, 528 },   { 10525, 78, 483 },
            { -3920, 77, 6253 },  { 2372, 421, 9826 },  { 1978, 263, -848 },
        },
    }

    local islands = ISLANDS_BY_PLACE[game.PlaceId] or {}
    local islandOptions = {}
    for i = 1, #islands do
        table.insert(islandOptions, "Island " .. i)
    end

    local selectedIsland = nil   -- índice
    local selectedNpc    = nil   -- nombre
    local tpIslandOn     = false
    local tpNpcOn        = false

    local function getRoot()
        local character = LocalPlayer.Character
        return character and character:FindFirstChild("HumanoidRootPart")
    end

    local function untoggle(flag)
        task.defer(function()
            pcall(function() Teleport:GetToggle(flag):Set(false, true) end)
        end)
    end

    -- ── Teleport Island ──────────────────────────────────────────────────────
    Teleport:Section("Teleport Island")

    if #islandOptions > 0 then
        Teleport:Dropdown({
            Title     = "Island",
            Options   = islandOptions,
            Default   = nil,
            AllowNone = true,
            Callback  = function(value)
                selectedIsland = type(value) == "string" and tonumber(value:match("%d+")) or nil
            end,
        })

        Teleport:Toggle({
            Title    = "Teleport to Island",
            Flag     = "tp_island_toggle",
            Default  = false,
            Callback = function(value)
                if value then
                    if not selectedIsland then
                        tpIslandOn = false
                        untoggle("tp_island_toggle")
                        notifyWithSound({
                            Title    = "Vyrion Hub | Teleport",
                            Content  = "Select an island first",
                            Type     = "Warning",
                            Icon     = "alert-triangle",
                            Duration = 3,
                        })
                        return
                    end
                    tpIslandOn = true
                    if tpNpcOn then tpNpcOn = false; untoggle("tp_npc_toggle") end
                else
                    tpIslandOn = false
                end
            end,
        })
    else
        Teleport:Paragraph({
            Name    = "Islands",
            Content = "No islands available for this place",
        })
    end

    -- ── Teleport NPC ─────────────────────────────────────────────────────────
    Teleport:Section("Teleport NPC")

    local function getNpcFolder()
        return workspace:FindFirstChild("AllNPC")
    end

    local function listNpcNames()
        local names, seen = {}, {}
        local folder = getNpcFolder()
        if folder then
            for i, npc in ipairs(folder:GetChildren()) do
                local name = npc.Name
                if not (string.find(name, "SetSpawn")
                    or string.find(name, "Quest")
                    or string.find(name, "BuyShips")) and not seen[name] then
                    seen[name] = true
                    table.insert(names, name)
                end
            end
        end
        table.sort(names)
        return names
    end

    local function getNpcCFrame(name)
        local folder = getNpcFolder()
        local npc = folder and folder:FindFirstChild(name)
        if not npc then return nil end
        if npc:IsA("BasePart") then return npc.CFrame end
        if npc:IsA("Model") then return npc:GetPivot() end
        return nil
    end

    local npcNames = listNpcNames()
    if #npcNames > 0 then
        Teleport:Dropdown({
            Title      = "NPC",
            Options    = npcNames,
            Default    = nil,
            AllowNone  = true,
            Searchable = true,
            Callback   = function(value)
                selectedNpc = type(value) == "string" and value or nil
            end,
        })

        Teleport:Toggle({
            Title    = "Teleport to NPC",
            Flag     = "tp_npc_toggle",
            Default  = false,
            Callback = function(value)
                if value then
                    if not selectedNpc then
                        tpNpcOn = false
                        untoggle("tp_npc_toggle")
                        notifyWithSound({
                            Title    = "Vyrion Hub | Teleport",
                            Content  = "Select an NPC first",
                            Type     = "Warning",
                            Icon     = "alert-triangle",
                            Duration = 3,
                        })
                        return
                    end
                    tpNpcOn = true
                    if tpIslandOn then tpIslandOn = false; untoggle("tp_island_toggle") end
                else
                    tpNpcOn = false
                end
            end,
        })
    else
        Teleport:Paragraph({
            Name    = "NPC",
            Content = "No NPCs found (workspace.AllNPC)",
        })
    end

    -- Mantiene al personaje en el destino mientras el toggle esté activo.
    RunService.RenderStepped:Connect(function()
        if not (tpIslandOn or tpNpcOn) then return end
        local root = getRoot()
        if not root then return end
        if tpIslandOn and selectedIsland and islands[selectedIsland] then
            local c = islands[selectedIsland]
            root.CFrame = CFrame.new(c[1], c[2], c[3])
        elseif tpNpcOn and selectedNpc then
            local cf = getNpcCFrame(selectedNpc)
            if cf then root.CFrame = cf end
        end
    end)

    -- ── Rejoin ───────────────────────────────────────────────────────────────
    Teleport:Section("Server")
    Teleport:Button({
        Title    = "Rejoin",
        Callback = function()
            pcall(function() TeleportService:Teleport(game.PlaceId) end)
        end,
    })
end


--========================================================--
-- SHOP | AUTO BUY KEYS
-- Migrado de KinglegacyGAVY (bloque shop_bkey / BuyKey remote).
-- Flags: "buykey" (toggle), "key1" (llave), "key_count" (cantidad).
-- Sin sub-tabs por ahora; se agregarán una vez verificado.
--========================================================--
do
    -- Inicializa flags si no existen (compatibilidad con saves anteriores)
    _G.Setting.buykey    = _G.Setting.buykey    or { false, "shop_bkey" }
    _G.Setting.key1      = _G.Setting.key1      or { "Key : Select" }
    _G.Setting.key_count = _G.Setting.key_count or { 1 }

    local KEY_OPTIONS = { "Copper Key", "Iron Key", "Gold Key", "Platinum Key" }

    -- Tab Shop
    local Shop = Window:Tab({ Title = "Shop", Icon = "shopping-bag" })

    --======================================================--
    -- CLAIM ALL CODES
    -- Intenta canjear cada código una sola vez por pulsación.
    -- El código duplicado RainbowDragon se incluye solo una vez.
    --======================================================--
    Shop:Section("Redeem Codes")

    local KING_LEGACY_CODES = {
        "YT90KCELEBRATION",
        "YT100KLEGEND",
        "Update8Release",
        "Update10Release",
        "WELCOMETOKINGLEGACY",
        "Peodic",
        "Peodiz",
        "DinoxLive",
        "TRADE8SLOTS",
        "2MFAV",
        "HALLOWEENRESET",
        "4BVISITAS",
        "FREESTATSRESET",
        "PITYSYSTEM",
        "LEGACYISLAND",
        "<3LEEPUNGG",
        "RainbowDragon",
        "SKGames",
        "MYTHICALDRAGON",
        "MOBILEFIXED",
        "Halloween2024",
        "Update7Release",
        "Update7.1",
        "OWNERMETEOR",
        "UPDATE5",
        "1MLikes",
        "FreePterSpin",
        "ExperienceDoubling",
        "PLAYKINGLEGACYFOR10GEMS",
        "10KYZX-4LPQ8-WFJ",
        "IslandQuestRepeat",
        "X100KSuccess",
        "FruitAwakeningTime",
        "Peodiz10k",
        "DragonColorRefund",
        "PlayKingLegacyFor5Gems",
        "PassiveMaster",
        "InfernoKingAwaits",
        "QuakeTsunamiBoost",
        "KioruV2PowerUp",
        "DragonColorsUnlocked",
        "ThirdSeaAdventures",
        "UPDATE6",
        "DOUGHAWAKENING",
        "ExperienceDoubled",
        "YT10K",
        "shutdownhotfix",
        "quickshutdown",
        "PvPArenaFun",
        "TelekinesisFruitPower",
        "Update4.7",
        "3xilescha1r",
        "Sub2Leepung",
        "UPDATE4.6YAY",
        "2BVisits",
        "Thx4Waiting",
        "2023",
        "delayedchristmas2022",
        "UPDATE4.5.3",
        "950KLIKES",
        "900KLIKES",
        "850KLIKES",
        "UPDATE4.5.2",
        "UPDATE4.5.0",
        "UPDATE4.0.2",
        "UPDATE4",
        "HYDRAGLYPHICS",
        "UPDATE3.5",
        "Update3_17",
        "550KLIKES",
        "500KLIKES",
        "Update3",
        "650KLIKES",
        "700KLIKES",
        "600KFAV",
    }

    -- Remote exacto confirmado por captura del juego.
    local function getKingLegacyCodeRemote()
        return game:GetService("ReplicatedStorage")
            :WaitForChild("Chest")
            :WaitForChild("Remotes")
            :WaitForChild("Functions")
            :WaitForChild("redeemcode")
    end

    local claimingCodes = false
    Shop:Button({
        Title = "Claim all codes",
        Callback = function()
            if claimingCodes then return end
            claimingCodes = true
            task.spawn(function()
                local remote
                local remoteOk = pcall(function()
                    remote = getKingLegacyCodeRemote()
                    assert(remote:IsA("RemoteFunction"), "redeemcode is not a RemoteFunction")
                end)
                if not remoteOk or not remote then
                    notifyWithSound({
                        Title = "Vyrion Hub | Shop",
                        Content = "The confirmed redeemcode RemoteFunction could not be reached.",
                        Type = "Warning",
                        Icon = "alert-triangle",
                        Duration = 5,
                    })
                    claimingCodes = false
                    return
                end

                local attempted, failed = 0, 0
                for _, code in ipairs(KING_LEGACY_CODES) do
                    local ok = pcall(function()
                        remote:InvokeServer(code)
                    end)
                    attempted = attempted + 1
                    if not ok then failed = failed + 1 end
                    task.wait(0.35)
                end

                notifyWithSound({
                    Title = "Vyrion Hub | Shop",
                    Content = string.format("Code attempts finished: %d/%d sent, %d errors. Expired or used codes may be rejected.", attempted - failed, #KING_LEGACY_CODES, failed),
                    Type = failed == #KING_LEGACY_CODES and "Warning" or "Info",
                    Icon = "gift",
                    Duration = 6,
                })
                claimingCodes = false
            end)
        end,
    })

    Shop:Section("Auto Buy Keys")

    -- Estado local de la llave seleccionada
    local selectedKey1 = _("key1")
    if type(selectedKey1) ~= "string"
        or selectedKey1 == "Key : Select"
        or not table.find(KEY_OPTIONS, selectedKey1) then
        selectedKey1 = nil
    end

    -- Dropdown: qué llave comprar
    Shop:Dropdown({
        Title     = "Select the keys to buy",
        Options   = KEY_OPTIONS,
        Default   = selectedKey1,
        AllowNone = true,
        Callback  = function(value)
            if type(value) == "string" and table.find(KEY_OPTIONS, value) then
                selectedKey1 = value
            else
                selectedKey1 = nil
            end
            __("key1", selectedKey1 or "Key : Select")

            -- Si el toggle ya estaba activo, notifica el cambio de llave
            if _("buykey") then
                notifyWithSound({
                    Title    = "Vyrion Hub | Shop",
                    Content  = selectedKey1
                        and ("Now buying: " .. selectedKey1)
                        or  "No key selected — buying stopped",
                    Type     = selectedKey1 and "Info" or "Warning",
                    Icon     = "key",
                    Duration = 3,
                })
                -- Sin llave válida, apaga el toggle automáticamente
                if not selectedKey1 then
                    __("buykey", false)
                end
            else
                -- Toggle apagado: solo actualiza el texto de selección
                if selectedKey1 then
                    notifyWithSound({
                        Title    = "Vyrion Hub | Shop",
                        Content  = "Selected: " .. selectedKey1,
                        Type     = "Info",
                        Icon     = "key",
                        Duration = 3,
                    })
                end
            end
        end,
    })

    -- Slider: cantidad por compra (1–99)
    local keyCount = math.clamp(tonumber(_("key_count")) or 1, 1, 99)
    Shop:Slider({
        Title    = "Amount per buy",
        Min      = 1,
        Max      = 99,
        Default  = keyCount,
        Callback = function(value)
            keyCount = math.floor(tonumber(value) or 1)
            __("key_count", keyCount)
        end,
    })

    -- Toggle: auto-comprar
    local buyToggle
    buyToggle = Shop:Toggle({
        Title    = "Start buying Keys",
        Flag     = "buykey",
        Default  = _("buykey") == true,
        Callback = function(value)
            if value then
                -- Validación: debe haber una llave seleccionada
                if not selectedKey1 then
                    __("buykey", false)
                    notifyWithSound({
                        Title    = "Vyrion Hub | Shop",
                        Content  = "Select a key first!",
                        Type     = "Warning",
                        Icon     = "key",
                        Duration = 3,
                    })
                    task.defer(function()
                        if buyToggle then buyToggle:Set(false, true) end
                    end)
                    return
                end
                __("buykey", true)
                notifyWithSound({
                    Title    = "Vyrion Hub | Shop",
                    Content  = "Buying " .. selectedKey1 .. " x" .. tostring(keyCount),
                    Type     = "Success",
                    Icon     = "key",
                    Duration = 3,
                })
            else
                __("buykey", false)
                notifyWithSound({
                    Title    = "Vyrion Hub | Shop",
                    Content  = "Auto Buy Keys stopped.",
                    Type     = "Warning",
                    Icon     = "key",
                    Duration = 3,
                })
            end
        end,
    })

    -- Worker: invoca BuyKey en el servidor cada 1 segundo
    -- (idéntico al spawn del original: mismo remote, mismos args)
    task.spawn(function()
        while true do
            task.wait(1)
            pcall(function()
                if not _("buykey") then return end
                local key = _("key1")
                if type(key) ~= "string" or key == "Key : Select" then return end
                -- Limpia prefijo "Key : " por si se guardó con él
                local cleanKey = key:gsub("^Key%s*:%s*", "")
                local amount   = math.clamp(math.floor(tonumber(_("key_count")) or 1), 1, 99)
                game:GetService("ReplicatedStorage")
                    :WaitForChild("Chest")
                    :WaitForChild("Remotes")
                    :WaitForChild("Functions")
                    :WaitForChild("BuyKey")
                    :InvokeServer(cleanKey, amount)
            end)
        end
    end)

    --======================================================--
    -- SECCIÓN: AUTO RANDOM FRUITS
    -- Migrado de KinglegacyGAVY (rd_fruit / shop_b3/b4/b5).
    -- Dropdown de llave (key2) + tres toggles mutuamente
    -- independientes: Random x1 (Open1), x3 (Open3), x10 (Open10).
    -- Worker: cada 0.5 s invoca UseKey por cada toggle activo,
    -- idéntico al spawn original.
    -- Los tres pueden estar activos a la vez (igual que el original),
    -- pero lo normal es usar solo uno.
    --======================================================--
    _G.Setting.key2        = _G.Setting.key2        or { "Key : Select" }
    _G.Setting.rd_fruit_x1  = _G.Setting.rd_fruit_x1  or { false }
    _G.Setting.rd_fruit_x3  = _G.Setting.rd_fruit_x3  or { false }
    _G.Setting.rd_fruit_x10 = _G.Setting.rd_fruit_x10 or { false }

    Shop:Section("Auto Random Fruits")

    -- Dropdown: con qué llave abrir frutas (misma tabla KEY_OPTIONS)
    local selectedKey2 = _("key2")
    if type(selectedKey2) ~= "string"
        or selectedKey2 == "Key : Select"
        or not table.find(KEY_OPTIONS, selectedKey2) then
        selectedKey2 = nil
    end

    Shop:Dropdown({
        Title     = "Select the key for Fruits",
        Options   = KEY_OPTIONS,
        Default   = selectedKey2,
        AllowNone = true,
        Callback  = function(value)
            if type(value) == "string" and table.find(KEY_OPTIONS, value) then
                selectedKey2 = value
            else
                selectedKey2 = nil
            end
            __("key2", selectedKey2 or "Key : Select")
            if selectedKey2 then
                notifyWithSound({
                    Title    = "Vyrion Hub | Shop",
                    Content  = "Fruit key: " .. selectedKey2,
                    Type     = "Info",
                    Icon     = "star",
                    Duration = 3,
                })
            end
        end,
    })

    -- Función auxiliar: invoca UseKey (idéntico al rd_fruit original)
    local function rdFruit(openType)
        local key = _("key2")
        if type(key) ~= "string" or key == "Key : Select" then return end
        local cleanKey = key:gsub("^Key%s*:%s*", "")
        game:GetService("ReplicatedStorage")
            :WaitForChild("Chest")
            :WaitForChild("Remotes")
            :WaitForChild("Functions")
            :WaitForChild("UseKey")
            :InvokeServer(cleanKey, openType)
    end

    -- Toggle: Random x1
    Shop:Toggle({
        Title    = "Random x1",
        Flag     = "rd_fruit_x1",
        Default  = _("rd_fruit_x1") == true,
        Callback = function(value)
            __("rd_fruit_x1", value)
            if value then
                -- Validación: necesita llave
                if not _("key2") or _("key2") == "Key : Select" then
                    __("rd_fruit_x1", false)
                    notifyWithSound({
                        Title = "Vyrion Hub | Shop", Content = "Select a key for Fruits first!",
                        Type = "Warning", Icon = "star", Duration = 3,
                    })
                    return
                end
                notifyWithSound({
                    Title = "Vyrion Hub | Shop", Content = "Random x1 started!",
                    Type = "Success", Icon = "star", Duration = 3,
                })
            else
                notifyWithSound({
                    Title = "Vyrion Hub | Shop", Content = "Random x1 stopped.",
                    Type = "Warning", Icon = "star", Duration = 3,
                })
            end
        end,
    })

    -- Toggle: Random x3
    Shop:Toggle({
        Title    = "Random x3",
        Flag     = "rd_fruit_x3",
        Default  = _("rd_fruit_x3") == true,
        Callback = function(value)
            __("rd_fruit_x3", value)
            if value then
                if not _("key2") or _("key2") == "Key : Select" then
                    __("rd_fruit_x3", false)
                    notifyWithSound({
                        Title = "Vyrion Hub | Shop", Content = "Select a key for Fruits first!",
                        Type = "Warning", Icon = "star", Duration = 3,
                    })
                    return
                end
                notifyWithSound({
                    Title = "Vyrion Hub | Shop", Content = "Random x3 started!",
                    Type = "Success", Icon = "star", Duration = 3,
                })
            else
                notifyWithSound({
                    Title = "Vyrion Hub | Shop", Content = "Random x3 stopped.",
                    Type = "Warning", Icon = "star", Duration = 3,
                })
            end
        end,
    })

    -- Toggle: Random x10
    Shop:Toggle({
        Title    = "Random x10",
        Flag     = "rd_fruit_x10",
        Default  = _("rd_fruit_x10") == true,
        Callback = function(value)
            __("rd_fruit_x10", value)
            if value then
                if not _("key2") or _("key2") == "Key : Select" then
                    __("rd_fruit_x10", false)
                    notifyWithSound({
                        Title = "Vyrion Hub | Shop", Content = "Select a key for Fruits first!",
                        Type = "Warning", Icon = "star", Duration = 3,
                    })
                    return
                end
                notifyWithSound({
                    Title = "Vyrion Hub | Shop", Content = "Random x10 started!",
                    Type = "Success", Icon = "star", Duration = 3,
                })
            else
                notifyWithSound({
                    Title = "Vyrion Hub | Shop", Content = "Random x10 stopped.",
                    Type = "Warning", Icon = "star", Duration = 3,
                })
            end
        end,
    })

    -- Worker: cada 0.5 s abre frutas por cada toggle activo
    -- (idéntico al spawn original: if shop_b3 / if shop_b4 / if shop_b5)
    task.spawn(function()
        while true do
            task.wait(0.5)
            pcall(function()
                if _("rd_fruit_x1")  then rdFruit("Open1")  end
                if _("rd_fruit_x3")  then rdFruit("Open3")  end
                if _("rd_fruit_x10") then rdFruit("Open10") end
            end)
        end
    end)
end

--========================================================--
-- VYRION | SETTINGS TAB
--========================================================--
do
    local Settings = Window:Tab({ Title = "Settings", Icon = "settings" })

    -- Settings sigue el mismo patrón de navegación que Fish:
    -- cada grupo de configuración vive dentro de su propia SubTab.
    local ConfigFarm = Settings:SubTab({ Title = "Config Farm", Icon = "sliders-horizontal" })
    ConfigFarm:Section("CONFIG FARM")

    -- Select Tool con Multi = true (Dropdown multi-select nativo de VyrionUI).
    -- Default debe ser tabla cuando Multi = true.
    local defaultTools = { savedFarmTool }
    -- Conserva las categorías seleccionadas; la rotación de equipamiento/skills sigue activa.
    _G.tool_rotation = defaultTools
    _G.tool_rotation_index = 1

    ConfigFarm:Dropdown({
        Title    = "Select Tool",
        Flag     = "main_tool",
        Options  = _G.table_tool,
        Default  = defaultTools,
        Multi    = true,
        Callback = function(value)
            -- value es tabla: { "Combat", "Sword", ... }
            local tools = type(value) == "table" and value or { value }
            _G.tool_rotation = tools
            _G.tool_rotation_index = 1 -- reinicia la rotación de equipamiento/skills
            -- Guarda la primera como main_tool para compatibilidad
            __("main_tool", tools[1] or "Combat")
            task.defer(function()
                equipSelectedFarmTool()
            end)
        end,
    })

    ConfigFarm:Slider({
        Title     = "Farm distancie",
        Flag      = "farm_distance",
        Default   = math.max(9, tonumber(_("farm_distance")) or 9),
        Min       = 9,
        Max       = 350,
        Increment = 1,
        Callback  = function(value)
            __("farm_distance", math.clamp(tonumber(value) or 9, 9, 350))
        end,
    })

    ConfigFarm:Toggle({
        Title    = "Auto Attack",
        Flag     = "auto_attack",
        Default  = _("auto_attack") ~= false,
        Callback = function(value)
            __("auto_attack", value == true)
        end,
    })

    -- ── AUTO SKILLS ──────────────────────────────────────
    -- Orden en la UI: Toggle -> Sección -> 3 dropdowns multi-select.
    ConfigFarm:Toggle({
        Title    = "Auto Launch Skills",
        Flag     = "auto_launch_skills",
        Default  = _("auto_launch_skills") == true,
        Callback = function(value)
            __("auto_launch_skills", value == true)
        end,
    })

    ConfigFarm:Section("Skills Launch Settings")

    -- Copia las opciones guardadas para no compartir la misma tabla con el estado.
    local function savedSkillList(flag, fallback)
        local saved = _(flag)
        local list = {}
        if type(saved) == "table" then
            for _, key in ipairs(saved) do list[#list + 1] = key end
        else
            for _, key in ipairs(fallback) do list[#list + 1] = key end
        end
        return list
    end

    local function normalizeSkillSelection(value)
        local list = {}
        if type(value) == "table" then
            for key, entry in pairs(value) do
                if type(entry) == "string" then
                    list[#list + 1] = entry
                elseif entry == true and type(key) == "string" then
                    list[#list + 1] = key
                end
            end
        elseif type(value) == "string" then
            list[1] = value
        end
        return list
    end

    ConfigFarm:Dropdown({
        Title    = "Select Combat Skills",
        Flag     = "skills_combat",
        Options  = { "Z", "X", "C", "V", "E" },
        Default  = savedSkillList("skills_combat", { "Z", "X", "C", "V", "E" }),
        Multi    = true,
        Callback = function(value)
            __("skills_combat", normalizeSkillSelection(value))
        end,
    })

    ConfigFarm:Dropdown({
        Title    = "Select Fruit Skills",
        Flag     = "skills_fruit",
        Options  = { "Z", "X", "C", "V", "E" },
        Default  = savedSkillList("skills_fruit", { "Z", "X", "C", "V", "E" }),
        Multi    = true,
        Callback = function(value)
            __("skills_fruit", normalizeSkillSelection(value))
        end,
    })

    ConfigFarm:Dropdown({
        Title    = "Select Sword Skills",
        Flag     = "skills_sword",
        Options  = { "Z", "X" },
        Default  = savedSkillList("skills_sword", { "Z", "X" }),
        Multi    = true,
        Callback = function(value)
            __("skills_sword", normalizeSkillSelection(value))
        end,
    })

    -- AUTO LAUNCH SKILLS | worker.
    -- Todas las skills del juego funcionan con Down/Up sobre SkillAction, igual
    -- que opez() de KingGaVY:
    --   SkillAction:InvokeServer("<Prefijo><Tool>_<Tecla>", { Type = "Down", MouseHit = cf })
    --   SkillAction:InvokeServer("<Prefijo><Tool>_<Tecla>", { Type = "Up",   MouseHit = cf })
    -- Prefijo según el ToolTip: Combat = FS_, Sword = SW_, Fruit Power = DF_.
    -- El MouseHit del Up es _G.VyrionAimTarget() (cubre pos_skill y boss priority).
    -- Se lanzan solo las teclas elegidas en el dropdown del tipo de tool equipada.
    --
    -- v70: lanzamiento estilo KingGaVY (Dungeon V2) apoyado en SkillAction.
    --   * Ronda por tools del dropdown (Combat -> Fruit -> Sword): equipa al
    --     instante y lanza todas sus teclas seguidas (abajo/arriba 0.025 s).
    --   * El M1 ya no espera al Down de las skills y dispara las tools
    --     marcadas a la vez, con tope de peticiones en vuelo por tool.
    do
        local SKILL_CONFIG = {
            ["Combat"]      = { prefix = "FS_", flag = "skills_combat", valid = { Z = true, X = true, C = true, V = true, E = true } },
            ["Fruit Power"] = { prefix = "DF_", flag = "skills_fruit",  valid = { Z = true, X = true, C = true, V = true, E = true } },
            ["Sword"]       = { prefix = "SW_", flag = "skills_sword",  valid = { Z = true, X = true } },
        }
        -- Mismo orden de lanzamiento que KingGaVY (V al final).
        local CAST_ORDER = { "Z", "X", "C", "E", "V" }

        -- Tiempos (mismos que keyboard() de KingGaVY: 0.025 s abajo / 0.025 s entre teclas).
        local SKILL_HOLD      = 0.025  -- abajo -> arriba (igual que keyboard() de KingGaVY)
        local SKILL_GAP       = 0.025  -- pausa entre teclas
        local SKILL_LOCK_MAX  = 0.6    -- candado de tool (se renueva en cada paso)
        local SWITCH_SETTLE   = 0.04   -- tras equipar, para que el servidor vea la tool
        local SWITCH_TIMEOUT  = 0.15   -- máximo esperando a que la tool pase al personaje

        -- Remote: se busca en background. Si al primer casteo aún es nil,
        -- se hace un intento síncrono con FindFirstChild como fallback.
        local skillActionRemote = nil
        task.spawn(function()
            skillActionRemote = game:GetService("ReplicatedStorage")
                :WaitForChild("Chest"):WaitForChild("Remotes")
                :WaitForChild("Functions"):WaitForChild("SkillAction")
        end)

        local function getSkillRemote()
            if skillActionRemote then return skillActionRemote end
            -- Fallback síncrono: si el task.spawn aún no resolvió el WaitForChild.
            local ok, remote = pcall(function()
                return game:GetService("ReplicatedStorage")
                    :FindFirstChild("Chest", true)  -- búsqueda recursiva
                    and game:GetService("ReplicatedStorage")
                        :WaitForChild("Chest", 0)
                        :WaitForChild("Remotes", 0)
                        :WaitForChild("Functions", 0)
                        :WaitForChild("SkillAction", 0)
            end)
            if ok and remote then
                skillActionRemote = remote
                return remote
            end
            return nil
        end

        local function isAutoLaunchSkillsEnabled()
            local setting = _G.Setting and _G.Setting.auto_launch_skills
            return setting and setting[1] == true
        end

        local function getEquippedTool()
            local character = LocalPlayer.Character
            if not character then return nil end
            for _, item in ipairs(character:GetChildren()) do
                if item:IsA("Tool") then
                    return item
                end
            end
            return nil
        end

        local function getSelectedSet(flag)
            local set = {}
            local setting = _G.Setting and _G.Setting[flag]
            local list = setting and setting[1]
            if type(list) == "table" then
                for _, key in ipairs(list) do
                    set[tostring(key)] = true
                end
            end
            return set
        end

        local function getAimCFrame(fallback)
            local aim = _G.VyrionAimTarget()
            if typeof(aim) == "CFrame" then return aim end
            return fallback
        end

        -- ── Lanzamiento estilo KingGaVY (Dungeon V2) apoyado en SkillAction ──
        -- KingGaVY lanza las teclas una tras otra (abajo 0.025 s / arriba 0.025 s)
        -- y la tool cambia sin esperar nada. Aquí es lo mismo, pero cada tecla se
        -- manda por SkillAction con MouseHit = objetivo del farm, así no depende
        -- de la mira del mouse ni de que el juego procese la tecla:
        --   * Una "ronda" recorre las tools marcadas en el dropdown Select Tool
        --     (Combat -> Fruit -> Sword). Por cada una: equipa al instante,
        --     espera un instante para que el servidor la vea y lanza TODAS sus
        --     teclas elegidas seguidas.
        --   * Down y Up van cada uno en su propio hilo: nunca se espera la
        --     respuesta del servidor.
        --   * El M1 ya no espera a este worker (no hay candado de Down).
        local function skillsStillActive()
            return isAutoLaunchSkillsEnabled()
                and isGeneralFarmModeActive()
                and typeof(_G.VyrionAimTarget()) == "CFrame"
                and os.clock() >= (_G.VyrionFarmWaitUntil or 0)
        end

        -- Mismo EquipTool que tooltip() de KingGaVY, pero esperando solo lo
        -- justo (unos frames) a que la tool pase al personaje.
        local function equipToolFast(tool)
            local character = LocalPlayer.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            if not (humanoid and humanoid.Health > 0) then return false end
            if tool.Parent == character then return true end

            pcall(function() humanoid:EquipTool(tool) end)
            local t0 = os.clock()
            while tool.Parent ~= character and os.clock() - t0 < SWITCH_TIMEOUT do
                task.wait()
            end
            if tool.Parent ~= character then return false end
            task.wait(SWITCH_SETTLE)
            return true
        end

        -- Down y Up sobre la skill; ninguno bloquea al llamador.
        local function fireSkill(remote, name, kind, aim)
            task.spawn(function()
                local t0 = os.clock()
                local ok, res = pcall(function()
                    return remote:InvokeServer(name, { Type = kind, MouseHit = aim })
                end)
                if _G.VyrionSkillDebug and kind == "Down" then
                    local dt = os.clock() - t0
                    _G.VyrionSkillDebugCount = (_G.VyrionSkillDebugCount or 0) + 1
                    if dt > 0.3 or _G.VyrionSkillDebugCount <= 40 then
                        print(string.format("[Vyrion] Down %s -> ok=%s res=%s (%.2fs)",
                            name, tostring(ok), tostring(res), dt))
                    end
                end
            end)
        end

        -- Una tecla: Down -> HOLD -> Up -> GAP (igual que keyboard() de KingGaVY).
        local function castKey(remote, tool, prefix, key)
            local aim = _G.VyrionAimTarget()
            if typeof(aim) ~= "CFrame" then return false end
            local name = prefix .. tool.Name .. "_" .. key

            _G.VyrionSkillKeyLockUntil = os.clock() + SKILL_LOCK_MAX
            fireSkill(remote, name, "Down", aim)
            task.wait(SKILL_HOLD)
            fireSkill(remote, name, "Up", getAimCFrame(aim))
            task.wait(SKILL_GAP)
            return true
        end

        -- Orden fijo: Combat, Fruit, Sword (solo las marcadas en el dropdown).
        local TOOL_ORDER = { "Combat", "Fruit Power", "Sword" }

        local function runSkillRound()
            local remote = getSkillRemote()
            if not remote then return false end

            local modes = getSelectedM1Modes()
            local modeByTip = { ["Combat"] = modes.Combat, ["Fruit Power"] = modes.Fruit, ["Sword"] = modes.Sword }
            local didCast = false

            for _, tip in ipairs(TOOL_ORDER) do
                if not skillsStillActive() then break end
                local config = SKILL_CONFIG[tip]
                if modeByTip[tip] and config
                    and not (config.prefix == "DF_" and _G.no_use_v_fruit == true) then

                    local selected = getSelectedSet(config.flag)
                    local keys = {}
                    for _, key in ipairs(CAST_ORDER) do
                        if selected[key] and config.valid[key]
                            and not (key == "V" and _G.no_use_v_fruit == true) then
                            keys[#keys + 1] = key
                        end
                    end

                    if #keys > 0 then
                        local character = LocalPlayer.Character
                        local backpack = LocalPlayer:FindFirstChildOfClass("Backpack")
                        local tool = character and findToolByTooltip(character, backpack, tip)
                        if tool then
                            _G.VyrionSkillKeyLockUntil = os.clock() + SKILL_LOCK_MAX
                            if equipToolFast(tool) then
                                _G.VyrionSkillCasting = true
                                for _, key in ipairs(keys) do
                                    if not skillsStillActive() or tool.Parent ~= LocalPlayer.Character then
                                        break
                                    end
                                    if castKey(remote, tool, config.prefix, key) then
                                        didCast = true
                                    end
                                end
                                _G.VyrionSkillCasting = false
                            end
                        end
                    end
                end
            end

            _G.VyrionSkillKeyLockUntil = 0
            _G.VyrionSkillCasting = false
            return didCast
        end

        task.spawn(function()
            _G.VyrionSkillKeyLockUntil = 0
            while true do
                if skillsStillActive() then
                    local ok, didCast = pcall(runSkillRound)
                    if not ok then
                        _G.VyrionSkillKeyLockUntil = 0
                        _G.VyrionSkillCasting = false
                    end
                    -- Sin nada que lanzar (no hay teclas/tool): no gira en vacío.
                    task.wait((ok and didCast) and 0 or 0.1)
                else
                    _G.VyrionSkillKeyLockUntil = 0
                    _G.VyrionSkillCasting = false
                    task.wait(0.05)
                end
            end
        end)
    end

    --========================================================--
    -- SMART FARMING | SMART AFK FARMING MODE
    -- Con el toggle activo, cuando aparece un boss/evento cuyo toggle esté
    -- encendido (Auto Kill Serpent, o los de la tab Events):
    --   1) Pausa los modos de farm (Farm Level, Kill Mob Near, Kill all Boss,
    --      Farm Material, Candy, Dungeon V2, Conquest / Conquest Hop, Auto Fish).
    --      Los toggles NO se apagan: al terminar el evento se reanudan solos.
    --   2) Notifica "Spawned <nombre>!" y va por el evento con prioridad.
    --   3) Si el evento desaparece, reanuda lo que estaba activo.
    --
    -- Serpent: se detecta por workspace.Areas.SerpentLocation y usa su propia
    --   lógica (Auto Serpent); su M1/skills obedecen Settings.
    -- Resto de eventos (EXPERIMENTAL): sus toggles aún no tenían lógica ni rutas
    --   conocidas, así que se buscan por NOMBRE (hunt) en Workspace.Monster.* y
    --   en los hijos de Workspace. Ajusta las palabras de "hunt" si el modelo del
    --   juego se llama distinto.
    --========================================================--
    ConfigFarm:Section("Smart Farming")

    do
        _G.VyrionSmartToken = (tonumber(_G.VyrionSmartToken) or 0) + 1
        local smartToken = _G.VyrionSmartToken

        -- Si el script se re-ejecutó con modos pausados, los devuelve primero.
        if type(_G.VyrionSmartSaved) == "table" then
            for flag, desired in pairs(_G.VyrionSmartSaved) do
                _G.Setting[flag] = _G.Setting[flag] or { false }
                _G.Setting[flag][1] = desired == true
            end
            _G.VyrionSmartSaved = nil
        end
        _G.VyrionSmartEvent = nil

        -- Flags de farm que se pausan mientras hay un evento prioritario.
        local PAUSE_FLAGS = {
            "auto_farm", "auto_kill_mob_near", "auto_kill_all_boss", "farm_kill_all_boss",
            "farmmaterial", "auto_farm_candies", "dungeon2", "dungeon1", "conquest", "conquesthop",
            "auto_skull_king", "auto_serpent",
        }
        local PAUSE_SET = {}
        for _, flag in ipairs(PAUSE_FLAGS) do PAUSE_SET[flag] = true end

        -- Orden = prioridad. hunt = palabras (minúsculas) para buscar el modelo.
        -- Prioridad Smart Farming (de mayor a menor):
        -- Serpent > Jack O' Lantern > Depth King > Sea Boss Event > Galleon > resto.
        -- Galleon se detecta SOLO por nombre exacto dentro de workspace.SeaMonster.
        local GALLEON_BOSS_NAMES = {
            ["Whale Galleon Boss"] = true,
            ["Ghost Galleon Boss"] = true,
            ["Kraken Galleon Boss"] = true,
            ["Shark Galleon Boss"] = true,
            ["Royal Galleon Boss"] = true,
        }
        local function findGalleonBoss()
            local sea = workspace:FindFirstChild("SeaMonster")
            if not sea then return nil end
            for name in pairs(GALLEON_BOSS_NAMES) do
                local model = sea:FindFirstChild(name)
                if model and model:IsA("Model") then
                    local hum = model:FindFirstChildOfClass("Humanoid")
                    if not hum or hum.Health > 0 then return model end
                end
            end
            return nil
        end

        local SMART_EVENTS = {
            { id = "serpent",    name = "Serpent",          flag = "auto_serpent",
              detect = function()
                  local areas = workspace:FindFirstChild("Areas")
                  return areas and areas:FindFirstChild("SerpentLocation")
              end },
            { id = "jack",       name = "Jack On Lantern",   flag = "auto_kill_jack_lantern", hunt = { "jack o lantern", "jack o' lantern" } },
            { id = "depthking",  name = "Depth King",        flag = "auto_kill_depth_king",
              detect = function()
                  return _G.VyrionDkDetect and _G.VyrionDkDetect() or nil
              end },
            { id = "kraken",     name = "Sea Boss Event",   flag = "seaevent",
              path = { "Monster", "Boss", "FuryTentacle" }, hunt = { "furytentacle", "fury tentacle" } },
            { id = "seamonster", name = "Sea Boss Event",   flag = "seaevent", hunt = {},
              detect = function()
                  local sea = workspace:FindFirstChild("SeaMonster")
                  if not sea then return nil end
                  for _, obj in ipairs(sea:GetChildren()) do
                      local lname = string.lower(obj.Name)
                      if not (string.find(lname, "galleon", 1, true) or string.find(lname, "galeon", 1, true)) then
                          local hum = obj:FindFirstChildOfClass("Humanoid")
                          if obj:IsA("Model") and (not hum or hum.Health > 0) then return obj end
                      end
                  end
                  return nil
              end },
            { id = "ship",       name = "Galleon",          flag = "ship", detect = findGalleonBoss },
            { id = "samurai",    name = "King Samurai",      flag = "auto_kill_king_samurai", hunt = { "king samurai" } },
            { id = "mother",     name = "Ms. Mother",        flag = "auto_kill_ms_mother",    hunt = { "ms. mother", "ms mother" } },
            { id = "pteranodon", name = "Pteranodon",       flag = "pteranodon", hunt = { "pteranodon" } },
            { id = "lord_saber", name = "Lord of Saber",    flag = "lord_saber", hunt = { "lord of saber", "lord saber" } },
            { id = "skhd",       name = "Sea King / Hydra", flag = "skhd",       path = { "SeaMonster", "SeaKing" }, hunt = { "sea king", "seaking", "hydra" } },
            { id = "gs",         name = "Ghost Ship",       flag = "gs",         path = { "GhostMonster", "Ghost Ship" }, hunt = { "ghost ship", "ghostship" } },
        }

        local smartPaused = false
        local smartSaved = {}     -- estado deseado de cada flag pausado
        local active = nil        -- { ev = evento, target = instancia }
        local smartStatusPara = nil

        -- Ruta exacta (p. ej. workspace.SeaMonster.SeaKing) antes de buscar por nombre.
        local function pathTarget(parts)
            local node = workspace
            for _, name in ipairs(parts) do
                node = node and node:FindFirstChild(name)
            end
            return node
        end

        local function isFlagOn(flag)
            local setting = _G.Setting and _G.Setting[flag]
            return type(setting) == "table" and setting[1] == true
        end

        local lastSmartStatusText = nil
        local function setSmartStatus(text)
            if not smartStatusPara or text == lastSmartStatusText then return end
            lastSmartStatusText = text
            pcall(function() smartStatusPara:Set(text) end)
        end

        -- Mientras está pausado, un toggle que el usuario cambia a mano solo
        -- actualiza el estado deseado (se aplica al reanudar), no reactiva el modo.
        local rawSet = __
        __ = function(flag, value)
            if smartPaused and PAUSE_SET[flag] then
                smartSaved[flag] = (value == true)
                return
            end
            return rawSet(flag, value)
        end

        -- Pausa todos los toggles de farm/eventos excepto el evento que dispara la pausa.
        local function pauseModes(exceptFlag)
            if smartPaused then return end
            smartPaused = true
            smartSaved = {}
            _G.VyrionSmartSaved = smartSaved
            for flag in pairs(PAUSE_SET) do
                if flag ~= exceptFlag then
                    local setting = _G.Setting and _G.Setting[flag]
                    if type(setting) == "table" and setting[1] == true then
                        smartSaved[flag] = true
                        setting[1] = false
                    end
                end
            end
            _G.m_b7 = false
            _G.m_b8 = false
            _G.__VyrionCurrentConquestFlag = nil
            pcall(function()
                local character = LocalPlayer.Character
                local root = character and character:FindFirstChild("HumanoidRootPart")
                if root then root.Anchored = false end
            end)
            if _G.VyrionSmartPauseFish then pcall(_G.VyrionSmartPauseFish, true) end
        end

        local function resumeModes()
            if not smartPaused then return end
            smartPaused = false
            for flag, desired in pairs(smartSaved) do
                _G.Setting[flag] = _G.Setting[flag] or { false }
                _G.Setting[flag][1] = desired == true
            end
            smartSaved = {}
            _G.VyrionSmartSaved = nil
            _G.m_b7 = isFlagOn("conquest")
            _G.m_b8 = isFlagOn("conquesthop")
            if _G.VyrionSmartPauseFish then pcall(_G.VyrionSmartPauseFish, false) end
        end

        -- Busca un modelo por nombre en Monster.Boss / Monster.Mon / Monster y en
        -- los hijos directos de Workspace (búsqueda superficial, barata).
        local function huntModel(keywords)
            local function scan(container)
                if not container then return nil end
                for _, child in ipairs(container:GetChildren()) do
                    if child:IsA("Model") then
                        local lname = string.lower(child.Name)
                        for _, kw in ipairs(keywords) do
                            if string.find(lname, kw, 1, true) then
                                local hum = child:FindFirstChildOfClass("Humanoid")
                                if not hum or hum.Health > 0 then return child end
                                break
                            end
                        end
                    end
                end
                return nil
            end
            local monster = workspace:FindFirstChild("Monster")
            if monster then
                local found = scan(monster:FindFirstChild("Boss"))
                    or scan(monster:FindFirstChild("Mon"))
                    or scan(monster)
                if found then return found end
            end
            return scan(workspace)
        end

        local function targetAlive(target)
            if not target or not target.Parent then return false end
            local hum = target:IsA("Model") and target:FindFirstChildOfClass("Humanoid")
            if hum and hum.Health <= 0 then return false end
            return true
        end

        local function scanEvents()
            for _, ev in ipairs(SMART_EVENTS) do
                if isFlagOn(ev.flag) then
                    local target = (ev.path and pathTarget(ev.path))
                        or (ev.hunt and huntModel(ev.hunt))
                        or (ev.detect and ev.detect())
                    if target and ev.id == "skhd" and not resolveSeaKingTargetPart(target) then
                        target = nil
                    end
                    -- Sea King sin objetivo vivo: mantener el evento mientras dure la
                    -- fase Sea King -> cofre (falsa muerte / cofre pendiente).
                    if not target and ev.id == "skhd" and _G.VyrionSkDetect then
                        target = _G.VyrionSkDetect()
                    end
                    -- El FuryTentacle muerto puede seguir en el Workspace unos segundos.
                    if target and (ev.id == "kraken" or ev.id == "jack") and not targetAlive(target) then
                        target = nil
                    end
                    if target then return ev, target end
                end
            end
            return nil, nil
        end

        -- Dungeon: DungeonUI en PlayerGui indica que el jugador está dentro de la raid.
        local function inDungeon()
            local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
            return pg ~= nil and pg:FindFirstChild("DungeonUI") ~= nil
        end

        -- Reinicio del personaje: Humanoid.Health = 0 y esperar el nuevo personaje.
        -- Devuelve true mientras el reinicio sigue en curso.
        local function stepDungeonReset(a)
            if not a.needsReset then return false end
            local char = LocalPlayer.Character
            if not a.resetChar then
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 then
                    a.resetChar = char
                    a.resetAt = os.clock()
                    hum.Health = 0
                end
            elseif (char and char ~= a.resetChar and char:FindFirstChild("HumanoidRootPart"))
                or os.clock() - a.resetAt > 15 then
                a.needsReset = false
            end
            return a.needsReset
        end

        local function startEvent(ev)
            pauseModes(ev.flag)
            active = { ev = ev, target = nil, needsReset = inDungeon() }
            _G.VyrionSmartEvent = ev.id
            notifyWithSound({
                Title    = "Vyrion Hub | Smart Farming",
                Content  = string.format("Spawned %s!", ev.name),
                Type     = "Success",
                Icon     = "zap",
                Duration = 5,
            })
        end

        local function endEvent()
            local name = active and active.ev.name or "Event"
            local endingId = active and active.ev.id
            if endingId == "ship" and _G.VyrionDisableGalleonFlight then
                pcall(_G.VyrionDisableGalleonFlight, LocalPlayer.Character)
                releaseFarmCharacter()
            end
            if endingId == "samurai" or endingId == "mother"
                or endingId == "jack" or endingId == "depthking" then
                _G.VyrionBossPriorityUntil = 0
                _G.VyrionFollowIsBoss = false
            end
            active = nil
            _G.VyrionSmartEvent = nil
            if endingId == "gs" and _G.VyrionCollectGhostChests then
                task.spawn(_G.VyrionCollectGhostChests)
            end
            if endingId == "skhd" then
                _G.VyrionSeaKingActive = false
                if not isFlagOn("skhd") then releaseFarmCharacter() end
            end
            if _G.VyrionSetSeaKingStatus and not isFlagOn("skhd") then
                _G.VyrionSetSeaKingStatus("Off")
            end
            resumeModes()
            notifyWithSound({
                Title    = "Vyrion Hub | Smart Farming",
                Content  = string.format("%s finished - resuming farm", name),
                Type     = "Info",
                Icon     = "play",
                Duration = 4,
            })
        end

        -- Runner genérico: se coloca sobre el objetivo y deja que el M1 y las
        -- skills (Settings) ataquen a _G.pos_skill.
        local function runHunt(target, eventId)
            local character = LocalPlayer.Character
            local root = getFarmRoot()
            if not character or not root then return end

            if eventId == "skhd" then
                local part = resolveSeaKingTargetPart(target)
                if part then
                    equipSelectedFarmTool()
                    applySeaKingOrbit(part, 0.1)
                    if _G.VyrionSetSeaKingStatus then
                        _G.VyrionSetSeaKingStatus("Attacking Sea King")
                    end
                end
                return
            end

            enableFarmHover(character)
            equipSelectedFarmTool()
            local part = target:FindFirstChild("HumanoidRootPart")
                or target.PrimaryPart
                or target:FindFirstChildWhichIsA("BasePart", true)
            if not part then return end
            if eventId == "ship" and _G.VyrionEnableGalleonFlight then
                pcall(_G.VyrionEnableGalleonFlight, character, part)
            end
            local isBoss = (eventId == "samurai" or eventId == "mother"
                or eventId == "jack" or eventId == "depthking")
            if isBoss then
                _G.VyrionBossPriorityUntil = os.clock() + 0.4
                _G.VyrionBossPos = part.CFrame
                _G.VyrionFollowIsBoss = true
                _G.VyrionBossCall = true
            end
            farmTp90(farmAboveCFrame(part))
            if isBoss then _G.VyrionBossCall = false end
            _G.pos_skill = part.CFrame
        end

        ConfigFarm:Toggle({
            Title    = "Smart Afk Farming Mode",
            Flag     = "smart_afk_farming",
            Default  = _("smart_afk_farming") == true,
            Callback = function(value)
                __("smart_afk_farming", value == true)
                if value then
                    setSmartStatus("Smart Farming | Watching for bosses/events...")
                else
                    if active then endEvent() end
                    setSmartStatus("Smart Farming | Off")
                end
            end,
        })

        smartStatusPara = ConfigFarm:Paragraph({
            Name    = "Status Smart Farming",
            Content = isFlagOn("smart_afk_farming")
                and "Smart Farming | Watching for bosses/events..."
                or "Smart Farming | Off",
        })

        task.spawn(function()
            local lastScan = 0
            while _G.VyrionSmartToken == smartToken do
                task.wait(0.1)
                local ok, err = pcall(function()
                    if not isFlagOn("smart_afk_farming") then
                        if active then endEvent() end
                        return
                    end

                    local now = os.clock()
                    if now - lastScan >= 0.5 or (active and not targetAlive(active.target)) then
                        lastScan = now
                        local ev, target = scanEvents()
                        if ev then
                            if not active or active.ev ~= ev then startEvent(ev) end
                            active.target = target
                        elseif active then
                            endEvent()
                        end
                    end

                    if active and active.needsReset then
                        stepDungeonReset(active)
                        setSmartStatus("Smart Farming | Resetting character (dungeon)")
                    elseif active then
                        -- Reafirma la pausa por si algo reactivó un modo (sin tocar el evento).
                        for flag in pairs(PAUSE_SET) do
                            local setting = _G.Setting and _G.Setting[flag]
                            if flag ~= active.ev.flag and type(setting) == "table" and setting[1] == true then
                                smartSaved[flag] = true
                                setting[1] = false
                            end
                        end
                        _G.m_b7, _G.m_b8 = false, false
                        if active.ev.id == "skhd" and _G.VyrionSkTick then
                            -- Sea King completo (ataque -> cofre con anti-empuje -> vigilar) en su tick.
                            _G.VyrionSkTick(0.1)
                        elseif active.ev.id == "depthking" then
                            -- Depth King completo (boss + cofre + espera en el Gate) lo lleva el tick del DK.
                            _G.VyrionDkTick(0.1)
                        elseif active.target and (active.ev.hunt or active.ev.id == "ship") then
                            runHunt(active.target, active.ev.id)
                        end
                        setSmartStatus(string.format("Smart Farming | Priority: %s", active.ev.name))
                    else
                        setSmartStatus("Smart Farming | Watching for bosses/events...")
                    end
                end)
                if not ok then warn("[Vyrion SmartFarming] " .. tostring(err)) end
            end
        end)
    end

    -- ── OTHER CONFIGURATIONS (SubTab) ────────────────────
    local Other = Settings:SubTab({ Title = "Other configurations", Icon = "settings-2" })

    -- THEME
    Other:Section("THEME")

    local allThemes = {
        "Vyrion", "Noir",
        -- Dos colores
        "Eclipse", "Candy", "Cosmos", "Inferno", "Lagoon", "Lavender", "Neon",
        "Venom", "IceFire", "Jade", "Royal", "Peach",
        -- Sin Accent2
        "Midnight", "Ocean", "Rose", "Emerald", "Amber", "Mono",
        "Nebula", "Synthwave", "Sakura", "Velvet", "Crimson", "Sunset",
        "Gold", "Cyber", "Toxic", "Matcha", "Aurora", "Frost", "Abyss",
        -- Seasonal
        "Halloween", "Haunted", "Christmas", "Valentine", "Lunar", "Tropical",
        "Dracula", "Coffee",
    }

    Other:Dropdown({
        Title    = "Theme",
        Flag     = "st_theme",
        Default  = _("st_theme") or "Noir",
        Options  = allThemes,
        Searchable = true,
        Callback = function(value)
            __("st_theme", value)
            pcall(function()
                VyrionUI:SetTheme(value, true)
            end)
            notifyWithSound({
                Title    = "Vyrion Hub | Settings",
                Content  = "Theme: " .. tostring(value),
                Type     = "Info",
                Icon     = "palette",
                Duration = 3,
            })
        end,
    })

    -- NOTIFICATIONS
    Other:Section("NOTIFICATIONS")

    Other:Toggle({
        Title    = "Notification Sound",
        Flag     = "st_notify_sound",
        Default  = _("st_notify_sound") ~= false,
        Callback = function(value)
            __("st_notify_sound", value)
        end,
    })

    Other:Toggle({
        Title    = "Mission Change Notifications",
        Flag     = "st_notify_mission",
        Default  = _("st_notify_mission") ~= false,
        Callback = function(value)
            __("st_notify_mission", value)
        end,
    })

    -- CONNECTION
    Other:Section("CONNECTION")

    Other:Toggle({
        Title    = "Auto Reconnect",
        Flag     = "auto_reconnect",
        Default  = _("auto_reconnect") == true,
        Callback = function(value)
            __("auto_reconnect", value)
            notifyWithSound({
                Title    = "Vyrion Hub | Settings",
                Content  = value and "Auto Reconnect enabled." or "Auto Reconnect disabled.",
                Type     = value and "Success" or "Warning",
                Icon     = "wifi",
                Duration = 3,
            })
        end,
    })

    -- PERFORMANCE
    Other:Section("PERFORMANCE")

    Other:Slider({
        Title     = "Task Delay (seconds)",
        Flag      = "st_task_delay",
        Default   = _("st_task_delay") or 0.1,
        Min       = 0.05,
        Max       = 1.0,
        Increment = 0.05,
        Suffix    = "s",
        Callback  = function(value)
            __("st_task_delay", value)
        end,
    })

    -- ISLANDS (AFK): elimina los hijos de workspace.Island y/o les quita las texturas.
    -- Los nombres escritos en "Keep islands" no se borran.
    Other:Section("ISLANDS (AFK)")

    local islandKeepNames = {}
    local function parseKeepList(text)
        local out = {}
        for name in string.gmatch(tostring(text or ""), "[^,]+") do
            local clean = name:gsub("^%s+", ""):gsub("%s+$", "")
            if clean ~= "" then out[clean] = true end
        end
        return out
    end

    Other:Input({
        Title       = "Keep islands (comma separated)",
        Placeholder = "Ej: Legacy Island1, Starter Island",
        Default     = "",
        Callback    = function(value)
            islandKeepNames = parseKeepList(value)
        end,
    })

    -- Plastilina: BaseParts a SmoothPlastic y sin Decal/Texture/SurfaceAppearance.
    local function plasticizeIslands(folder)
        for _, d in ipairs(folder:GetDescendants()) do
            if d:IsA("Decal") or d:IsA("Texture") or d:IsA("SurfaceAppearance") then
                pcall(function() d:Destroy() end)
            elseif d:IsA("BasePart") then
                pcall(function()
                    d.Material = Enum.Material.SmoothPlastic
                    d.TextureID = ""
                end)
            end
        end
    end

    -- Borra hijos de workspace.Island que no estén en la lista de conservar.
    local function removeIslandChildren(folder)
        local removed = 0
        for _, child in ipairs(folder:GetChildren()) do
            if not islandKeepNames[child.Name] then
                if pcall(function() child:Destroy() end) then removed = removed + 1 end
            end
        end
        return removed
    end

    local islandRemoveOn = false
    local islandPlasticOn = false

    Other:Toggle({
        Title    = "Remove Islands",
        Flag     = "remove_islands",
        Default  = _("remove_islands") == true,
        Callback = function(value)
            __("remove_islands", value)
            islandRemoveOn = value == true
        end,
    })

    Other:Toggle({
        Title    = "Low Terrain (plasticine islands)",
        Flag     = "island_plastic",
        Default  = _("island_plastic") == true,
        Callback = function(value)
            __("island_plastic", value)
            islandPlasticOn = value == true
        end,
    })

    -- Bucle: revisa cada 2 s porque las islas pueden volver a cargarse (streaming).
    islandRemoveOn = _("remove_islands") == true
    islandPlasticOn = _("island_plastic") == true
    task.spawn(function()
        while true do
            task.wait(2)
            local folder = workspace:FindFirstChild("Island")
            if folder then
                if islandRemoveOn then removeIslandChildren(folder) end
                if islandPlasticOn then plasticizeIslands(folder) end
            end
        end
    end)

    -- ANTILAG
    -- Reduces the effects / Clear All Effects actúan sobre workspace.Effects.
    -- Auto Fish (detección de captura) y Dungeon (bolas/gravedad/warning)
    -- LEEN workspace.Effects, así que mientras alguno esté activo "Clear All
    -- Effects" no borra nada (solo reduce) para no romperlos.
    Other:Section("ANTILAG")

    do
        local Lighting = game:GetService("Lighting")
        local Terrain  = workspace:FindFirstChildOfClass("Terrain")

        local function getEffects()
            return workspace:FindFirstChild("Effects")
        end

        local function clearProtected()
            return _("auto_fish") == true or _("dungeon2") == true
        end

        local function antilagNotify(text, kind)
            pcall(function()
                notifyWithSound({
                    Title    = "Vyrion Hub | Antilag",
                    Content  = text,
                    Type     = kind or "Success",
                    Icon     = "zap",
                    Duration = 3,
                })
            end)
        end

        -- ── Reduce the effects ───────────────────────────────────────────
        -- Apaga partículas, trails, beams, humo/fuego y luces (no destruye).
        local REDUCE_CLASSES = {
            ParticleEmitter = true, Trail = true, Beam = true, Smoke = true,
            Fire = true, Sparkles = true, PointLight = true, SpotLight = true,
            SurfaceLight = true,
        }
        local reduceOrig = setmetatable({}, { __mode = "k" })

        local function reduceInstance(inst)
            if REDUCE_CLASSES[inst.ClassName] and reduceOrig[inst] == nil then
                reduceOrig[inst] = inst.Enabled
                inst.Enabled = false
            end
        end

        local function reduceAll()
            local folder = getEffects()
            if folder then
                for _i, d in ipairs(folder:GetDescendants()) do
                    pcall(reduceInstance, d)
                end
            end
            -- Auras de personajes (Buso/Ken, etc.): partículas, trails y luces.
            local chars = workspace:FindFirstChild("PlayerCharacters")
            if chars then
                for _i, d in ipairs(chars:GetDescendants()) do
                    pcall(reduceInstance, d)
                end
            end
        end

        local function restoreReduced()
            for inst, was in pairs(reduceOrig) do
                if inst.Parent then
                    pcall(function() inst.Enabled = was end)
                end
                reduceOrig[inst] = nil
            end
        end

        -- ── Clear All Effects ────────────────────────────────────────────
        local function clearAll()
            local folder = getEffects()
            if not folder then return end
            for _i, child in ipairs(folder:GetChildren()) do
                pcall(function() child:Destroy() end)
            end
        end

        -- Watchdog anti-lag del farm: los VFX de las skills se acumulan en
        -- workspace.Effects y el FPS cae poco a poco. Mientras un farm general
        -- está activo, si hay demasiados hijos se borran los más viejos.
        -- No actúa con Auto Fish / Dungeon activos (leen esa carpeta).
        local EFFECTS_CAP = 120
        task.spawn(function()
            while task.wait(2) do
                pcall(function()
                    if not isGeneralFarmModeActive() or clearProtected() then return end
                    local folder = getEffects()
                    if not folder then return end
                    local kids = folder:GetChildren()
                    for i = 1, #kids - EFFECTS_CAP do
                        pcall(function() kids[i]:Destroy() end)
                    end
                end)
            end
        end)

        -- Vigila workspace.Effects (por si el juego recrea la carpeta).
        local boundFolder, connAdded, connChild = nil, nil, nil
        local boundChars, connChars = nil, nil

        local function onDescendant(d)
            if _("antilag_clear") == true and not clearProtected() then
                return -- el hijo raíz se borra desde ChildAdded
            end
            if _("antilag_reduce") == true or _("antilag_clear") == true then
                pcall(reduceInstance, d)
            end
        end

        local function onChild(child)
            if _("antilag_clear") == true and not clearProtected() then
                task.defer(function()
                    if child.Parent then pcall(function() child:Destroy() end) end
                end)
            end
        end

        task.spawn(function()
            while task.wait(1) do
                local chars = workspace:FindFirstChild("PlayerCharacters")
                if chars ~= boundChars then
                    if connChars then connChars:Disconnect(); connChars = nil end
                    boundChars = chars
                    if chars then
                        connChars = chars.DescendantAdded:Connect(function(d)
                            if _("antilag_reduce") == true or _("antilag_clear") == true then
                                pcall(reduceInstance, d)
                            end
                        end)
                    end
                end
                local folder = getEffects()
                if folder ~= boundFolder then
                    if connAdded then connAdded:Disconnect(); connAdded = nil end
                    if connChild then connChild:Disconnect(); connChild = nil end
                    boundFolder = folder
                    if folder then
                        connAdded = folder.DescendantAdded:Connect(onDescendant)
                        connChild = folder.ChildAdded:Connect(onChild)
                        if _("antilag_clear") == true and not clearProtected() then
                            pcall(clearAll)
                        elseif _("antilag_reduce") == true then
                            pcall(reduceAll)
                        end
                    end
                end
            end
        end)

        -- ── Set the map to Low graphics ──────────────────────────────────
        local lowParts   = setmetatable({}, { __mode = "k" })
        local lowPost    = setmetatable({}, { __mode = "k" })
        local lowState   = nil   -- valores originales de Lighting / agua / calidad
        local lowToken   = 0     -- invalida barridos en curso al apagar
        local lowConn    = nil

        local function isMapPart(p)
            if not p:IsA("BasePart") or p:IsA("Terrain") then return false end
            local eff = getEffects()
            if eff and p:IsDescendantOf(eff) then return false end
            -- No tocar personajes/mobs (modelos con Humanoid).
            local model = p:FindFirstAncestorOfClass("Model")
            while model do
                if model:FindFirstChildOfClass("Humanoid") then return false end
                model = model:FindFirstAncestorOfClass("Model")
            end
            return true
        end

        -- Partes "brillantes" (lava, fuego, neon...) se ocultan por completo.
        -- Se ponen invisibles en vez de destruirse para no quitar suelos/puentes
        -- y poder restaurarlas al apagar el toggle.
        local GLOW_MATERIALS = {
            [Enum.Material.Neon]        = true,
            [Enum.Material.ForceField]  = true,
            [Enum.Material.CrackedLava] = true,
        }
        local GLOW_NAMES = { "lava", "magma", "fire", "flame", "ember", "glow" }

        local function isGlowPart(p)
            if GLOW_MATERIALS[p.Material] then return true end
            local n = string.lower(p.Name)
            for _i, k in ipairs(GLOW_NAMES) do
                if string.find(n, k, 1, true) then return true end
            end
            return false
        end

        local LOW_FX = {
            ParticleEmitter = true, Fire = true, Smoke = true, Sparkles = true,
            Beam = true, Trail = true, PointLight = true, SpotLight = true,
            SurfaceLight = true,
        }
        local lowFx = setmetatable({}, { __mode = "k" })

        local function lowFxItem(o)
            if lowFx[o] ~= nil then return end
            local eff = getEffects()
            if eff and o:IsDescendantOf(eff) then return end
            local model = o:FindFirstAncestorOfClass("Model")
            while model do
                if model:FindFirstChildOfClass("Humanoid") then return end
                model = model:FindFirstAncestorOfClass("Model")
            end
            lowFx[o] = o.Enabled
            o.Enabled = false
        end

        local function lowPart(p)
            if lowParts[p] ~= nil or not isMapPart(p) then return end
            lowParts[p] = { p.Material, p.Reflectance, p.CastShadow, p.Transparency }
            if isGlowPart(p) then
                p.Transparency = 1
            end
            p.Material    = Enum.Material.SmoothPlastic
            p.Reflectance = 0
            p.CastShadow  = false
        end

        local function lowItem(d)
            if LOW_FX[d.ClassName] then
                lowFxItem(d)
            elseif d:IsA("BasePart") then
                lowPart(d)
            end
        end

        local function lowPostEffects()
            local containers = { Lighting, workspace.CurrentCamera }
            for _i, c in ipairs(containers) do
                if c then
                    for _j, e in ipairs(c:GetChildren()) do
                        if e:IsA("PostEffect") and not e:IsA("ColorCorrectionEffect")
                            and lowPost[e] == nil then
                            lowPost[e] = e.Enabled
                            e.Enabled = false
                        end
                    end
                end
            end
        end

        local function enableLow()
            lowToken += 1
            local myToken = lowToken

            if not lowState then
                lowState = {
                    GlobalShadows = Lighting.GlobalShadows,
                    quality = nil,
                }
                pcall(function() lowState.quality = settings().Rendering.QualityLevel end)
                if Terrain then
                    lowState.WaterWaveSize     = Terrain.WaterWaveSize
                    lowState.WaterWaveSpeed    = Terrain.WaterWaveSpeed
                    lowState.WaterReflectance  = Terrain.WaterReflectance
                end
            end

            pcall(function() Lighting.GlobalShadows = false end)
            pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
            if Terrain then
                pcall(function()
                    Terrain.WaterWaveSize    = 0
                    Terrain.WaterWaveSpeed   = 0
                    Terrain.WaterReflectance = 0
                end)
            end
            pcall(lowPostEffects)

            -- Partes que se carguen después (streaming).
            if lowConn then lowConn:Disconnect() end
            lowConn = workspace.DescendantAdded:Connect(function(d)
                if _("antilag_lowgfx") == true then
                    pcall(lowItem, d)
                end
            end)

            -- Barrido del mapa en trozos para no congelar el juego.
            task.spawn(function()
                local all = workspace:GetDescendants()
                for i = 1, #all do
                    if myToken ~= lowToken then return end
                    local d = all[i]
                    pcall(lowItem, d)
                    if i % 400 == 0 then task.wait() end
                end
            end)
        end

        local function disableLow()
            lowToken += 1
            local myToken = lowToken
            if lowConn then lowConn:Disconnect(); lowConn = nil end

            if lowState then
                pcall(function() Lighting.GlobalShadows = lowState.GlobalShadows end)
                if lowState.quality then
                    pcall(function() settings().Rendering.QualityLevel = lowState.quality end)
                end
                if Terrain and lowState.WaterWaveSize ~= nil then
                    pcall(function()
                        Terrain.WaterWaveSize    = lowState.WaterWaveSize
                        Terrain.WaterWaveSpeed   = lowState.WaterWaveSpeed
                        Terrain.WaterReflectance = lowState.WaterReflectance
                    end)
                end
                lowState = nil
            end

            for e, was in pairs(lowPost) do
                if e.Parent then pcall(function() e.Enabled = was end) end
                lowPost[e] = nil
            end

            for fx, was in pairs(lowFx) do
                if fx.Parent then pcall(function() fx.Enabled = was end) end
                lowFx[fx] = nil
            end

            task.spawn(function()
                local n = 0
                for p, o in pairs(lowParts) do
                    if myToken ~= lowToken then return end
                    if p.Parent then
                        pcall(function()
                            p.Material    = o[1]
                            p.Reflectance = o[2]
                            p.CastShadow  = o[3]
                            p.Transparency = o[4] or p.Transparency
                        end)
                    end
                    lowParts[p] = nil
                    n += 1
                    if n % 400 == 0 then task.wait() end
                end
            end)
        end

        -- ── Toggles ──────────────────────────────────────────────────────
        Other:Toggle({
            Title    = "Reduces the effects",
            Flag     = "antilag_reduce",
            Default  = _("antilag_reduce") == true,
            Callback = function(value)
                __("antilag_reduce", value)
                if value then
                    pcall(reduceAll)
                elseif _("antilag_clear") ~= true then
                    restoreReduced()
                end
            end,
        })

        Other:Toggle({
            Title    = "Clear All Effects",
            Flag     = "antilag_clear",
            Default  = _("antilag_clear") == true,
            Callback = function(value)
                __("antilag_clear", value)
                if value then
                    if clearProtected() then
                        pcall(reduceAll)
                        antilagNotify("Auto Fish/Dungeon use workspace.Effects, so effects are only reduced while they are active.", "Warning")
                    else
                        pcall(clearAll)
                    end
                elseif _("antilag_reduce") ~= true then
                    restoreReduced()
                end
            end,
        })

        Other:Toggle({
            Title    = "Set the map to Low graphics",
            Flag     = "antilag_lowgfx",
            Default  = _("antilag_lowgfx") == true,
            Callback = function(value)
                __("antilag_lowgfx", value)
                if value then
                    enableLow()
                else
                    disableLow()
                end
            end,
        })

        -- Si venían activados desde la config guardada, aplicarlos al cargar.
        task.defer(function()
            if _("antilag_lowgfx") == true then pcall(enableLow) end
        end)
    end


        -- ── VISUAL OPTIMIZATION ──────────────────────────────────────────
        -- Todo es local: no destruye personajes ni cambia el estado del servidor.
        local Players = game:GetService("Players")
        local LocalPlayer = Players.LocalPlayer
        local RunService = game:GetService("RunService")
        local visualRunning = true

        -- Guarda valores originales para restaurarlos al desactivar cada opción.
        local hiddenParts = {
            localPlayer = setmetatable({}, { __mode = "k" }),
            others = setmetatable({}, { __mode = "k" }),
        }
        local hiddenImages = {
            localPlayer = setmetatable({}, { __mode = "k" }),
            others = setmetatable({}, { __mode = "k" }),
        }
        local hiddenNpcVisuals = setmetatable({}, { __mode = "k" })
        local hiddenPostFx = setmetatable({}, { __mode = "k" })
        local npcAnimConnections = setmetatable({}, { __mode = "k" })

        local function isCharacterModel(model)
            return model and model:IsA("Model") and model:FindFirstChildOfClass("Humanoid") ~= nil
        end

        local function setCharacterHidden(character, hidden)
            if not character then return end
            local scope = (character == LocalPlayer.Character) and "localPlayer" or "others"
            local partStates = hiddenParts[scope]
            local imageStates = hiddenImages[scope]
            for _, obj in ipairs(character:GetDescendants()) do
                if obj:IsA("BasePart") then
                    if hidden then
                        if partStates[obj] == nil then partStates[obj] = obj.LocalTransparencyModifier end
                        obj.LocalTransparencyModifier = 1
                    elseif partStates[obj] ~= nil then
                        pcall(function() obj.LocalTransparencyModifier = partStates[obj] end)
                        partStates[obj] = nil
                    end
                elseif obj:IsA("Decal") or obj:IsA("Texture") then
                    if hidden then
                        if imageStates[obj] == nil then imageStates[obj] = obj.Transparency end
                        obj.Transparency = 1
                    elseif imageStates[obj] ~= nil then
                        pcall(function() obj.Transparency = imageStates[obj] end)
                        imageStates[obj] = nil
                    end
                end
            end
        end

        local function setPlayersHidden(includeLocal, hidden)
            for _, player in ipairs(Players:GetPlayers()) do
                if includeLocal or player ~= LocalPlayer then
                    if player.Character then
                        setCharacterHidden(player.Character, hidden)
                    end
                end
            end
        end

        local function isNpcModel(model)
            if not isCharacterModel(model) then return false end
            for _, player in ipairs(Players:GetPlayers()) do
                if player.Character == model then return false end
            end
            return true
        end

        local function setNpcAppearanceHidden(hidden)
            for _, obj in ipairs(workspace:GetDescendants()) do
                if obj:IsA("Model") and isNpcModel(obj) then
                    for _, item in ipairs(obj:GetDescendants()) do
                        if item:IsA("Decal") or item:IsA("Texture") or item:IsA("SurfaceAppearance") then
                            if hidden then
                                if hiddenNpcVisuals[item] == nil then
                                    if item:IsA("SurfaceAppearance") then
                                        hiddenNpcVisuals[item] = {
                                            "SurfaceAppearance",
                                            item.ColorMap, item.NormalMap,
                                            item.RoughnessMap, item.MetalnessMap,
                                        }
                                        item.ColorMap = ""
                                        item.NormalMap = ""
                                        item.RoughnessMap = ""
                                        item.MetalnessMap = ""
                                    elseif item:IsA("Decal") or item:IsA("Texture") then
                                        hiddenNpcVisuals[item] = { "Transparency", item.Transparency }
                                        item.Transparency = 1
                                    end
                                end
                            elseif hiddenNpcVisuals[item] ~= nil then
                                local saved = hiddenNpcVisuals[item]
                                pcall(function()
                                    if saved[1] == "SurfaceAppearance" then
                                        item.ColorMap = saved[2]
                                        item.NormalMap = saved[3]
                                        item.RoughnessMap = saved[4]
                                        item.MetalnessMap = saved[5]
                                    else
                                        item[saved[1]] = saved[2]
                                    end
                                end)
                                hiddenNpcVisuals[item] = nil
                            end
                        end
                    end
                end
            end
        end

        local function setBlurHidden(hidden)
            local camera = workspace.CurrentCamera
            local containers = { game:GetService("Lighting"), camera }
            for _, container in ipairs(containers) do
                if container then
                    for _, effect in ipairs(container:GetChildren()) do
                        if effect:IsA("BlurEffect") then
                            if hidden then
                                if hiddenPostFx[effect] == nil then
                                    hiddenPostFx[effect] = effect.Enabled
                                end
                                effect.Enabled = false
                            elseif hiddenPostFx[effect] ~= nil then
                                pcall(function() effect.Enabled = hiddenPostFx[effect] end)
                                hiddenPostFx[effect] = nil
                            end
                        end
                    end
                end
            end
        end

        local function stopNpcAnimations()
            for _, obj in ipairs(workspace:GetDescendants()) do
                if obj:IsA("Model") and isNpcModel(obj) then
                    local humanoid = obj:FindFirstChildOfClass("Humanoid")
                    local animator = humanoid and humanoid:FindFirstChildOfClass("Animator")
                    if animator then
                        for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                            pcall(function() track:Stop(0) end)
                        end
                    end
                end
            end
        end

        local function restoreNpcVisuals()
            for item, saved in pairs(hiddenNpcVisuals) do
                if item.Parent then
                    pcall(function() item[saved[1]] = saved[2] end)
                end
                hiddenNpcVisuals[item] = nil
            end
        end

        Other:Toggle({
            Title = "Hide NPC Appearance",
            Flag = "antilag_hide_npc",
            Default = _("antilag_hide_npc") == true,
            Callback = function(value)
                __("antilag_hide_npc", value)
                if value then setNpcAppearanceHidden(true) else restoreNpcVisuals() end
            end,
        })

        Other:Toggle({
            Title = "Disable NPC Animations",
            Flag = "antilag_npc_animations",
            Default = _("antilag_npc_animations") == true,
            Callback = function(value)
                __("antilag_npc_animations", value)
                if value then stopNpcAnimations() end
            end,
        })

        Other:Toggle({
            Title = "Hide Other Players",
            Flag = "antilag_hide_players",
            Default = _("antilag_hide_players") == true,
            Callback = function(value)
                __("antilag_hide_players", value)
                setPlayersHidden(false, value)
            end,
        })

        Other:Toggle({
            Title = "Hide Local Character",
            Flag = "antilag_hide_local",
            Default = _("antilag_hide_local") == true,
            Callback = function(value)
                __("antilag_hide_local", value)
                if LocalPlayer.Character then
                    setCharacterHidden(LocalPlayer.Character, value)
                end
            end,
        })

        Other:Toggle({
            Title = "Disable Blur",
            Flag = "antilag_disable_blur",
            Default = _("antilag_disable_blur") == true,
            Callback = function(value)
                __("antilag_disable_blur", value)
                setBlurHidden(value)
            end,
        })

        -- Reaplica a personajes nuevos y a objetos que se carguen por streaming.
        local function bindPlayerCharacter(player)
            player.CharacterAdded:Connect(function(character)
                task.wait(0.5)
                if player == LocalPlayer and _("antilag_hide_local") == true then
                    setCharacterHidden(character, true)
                elseif player ~= LocalPlayer and _("antilag_hide_players") == true then
                    setCharacterHidden(character, true)
                end
            end)
        end
        for _, player in ipairs(Players:GetPlayers()) do bindPlayerCharacter(player) end
        Players.PlayerAdded:Connect(bindPlayerCharacter)

        task.spawn(function()
            while task.wait(2) do
                if _("antilag_hide_npc") == true then
                    pcall(setNpcAppearanceHidden, true)
                end
                if _("antilag_npc_animations") == true then
                    pcall(stopNpcAnimations)
                end
                if _("antilag_disable_blur") == true then
                    pcall(setBlurHidden, true)
                end
            end
        end)

        task.defer(function()
            if _("antilag_hide_npc") == true then pcall(setNpcAppearanceHidden, true) end
            if _("antilag_npc_animations") == true then pcall(stopNpcAnimations) end
            if _("antilag_hide_players") == true then setPlayersHidden(false, true) end
            if _("antilag_hide_local") == true and LocalPlayer.Character then
                setCharacterHidden(LocalPlayer.Character, true)
            end
            if _("antilag_disable_blur") == true then pcall(setBlurHidden, true) end
        end)

    -- ABOUT
    Other:Section("ABOUT")

    Other:Button({
        Title    = "Reset All Settings",
        Callback = function()
            _G.Setting = {
                auto_farm          = { false, "m_b2" },
                auto_kill_mob_near = { false, "m_b6" },
                auto_kill_all_boss = { false, "m_b9" },
                farm_kill_all_boss = { false, "m_b9" },
                main_tool          = { "Mele", "m_b1" },
                mobdis             = { false, "m_b3" },
                distancemob        = { 200,   "m_b4" },
                distance           = { 8,     "m_b5" },
                farm_distance      = { 9,     "farm_distance" },
                conquest           = { false, "m_b7" },
                conquesthop        = { false, "m_b8" },
                auto_reconnect     = { false, "st_b12" },
                material           = { "Material : Select", "ib_b1" },
                farmmaterial       = { false, "ib_mb" },
                auto_farm_candies  = { false, "ib_candy" },
                dungeon_select     = { "Normal", "d_b1" },
                dungeon2           = { false, "d_b3" },
                dungeon1           = { false, "dungeon1" },
                dodgev2            = { false, "d_b4" },
                lowheath           = { 50 },
                auto_fish          = { false, "fish_b1" },
                fish_cframe        = { nil,   "fish_cf" },
                auto_serpent       = { false, "f_b4" },
                serpent_sword      = { "" },
                smart_afk_farming  = { false, "smart_afk_farming" },
                stat_melee         = { false, "stat_melee" },
                stat_defense       = { false, "stat_defense" },
                stat_sword         = { false, "stat_sword" },
                stat_fruit         = { false, "stat_fruit" },
                auto_buso          = { false, "auto_buso" },
                auto_ken           = { false, "auto_ken" },
                hide_game_notifs   = { false, "hide_game_notifs" },
                auto_skull_king    = { false, "auto_skull_king" },
                auto_kill_king_samurai = { false, "auto_kill_king_samurai" },
                auto_kill_ms_mother = { false, "auto_kill_ms_mother" },
                auto_kill_depth_king = { false, "auto_kill_depth_king" },
                auto_kill_jack_lantern = { false, "auto_kill_jack_lantern" },
                auto_second_sea    = { false, "auto_second_sea" },
                auto_third_sea     = { false, "auto_third_sea" },
                auto_farm_dragon   = { false, "auto_farm_dragon" },
                dragon_orb_required = { 10, "dragon_orb_required" },
                st_theme           = { "Noir" },
                st_notify_sound    = { true },
                st_notify_mission  = { true },
                st_task_delay      = { 0.1 },
                antilag_reduce     = { false, "antilag_reduce" },
                antilag_clear      = { false, "antilag_clear" },
                antilag_lowgfx     = { false, "antilag_lowgfx" },
            }
            pcall(function() VyrionUI:SetTheme("Noir", true) end)
            notifyWithSound({
                Title    = "Vyrion Hub | Settings",
                Content  = "All settings have been reset.",
                Type     = "Warning",
                Icon     = "refresh-cw",
                Duration = 4,
            })
        end,
    })

    Other:Label({ Title = "Vyrion Hub — VyrionUI v5" })
    Other:Label({ Title = "github.com/vyrionUi/VyrionUI.luau" })
end

--========================================================--
-- ANTI AFK: Roblox desconecta tras ~20 min sin input (evento Idled).
-- Además envía un clic derecho virtual cada 60 s para que el servidor
-- vea actividad aunque no toques la pantalla.
--========================================================--
do
    local VirtualUser = game:GetService("VirtualUser")
    local LP = game:GetService("Players").LocalPlayer

    local function antiAfkPulse()
        pcall(function()
            local cam = workspace.CurrentCamera
            local cf = cam and cam.CFrame or CFrame.new()
            VirtualUser:CaptureController()
            VirtualUser:Button2Down(Vector2.new(0, 0), cf)
            task.wait(0.1)
            VirtualUser:Button2Up(Vector2.new(0, 0), cf)
        end)
    end

    LP.Idled:Connect(function()
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
        antiAfkPulse()
    end)

    task.spawn(function()
        while true do
            task.wait(60)
            antiAfkPulse()
        end
    end)
end
