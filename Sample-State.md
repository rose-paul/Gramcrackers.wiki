```javascript
{
    entities: {
        users: {
            17: {
                id: 17,
                username: "pvd909"
            },
        
            29: {
                id: 29,
                username: "dima89"
            }

            19: {
                id: 19,
                username: "yzerman19"
            }
        },

        posts: {
            1: {
                id: 1,
                userId: 17,
                caption: null
            },

            2: {
                id: 2,
                userId: 17,
                caption: "I could eat this every day!"
            },

            3: {
                id: 3,
                userId: 29,
                caption: null            
            }

        },

        comments: {
            10: {
                id: 10,
                body: "where is this",
                postId: 1,
                userId: 29,
                parentCommentId: null
            },

            11: {
                id: 11,
                body: "you ATE that????",
                postId: 2,
                userId: 29,
                parentCommentId: null
            },

            12: {
                id: 12,
                body: "sure did",
                postId: 2,
                userId: 17,
                parentCommentId: 11
            }
           
        },

        likes: {
            1: {
                id: 1,
                userId: 98,
                likeableId: 70,
                likeableType: "Comment"
            },
            
            2: {
                id: 2,
                userId: 17,
                likeableId: 77,
                likeableType: "Comment"
            },
            
            3: {
                id: 3,
                userId: 14,
                likeableId: 79,
                likeableType: "Post"
            }
        },

        followers: {
            10: {
                id: 10,
                userId: 19,
                followerId: 20
            },

            14: {
                id: 14,
                userId: 19,
                followerId: 82
            },

            18: {
                id: 18,
                userId: 17,
                followerId: 19
            }
        }

    },
    errors: {
        login: ["Incorrect username/password combination"],
        comment: ["Comment cannot be blank"]
    }
}
```