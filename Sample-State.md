## Sample State

``` javascript
{
    entities: {
        users: {
            //5 is the current user and thus it will have email in its state. The
            //visibiity of other user data will depend on if they are connected or not.
            5: {
                id: 5, 
                email: "anna@gmail.com", 
                handle: "annas_space"
            },
            //current user has access to other users basic information before connecting
            //with the, 
            8: {
                id: 8, 
                handle: "hello_bob", 
                first_name: "Bob", 
                last_name: "Bobber"
            },
            //once current user connects, they will have access to full profile of 
            //user id 8 depending on what information user id 8 has provided
            8: {
                id: 8, 
                handle: "hello_bob", 
                first_name: "Bob", 
                last_name: "Bobber", 
                pronouns: "He/Him", 
                location: "Miami, Florida", 
                industry: "Software"
            },
        },
        //once in the profile, the current user can see who user id 8 is connected too and 
        //if they share connections.
        connections: {
            12: {
                id: 12, 
                handle: "prof_alvarez", 
                first_name: "Edward", 
                last_name: "Alvarez", 
                connected: fasle
            },
            17: {
                id: 17, 
                handle: "royp", 
                first_name: "Roy", 
                last_name: "Phillips",
                connected: false
            }, 
            23: {
                id: 23, 
                handle: "reactMolly", 
                first_name: "Molly", 
                last_name: "Carlson", 
                connected: true
            }, 
            2: {
                id: 2, 
                handle: "jmendez", 
                first_name: "Juan", 
                last_name: "Mendez", 
                connected: false
            },
        },
        //current user can see posts which user id 8 has created and if they have liked
        //them
        posts: {
            11:{
                id: 11, 
                author_id: 8, 
                body: "Has anyone ever interviewed at Ultimate Software?", 
                created_at: "04/10/2021 10:07 PM" //created at will have date and time post was made
                liked: false //if current user has like the post
            }, 
            21: {
                id: 21, 
                author_id: 8, 
                body: "DevOps roles are super in-demand at many tech companies.", 
                created_at: "04/19/2021 12:40 AM" 
                liked: true 
            }, 
            7: {
                id: 7, 
                author_id: 8, 
                body: "Django... is it worth learning?", 
                created_at: "05/02/2021 09:27 PM" 
                liked: true 
            }, 
            32: {
                id: 32, 
                author_id: 8, 
                body: "Happy to be joining the Ultimate family this fall", 
                created_at: "06/27/2021 02:01 PM" 
                liked: true 
            }
        }
    }
}


```