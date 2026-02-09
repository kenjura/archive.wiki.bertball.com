This is a WIP system for tabletop roleplaying games. It should be recognizable to those familiar with popular games involving dragons and/or dungeons, but has different design goals.


# Quick Notes
To generate a character:
- Determine level
- Generate [Ability Scores](../../../system8/basics/Ability Scores)
- Select [Feats](../../../system8/Feats) (1 feat per level)
- If needed, peruse [Powers](../../../system8/Powers) (per feat selection)
- Check out [Gear](../../../system8/Gear)



# Changes
- Feats are standard
- Skills are more interesting
- Death to paths?
- Actual magic item system
- More deadly
  - No more HP, just accumulate wounds
  - Parry and Dodge make it easier to avoid damage (baseline maneuvers, uses reaction, feats to improve)
  - Roll Con vs wounds to ignore effects (flesh wounds)
    - Fail: disabled/unstable
    - Alternative: acquire injury
  - No more proficiency bonus to saves
- Proficiency bonus 
- Better monsters
- Don't need classes anymore
- Powers:
  - Fire can only make a cone, unless you have an implement (wand: line, orb: circle, etc)


# Basics 

## Feats
See [Feats](../../../system8/Feats)

## Classes and Paths

All paths cancelled. Good abilities become feats.

Ranger, barbarian, paladin



## Numbers

We've already tried sky-high stats. Let's try a different approach.
- Point buy (unweighted) at start.
  - Not hard to get an 18 in your core stat, but impossible to get all 18s
- Racial mods
- No level-based stat adds, tier bonus, etc
- Proficiency bonus starts higher




## Classes
No classes. Instead, you can choose one of the following per level:
- One feat
- One monster ability

Feats can do many, many things, such as:
- Traditional feats such as Cleave, etc
- More expensive feats that cost multiple slots, e.g. Whirlwind Attack
- Grants knowledge of all powers of a given school/rank
- Grants core class ability (such as Barbarian Rage, Sneak Attack, Ki Strike)
- Grants path ability (such as those traditionally gained at level 2/6/10/14/18 in 5e)


Too many choices? That's a UX problem, not a system problem.


# Hit Points and Mana
No more magic numbers. Only ability checks!

## Hit Points
No more hit dice, no more Hit Points.

If you get hit, and you don't Dodge or Parry (core maneuvers available to all, spends reaction), and you don't Resist, Block, or otherwise avoid or mitigate, then you suffer Wounds.

Wounds are cumulative. If you have 0, and you take 12 damage, you have 12 Wounds. If you take another 10, you have 22 Wounds.

Each time you take Wounds, roll Con vs Wounds. If you pass, you are **Bloodied**; you can grit through the pain, suffering no immediate consequences. You are still **Unstable** and need to deal with that. But you can stay in the fight.

If you fail the above check, you are **Disabled** and can no longer take standard actions. You'll need the help of medicine, magic, specific feats, or a really lucky auto-stabilization roll to get back in the fight.

While **Unstable**, you suffer 1 Wound per round automatically. This requires a roll vs being Disabled, as normal. If you pass 3 of these in a row, or roll a single natural 20, you self-stabilize, and are no longer Unstable.

If you fail 3 checks in a row, or roll a single natural 1, you start **Dying**. You are completely unable to act. You still accumulate 1 Wound per round. Failure from here causes permanent death. Success causes stabilization (but still unconscious).

Long rest converts unconscious to disabled, or disabled to bloodied, etc.

### Injuries
Once it has been determined that you are taking Wounds, and whether or not this will put you in an unfortunate condition (e.g. disabled, dying), there is an alternative. You can exchange the entire attack for an Injury. In this case, you gain a long-lasting (possibly permanent) injury, but the Wounds themselves are stricken from the record.

The PC taking the damage gets to choose the injury, subject to the following caveats:
- It has to make sense. A sword may cause a severed limb, but a poison gas cloud probably won't.
- It has to make you worse off than before. If you're already missing your left arm, losing your left hand is not a valid injury.
- It cannot be mitigated by temporary bodily changes. If you are polymorphed into a squid, and you opt into a severed tentacle, you cannot argue that, upon changing back into a humanoid, your four limbs are intact, because the squid had seven intact ones and 7 > 4.

