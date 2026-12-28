# enclosure-terrain-2

Terrain for the [enclosure scanner](https://github.com/ObuObuHub/enclosure-lidar-detector), part 2 of 4 (north 333–374).

- **Source:** *LAKI III* airborne LiDAR, terrain model at 0.5 m, © ANCPI, for the counties of Dolj, Gorj, Mehedinți and Caraș-Severin, Romania,
  from [`tumulus-lidar-tiles`](https://github.com/ObuObuHub/tumulus-lidar-tiles). **Modified:** averaged to cells of 2 m, heights rounded to 2 cm.
- **Files:** `t/N_E.tile`, 1 × 1 km each, N and E in km (EPSG:3844, Stereo 70). The first four bytes hold the first height (float32, little-endian);
  the rest is a lossless WebP picture of the differences between neighbouring heights.
