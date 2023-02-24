![screenshot_20230224_200741](https://user-images.githubusercontent.com/17710938/221269701-b146835e-da93-4f86-ac22-0cd11d16565b.png)

Buffers can be used to automatically start carts. 
Each buffer can be configured with station name and stop time in seconds. After this time, the cart starts again automatically.

If more than one cart is used on a route and a buffer is already blocked by a cart, a second cart stops one block before the buffer. 
A cart in this position will no longer be started.

To bring the car back into play, a cart pusher must be used. The cart pusher block must be placed under the rail two blocks away from a buffer. This means that up to 2 additional carts can be pushed in front of a buffer.

The arrow on the cart pusher points in the pushing direction.