## 1.Skeleton Horses burning during day with armor on
Described behavior usually happens as a result of Skeleton Horses Spawn mod's config (located at .minecraft/config/skeletonhorsesspawn.json5) values. 
In order to fix the issue, one must change `shouldBurnSkeletonHorsesInDaylight` to `false` in the config, so the whole file looks like this:

        
    // The chance a skeleton that has spawned on the surface is riding a horse.
	// min: 0.0, max: 1.0
	"chanceSurfaceSkeletonHasHorse": 0.1,
	// If enabled, burns skeleton horses when daylight shines upon them.
	"shouldBurnSkeletonHorsesInDaylight": false,
	// If enabled, a skeleton horse with rider will only spawn on the surface.
	"onlySpawnSkeletonHorsesOnSurface": true
