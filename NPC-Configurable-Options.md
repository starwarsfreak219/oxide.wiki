model_id - The model ID for a NPC.

texture_alias - Applies a Texture Alias based on what textures are available in a NPCs .adr file.

name_id - Applies the name to a NPC. This will also display as a pop-up if `enable_interact_popup` is set to `true`

sub_title_id - Applies the sub title to a NPC (text below name, like squads).

terrain_object_id - This is found in the game asset files with some slight configuration in Unity with the ForgeLight Toolkit. This is a epoch number.

name_offset_x - Offset of the name in the x coordinate direction

name_offset_y - Offset of the name in the y coordinate direction

name_offset_z - Offset of the name in the z coordinate direction

enable_interact_popup - A boolean (true/false) option to enable the pop-up above the game bar dock.

interact_popup_radius - The radius for which the interact_popup will show.

show_name - A boolean (true/false) option to show or hide the name (true = show, false = hide).

bounce_area_id - The area ID value for bounce NPCs (like the Sarlacc Pit on Felucia)

enable_gravity - A boolean (true/false) option that turns on or off gravity for a NPC

enable_tilt - A boolean (true/false) option that enables tilting of a NPC.

use_terrain_model - A boolean (true/false) option that determines whether the `terrain_object_id` should be used, or if the `model_id` should be used.

attachments - A vector of attachments that can be applied to NPCs.

composite_effect_id - A effect ID that can be applied to a NPC

clickable - A boolean (true/false) option that determines whether a NPC is clickable or not.