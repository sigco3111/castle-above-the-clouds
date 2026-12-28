# Castle above the clouds

![The castle on its cliff above the clouds](preview.jpg)

A realistic medieval castle in the sky that runs in your browser. Walk through it, talk to the people who live there, collect things, follow quests, and ride a dragon.

**[Open the castle](https://kiaramarku.github.io/castle-above-the-clouds/)** (best on a computer)

Made by [Kiara Marku](https://github.com/KiaraMarku) with [Claude](https://claude.com), using the new Opus 5.6 model, and [three.js](https://threejs.org).

## Make your own world

This project is open source. Star it, fork it, and change whatever you want.

```
git clone https://github.com/KiaraMarku/castle-above-the-clouds.git
cd castle-above-the-clouds
python3 -m http.server
```

Then open http://localhost:8000. There is nothing to install or build.

- `talk.js`: the characters, what they say, the quests and the objects. Start here, it is the easiest file to change
- `life.js`: people, doors, dragon, sounds and everything that moves
- `index.html`: the page, the light and the rendering
- `nav.js`: how you find your way around the castle

## Licence

The code is under the [MIT licence](LICENSE). The 3D models are not: they keep the licences below, so keep the credits if you use them.

| Models | Author | Licence |
| --- | --- | --- |
| The queen, the prince, his wife, the witch princess, the tower princess | Kiara Marku | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Ivorae](https://sketchfab.com/3d-models/ivorae-the-faceless-queen-aa8b7dd2a24540728e7c8bcdd47926cb), [Alderic](https://sketchfab.com/3d-models/alderic-the-sovereign-king-dd5502e4eca64b9f8e4b0ba357831b06), [Elysavra](https://sketchfab.com/3d-models/elysavra-the-emerald-court-princess-888290bef223497ca7e00d1fc0d43ead), [Ordeval](https://sketchfab.com/3d-models/ordeval-the-gilded-lionheart-f13b4ac4767a4904b52566391e4699a1), [Eirvanna](https://sketchfab.com/3d-models/eirvanna-the-ivory-frost-oracle-8956fbef43bf4db9a9cae95987bab55b), adapted | [6 (Atahan3D)](https://sketchfab.com/Atahan3D) | CC BY 4.0 |
| [Theodora](https://sketchfab.com/3d-models/princess-nun-royal-queen-74b7fd7e20db45438ca7516911257c89), adapted | [Prozone](https://sketchfab.com/Furnitures) | CC BY 4.0 |
| [Knights](https://sketchfab.com/3d-models/medieval-knight-sculpture-game-ready-6cdd055b4afa41eb9360dbbfe75c7f10), adapted | [by__Rx](https://sketchfab.com/by__Rx) | CC BY 4.0 |
| [Guards](https://sketchfab.com/3d-models/fuse-civilian-1-6fc4bddf4d364e6b9fa2f050011e03ce) and [servants](https://sketchfab.com/3d-models/fuse-civilian-2-671bd73d045f47b4952fe2899772e124), adapted | [Leonardo Carvalho](https://sketchfab.com/livrosparacriancas) | CC BY 4.0 |
| Icons, some adapted | Lorc, Delapouite and contributors, [game-icons.net](https://game-icons.net) | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Stone, props and sounds | | Public domain |
