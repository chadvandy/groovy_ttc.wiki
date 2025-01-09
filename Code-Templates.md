It's easy as Pi to make any custom units integrated with tabletop caps, or to make your own tweaks to vanilla units.

***
# New Caps, or Tweak Existing
The following will work for either entirely new caps for new units, or for setting up rebalances for caps added by TTC or another mod entirely.

In your .pack, make a new file in `?.pack/script/ttc/?.lua`, where the first ? is your mod name and the second ? is the script file name (make it something unique!)

Use the following code to establish tabletop caps for your units:
```lua
-- Create a table w/ a list of all of the units to add to the tabletop caps tracker.
-- NOTE: my_units can be whatever you want; just make sure it matches with the code at the bottom.
local my_units = {
    -- main_unit_key    cap_type    cap_amount (if not core)
    {"my_cool_unit",    "core"},
    {"my_other_unit",   "special",  2},
    {"my_awesome_unit", "rare",     1},
}

-- Get the "tabletopcaps" object created by TTC, and test if it exists.
-- This ensures this script won't cause any issues if run without TTC enabled, or
-- if there are issues w/ the tabletopcaps object.
local ttc= core:get_static_object("tabletopcaps")
if ttc then
    -- tabletopcaps exists - submit a callback to run once TTC is done its setup actions.
    ttc.add_setup_callback(function()
        -- Run our tweaks - in this case, just submitting the above unit list to TTC.
        ttc.add_unit_list(my_units) -- NOTE: ensure this matches the variable name above!
    end)
end
```