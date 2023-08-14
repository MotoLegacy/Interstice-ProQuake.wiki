## Info

[SUPERHOT Quake](https://www.moddb.com/mods/superhot-quake) is a rather advanced mod that requires extensive engine modifications to be accommodated in full. The mod contains a fallback "backwards compatibility" mode designed for vanilla (WinQuake compatible!) source ports, however it was opted to properly support the modification's "full" mode, requiring research into behavior as the source code was never released :(

Note that SUPERHOT Quake compatibility is _not_ entirely completed inside of Interstice, as it is missing some visual flair. This will be fixed in the future.

<br>

## "FULL Mode" Gameplay Support

### Initialization

The progs for the mod have a two-step cvar read process to determine whether to run with full support or in WinQuake mode. The required cvars are `shq_superhot` (which must be defined and set to 1), and `sv_protocol` (this must either return the protocol for NetQuake, FitzQuake, or RMQ. Interstice only supports NetQuake, so this is always set to `15`). There will be a `dprint` to let you know if this check passed.

### cvar List

Additionally, the following `cvars` must be defined and given their appropriate default values:

* `shq_superhot` with a default value of `1`.
* `shq_gamemode` with a default value of `0`.
* `shq_hotswitch` with a default value of `1`.
* `shq_permadeath` with a default value of `0`.
* `shq_fast_bullets` with a default value of `0`.
* `shq_one_bullet` with a default value of `0`.
* `shq_slowmo_min` with a default value of `0.05`.
* `shq_slowmo_dec` with a default value of `0.1`.
* `shq_slowmo_inc` with a default value of `0.1`.
* `shq_pickups` with a default value of `114`.
* `shq_weapon_drops` with a default value of `1`.
* `shq_zero_bullet` with a default value of `0`.
* `shq_lethal_melee` with a default value of `0`.
* `shq_overkill_melee` with a default value of `0`.
* `shq_crosshair_state` with a default value of `4`.
* `shq_crosshair_scale` with a default value of `1`.
* `shq_challenge_speedrun` with a default value of `0`.
* `shq_challenge_speedrunrt` with a default value of `0`.
* `shq_challenge_axeonly` with a default value of `0`.
* `shq_challenge_fullstop` with a default value of `0`.
* `shq_challenge_ad2013` with a default value of `0`.
* `shq_challenge_ad2017` with a default value of `0`.
* `shq_challenge_hotswitch` with a default value of `1`.
* `shq_challenge_barehands` with a default value of `0`.
* `shq_challenge_throwing` with a default value of `0`.
* `shq_challenge_superthrowing` with a default value of `0`.
* `shq_challenge_ghost` with a default value of `0`.
* `shq_challenge_hardmode` with a default value of `0`.
* `shq_challenge_impossible` with a default value of `0`.
* `shq_challenge_norestart` with a default value of `0`.
* `shq_challenge_speedrun_highscores` with a default value of `0`.
* `shq_challenge_speedrunrt_highscores` with a default value of `0`.
* `shq_crosshair_interactive` with a default value of `0`.
* `shq_endless_kills` with a default value of `0`.
* `shq_lethal_throwable` with a default value of `0`.
* `shq_overkill_throwable` with a default value of `0`.
* `shq_disallowed_weapons` with a default value of `0`.
* `shq_enemy_flinch_chance_modifier` with a default value of `1`.
* `shq_hotswitch_interval` with a default value of `5`.
* `shq_lowhealth` with a default value of `3`.
* `shq_lowammo` with a default value of `3`.
* `shq_lowdamage` with a default value of `3`.
* `shq_quiet` with a default value of `1`.
* `shq_pickup_on_touch` with a default value of `0`.
* `shq_pickup_only_with_empty_hands` with a default value of `1`.
* `shq_pickup_prevent_accidental_discharge` with a default value of `0`.
* `shq_game_hints` with a default value of `1`.
* `shq_bullet_slicing` with a default value of `1`.
* `shq_ballistic` with a default value of `1`.
* `shq_no_persistent_inventory` with a default value of `1`.
* `shq_stealth` with a default value of `1`.
* `shq_inventory` with a default value of `0`.
* `shq_noammo_warning` with a default value of `1`.
* `shq_ignore_weapon_safety` with a default value of `1`.
* `shq_supergib` with a default value of `1`.
* `shq_gib_time` with a default value of `0`.
* `shq_noweaponswitch` with a default value of `1`.
* `shq_noachievements` with a default value of `0`.
* `shq_slowmo` with a default value of `2`.
* `shq_slowmo_max` with a default value of `1.0`.
* `shq_slowmo_move_scale` with a default value of `1.0`.
* `shq_slowmo_look_scale` with a default value of `0.2`.
* `lifetype` with a default value of `0`.
* `lifelimit` with a default value of `0`.
* `shq_achievement_accessdenied` with a default value of `0`.
* `shq_achievement_bored` with a default value of `0`.
* `shq_achievement_cantgetenough` with a default value of `0`.
* `shq_achievement_charted` with a default value of `0`.
* `shq_achievement_conserveammo` with a default value of `0`.
* `shq_achievement_deepweb` with a default value of `0`.
* `shq_achievement_dudes` with a default value of `0`.
* `shq_achievement_fullpackage` with a default value of `0`.
* `shq_achievement_getredy` with a default value of `0`.
* `shq_achievement_hercules` with a default value of `0`.
* `shq_achievement_itsamemario` with a default value of `0`.
* `shq_achievement_just` with a default value of `0`.
* `shq_achievement_killing` with a default value of `0`.
* `shq_achievement_notheydidnt` with a default value of `0`.
* `shq_achievement_oneofus` with a default value of `0`.
* `shq_achievement_pointlessbutcool` with a default value of `0`.
* `shq_achievement_ratatatata` with a default value of `0`.
* `shq_achievement_red` with a default value of `0`.
* `shq_achievement_shishkebap` with a default value of `0`.
* `shq_achievement_soitispossible` with a default value of `0`.
* `shq_achievement_spreadthesystem` with a default value of `0`.
* `shq_achievement_standredy` with a default value of `0`.
* `shq_achievement_wecanseeyou` with a default value of `0`.
* `shq_achievement_wetoldyoutoleave` with a default value of `0`.
* `shq_achievement_withakatana` with a default value of `0`.
* `shq_achievement_enlightening` with a default value of `0`.
* `shq_achievement_whatashame` with a default value of `0`.
* `shq_achievement_garbagecollector` with a default value of `0`.
* `shq_achievement_predator` with a default value of `0`.

Here is a [pastebin](https://pastebin.com/raw/T5MJzB9m) that contains the initialization of all of these cvars in the syntax of `cvar_t NAME = {"NAME", "VALUE"};`

Following these two steps, the gameplay should initialize with matching behavior to the official release. However, there are still a couple of steps required to prevent crashing during gameplay.

### QuakeC builtins

SUPERHOT Quake features two QuakeC builtins, both of which are for printing to the screen:

```c
__variant(...) _superhotprint = #65; 
__variant(...) _closedcaptionprint = #66; 
```

These can both be redirected safely to `PF_centerprint`, which is what Interstice does. This means that there will be conflicts with in-game printing, however:

```c
void PF_65(void)
{
	if (IS_SUPERHOT)
		PF_centerprint();
}

void PF_66(void)
{
	if (IS_SUPERHOT)
		PF_centerprint();
}
```

### Particle effects

The final step to allowing gameplay without crashing is implementation of various particle effects that are called via the `TEnt` system. Interstice does not support full implementation of the visual effects themselves, however they are redirected to sibling effects:

* `TE_SHQ_THROWN_WEAPON_BREAK` has an id of `40` and is assigned to `TE_EXPLOSION2`.
* `TE_SHQ_LASERSPIKE` has an id of `41` and is assigned to ``.
* `TE_SHQ_LASERSPIKE` has an id of `41` and is assigned to ``.
