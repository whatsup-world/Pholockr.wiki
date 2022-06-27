```js
store = {
    seeesion: {}
    images: {
        imageUrl,
        user: {user information whoever uploaded this image},
        comments: {
            comment,
            user: {userName who wrote the comments}
        }
    },
    comments: {
        comment,
        imageData: {imageId that belongs to},
        userData: {userId that belongs to}
    },
    albums: {
        albumData,
        images: {
            imageUrl,
            comments: {
                comment,
                user: {userName who wrote the comments}
            }
        }
    }
    allImages: [shows all images that user uploaded]
}
```