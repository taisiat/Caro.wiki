``` js
{
	entities: {
		users: {
            1: {
                id: 1,
                first_name: "Vin",
                last_name: "Diesel",
                approved_to_drive: false,
                is_superhost: true,
                is_clean_certified: true,
                email: "vin@diesel.com",
                phone_number: "111-111-1111",
                profile_pic_url: "https://i.imgur.com/example.jpg",
                created_at: "2021-05-01T00:00:00.000Z"
            }
        },
		cars: {
            1: {
                id: 1,
                make: "Dodge",
                model: "Charger",
                year: 1970,
                mpg: 15,
                doors_count: 2,
                seats_count: 5,
                category: "Muscle Car",
                automatic: false,
                description: "Designed by Sean Smith and built to absolute perfection (as far as some beliefs) by SpeedKore. Featured as a minor car character in “The Fate of the Furious” and slightly more prominently in “F9” (aka “F9: The Fast Saga” or “Fast & Furious 9”). Gifted to Vin Diesel as a birthday present from the cast.",
                guidelines: "Please return the car in the same condition as you received it. No smoking, no pets, no off-roading, no speeding",
                daily_rate: 1000,
                location: [37.92836210660829, -122.35291441475073],
                active: true,
                host_id: 1
                created_at: "2021-05-01T00:00:00.000Z"
            }
        },
        trips: {
            1: {
                id: 1,
                status: "pending",
                start_date: "2021-05-05",
                end_date: "2021-05-08",
                start_hour: 12,
                end_hour: 8,
                delivery_info: "I will meet you at the airport.",
                protection_plan: "standard protection plan",
                payment_method: "credit card",
                price: 3000,
                driver_id: 2,
                car_id: 1,
                created_at: "2021-05-01T00:00:00.000Z"
            }
        },
        carReviews: {
            1:{
                id: 1,
                star_rating: 5,
                cleanliness_rating: 5,
                maintenance_rating: 5,
                communication_rating: 5,
                convenience_rating: 5,
                accuracy_rating: 5,
                review: "This car is amazing!",
                driver_id: 2,
                car_id: 1,
                created_at: "2021-05-01T00:00:00.000Z"
            }
        },
        carFavorites: {
            1: {
                id: 1,
                driver_id: 2,
                car_id: 1
            }
        },
        badges: {
            1: {
                id: 1,
                title: "All-Star Hosts",
                description: "All-Star Hosts are the most experienced and responsive hosts on Turo. These outstanding hosts have completed at least 10 trips in the last year, and consistently go the extra mile, earning excellent reviews from guests."
            },
            2: {
                id: 2,
                title: "Cleaning & disinfection training",
                description: "This host has completed training on enhanced cleaning and disinfection practices that use the latest recommendations compiled from the CDC, EPA, WHO, and vehicle detailing experts."
            }
        },
        userBadges:{
            1: {
                id: 1,
                user_id: 1,
                badge_id: 1
            }
        },
        features: {
            1: {
                id: 1,
                title: "Must be 21+ to book"
            }
            2: {
                id: 2,
                title: "Backup camera"
            }
        },
        carFeatures:{
            1: {
                id: 1,
                car_id: 1,
                feature_id: 1
            }
        },
        extras: {
            1: {
                id: 1,
                title: "Child safety seat",
                description: "",
                price: 35
            },
            2: {
                id: 2,
                title: "Prepaid refuel",
                description: "Save time, make drop-off a breeze, and avoid additional fees by adding this Extra, which allows you to return my car at any fuel level. Price includes up to a full tank of gas.",
                price: 80
            }
        },
        tripExtras:{
            1: {
                id: 1,
                trip_id: 1,
                extra_id: 1
            }
        },
        carImages: {
            1: {
                id: 1,
                car_id: 1,
                image_url: "https://i.imgur.com/example.jpg"
            }
        },
        icons: {
            1: {
                id: 1,
                icon_id: 1,
                image_url: "https://i.imgur.com/example.jpg"
            }
        }
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		tripErrors: [],
        carReviewErrors: [],
	}
}
```