Welcome to the API-Project wiki!

![dbschemaairbnb](https://user-images.githubusercontent.com/102115797/185704571-a65985c8-1354-40ee-a059-000394f5383e.PNG)
)

Redux State Shape 

1. store = {
1.   session: {},
1.   spots: {
1.     spotId: {
1.       spotData,
1.     },
1.     avgRating,
1.     previewImage,
1.   },
1.   bookings: {
1.     bookingId: {
1.       bookingData,
1.       userData,
1.     }
1.   },
1.   reviews: {
1.     reviewId: {
1.       reviewData,
1.       userData,
1.     }
1.   }
1. }






created one slice of state per spots, bookings, and reviews. Spots should include spotData, avgRating and previewImage. The other features follow similar principles.

             
  
1. Features List: 
1. Feature: Spots - Required 1st feature with Full CRUD
1. Feature: Bookings
1. Feature: Reviews
1. Feature: Favorites
1. Bonus: Spots search
1. Bonus: Messaging
1. Bonus: User/host profiles
1. Bonus: AWS Upload
1. Bonus: Google Maps on search
