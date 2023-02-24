![screenshot_20230224_182644](https://user-images.githubusercontent.com/17710938/221247083-a68f40de-4e5c-4471-94ef-163991dcb5f8.png)

The speed of the carts is mainly influenced by power rails. Brake rails are irrelevant, the cart does not brake here. The maximum speed is 8 m/s. This assumes a ratio of power rails to normal rails of 1 to 4 on a flat section of rail. A rail section is a series of rail nodes without a change of direction. After every curve / kink, the speed for the next section of the route is newly determined, taking into account the swing of the cart. This means that a cart can roll over short rail sections without power rails.

In order to additionally brake the cart at certain points (at switches or in front of a buffer), speed limit signs can be placed on the track. With these signs the speed can be reduced to 4, 2, or 1 m / s. The "No speed limit" sign can be used to remove the speed limit. But this only works for Minecart and Techage carts. 

The speed limit signs must be placed next to the track so that they can be read from the cart. This allows different speeds in each direction of travel.

Speed limit signs are necessary in areas with more than one junction/railroad switch. If a cart drives with full speed (8 m/s) and the server has some lag, it could happen that for a change of direction the cart then uses the wrong junction.

Other use cases for speed limit signs are at stations or the last few meters before buffers to reduce speed for a more realistic look.