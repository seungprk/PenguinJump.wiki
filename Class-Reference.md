Penguin

jump(_:) -> takes in a velocity CGVector (GameScene doesn't use this directly)

Iceberg Generator

init(view:camera:) -> uses the camera of the game scene to figure out when to generate and delete icebergs

update() -> place inside GameScene update override
updateCurrentBerg(_:) -> used to figure out which iceberg the penguin is on (to choose left/right in a fork)

Iceberg

land() -> called when the penguin is not in the air and intersects with the iceberg
sink(_:completion:) -> called when landed to start sinking