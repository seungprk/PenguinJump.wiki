Welcome to the PenguinJump wiki!

Double jump (second move action applied only once while the penguin is in the air) is implemented in the GameScene instead of the Penguin SKSpriteNode subclass because the initial TouchesBegan is outside of the Penguin node.

The Iceberg Generator takes care of figuring out when to create new icebergs and when to remove them. The IcebergGenerator's update method should be called during the GameScene's update while a game is in session.

The Iceberg class is used mostly by the Iceberg Generator. The one instance when the GameScene needs to call the sink(_:completion:) method in the Iceberg class is after detecting a collision between the penguin's shadow and an iceberg (meaning the penguin has landed on it). 