# **Motivations behind the spatial performance tool : _Live 4 Life_**

## **A dream for Free and Open source living Art : _Free parties will survive_**

**Like the composer Francis Dhomont, my main concerns in music, art and life do not concern those of “pure music”, referring only to itself, but touch on extra-musical themes (capitalism, free parties, loneliness).** 

I could qualify my sound improvisations in the same way as Francis Dhomont does for his piece _Phœnix XXI_ : **“a music that is abstract in its realisation, but figurative in its intentionality”**.

**My improvisations thus question, via the tool and the way of creating, the most important themes in my life and offer my interpretation of society**, as expressed by Luigi Nono, which is quoted by Joshua D. Parmenter (a long-time developer of SuperCollider) in every email on the SuperCollider mailing lists :

“**Every composer – at all times and in all cases – gives his own interpretation of how modern society is structured : whether actively or passively, consciously or unconsciously, he makes choices in this regard.** He may be conservative or he may subject himself to continual renewal; or he may strive for a revolutionary, historical or social palingenesis.”

The project _Live 4 Life_, which is a form of resistance to this imposed world, was born from the desire to reconnect with life. It was created in response to the world and the environment (societal, family and personal) in which I lived. I thus reflect in my improvisations this individualistic world and my disillusioned way of facing it, by **trying to use free code as much as possible, so as not to reproduce and encourage this commercial world**. Without my personal experiences or traumas in my family or in the professional world, having worked in multinational companies in the fields of banking, industry and communication, my intention of wanting to create this project in open source might never have seen the light of day.

