The Vertex particle system<sup>[1](#partsys)</sup> allows you to define sophisticated, dynamic visual effects for your weapons without the need to animate them manually. The system consists of two parts: `particleType`s and `particleEmitter`s, both of which are defined in `animations.xml`.

### `particleType`

This determines how your particles look and behave once created.

**Attributes:**
* `name` - A unique identifier for the `particleType`.

**Child Tags:**
* `anim`
  * **Value:** The name of an `anim` for the particle to use.
  * **Attributes:**
    * `animated` (optional) - The specified `anim` will progress through its frames over time if `true`. `false` by default.
    * `random` (optional) - The specified `anim` will start on a random frame if `true`. `false` by default.
    * `lifetime` (optional) - If `true`, the specified `anim` will start on its first frame regardless of the value of `random`, and will play one complete cycle during its lifetime. If `false`, the specified `anim` will play at the speed specified in its `time` tag, looping if `time` is shorter than the particle's lifetime. `false` by default.
* `colors` (optional) - The `color` tag can have unlimited `color` children. Particles progress through their colors linearly through their lifetime.
  * **Child Tags:**
    * `color`
      * **Attributes:**
        * `r` - The red value of the color (0-255).
        * `g` - The green value of the color (0-255).
        * `b` - The blue value of the color (0-255).
        * `a` - The alpha value of the color (0-1).
* `lifetime` - A particle's lifetime will be a value between `min` and `max` upon creation. The value of `lifetime` decreases as time progresses, and the particle is destroyed when it reaches 0.
  * **Attributes:**
    * `min` - The minimum lifetime of the particle in seconds.
    * `max` - The maximum lifetime of the particle in seconds.
* `speed` (optional) - The speed a particle travels at will be a value between `min` and `max` upon creation.
  * **Attributes:**
    * `min` - The minimum speed of the particle in pixels per seconds.
    * `max` - The maximum speed of the particle in pixels per seconds.
    * `increment` (optional) - The change in speed to apply to the particle every second.
* `direction` (optional) - The direction a particle travels in will be a value between `min` and `max` upon creation. Refer to the [Weapon Orientation Diagram](#weapon-orientation-diagram) to see which values correspond to which direction relative to the weapon from which the particle is emitted.
  * **Attributes:**
    * `min` - The minimum direction of the particle in degrees.
    * `max` - The maximum direction of the particle in degrees.
    * `increment` (optional) - The change in direction to apply to the particle every second.
* `orientation` (optional) - A particle's orientation determines the rotation of its `anim`. It will be a value between `min` and `max` upon creation. Refer to the [Weapon Orientation Diagram](#weapon-orientation-diagram) to see which values correspond to which direction relative to the weapon from which the particle is emitted.
  * **Attributes:**
    * `min` - The minimum orientation of the particle in degrees.
    * `max` - The maximum orientation of the particle in degrees.
    * `increment` (optional) - The change in orientation to apply to the particle every second.
    * `relative` (optional) - If `false`, the particle's rotation will be `orientation`. If `true`, the particle's rotation will be `orientation + direction`. `false` by default.
* `scale` (optional) - The size of particle's `anim` is multiplied by its `scale`. It will be a value between `min` and `max` upon creation. 
  * **Attributes:**
    * `min` - The minimum scale of the particle.
    * `max` - The maximum scale of the particle.
    * `increment` (optional) - The change in scale to apply to the particle every second.

#### **Weapon Orientation Diagram**

These angles are relative to the orientation of the weapon. A particle with a `direction` of 90 degrees will always travel in the same direction as the weapon's projectile.

![part-ref](https://github.com/ChronoVortex/FTL-HS-Vertex/assets/33610911/5436ea4e-fea7-4866-8e9a-3e9e748ee8cd)

#### **Example**

In this example, the emitter creating the particles has a `count` of 3 and an `x` and `y` value equal to the weapon's fire point.

```xml
<particleType name="rgb_smoke">
    <anim animated="true" random="true" lifetime="false">explosion_repair</anim>
    <colors>
        <color r="255" g="0" b="0" a="1"/>
        <color r="0" g="255" b="0" a="0.67"/>
        <color r="0" g="0" b="255" a="0.33"/>
        <color r="255" g="255" b="255" a="0"/>
    </colors>
    <lifetime min="3" max="3"/>
    <speed min="30" max="40" increment="-15"/>
    <direction min="0" max="90" increment="0"/>
    <orientation min="90" max="90" increment="90" relative="true"/>
    <scale min="0.5" max="1" increment="0.5"/>
</particleType>
```

![part-type-anim](https://github.com/ChronoVortex/FTL-HS-Vertex/assets/33610911/96f47db7-8932-445f-9051-aa461b02132c)

***

### `particleEmitter`

This determines when, where and how many of your particles are created.

**Attributes:**
* `name` - A unique identifier for the `particleEmitter`.

**Child Tags:**
* `type` - The name of a `particleType` for the emitter to use.
* `on` - The event during which the emitter creates particles. Valid events include:
  * `FIRE` - Particles are emitted from the weapon when it fires.
  * `EXPLOSION` - Particles are emitted from the weapon's projectile when it hits something.
* `x` and `y` - The location at which to create the particles, relative to wherever their event causes them to emit from.
* `count` - The number of particles to create every time the event is triggered.
* `renderUnderShip` (optional) - If `true`, particles created by this emitter will be rendered under the ship hull sprite. `false` by default.
* `shape` (optional) - If defined, particles can be created anywhere inside a given area instead of only at the point defined by `x` and `y`. Refer to the [Emitter Area Diagram](#emitter-area-diagram) for a visual representation. Valid shapes for the area include:
  * `LINE`
  * `RECT`
  * `ELLIPSE`
* `w` and `h` (optional, required if `shape` is defined) - The width and height of the emitter area.

#### **Emitter Area Diagram**

![emit-area-ref](https://github.com/ChronoVortex/FTL-HS-Vertex/assets/33610911/ae5d13a9-68fd-4f69-8b5e-be8f03b7bca3)

#### **Example**

```xml
<particleType name="part_explosion_missile1">
    <anim animated="true" lifetime="true">explosion_missile1</anim>
    <lifetime min="0.5" max="0.7"/>
</particleType>
<particleEmitter name="emitter_explosion_scatter">
    <type>part_explosion_missile1</type>
    <on>EXPLOSION</on>
    <x>-40</x>
    <y>-40</y>
    <count>7</count>
    <renderUnderShip>false</renderUnderShip>
    <shape>ELLIPSE</shape>
    <w>80</w>
    <h>80</h>
</particleEmitter>
```

![emitter-anim-ref](https://github.com/ChronoVortex/FTL-HS-Vertex/assets/33610911/fe167460-bc5d-4019-9c24-f49ba1c4f19a)

***

### `blueprints.xml`

Once you've defined your particles in `animations.xml`, you can attach emitters to weapons inside `blueprints.xml` using the following syntax:

```xml
<weaponBlueprint name="WEAPON_NAME">
    <particleEmitters>
        <particleEmitter>
            <!-- Takes all the same child tags as the particleEmitter in animations.xml -->
        </particleEmitters>
        <particleEmitter name="emitter_name" /> <!-- You can assign an emitter defined in animations.xml to the
                                                     weapon using the name tag. If you do so, any child tags
                                                     you define here will override the ones derived from the
                                                     particleEmitter in animations.xml -->
        <!-- the particleEmitters tag can hold unlimited particleEmitter children. -->
    </particleEmitters>
</weaponBlueprint>
```

***

1. <a name="partsys">If you're unfamiliar with the concept of a particle system, you can learn more [here](https://en.wikipedia.org/wiki/Particle_system).</a>
