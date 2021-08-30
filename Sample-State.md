## Sample State

``` javascript
{
    entities: {
        users: {
            //5 is the current user and thus it will have email in its state. The
            //visibility of other user data will depend on if they are connected or not.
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
                first_name: "Bob", 
                last_name: "Bobber", 
                pronouns: "He/Him", 
                location: "Miami, Florida", 
                industry: "Software"
            }

        }
    }
}


```