**Not wishing to adapt my ideas to a commercial product**, I chose in 2011 to develop my own spatialised sound performance tool on the open source SuperCollider platform, with the ultimate goal of going beyond the simple sharing of listening or looking. Indeed, the ultimate objective was to tend towards a liberalisation of modes of creations, focusing more on doing it together outside the market and the sharing of creative practices open to all, by giving all the code developed over the years, like many artists who distribute their codes in open source, such as [Fredrik Olofsson](https://www.fredrikolofsson.com/code) or CHDH with [egregore](https://chdh.net/egregore_source.php) or [vivarium projects](https://sourceforge.net/projects/chdh-vivarium).

[The series of performances on capitalism _Free parties will survive_](https://www.youtube.com/playlist?list=PLfMKE2ddDHz5RLHj_hlBiAbe8XZ-wijtI), addresses the relationship to money, property and this desire to always want more. It represents my hatred for this inhuman system for me, by using and opposing it with hardcore sounds from the free parties of the 2000s, just as harsh, symbolising a certain desire for revolt, freedom, anarchy. **In my opinion, the capitalist system exacerbates and uses the failings of man such as selfishness. Unlike Adam Smith, who relies in particular on this character trait to lay down the main principles of economic liberalism, I can only believe in a system that promotes and encourages the values of equity and sharing.** In the same way as the composer [Raphaël Cendo](https://vimeo.com/240664490), I try to resist this capitalist system by taking little interest in the production of a (musical) object for an object or in the transmission of perception, but to the concrete way of realising a sharable object or transmitting an experience. However, I consider that the discourse has little scope without a voluntary act accompanying the thought. That is why my only way to deal with capitalism, was to offer improvisations from free and open source creation and production tools.

**I also have my contradictions and my development limits**, in the sense that I also use commercial products, especially with controllers or the Mac computer. **However, I try to tend towards free, at least in terms of software.** Currently, I do not use Linux, because a lot of spatialisation systems I used were connected in ethernet with Dante, which does offer drivers only for Mac and Windows. The use of Linux would then have required the purchase of an expensive and bulky sound card. And, if I chose to use cheap and professional commercial physical controllers, it is so that anyone can make the tool their own, without having to build their own interfaces.

According to Jacques T. Godbout, “**the work of art is a gift because the gift, [...] is what confirms to one another that we are not things**”. 
* How then to express this gift in music, electronic performance or digital art ? 
* **Is showing or hearing an experience or a composition a sufficient form of expression or sharing ?**
* How to transmit more and create stronger links with others, by making the barrier that separates the researcher artist from the public fade and that the latter exchange their roles ?

**My tool and technology practice aims to focus not just on what is created and entertainment, but on the how and how the work is done through code sharing and future training workshops or participative performance installations.**

On the grave of Karl Marx, there is the following epitaph: **“The philosophers have only interpreted the world in various ways. The point however is to change it”**.
**The development, promotion and almost exclusive use of open source software represented my utopian way of changing my world, however small, like a little dust to stop the capitalist machine.**

**However, by persevering in this radical position, I have also excluded myself from the “world“, because I no longer consider the profusion of electronic productions made with commercial software, even if I may like them, because they do not intrinsically transmit the idea of sharing and are not intended to put into questions dominant positions in society.**

Once, I heard an engineer artist, telling that he does not care about what the audience thinks about its performance. This vision of an artist only preoccupied by its sonic world or expression, with no real engagement for the society in its art, does not interest me in the same way.

## **A research on how to link and associate rhythm and space of sound events with dynamic, finite event-based spatialisation**

Contrary to most tools with **input-based spatialisation** from a fixed number of tracks, the tool is based on **layer- and event-based spatialisation**, which allows to control the temporality (rhythm, density, duration and amplitude) of spatialised sound events.

1. In **continuous input-based spatialisation, you choose the position or trajectory of each continuous input** (like in most spatialisation plugins such as Ircam Spat). It tends to create more simple and clear spatialisation.

2. In **finite event-based spatialisation, you choose (among a pre-defined library) the position and trajectory for several layers of events with different times of beginning and durations** (like in some creation systems allowing to control both time and space of events, such as Live 4 Life or Sound Particles). It tends to create more complex and confusing spatialisation.

## **A way to mix different spatialisation concepts and paradigms**

### Mixing object-based and channel-based paradigms

1. An **object-based paradigm (sound sent to a virtual 3D position)** involves that spatialisation can be easily reproduced to other different spatial configurations. The spatial algorithm tends to make forgive the presence of loudspeakers and be more CPU demanding, which has the effect of lowering the maximum number of spatialised events in real time.

2. A **channel-based paradigm (sound or effect sent to a physical loudspeaker position)** involves that spatialisation cannot be reproduced in the exact same way on different loudspeaker configurations. The simple spatial algorithm tends to reinforce the presence of loudspeakers and have a low CPU usage, which has the effect of increasing the maximum number of spatialised events in real time.

**Despite the tendency towards object-based paradigm for reasons of standardisation and reproduction in every space regardless of speaker setup, mixing channel- and object-based paradigms to be used on every sound event allows to take advantage of the strengths of channel approach. Sending a sound directly to a specific loudspeaker can have much more impact (and at least a different effect)** than sending it at the exact same coordinates of the loudspeaker through VBAP or ambisonics algorithm. However, it has also the effect that sequences integrating channel-based or a multichannel effect system are different according to the number of loudspeakers available and cannot be reproduced in the same way on different loudspeaker configurations.

### Mixing abstract and concrete spatialisation techniques

I categorise two main kinds of spatialisation from the point of view of the composer.

1. **Abstract spatialisation**, which **refers to a specific spatial trajectory or precise position applied to a sound**, is present in almost all spatialisation tools, maybe because it is direct and the most controllable and the easiest way to conceive abstractly a position in space. 

2. **Concrete spatialisation takes more into account the internal parameters of the sound**, either with correlation by linking a spectral parameter or intensity of the sound to a spatial dimension, or with micro/macro decorrelation – for example, on time, phase, playback speeds, transposition or distortion – which **tends to create a diffuse/contrasted space**.

# **The characteristics of this spatial performance tool**

What makes the difference with other spatialisation tools ? 

**It is not only a spatialisation tool, but a whole sound creation system to play with sequences of parameters** (rhythm, spectrum, space and effects), **integrating spatialisation at different levels, both at the heart of each sound synthesis and each loudspeaker**.

The **spatial performance tool** ***Live 4 Life*** aims to simplify the creation and control in real time of mass of spatialised sound objects on **various kinds of loudspeaker configurations (particularly stereo, quadriphonic or octophonic setups, as well as domes of 16, 24 or 32 loudspeakers...)** with several controllers (currently, you can control it with the GUI and the keyboard, and you can also add an [Akai APC Mini](https://www.akaipro.com/apc-mini), 2 tablets with [Lemur App](https://liine.net/en/products/lemur/), 2 [MIDI Fighter Twister](https://www.midifighter.com/#Twister) and a [Sensel Morph](https://morph.sensel.com)). 

# **Links to concert excerpts**

* [1-minute concert excerpt at Journées d’Informatique Musicale in May 2019: _Free parties will survive_](https://youtu.be/gtzLdNBU2as)
* [2'30 concert excerpt at Ultrasons Festival in January 2020: _Parmegiani meets SuperCollider_](https://youtu.be/PItu0WIPAFk)