<img src="https://i.postimg.cc/m2DmT2bY/110393325.png" alt="Lev Logo" width="200"/>

We currently support the Apartment Shells from Lev and have preconfigured the offsets for our housing script!
> [Lev-Apartments](https://www.github.com/levdevlev/lev-apartments) \
> Credits to [Lev](https://www.github.com/levdevlev) for the offsets & [ComplexZA](https://www.github.com/complexza) for setting up the wiki!

## Installation Instructions

1. Make sure you have downloaded the Apartment Shell from Lev's Github and added it to your server resources.
2. Copy the required shell info that you need into `ps-housing/shared/config.lua` | Around Line 117 under Config.Shells.

## Config Info
```lua
["Lev Apartment"] = {
        label = "Lev Apartment",
        hash = `lev_apartment_shell`,
        doorOffset = { x = -0.460083, y = -2.334961, z = -1.524574, h = 271.055664, width = 2.0 },
        stash = {
            maxweight = 350000, 
            slots = 12,
        },
        imgs = {
            {
                url = "https://media.discordapp.net/attachments/1075836266005938216/1135668239083503646/image.png",
                label = "Entrance and Bedroom",
            },

        },
    },
```