Every injury has a Max Damage. If you suffer 24 Wounds, you can nullify it by selecting an Injury with a Max Damage of 25, or anything higher. An Injury with a Max Damage of 10 would not be a valid choice.

Examples:
Injury           | Max Damage | Effect
---------------- | ---------- | ------
Arm damaged      | 10         | Disadvantage with checks using that limb. DC 15 Con or medicine to heal with long rest.
Arm disabled     | 25         | Unable to take actions requiring the use of said limb. Three DC 20 Con or Medicine checks (one long rest each) to reduce to Arm Damage.
Arm severed      | 50         | As disabled arm, but permanent (barring magical intervention or racial regeneration).
Leg damaged      | 15         | Speed reduced by 50%. DC 15 Con or Medicine to heal with long rest. Disadvantage to any checks involving legs, such as Athletics, Acrobatics, etc (as adjudicated by DM)
Leg disabled     | 30         | Speed reduced to 5 ft per move or std action. Cannot perform actions requiring the leg's use (e.g. many uses of Athletics, Acrobatics, etc)
Leg destroyed    | 75         | As Leg Disabled, but permanent (barring magic/renegeration)

Other ideas:
- Eyes
- Ears
- Scars (cool 5, disfiguring 15, revolting 30)
- Etc



## Mana
No more Mana! What does that mean?

When you use a given ability score to cast a spell, you must always roll a skill or ability check with that ability, even if you don't need to set a DC or target an AC.

The DC is 10 + Mana cost. Yeah, there's still a "Mana cost" of sorts, just no Mana stat from which to subtract it. On success, you cast the spell, nothing happens. On failure, you may choose to either lose the spell or Strain the ability.

Ability Strain reduces the ability score by 2 points. If you reduce it below 10, you cannot use that ability score to cast spells.

Long rest restores 2 Strain to one chosen ability score.




# Races

All D&D races gone. As is the word "race".

Each level represents either training or innate ability. I suppose you could say there are two Classes in the game, one representing each.

Levels of training grant 1 Feat, as mentioned.

Innate ability should total 0 at 1st level, but it can do so by balancing useful abilities with disadvantages.

Examples:

## Sylvans
- (+1 level) gain +2 to two ability scores or +4 to one ability score.
- (+1 level) gain the ability to Fey Step (recharge 33%, move, ranged, teleport within line of sight)
- (+1 level) gain the ability to Charm (recharge 33%, std, range; subject is charmed, Cha ends, ends automatically or fails immediately if you or obvious ally is hostile)
- (+1 level) gain the ability to summon a minor animal to aid you (e.g. rat, owl, fox)
- (+2 level) gain a powerful animal or plant like form you can shift into for a limited time
- (-1 level) you physically cannot speak a direct lie. You can exaggerate, or mislead, or use weasel worlds, but direct, factual lies are impossible.
- (-2 levels) you are obligated to honor any deal, bargain, or promise made, even if it is not in your favor.
- (-3 levels) you are vulnerable to iron and iron-based weapon attacks. You cannot wield iron weapons or wear iron armor.

## Netherkind
- (+1 level) gain +2 to two ability scores or +4 to one ability score.
- (+1 level) Resist (necrotic)
- (-1 level) Vulnerable (radiant)
- (+2 levels) Blood Drain: you have a bite attack inflicting 1d4 Con damage. Drained blood can reduce any Con damage you might have, or otherwise grant temporary Con (up to 10 higher than normal).
- (-2 levels) Blood Addiction: you must feed on blood to survive. Your subjects must be of the same phenotype as you (e.g., in most cases, natural humanoids). You lose 2 points of Con every day simply existing. Food is tasty, but does not slake your blood hunger. You must have the Blood Drain ability in order to feed. If your Con drops below 10, you must pass a Wis save (DC = 10 + amount Con is below normal) every time you have the opportunity to feed, if you do not wish to. If your Con drops 10 points below normal, or below 4, you lose control of your character, as they drop all inhibitions and pursue feeding until max Con is reached.
- (+2 levels) Regeneration: (requires Blood Drain) At the beginning of each round, even if you are otherwise unable to take actions, you can choose to exchange Con points to remove Wounds. Every 2 Con points removes 1 Wound per level. This automatically stabilizes you if you were unstable, and allows you to re-roll your Con check to determine if you are disabled or merely bloody. If dying, this ability does not restore your ability to act, unless it reduces your Wounds to 0.
- (-2 levels) Sunlight Vulnerability: Each round you spend in natural sunlight, you suffer 10 Wounds. This occurs if any portion of your body is exposed to the light.
- (-1 levels) Holy Ward: You cannot cross the threshold of a sanctified place or the home of a mortal without invitation. If you find yourself inside one, you must spend all actions to exit as quickly as possible. If a living creature presents you with a holy symbol in which they possess true faith, you cannot approach closer to them voluntarily.

