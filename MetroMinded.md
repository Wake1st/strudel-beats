# Metro Minded

```
samples('github:switchangel/pad')
let chords = chord("<Bbm9 Fm9>/4").dict('ireal')

$: s("[bd hh*2]*4").bank("tr909").dec(.1).gain(.1)
$: s("<[0!3 cp]!3 [bd cp*6]>").dec(.2).gain(.2)

$: chords.offset(-3).voicing().s("gm_epiano1:4").phaser(6).room(.2).gain(.1)
$: s("swpad:3").scrub("{0.1!2 .15@3 0.4!2 <0.6:1.2>}%8").gain(.3)

$: n("<0!2 1*3>").set(chords).mode("root:c2")
  .voicing().s("gm_acoustic_bass"),
  chords.n("[0 <9 5 <4 8>>*2](<5 7>,8)")
  .anchor("G3").voicing()
  .segment(5).clip(rand.range(.4,.8))
  .room(.75).shape(.75).delay(.25)
  .fm(sine.range(3,9).slow(5))
  .lpf(sine.range(500,1000).slow(3)).lpq(5)
  .rarely(ply("2")).chunk(4, fast(2.5))
  .gain(perlin.range(.12, .18))
  .mask("<0 1 1 0>/16")
```
