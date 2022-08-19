Welcome to the API-Project wiki!

![dbschemaairbnb](https://user-images.githubusercontent.com/102115797/185704571-a65985c8-1354-40ee-a059-000394f5383e.PNG)
)

Redux State Shape 

* > ``{ 
* > store = {
* >   session: {},
* >   spots: {
* >     spotId: {
* >       spotData,
* >     },
* >     avgRating,
* >     previewImage,
* >   },
* >   bookings: {
* >     bookingId: {
* >       bookingData,
* >       userData,
* >     }
* >   },
* >   reviews: {
* >     reviewId: {
* >       reviewData,
* >       userData,
* >     }
* >   }
* > }
* > }``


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
