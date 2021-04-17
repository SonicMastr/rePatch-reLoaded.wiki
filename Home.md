# ReData Copying your homebrew data files from ux0:data to another partition

## So get this
### It's actually extremely simple. Just copy the files from `ux0:/data/` to `YOUR_DESIRED_PARTITION:/reData/`. That's it

Example:
- ux0:data/Sonic1/Data.rsdk -> imc0:reData/Sonic1/Data.rsdk or uma0:reData/Sonic1/Data.rsdk
- ux0:data/RE3 -> imc0:reData/RE3 or uma0:reData/RE3

Once done copying files, simply delete the originals in ux0 and free up your space. 99% of homebrew that use that data will now default to the reData folder (Vitashell is exluded. Don't even try). If you ever want to go back, simply copy it back to ux0.
