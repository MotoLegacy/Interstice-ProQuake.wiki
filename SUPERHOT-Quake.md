## Info

[SUPERHOT Quake](https://www.moddb.com/mods/superhot-quake) is a rather advanced mod that requires extensive engine modifications to be accommodated in full. The mod contains a fallback "backwards compatibility" mode designed for vanilla (WinQuake compatible!) source ports, however it was opted to properly support the modification's "full" mode, requiring research into behavior as the source code was never released :(

This makes Interstice the first source port to attempt and succeed in implementation.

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

The final step to allowing gameplay without crashing is implementation of various particle effects that are called via the `TEnt` system. Interstice does not support full implementation of the visual effects themselves, however they are redirected to sibling effects when applicable:

* `TE_SHQ_THROWN_WEAPON_BREAK` has an id of `40` and is assigned to `TE_EXPLOSION2`.
* `TE_SHQ_LASERSPIKE` has an id of `41` and is assigned to `TE_SUPERSPIKE`.
* `TE_SHQ_TRAIL` has an id of `42` and is read but ignored, in the order of `SHORT, CORD, CORD, CORD`.
* `TE_SHQ_TRAIL2` has an id of `43` and is read but ignored, in the order of `SHORT, CORD, CORD, CORD`.
* `TE_SHQ_TRAIL3` has an id of `44` and is assigned to `TE_BEAM`.
* `TE_SHQ_TELEPORT2` has an id of `45` and is assigned to `TE_TELEPORT`.

### DarkFlashing

SUPERHOT Quake has an alternative to BonusFlash (`bf`) called DarkFlashing, assigned to `df` in the console. It is used when attempting to fire a weapon that is out of ammo. Interstice's implementation follows:

```c
/*
==================
V_DarkFlash_f

SUPERHOT Quake specific version of BonusFlash, but dark.
==================
*/
static void V_DarkFlash_f (void)
{
	if (IS_SUPERHOT) {
		cl.cshifts[CSHIFT_BONUS].destcolor[0] = 0;
		cl.cshifts[CSHIFT_BONUS].destcolor[1] = 0;
		cl.cshifts[CSHIFT_BONUS].destcolor[2] = 0;
		cl.cshifts[CSHIFT_BONUS].percent = 100;
	}
}
```

### Misc.

SUPERHOT Quake attempts to assign View Model offsets via a few cvars, that are a required soft-implementation to suppress prints to the console every time to acquire a weapon:

* `v_ofsx`
* `v_ofsy`
* `v_ofsz`
* `v_viewmodel_pitch`
* `v_viewmodel_yaw`
* `v_viewmodel_roll`

<br>

## Rendering Modifications/Palette Hacking

In order to better simulate the rendering quirks of SUPERHOT, implementation has two factors in place. The first one is forced-flat shading, making triangles on meshes harsh and visible. The second is a hack that intercepts in-coming model skins and world textures, iterating over their palette index, and based on what they are making modifications.

### The World

* Lava textures (`*lava1`, `*lava2`) are forced to be completely filled with the dark red palette index `247`.
* Water textures (`*water0`, `*water1`, `*water2`) are forced to a white blue with the palette index `245`.
* The teleporter texture (`*teleport`) is forced to the dark purple palette index `142`.

Standard brush textures (ones that don't meet the above critera) are forced to the light gray palette index `6`, unless they are in the bottom two (fullbright) row of the palette, that being anything greater than `243`, in which case they are all set to bright yellow `252`.

Here is Interstice's implementation:

```c
byte* convert_btex_to_superhot(char* name, byte* data, int width, int height)
{
	int pixels = width * height;

	// Lava is red
	if (strcasecmp(name, "*lava1") == 0 || strcasecmp(name, "*lava2") == 0) {
		for (int i = 0; i < pixels; i++) {
			data[i] = 247;
		}
	} 
	// Water is blue
	else if (strcasecmp(name, "*water0") == 0 || strcasecmp(name, "*water1") == 0 || strcasecmp(name, "*water2") == 0) {
		for (int i = 0; i < pixels; i++) {
			data[i] = 245;
		}
	}
	// Teleporter is dark purple
	else if (strcasecmp(name, "*teleport") == 0) {
		for (int i = 0; i < pixels; i++) {
			data[i] = 142;
		}
	}
	// Default to gray with fullbrights yellow
	else {
		for (int i = 0; i < pixels; i++) {
			if (data[i] > 243)
				data[i] = 252;
			else
				data[i] = 6;
		}	
	}

	return data;
}
```

### Entities

Entities are always a solid color, said color depending on their type. There are three types, those being Weapons, Enemies, and everything else. The "everything else" palette index is the bright orange palette index `108`. Here is a [pastebin](https://pastebin.com/raw/9rqwrxY6) of the full implementation for this section.

#### Weapons

Weapons are forced to the dark gray palette index `1`. Here is the list of weapons Interstice supports (along with a hack for a walltorch, yay!):

* `progs/v_axe.mdl`
* `progs/v_nail.mdl`
* `progs/v_nail2.mdl`
* `progs/v_rock.mdl`
* `progs/v_rock2.mdl`
* `progs/v_shot.mdl`
* `progs/v_shot2.mdl`
* `progs/v_spike.mdl`
* `progs/v_light.mdl`
* `progs/g_nail.mdl`
* `progs/g_nail2.mdl`
* `progs/g_rock.mdl`
* `progs/g_rock2.mdl`
* `progs/g_shot.mdl`
* `progs/g_shot2.mdl`
* `progs/g_spike.mdl`
* `progs/flame.mdl`
* `progs/g_light.mdl`

#### Enemies

Enemies are forced to the bright red palette index `251`. Here is the list of weapons Interstice supports (no hacks this time!): 

* `progs/boss.mdl`
* `progs/enforcer.mdl`
* `progs/demon.mdl`
* `progs/h_demon.mdl`
* `progs/soldier.mdl`
* `progs/h_guard.mdl`
* `progs/hknight.mdl`
* `progs/h_hellkn.mdl`
* `progs/knight.mdl`
* `progs/h_knight.mdl`
* `progs/ogre.mdl`
* `progs/h_ogre.mdl`
* `progs/fish.mdl`
* `progs/dog.mdl`
* `progs/h_dog.mdl`
* `progs/wizard.mdl`
* `progs/h_wizard.mdl`
* `progs/tarbaby.mdl`
* `progs/shambler.mdl`
* `progs/h_shams.mdl`
* `progs/oldone.mdl`
* `progs/shalrath.mdl`
* `progs/h_shal.mdl`
* `progs/zombie.mdl`
* `progs/h_zombie.mdl`
* `progs/gib1.mdl`
* `progs/gib2.mdl`
* `progs/gib3.mdl`
* `progs/zom_gib.mdl`

<br>

## End Result

:^)

![shq_0](https://github.com/MotoLegacy/Interstice-ProQuake/assets/26030250/2ef2b45d-6048-458c-a482-0948abe3512c)
![shq_1](https://github.com/MotoLegacy/Interstice-ProQuake/assets/26030250/54d4ae90-73c7-4ed2-a780-b105b38cce39)