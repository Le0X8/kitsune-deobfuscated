# findings

## show any text

```js
showText(Wv.Jc.ha.Bd[6].ha.Lc.Ea, 'Hello, world!', {
  size: 30,
  outline: '#000',
  color: '#0f0',
  outlinePixels: 4,
});
```

## set the marathon score text (in compass menu)

```js
Wv.Jc.ha.Ea.NW.QO.text = 'Test 123';
```

## open the compass menu

```js
openScreen(Wv.Jc.ha.Bd[6].ha.Lc.ha, 'stats');
```

## close current window

```js
Wv.Jc.ha.Bd[6].ha.Lc.ha.close();
```

## teleport to preset location

```js
teleportToLocation(Wv.Jc.ha.Bd[6].ha.Lc.tb, 'hub');
```

## disable player movement

```js
io(Wv.Jc.ha.Bd[6].ha.Lc.tb, lr).disable();
```

## make player invisible

```js
Q(Wv.Jc.ha.Bd[6].ha.Lc.tb, [Bi, M]).alpha = 0;
```

## Interdimensional teleport (dimension, room, warpPoint)

```js
Mq(
  Wv.Jc.ha.Bd[6].ha.Lc,
  new PresetLocation('interior', 'rugbydojohallway', 'rugbydojohallwayn')
);
```

## get current location data (name, dimension, ...)

```js
Wv.Jc.ha.Bd[6].ha.Lc.fm;
```

## play video

just do an interdimensional teleport into the video dimension. The room is the video id.

Keep in mind that after the video ends, you might get teleported into a minigame if it's an intro video. Also, the outro video will enable the cherry blossom effect.

## get key code for bind

```js
// Keybind 2: up
Object.entries(Wv.Jc.Dk.Jc.tb).filter((d) => d[1] == 2)[0][0];
```

## simulate key press

```js
// go forwards
const forwardsKey = Object.entries(Wv.Jc.Dk.Jc.tb).filter(
  (d) => d[1] == 2
)[0][0];
Wv.Jc.Dk.Jc.Ob[forwardsKey] = true; // w key down
```
