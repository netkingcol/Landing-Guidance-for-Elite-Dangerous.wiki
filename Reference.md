This section provides detailed reference information on various aspects of the Landing Guidance package.

### Contents

[Calculate the bearing between two positions](#calculate-the-bearing-between-two-positions)\
[Calculate the distance between two positions](#calculate-the-distance-between-two-positions)\
[Calculate the slope to the destination](#calculate-the-slope-to-the-destination)

### Calculate the bearing between two positions

The formula for computing the bearing between two sets of latitude/longitude co-ordinates is:

```
    θ = atan2( sin Δλ ⋅ cos φ2 , cos φ1 ⋅ sin φ2 − sin φ1 ⋅ cos φ2 ⋅ cos Δλ )
```

where (φ1,λ1) is the start point, (φ2,λ2) the end point, and Δλ is the difference in longitude.

In the context of Landing Guidance, the start point is the current position of the ship as it flies in orbital cruise, and the end point is the target landing location on the planetary surface.

#### External reference

For further reading, this web page is useful: [Calculate distance and bearing between lat/lon points](https://www.movable-type.co.uk/scripts/latlong.html)


### Calculate the distance between two positions

The formula for computing the distance, as the crow flies, between two sets of latitude/longitude co-ordinates is given by the haversine formula:

```
    a = sin²(Δφ/2) + cos φ1 ⋅ cos φ2 ⋅ sin²(Δλ/2)
    c = 2 ⋅ atan2( √a, √(1−a) )
    d = R ⋅ c
```

where (φ1,λ1) is the start point, (φ2,λ2) the end point, and R is the radius of the planet/moon.

In the context of Landing Guidance, the start point is the current position of the ship as it flies in orbital cruise, and the end point is the target landing location on the planetary surface. The radius of the body becomes available when the ship enters orbital cruise.

#### External reference

For further reading, this web page is useful: [Calculate distance and bearing between lat/lon points](https://www.movable-type.co.uk/scripts/latlong.html)

### Calculate the slope to the destination

The slope to the destination, as reported to the pilot in Landing Guidance, is no more than the angle below the horizontal to the target location. This calculation ignores the curvature of the body and is found from:

```
    slope = atan(altitude/range)
```

This calculation may seem crude and inaccurate, and it's fair to say that it is relatively meaningless while the target location is 'over the horizon'. It becomes more useful as the ship approaches its destination and the assumption of a flat planet can be allowed.