# Moon Coordinate Approximation

There are many moons in Starbase, but only one of them has a WarpGate. The remaining moons must be piloted to manually and exist **far, _far_** away from GPS range. In order to place the moons in Atlas, I approximated their coordinates with information collected by the community and some math.

## The Directional Vector

The first part of the math is the directional vector. This is a measurement of direction from a point inside GPS range towards a target moon. Essentially, by measuring this we end up with a 'line' in space pointing towards the moon.

Measuring this directional vector is tricky. In order to do it, I contracted a ship design known as the Astrolabe from SHIPMAKERS. It has a max-length thing hull with receivers positioned equidistant from each other with aligned head positions.

These receivers let us define a 'line'. We use separate IPS Mono implementations on each receiver to get 4 coordinates, and then those coordinates let us define a line in 3D space.

## The Precision Problem

YOLOL is only precise to 3 decimal places. In addition, there is a minimum world distance a receiver must move before its value is updated. The combination of these things creates a problem when measuring directional vectors at very far out objects.

The further an object is away from you, the more the directional vector's precision matters. At extreme distances, even a change of 0.0001 on a vector measurement translates to 100,000s of kilometers down the line. But since YOLOL's precision is limited, we need to come up with a solution.

The two in-game solutions include:
1. Make the ship longer. The further apart the receivers are, the more precise a vector you can measure.
2. Take multiple vector measurements to better approximate the object's position.

#1 isn't really an option in-game without some wacky live welding shenanigans. Plus, to make a ship long enough for the precision we need, we'd have to combine like 100 ships together. So #1 is out.

Thus, I attempted #2. Measuring multiple vectors is ideal and allows us to double check our math from multiple perspectives. To do this, we change our position when we measure the vector.

But we run into another problem... GPS range. In order to measure a vector, we need to be within GPS range. Given the range of the transmitters, we can only get out to about 1,000,000 meters in any direction. For the best precision, we want our various vector starting points to be as far apart from each other as possible so the directional vectors are significantly different from each other.

With the ideal positioning, we go a million meters north and a million meters south... right on the edges of GPS range. This gives us a difference of about 2 million meters between vector starting points.

But, I discovered in practice that even this isn't enough. The moons are **so far away** that 2 million meters isn't enough of a difference to make up for YOLOL's lack of precision.

## External Calculations

In order to bypass YOLOL's precision, we do the multilateration GPS math _outside_ of the game in Google Spreadsheets. This lets us keep significant figures through operations and gives us a much more precise result.

So instead of calculation the GPS coordinates of each transmitter in-game, we export comma separated lists of raw Receiver strength values and then do the math 100% outside of the game from there.

This was enough to give accurate vector directions.

## The Distance

We then need a distance from the starting point to the target moon. Lucky for us, capital ships gave this to us.

When a capital ship jump chip is loaded, the exact jump distance to the destination is displayed in the UI. This lets us use capital ship jumps as 'rulers' to get precise distance measurements to moons.

Of course I did not have the motivation or the time to make a capital myself. So I have collected distances from players and groups in the community for use in the math. Of course their measurements can't be 100% perfect from the spots I measured my directions to the moon's center... but it is enough to let us place the moons in their approximate locations.

## Increasing Precision

In order to better place the moons, we have a few options. But they take a good amount of in-game time and work. Given the game's slowed development, I no longer have the motivation to use this methods myself solo. If you are reading this and are interested in helping me better place the moons in Atlas, hit me up on Discord at Fryke#0746

1. The first option is to properly record multiple directional vectors for each moon at different starting positions. We can then compare the estimated intersection points with the distances we have to better confirm moon positions.
2. The second option is to great grand vector measurement ships that span very long distances. The longer the ship, the more accurate the directional measurements.
3. And the third option is to use capital ships not only as distance rulers, but as directional rulers as well. We can't place receivers on a capital ship, but we can make a makeship receiver 'ruler' that we can carry around and then **snap** it to the capital's frame. If we execute a jump from a moon to a point within GPS range and then use the snappable-receiver-ruler on the capital ship's hull, we end up with a perfectly aligned directional vector, a perfect starting point, and a perfect distance. This is the ideal method as of writing this article, but I do not have a capital, chips, or the motivation necessary to do it myself.