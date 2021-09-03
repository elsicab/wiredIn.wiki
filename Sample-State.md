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
        //in the profilre, current user can see user id 8 education and experience 
        education: {
            18: {
                user_id: 8,
                school: "Miami Dade College", 
                degree: "Associates in Art", 
                field: "Computer Science", 
                start: "August 2010", 
                end: "May 2012", 
                gpa: 3.7
            }, 
            26: {
                user_id: 8,
                school: "University of Miami", 
                degree: "Bachelors in Computer Science", 
                field: "Computer Science", 
                start: "August 2012", 
                end: "December 2014",
                gpa: 3.2
            }, 
            3: {
                user_id: 8,
                school: "University of Miami", 
                degree: "Masters in Business Administration"
            },
        },
        experience : {
            5: {
                user_id: 8,
                title: "Sales Representative", 
                company: "Best Buy", 
                location: "Doral, Florida",
                start: "August 2011", 
                end: "June 2012"
            }, 
            23: {
                user_id: 8,
                title: "Geek Squad", 
                company: "Best Buy", 
                location: "Doral, Florida",
                start: "June 2012", 
                end: "September 2013", 
                industry: "IT", 
            }, 
            12: {
                user_id: 8,
                title: "Intern (JAVA)", 
                company: "ERT Logistics", 
                location: "Davie, Florida",
                start: "January 2014", 
                end: "May 2014", 
                industry: "Software Development"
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
                created_at: "04/10/2021 10:07 PM", //created at will have date and time post was made
                liked: false //if current user has like the post
            }, 
            21: {
                id: 21, 
                author_id: 8, 
                body: "DevOps roles are super in-demand at many tech companies.", 
                created_at: "04/19/2021 12:40 AM", 
                liked: true 
            }, 
            7: {
                id: 7, 
                author_id: 8, 
                body: "Django... is it worth learning?", 
                created_at: "05/02/2021 09:27 PM", 
                liked: true 
            }, 
            32: {
                id: 32, 
                author_id: 8, 
                body: "Happy to be joining the Ultimate family this fall", 
                created_at: "06/27/2021 02:01 PM", 
                liked: true 
            },
        },
        //current user can also acces user id 8 comments and replies 
        comments:{
            9: {
                id: 9, 
                author_id: 14, 
                parent_id: 32,
                body: "Congratualtions! I wish you the best on this new career path"
            },
            24: {
                id: 21,
                author_id: 26,
                parent_id: 17,
                body: "I'm actually between React and Angular right now, don't know which to learn."
            },
            4: {
                id: 4,
                author_id: 8,
                parent_id: 2,
                body: "I interviewed with them once. Just your basic java questions."
            },
            11: {
                id: 11,
                author_id: 5,
                parent_id: 21,
                body: "Great news because that's what I want to pursue"
            },
        },
        //current user can also acces user id 8 likes 
        likes: {
            12: {
                id: 12,
                liker_id: 8,
                likable_id: 21,
                type: "post"
            },
            19: {
                id: 19,
                liker_id: 5,
                likable_id: 32,
                type: "post"
            },
            5: {
                id: 5,
                liker_id: 12,
                likable_id: 9,
                type: "comment"
            },
            22: {
                id: 22,
                liker_id: 1,
                likable_id: 14,
                type: "comment"
            },
        },
    },
    ui: {
        loading: false, 
        modal: "addExperience", 
        modal: "addEducation", 
        modal: "editProfile"
    }, 
    session: {
        currentUserId: 5
    },
    errors: {
        login: ["Invalid Credentials- Please try again."],
        postSubmit: ["Error: Post cannot be more than 300 characters"],
        commentSubmit: ["Error: Comment cannot be more than 300 characters"]
    }
}



```