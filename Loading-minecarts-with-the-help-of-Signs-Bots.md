![screenshot_20230225_144238](https://user-images.githubusercontent.com/17710938/221360219-e5fafbf3-c212-4475-9a72-2df24a9af9b4.png)

To load/unload a minecart, you need:
- a signs bot
- a sign "add to cart" or "take from cart"
- a cart sensor

The sensor must be placed behind the rail, the sign on top of the rail. 
To place the sign, remove a stationary cart if necessary.

By means of the sign "add to cart", the bot takes one item stack from slot one from its own inventory, drops it into the cart, and starts the cart afterwards.

By means of the sign "take from cart", the bot picks up one item stack from the cart, moves this stack into its own inventory at slot one, and starts the cart afterwards.