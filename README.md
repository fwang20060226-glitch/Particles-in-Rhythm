# Particles in Rhythm

A wave curls out of thousands of white points. Each point leaves a short line behind it. As the music changes, those lines gather into a crest and break apart over a shifting reflection.

[Watch the recording](https://dems.asc.ohio-state.edu/wp-content/uploads/2026/10/%E5%B1%8F%E5%B9%95%E5%BD%95%E5%88%B6-2026-09-30-150542.mp4) · [Read the original *Tidal Memory* journal](https://dems.asc.ohio-state.edu/index.php/pressure-project-1-tidal-memory-an-audio-reactive-particle-sea/) · [Download the TouchDesigner project](https://github.com/fwang20060226-glitch/Particles-in-Rhythm/raw/refs/heads/main/Particles%20in%20Rhythm.toe)

## Play it with your own music

1. Open `Particles in Rhythm.toe` in TouchDesigner. I saved the project in build **2025.33230** on Windows.
2. Select `/project1/audiofilein1` and set **File** to a local track you have permission to use. The original reference, `Zhuyu Audio.mp3`, is not included.
3. Start the timeline and open the viewer for `/project1/out1`. Try a track that moves from a quiet passage into a strong beat. Watch what happens to the outline of the crest.

## How the wave takes shape

| Stage | Inside the patch |
| --- | --- |
| Form | I stretched a Sphere POP, disturbed its surface with noise and scattered 3,000 points across it with Sprinkle POP. |
| Motion | Feedback POP carries positions from frame to frame. Animated noise bends the paths, while CHOPs translate changes in the music into control values. |
| Trails | Trail POP keeps a short history of each point. Line Metrics and Lookup Attribute shape the strands that make the crest visible. |
| Reflection | The `lake_effect` network flips the rendered wave and distorts the reflection with noise. |

## What changed in five hours

I started with a flat field of particles to see how density and color affected the flow. Moving the source into 3D gave the wave room to curl. The bigger surprise came when I turned on the trails. A handful of dots suddenly looked like threads in a piece of fabric.

The reflection was what made me see water. Once it was in place, I kept the palette to white and cool blue against black. I spent the rest of the session adjusting how far the music could push the particles before I lost the shape of the wave.

## Credits

I documented this study under the title *Tidal Memory: An Audio-Reactive Particle Sea*.

- **Particle technique** — [Particle-wave tutorial by 布鲁斯Qing](https://www.bilibili.com/video/BV1RsTw6JEVp/)
- **Audio analysis** — *A More Accurate Beat Detection* by Bileam Tschepe (elekktronaut)
- **Music in the original recording** — *珠玉* by Shan Yichun (单依纯)
