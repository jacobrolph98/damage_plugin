This library provides various components, messages & systems to handle the storage & change of health of entities. 
```
let npc_entity = commands.spawn((
    Name::new("NPC"),
    Health(100.),
    // Optional components
    MaxHealth(100.), // Recommended to cap healing to reasonable levels
    MinDamage(5.), // Damage under this value will be ignored
    MaxDamage(20.), //Damage over this value will be reduced to this value
    DamageMultiplier(2.), // Incoming damage will be multiplied by 2
    HealMultiplier(2.), // Incoming healing will be multiplied by 2
    Armour { // Halves incoming damage given this rating
            rating: 2.,
            formula: |damage, rating| damage * (1.0 / rating)
        },
)).id();

damage_msg.write(DamageMessage {
    target: npc_entity,
    source: None,
    amount: 20.,
});

heal_msg.write(HealMessage {
    target: npc_entity,
    source: None,
    amount: 10.,
});

for fatality in fatal_hits_msg.read() {
    info!("Entity has 0 health, despawning");
    commands.entity(fatality.target).despawn();
}
```
Interface with this library with the following;
### Messages
- Write DamageMessage
    - Target entity, amount, and optionally source entity
- Write HealMessage
    - Target, amount, optionally source
- Read FatalHitMessage
    - Written when an entity's health reaches 0
- Read ReportDamageMessage / ReportHealMessage
    - Written when damage/healing is inflicted, reporting the amount dealt after modifiers were applied

### Components
- Health, f32
    - Naturally, everything this plugin interacts with requires this component
- MaxHealth (optional)
    - Health will not go above this value 
- DamageMultiplier
    - Multiplies incoming damage
- HealMultiplier
    - Multiplies incoming healing
- MaxDamage
    - Incoming damage will be capped to this value
- MinDamage
    - Incoming damage less than this value will be ignored
- Armour
    - Provide an armour rating & custom formula which receives and returns an f32

Want to add damage types in the future