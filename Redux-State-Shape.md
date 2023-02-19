```javascript
store = {
    session: {
        user: { UserData }
    },
    spots: {
        allSpots: {
            [spotId]: {
                SpotData
            }
        },
        singleSpot: {
            spotData,
            SpotImages: [
                {
                    SpotImageData
                }
            ],
            Owner: {
                OwnerData
            }
        },
        userSpots: {
            [spotId]: {
                spotData
            }
        }
    },
    reviews: {
        spotReviews: {
            [reviewId]: {
                ReviewData,
                User: {
                    UserData
                },
                ReviewImages: [
                    {
                        ReviewImageData
                    }
                ]
            }
        },
        userReviews: {
            [reviewId]: {
                ReviewData,
                User: { UserData },
                Spot: { SpotData },
                ReviewImages: [ ReviewImageData ]
            }
        },
        orderedSpotReviews: [
            {
                ReviewData,
                User: { UserData },
                ReviewImages: [ ReviewImageData ]
            }
        ]
    }
}
```