Other vampire abilities are generally +1 level.



# The World

Like 3e, this system has an Implied Setting. Effectively, that means it has everything a normal setting has except a map. More specifically:
- It has "races" (though not the traditional ones), and rules for making your own
- It has places (interesting towns, dungeons, ruins, etc), but you decided where they are
- It has a few gods and other powers, and rules for making your own
- It has a prevailing magic system that explains magic users, powerful beings, etc
- It has a socioeconomic and political reality that allows for adventurers
- It has a magic item economy
- It has a medieval fantasy aesthetic, with a few things from other settings (i.e. artifice, automata), but not full-blown Steampunk (but it can be)
- Everything in it is portable to other worlds


## People
The words "race", "races", and "racial" shall not appear in the work. The section that describes the innate abilities of PCs and NPCs shall be called People, and it will explain all of the People in the setting.

> We have heard of worlds where magic hides, and must be teased out through rigorous study, and purchased dearly from the world's life force. We have seen visages of worlds where magic flows too freely, and is tamed and weaponized, perverted in its purpose, until all life is drained from the world by one means or another. This is not our world.
> 
> Our world sits in the balance between Aether and Nether. Above, the Aether stirs, ever creative, blossoming into existence from nothing. In its pure form, it is power, and potential, and all things--but far too potent for mortals. The Aether is the realm of the Divine. But Aether does not last forever. It decays--some say it evolves--but the transition is permanent. Aether becomes Fire, or Earth, or Life. It becomes the air we breathe, the water we drink. It becomes the complex elements that form the biosphere, and the simple energies that make the elements vital. And, at long last, when matter and energy have expired, they decay once more, descending into the Nether, from which they will never return.
> 
> The many elements and energies of our world keep it vital and diverse. Minerals, plants, and animals exist in abundance, all aligning with one element or another, or several, or even an ever-changing preference. And so, too, does intelligent and sentient life form its clades and niches. The many peoples of our world all have a favorite element or two, or a guiding energy that unites them. The Sylvans, full of Life, are similar to the many animals and plants of the surface world, but with the advantage of speech, tools, and complex society. The Elementals dwell where pure elemental energies ebb--in the earth's crust, in pools of fire, in deepest ocean, amidst the clouds, etc.
> 
> It is even said that, beyond our world, others peoples live similar lives. The Devi are the peoples of Aether, kin to the gods themselves. Below, the Netherkin scrape some sort of existence together in a realm of eternal decay. Some clever folk have even engineered new energies, distinct from those of nature: Artifice makes wonderful toys, and terrible weapons, and even a new sort of people: the Automata. Similarly, not all people agree on how magic ought to be used, and some have used it--intentionally or otherwise--to warp natural people and creatures into something nature never intended: the Divergent.
> 
> But people are as people do. No one element or energy is right, and none is wrong. People do good, and bad, and they change their minds. No one sits in judgment. There are godly beings, every one with a story to tell of their exploits, their virtues and vices, but there is no consensus as to who is right and who is wrong, for people believe what they wish to believe. Religions are as numerous as any other invention of people--they are an attempt to understand a Universe which is more complex, beautiful, and awesome than any work of words has ever captured. There is more mystery in the Earth and the Heavens than may ever be explored.


