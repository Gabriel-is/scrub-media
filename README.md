# scrub-media

Screenshots, GIFs and short clips of [scrub](https://scrub.tobe.you), the video player, for its web page.
Served to the page through the jsDelivr CDN. Kept out of the site repo on purpose: the site repo holds no binaries.

## Footage credits

The clips show scenes from Blender Foundation open movies, used under Creative Commons licences:

- **Sintel** © copyright Blender Foundation | durian.blender.org ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))
- **Tears of Steel** © copyright Blender Foundation | mango.blender.org ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))
- **Big Buck Bunny** © copyright 2008, Blender Foundation | www.bigbuckbunny.org ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))
- **Elephants Dream** © copyright 2006, Blender Foundation / Netherlands Media Art Institute | www.elephantsdream.org ([CC BY 2.5](https://creativecommons.org/licenses/by/2.5/))
- **Caminandes: Gran Dillama** © Blender Foundation | caminandes.com ([CC BY](https://creativecommons.org/licenses/by/3.0/))

Subtitles are the films' community translations from download.blender.org.
The clips are silent; the films' soundtracks are not used.

## Files

`showcase/`: the clips and stills on the scrub page (H.264, silent, 1280 wide), each with a poster frame (`.jpg`).
Link them from the page by commit, e.g.
`https://cdn.jsdelivr.net/gh/Gabriel-is/scrub-media@<commit>/showcase/glow.mp4`,
so a cached file never changes under the page.
