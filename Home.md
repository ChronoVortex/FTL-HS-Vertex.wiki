This wiki outlines the new tags and LUA utility functions made available by Vertex.

# Tags

### `mindControl`

Can be used with weapon blueprints. Crew hit by the weapon will be mind controlled.

**Value:** Determines the duration of the mind control.

**Attributes:**
* `limit` (optional) - If specified, limits the number of crew that can be mind controlled by each of the weapon's projectiles to the given value. In unspecified, an unlimited number of crew may be mind controlled. Does not work with beams.
* `endSound` (optional) - If specified, this sound will play when mind control ends on crew effected by this weapon.

**Example:** A weapon with this tag will mind control up to 2 enemy crew for 10 seconds when it hits. When mind control on each crew member ends, the `mindControlEnd` sound effect will play.
```xml
<mindControl limit="2" endSound="mindControlEnd">10</mindControl>
```

***

### `augEffects` and `augEffect`

Can be used with weapon or drone blueprints. Equipment with these tags will provide the specified augment effects. Any number of `augEffect` tags can be defined as children of `augEffects`.  Attributes belong to `augEffect`.

**Attributes:**
* `effect` - The augment effect the equipment should provide. Refer to Hyperspace documentation for available augments.
* `amount` - The amount of the given effect that will be provided.
* `needsPower` - If `true`, the equipment must be powered to provide this effect. Otherwise it will provide the effect while equipped.

**Example:** A weapon or drone with these tags will always increase shield recharge speed by 50% while equipped and improve weapon cooldown by 15% while powered.
```xml
<augEffects>
    <augEffect effect="SHIELD_RECHARGE" amount="0.5" needsPower="false"/>
    <augEffect effect="AUTO_COOLDOWN" amount="0.15" needsPower="true"/>
</augEffects>
```

**Additional Notes:** The following augment effects do not function correctly with these tags.
* NANOBOT_DEFENSE_SYSTEM
* FTL_JUMPER_GOOD
* EXPLOSIVE_REPLICATOR
* O2_MASKS
* SLUG_GEL
* FIRE_EXTINGUISHERS