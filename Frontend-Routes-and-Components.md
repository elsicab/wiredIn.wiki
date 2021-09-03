## Frontend Routes and Components

### Organization for Frontend Components:
* Root
  * App 
    * `Navbar` (Links in navbar change in accordance if signed in or not)
    * [Main Component]

***
### If not logged in 
*  `/`
   * `Header`
   * `JoinPrompt`
   * `SearchPrompt`
   * `ConnectPrompt`
*  `/join`
   * `SingupForm`
*  `/login`
   * `LoginForm`

***
### If logged in 
* `/user/:id/home` (current user feed)
   * `LeftNavbar`
      * `Image`
      * `CurrentUserInfo`
      * `Connections`
  * `MainFeed`
     * `Posts` 
        * `Comments`   
           *`Replies`  
        * `Likes`
  * `RightNavbar`
     * `NewsLinks`
     * `CoursesLinks`
* `/user/:id`
  * `Profile`
     * `MainUserInfo`
     * `Experience`
     * `Education`
     * `Dashboard`
        * `ProfileViews` 
     * `Activity`
        * `Connections`
* `/user/:id/network`
     * `Connections`
        * `ConnectionList`
        * `AddConnections`
* `/user/:id` (visiting another connected user's page)
   * `Profile` (access to all information provided by profile owner)
***

### Either
* `/search`
   * `SearchBar`
      * `Results`
         * `People`
         * `Jobs`
* `/user/:id` (visiting another user's page which is not a connection)
   * `Profile` (access to basic information provided by profile owner (example: name, picture))
   * `AddConnection`
   * `Activity`
       *`Comments`
       *`Liked`
       *`Shared`


***
### Modals
* editProfile
* addExperience 
* addEducation
* createPost