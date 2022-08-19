Welcome to the API-Project wiki!

![dbschemaairbnb](https://user-images.githubusercontent.com/102115797/185704571-a65985c8-1354-40ee-a059-000394f5383e.PNG)
)

Redux State Shape 
store = {
   session: {},
      spots: {
        spotId: {
            ...spotData,
         },
           avgRating
           previewImage: {
            images : {
                  imageId: {
                       imgUrl
         }
        }
       } 
     } ,
       bookings: {
          bookingId: {
              ...bookingData: 
               ...userData,
               ...spotData,
               ...reviewData
          },
        reviews: {
            reviewId: {
               ...reviewData:
                ...userData,
                 ...spotData,
                 ...bookingData,
              },

               images: {
                  imageId: {
                       imgurl
         },
}

created one slice of state per spots, bookings, and reviews. Spots should include spotData, avgRating and previewImage. The other features follow similar principles.

             
  
Features List: 
Feature: Spots - Required 1st feature with Full CRUD
Feature: Bookings
Feature: Reviews
Feature: Favorites
Bonus: Spots search
Bonus: Messaging
Bonus: User/host profiles
Bonus: AWS Upload
Bonus: Google Maps on search
