# K4MB1 Shells Support & Offsets // Work in Progress
<img src="https://dunb17ur4ymx4.cloudfront.net/webstore/logos/fa9611648b052d7cb37b45e4e69ed66c85620451.png" alt="K4MB1" width="200"/>

We currently support all 124 shells from K4MB1 and have preconfigured the offsets for our housing script!
### Contributor
- [ComplexZA](github.com/complexza)

## Installation Instructions

1. Make sure you have downloaded the shells from Keymaster and added have them to your server resources.
2. Copy the required shell info that you need into `ps-housing/shared/config.lua` Around Line 117 under Config.Shells.

## Config Info

```lua
    ["Standard Motel"] = {
        label = "Standard Motel",
        hash = `standardmotel_shell`,
        doorOffset = { x = -0.5, y = -2.3, z = 0.0, h = 90.0, width = 1.5 },
        stash = {
            maxweight = 100000, 
            slots = 12,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712181017460736/motel.webp",
                label = "Motel",
            },
        }
    },

    ["Modern Hotel"] = {
        label = "Modern Hotel",
        hash = `modernhotel_shell`,
        doorOffset = { x = 4.98, y = 4.35, z = 0.0, h = 179.79, width = 2.0 },
        stash = {
            maxweight = 150000, 
            slots = 20,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712459691208704/angle_1.webp",
                label = "Angle 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712460110643210/angle_2.webp",
                label = "Angle 2",
            },
        }
    },

    ["Apartment Furnished"] = {
        label = "Apartment Furnished",
        hash = `furnitured_midapart`,
        doorOffset = { x = 1.44, y = -10.25, z = 0.0, h = 0.0, width = 1.5  },
        stash = {
            maxweight = 200000, 
            slots = 25,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712598019354684/bathroom.webp",
                label = "Bathroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712598409420850/Bedroom.webp",
                label = "Bedroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712598807887942/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712599185371146/Kitchen_and_Dining.webp",
                label = "Kitchen and Dining",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712599629963366/living_room_1.webp",
                label = "Living Room Angle 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712599982293022/living_room_2.webp",
                label = "Living Room Angle 2",
            },
        },
    },

    ["Apartment Unfurnished"] = {
        label = "Apartment Unfurnished",
        hash = `shell_v16mid`,
        doorOffset = { x = 1.34, y = -14.36, z = -0.5, h = 354.08, width = 1.5  },
        stash = {
            maxweight = 200000, 
            slots = 25,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712919412088955/bathroom.webp",
                label = "Bathroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712919735054417/bedroom.webp",
                label = "Bedroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712920083189770/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712920464859257/kitchen.webp",
                label = "Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101712920846544907/livingroom.webp",
                label = "Living Room",
            },
        },
    },

    ["Apartment 2 Unfurnished"] = {
        label = "Apartment 2 Unfurnished",
        hash = `shell_v16low`,
        doorOffset = { x = 4.69, y = -6.5, z = -1.0, h = 358.50, width = 1.5  },
        stash = {
            maxweight = 200000, 
            slots = 25,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713104288612384/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713104926154853/kitchen.webp",
                label = "Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713105333006357/livingroom.webp",
                label = "Living Room",
            },
        },
    },

    ["Garage"] = {
        label = "Garage",
        hash = `shell_garagem`,
        doorOffset = { x = 14.0, y = 1.7, z = -0.76, h = 88.49, width = 2.0  },
        stash = {
            maxweight = 500000, 
            slots = 50,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713200220745748/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713200677933126/garage.webp",
                label = "Garage",
            },
        },
    },

    ["Office"] = {
        label = "Office",
        hash = `shell_office1`,
        doorOffset = { x = 1.2, y = 4.90, z = -0.73, h = 180.0, width = 2.0  },
        stash = {
            maxweight = 250000, 
            slots = 30,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713285117648976/entry.webp",
                label = "Entance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713285449007196/office.webp",
                label = "Office",
            },
        },
    },

    ["Store"] = {
        label = "Store",
        hash = `shell_store1`,
        doorOffset = { x = -2.69, y = -4.56, z = -0.62, h = 1.91, width = 2.0  },
        stash = {
            maxweight = 500000, 
            slots = 50,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713353291878420/room_1.webp",
                label = "Room 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713353937789018/room_2.webp",
                label = "Room 2",
            },
        },
    },

    ["Warehouse"] = {
        label = "Warehouse",
        hash = `shell_warehouse1`,
        doorOffset = { x = -8.96, y = 0.11, z = -0.95, h = 270.64, width = 2.0  },
        stash = {
            maxweight = 1000000, 
            slots = 100,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713451149172766/angle1.webp",
                label = "Angle 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713451551838278/angle2.webp",
                label = "Angle 2",
            },
        },
    },

    ["Container"] = {
        label = "Container",
        hash = `container_shell`,
        doorOffset = { x = 0.05, y = -5.7, z = -0.22, h = 1.7, width = 2.2  },
        stash = {
            maxweight = 500000, 
            slots = 100,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713526319497267/container.webp",
                label = "Container",
            },
        },
    },

    ["2 Floor House"] = {
        label = "2 Floor House",
        hash = `shell_michael`,
        doorOffset = { x = -9.6, y = 5.63, z = -4.07, h = 268.55, width = 2.0  },
        stash = {
            maxweight = 300000, 
            slots = 50,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713596683145267/bathroom.webp",
                label = "Bathroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713597232586777/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713597698166844/floor2.webp",
                label = "Floor 2",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713598201471106/kitchen.webp",
                label = "Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713598734159962/livingroom.webp",
                label = "Living Room",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713599178752020/room1.webp",
                label = "Room 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713599690448956/room2.webp",
                label = "Room 2",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713600176996394/room3.webp",
                label = "Room 3",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713596179816499/room3dresser.webp",
                label = "Room 3 Dresser",
            },
        },
    },

    ["House 1"] = {
        label = "House 1",
        hash = `shell_frankaunt`,
        doorOffset = { x = -0.34, y = -5.97, z = -0.57, h = 357.23, width = 2.0  },
        stash = {
            maxweight = 200000, 
            slots = 50,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713982059974656/bathroom.webp",
                label = "Bathroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713982491983942/diningroom.webp",
                label = "Dining Room",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713982848512030/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713983175659530/kitchen.webp",
                label = "Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713983490228285/livingroom.webp",
                label = "Living Room",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713983821590578/room1.webp",
                label = "Room 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101713984169709690/room2.webp",
                label = "Room 2",
            },
        },
    },

    ["House 2"] = {
        label = "House 2",
        hash = `shell_ranch`,
        doorOffset = { x = -1.23, y = -5.54, z = -1.1, h = 272.21, width = 2.0  },
        stash = {
            maxweight = 500000, 
            slots = 50,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714310809518131/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714311228964956/hallway.webp",
                label = "Hallway",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714311623213177/kitchen.webp",
                label = "Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714311988133910/mainarea.webp",
                label = "Main Area",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714312394977370/room.webp",
                label = "Room",
            },
        },
    },

    ["House 3"] = {
        label = "House 3",
        hash = `shell_lester`,
        doorOffset = { x = -1.61, y = -6.02, z = -0.37, h = 357.7, width = 2.0  },
        stash = {
            maxweight = 15000, 
            slots = 20,
        },
        imgs = {
            {
                url = "https://i.postimgs.cc/HLbdwtRd/angle1.webp",
                label = "Angle 1",
            },
            {
                url = "https://i.postimgs.cc/C1YYmqpD/angle2.webp",
                label = "Angle 2",
            },
            {
                url = "https://i.postimgs.cc/26wYJSCt/entry.webp",
                label = "Entrance",
            },
        },
    },

    ["House 4"] = {
        label = "House 4",
        hash = `shell_trevor`,
        doorOffset = { x = 0.2, y = -3.82, z = -0.41, h = 358.4, width = 2.0  },
        stash = {
            maxweight = 10000, 
            slots = 12,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714761596543107/bathroom.webp",
                label = "Bathroom",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714761994997760/entry.webp",
                label = "Entrance",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714762343133227/kitchen.webp",
                label = "Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714762741588018/livingroom.webp",
                label = "Living Room",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714763140042772/room1.webp",
                label = "Room 1",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714763500761158/room2.webp",
                label = "Room 2",
            },
        },
    },

    ["Trailer"] = {
        label = "Trailer",
        hash = `shell_trailer`,
        doorOffset = { x = -1.27, y = -2.08, z = -0.48, h = 358.84, width = 2.0  },
        stash = {
            maxweight = 10000, 
            slots = 12,
        },
        imgs = {
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714470985809920/entranceandkitchen.webp",
                label = "Entrance and Kitchen",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714471329747026/main.webp",
                label = "Main",
            },
            {
                url = "https://cdn.discordapp.com/attachments/1101313033684394084/1101714471665274980/room1.webp",
                label = "Room",
            },
        },
    },

    -- ## Start of Custom Shells ## --

    ["Medium 2"] = { -- Offset Done
        label = "Medium 2",
        hash = `shell_medium2`,
        doorOffset = { x = 6.054199, y = 0.382324, z = 0.33, h = 183.214432, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Medium 3"] = {  -- Offset Done
        label = "Medium 3",
        hash = `shell_medium3`,
        doorOffset = { x = -2.531494, y = 7.683968, z = 1.199226, h = 9.501015, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Banham"] = { -- Offset Done
        label = "Banham",
        hash = `shell_banham`,
        doorOffset = { x = -3.309204, y = -1.633553, z = 1.546971, h = 273.254150, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Westons"] = { -- Offsets Done
        label = "Westons",
        hash = `shell_westons`,
        doorOffset = { x = 4.260498, y = 10.597954, z = 1.359489, h = 355.482849, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Westons 2"] = { -- Offsets Done
        label = "Westons 2",
        hash = `shell_westons2`,
        doorOffset = { x = -1.785950, y = 10.628555, z = 1.359482, h =357.443848, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Classic House"] = { -- Offset Done
        label = "Classic House",
        hash = `classichouse_shell`,
        doorOffset = { x = 4.673340, y = -2.040459, z = -2.374672, h = 267.887787, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Classic House 2"] = { -- Offset Done
        label = "Classic House 2",
        hash = `classichouse2_shell`,
        doorOffset = { x = 4.774292, y = -2.059242, z = -2.374664, h = 271.965576, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Classic House 3"] = {  -- Offset Done
        label = "Classic House 3",
        hash = `classichouse3_shell`,
        doorOffset = { x = 4.698425, y = -2.107468, z = -2.374580, h = 274.642731, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Highend House 1"] = { -- Offset Done
        label = "Highend House 1",
        hash = `shell_apartment1`,
        doorOffset = { x = -2.065613, y = 9.043091, z = 4.212166, h = 9.205745, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Highend House 2"] = { -- Offset Done
        label = "Highend House 2",
        hash = `shell_apartment2`,
        doorOffset = { x = -2.120056, y = 9.027351, z = 4.212135, h = 358.497131, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Highend House 3"] = { -- Offset Done
        label = "Highend House 3",
        hash = `shell_apartment3`,
        doorOffset = { x = 11.797729, y = 4.479141, z = 4.019722, h = 298.838257, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Deluxe House 1"] = { -- Offset Done
        label = "Deluxe House 1",
        hash = `shell_highend`,
        doorOffset = { x = -22.304382, y = -0.381943, z = 8.217484, h = 90.820076, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Deluxe House 2"] = {  -- Offset Done
        label = "Deluxe House 2",
        hash = `shell_highendv2`,
        doorOffset = { x = -10.422729, y = 1.049477, z = 2.554939, h = 89.392380, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Stash House 1"] = {  -- Offset Done
        label = "Stash House 1",
        hash = `stashhouse_shell`,
        doorOffset = { x = 21.884460, y = -0.477188, z = -0.860867, h = 265.865234, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Stash House 2"] = {  -- Offset Done
        label = "Stash House 2",
        hash = `stashhouse2_shell`,
        doorOffset = { x = -1.904419, y = 2.107719, z = 0.001724, h = 90.334167, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Garage Low"] = {  -- Offset Done
        label = "Garage Low",
        hash = `shell_garages`,
        doorOffset = { x = 5.884705, y = 3.771614, z = 0.890028, h = 358.834900, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Garage High"] = { -- Offset Done
        label = "Garage High",
        hash = `shell_garagel`,
        doorOffset = { x = 13.139648, y = -14.397865, z = 0.490021, h = 268.182465, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Office Big"] = {  --Offset Done
        label = "Office Big",
        hash = `shell_officebig`,
        doorOffset = { x = -12.479675, y = 2.942459, z = 0.388428, h = 347.092407, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Barber"] = {  -- Offset Set
        label = "Barber",
        hash = `shell_barber`,
        doorOffset = { x = 1.619507, y = 5.448441, z = 0.547150, h = 352.416687, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Gunstore"] = { --Offset Done
        label = "Gunstore",
        hash = `shell_gunstore`,
        doorOffset = { x = -3.822266, y = 4.547615, z = 0.226540, h = 84.654144, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Store 1"] = {
        label = "Store 1",
        hash = `shell_store2`,
        doorOffset = { x = -0.754944, y = -5.073349, z = 0.03311, h = 183.253403, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Warehouse 2"] = { -- Offset Done
        label = "Warehouse 2",
        hash = `shell_warehouse2`,
        doorOffset = { x = -12.605469, y = 5.650505, z = -1.249057, h = 92.038658, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Warehouse 3"] = { -- Offset Done
        label = "Warehouse 3",
        hash = `shell_warehouse3`,
        doorOffset = { x = 2.615845, y = -1.639626, z = 0.032785, h = 265.172577, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Container 2"] = {  -- Offset Done
        label = "Container 2",
        hash = `container2_shell`,
        doorOffset = { x = -0.055847, y = -5.738403, z = 0.203583, h = 182.422287, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Furnised Stash 1"] = { -- Offset Done
        label = "Furnised Stash 1",
        hash = `stashhouse1_shell`,
        doorOffset = { x = 21.876343, y = -0.494499, z = -1.060875, h = 269.420013, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Furnised Stash 2"] = { -- Offset Done
        label = "Furnised Stash 2",
        hash = `stashhouse3_shell`,
        doorOffset = { x = -0.069702, y = 5.556145, z = 1.001724, h = 1.231537, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Furnised Motel"] = {  -- Offset Done
        label = "Furnised Motel",
        hash = `furnitured_motel`,
        doorOffset = { x = -1.582336, y = -4.000572, z = 0.350227, h = 178.740875, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Mansion"] = { -- Offset Done
        label = "Mansion",
        hash = `k4_mansion_shell`,
        doorOffset = { x = -0.332092, y = -0.633469, z = 1.976494, h = 356.236053, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Mansion 2"] = { -- Offset Done
        label = "Mansion 2",
        hash = `k4_mansion2_shell`,
        doorOffset = { x = -0.332092, y = -0.633469, z = 1.976494, h = 356.236053, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Mansion 3"] = { -- Offset Done
        label = "Mansion 3",
        hash = `k4_mansion3_shell`,
        doorOffset = { x = -0.332092, y = -0.633469, z = 1.976494, h = 356.236053, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2"] = { -- Offset Done
        label = "Default V2",
        hash = `default_housing1_k4mb1`,
        doorOffset = { x = -2.203308, y = -5.880142, z = 0.312798, h = 177.924591, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 2"] = { -- Offset Done
        label = "Default V2 2",
        hash = `default_housing2_k4mb1`,
        doorOffset = { x = -4.351929, y = 17.318459, z = 0.589027, h = 94.611198, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 3"] = { -- Offset Done
        label = "Default V2 3",
        hash = `default_housing3_k4mb1`,
        doorOffset = { x = -1.382263, y = -1.966370, z = 0.589027, h = 184.387848, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 4"] = { -- Offset Done
        label = "Default V2 4",
        hash = `default_housing4_k4mb1`,
        doorOffset = { x = 0.284485, y = -3.759293, z = 0.398003, h = 180.391235, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 5"] = { -- Offset Done
        label = "Default V2 5",
        hash = `default_housing5_k4mb1`,
        doorOffset = { x = 1.353271, y = -14.258728, z = 0.482475, h = 178.609268, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 6"] = {
        label = "Default V2 6",
        hash = `default_housing6_k4mb1`,
        doorOffset = { x = 4.75, y = -6.49, z = 1.03, h = 359.60, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Deluxe 1"] = {
        label = "Default V2 Deluxe 1",
        hash = `deluxe_housing1_k4mb1`,
        doorOffset = { x = -22.28, y = -0.45, z = 7.26, h = 268.97, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Deluxe 2"] = {
        label = "Default V2 Deluxe 2",
        hash = `deluxe_housing2_k4mb1`,
        doorOffset = { x = -10.30, y = 0.87, z = 6.55, h = 274.91, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Deluxe 3"] = {
        label = "Default V2 Deluxe 3",
        hash = `deluxe_housing3_k4mb1`,
        doorOffset = { x = -9.37, y = 5.66, z = 1.08, h = 270.04, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Highend 1"] = {
        label = "Default V2 Highend 1",
        hash = `highend_housing1_k4mb1`,
        doorOffset = { x = -2.22, y = 9.02, z = 8.69, h = 182.64, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Highend 2"] = {
        label = "Default V2 Highend 2",
        hash = `highend_housing2_k4mb1`,
        doorOffset = { x = -2.22, y = 9.02, z = 8.69, h = 171.95, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Highend 3"] = {
        label = "Default V2 Highend 3",
        hash = `highend_housing3_k4mb1`,
        doorOffset = { x = 11.48, y = 4.50, z = 2.42, h = 128.15, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Medium 1"] = {
        label = "Default V2 Medium 1",
        hash = `medium_housing1_k4mb1`,
        doorOffset = { x = -0.24, y = -5.66, z = 1.71, h = 1.5, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Medium 2"] = {
        label = "Default V2 Medium 2",
        hash = `medium_housing2_k4mb1`,
        doorOffset = { x = 6.04, y = 0.34, z = 1.03, h = 357.99, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Modern 1"] = {
        label = "Default V2 Modern 1",
        hash = `modern_housing1_k4mb1`,
        doorOffset = { x = 4.29, y = 10.52, z = 6.30, h = 178.92, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Modern 2"] = {
        label = "Default V2 Modern 2",
        hash = `modern_housing2_k4mb1`,
        doorOffset = { x = -1.76, y = 10.37, z = 6.30, h = 184.71, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Default V2 Modern 3"] = {
        label = "Default V2 Modern 3",
        hash = `modern_housing3_k4mb1`,
        doorOffset = { x = -3.39, y = -1.45, z = 5.65, h = 90.77, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Vinewood House 1"] = {
        label = "Vinewood House 1",
        hash = `vinewood_housing1_k4mb1`,
        doorOffset = { x = 11.86, y = -2.73, z = 3.96, h = 2.11, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Vinewood House 2"] = { -- Offset Done
        label = "Vinewood House 2",
        hash = `vinewood_housing2_k4mb1`,
        doorOffset = { x = 1.57, y = 4.96, z = 2.63, h = 2.11, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Vinewood House 3"] = {
        label = "Vinewood House 3",
        hash = `vinewood_housing3_k4mb1`,
        doorOffset = { x = 3.41, y = 7.11, z = 2.76, h = 2.11, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Luxury House 1"] = {
        label = "Luxury House 1",
        hash = `luxury_housing1_k4mb1`,
        doorOffset = { x = -6.344482, y = -1.034912, z = 3.0, h = 268.09, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Luxury House 2"] = {
        label = "Luxury House 2",
        hash = `luxury_housing2_k4mb1`,
        doorOffset = { x = -6.344482, y = -1.034912, z = 3.0, h = 268.09, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Luxury House 3"] = {
        label = "Luxury House 3",
        hash = `luxury_housing3_k4mb1`,
        doorOffset = { x = -6.344482, y = -1.034912, z = 3.0, h = 268.09, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Luxury House 4"] = {
        label = "Luxury House 4",
        hash = `luxury_housing4_k4mb1`,
        doorOffset = { x = -6.344482, y = -1.034912, z = 3.0, h = 268.09, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Manor House"] = {
        label = "Manor House",
        hash = `manor_housing1_k4mb1`,
        doorOffset = { x = 6.839844, y = -9.136841, z = 13.0, h = 359.318207, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Garage 1"] = {
        label = "Garage 1",
        hash = `new_garages1_k4mb1`,
        doorOffset = { x = 0.000366, y = 14.130432, z = 1.827162, h = 183.492355, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Garage 2"] = { -- Offset Set.
        label = "Garage 2",
        hash = `new_garages2_k4mb1`,
        doorOffset = { x = -3.909973, y =  0.217209, z = 0.369334, h = 95.791946, width = 2.0  },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Garage 3"] = { -- Offset Done
        label = "Garage 3",
        hash = `new_garages3_k4mb1`,
        doorOffset = { x = -3.837524, y = -0.240242, z = 0.671257, h = 90.900597, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Garage 4"] = { -- Offset Done
        label = "Garage 4",
        hash = `new_garages4_k4mb1`,
        doorOffset = { x = 8.928040, y = 1.422180, z = 0.240028, h = 272.177185, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Safehouse"] = { -- Offset Done
        label = "Safehouse",
        hash = `safehouse_k4mb1`,
        doorOffset = { x = -5.219299, y = 0.992210, z = 0.422609, h = 90.287308, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },

    ["Warehouse New"] = { -- Offset Done
        label = "Warehouse New",
        hash = `warehouse_k4mb1`,
        doorOffset = { x = 13.626404, y = -7.377777, z = 0.062355, h = 271.706299, width = 2.0 },
        stash = {
            maxweight = 10000,
            slots = 12,
        },
        imgs = {
            {
                url = "",
                label = "Main",
            },
        },
    },
```