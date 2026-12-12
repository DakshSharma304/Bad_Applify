# Bad Applify
turns any video into Bad Apple!

## Algorithm

My algorithm is very fast and efficient due to the fact that Bad Apple is black and white. It simply takes the number of bright pixels and dark pixels needed, uses a simple greedy algorithm at the border to assign the brightest pixel to border the darkest and so on, until the borders are made, then just places the remaining bright pixels in bright spots and dark pixels in dark spots in an opposite gradient to each other.

At first, I coded a greedy that checked contrast for every possible dark pixel and chose one, but then I realized that was unnecessary. It gives slightly better quality(allegedly, I can't see the difference) but its not noticable and this algorithm is 79x faster.

## Inspiration

Obamify by Spu7nix and all of those Bad Apple! but... videos