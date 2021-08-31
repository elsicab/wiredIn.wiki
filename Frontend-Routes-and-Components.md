## Frontend Routes and Components

### Organization for Frontend Components:
* Root
  * App 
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
* `/user/:id` (visiting another connected user's page)
   * `Profile` (access to all information provided by profile owner)
* `/user/:id` (visiting another user's page which is not a connection)
   * `Profile` (access to basic information provided by profile owner (example: name, picture))
***

### Either
* 
* 
* 
* 
* 
* 
* 

***
### Modals
* add experience 
* add education
* create post