Gods:
- Each ethnic group has a "pantheon" of sorts. Each pantheon is an entirely different approach to religion.
- Sylvan gods are beings like Wolf, Eagle, Bear, etc, and a more powerful and distant class such as Sky, Moon, and Mother (the world itself). They don't do a lot of judging. The religion believes in constant reincarnation, without a karmic system--after all, natural is self-balancing. Sometimes you're the predator, sometimes you're the prey.
- Elemental gods are simply the most powerful elemental beings in a given area. There is no separate world in which elementals exist. Elementals are also ageless, and are absorbed into their element when they die (preferably), so there is no afterlife. Sadly, many Elementals are destroyed in order to harvest elemental crystals. This is frowned upon.


Humans:
- More sort of the "mutts" of the world. Some consider themselves "pure", but the reality is they are the genetic "average" of all the more extreme forms of humanoid out there. Different stories are told of origins--some even prefer that humans arrived from elsewhere, perhaps via lost magicks or technology--a reason for some to pursue such knowledge with zeal and even abandon.


## Magic

So Aether becomes elements and energy. More specifically, all those twinkly white things in the sky are explosions of Aether, pure and white, devolving into matter and energy spewed in every direction. Some time ago, perhaps at the direction of gods, this world was woven together from many elements and energies. Other worlds may even exist, somewhere out in the Cosmos.

But what is magic, then? Well, magic is just a continuum of possibility in a Universe where more energies exist than in ours. While thermal and electromagnetic potential exist in both Universes, only in this one does pure Fire, Air, or Life energy bind itself to matter. And thus, said energies can be coaxed apart, and formed into something useful.

The most traditional magicks are probably those of the Sylvan and Elemental peoples, at least before the increase in the complexity of civilization over the last few thousand years. For long eons prior, Sylvans and Elementals practiced traditional arts that could be called "magic". 

Sylvan "magic" is mainly incorporated into their forms, which can grow and evolve in power as they become more potent. The more esoteric and "magicky" of their arts are those involving the Spirit Realm, a coterminous space (or an extension of existing space that others cannot see). Within the context of ancient Sylvan life, this might not even be considered magic at all--although these days, only a small few practice the ancient ways.

Elemental magic is a bit more obvious, albeit restricted to the spaces and times where the energy abounds. Within nodes of elemental power, Elementals can create many effects in line with the energy they are using. Far away from such sources, they must draw on their own internal energy, which can diminish them quickly.

So is that it? What of robed wizards animating brooms? Broom-riding witches brewing potions in cauldrons?

Well, apart from things that are decidedly *not* spellcasting such as Alchemy, such magic definitely exists, and is the result of careful study and experimentation by many generations of clever practitioners (of varying ethical persuasions).

The mechanisms by which a Sylvan might call upon natural power to change their form, or by which an Elemental might cause Earth to roil or Fire to blaze, were once mysterious. Through study, practitioners have made them less so. Given that all elements and energies have a natural affinity, it becomes possible to create tools to help create overt magical effects.

For instance, a tree is a fairly advanced form of Life energy, so a branch of that tree can be used to manipulate said energy. Staves and wands are a common sight among those who wish to wield the energies of Life. Elementalism is really quite simple: earth is earth, water is water, etc. If one wishes to control fire, one needs some fire to control. Older schools of elementalism deal exclusively with manipulating what already exists in nature, and is at hand. In times past, fire elementalists would not be caught outside without a burning brazier, firebrand, or some such source of their preferred element.

But we mustn't forget that all things come from Aether, which means there exists a primeval source for any desired energy. Perhaps the greatest discovery of the magical arts--certainly the most disruptive--was that the Aether, long known not to have any direct affinity with any known physical object, does in fact have affinity with complex thought-forms: words, symbols, mathematics, geometry, etc. Careful, exhaustive study of the appearance of abstract logic in nature (e.g. hexagons in beehives, crystalline structures in rock, the golden ratio, etc) eventually yielded the unifying theorem: how abstract, otherwise unreal structures that seem only to exist in the mind ultimately link with the Aether above. And so, mages learned to call upon Aether to create their own energies.

(This has been the subject of much criticism)