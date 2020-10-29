# Login

**As an unauthorized user, I want to login, so that I can access my profile, create stories, like stories, comment on stories, follow other profiles.**
## Questions

* Will the user enter a username or an email address to login?
   * User will login via email and password
* What routes should we use for login?
   * User will login via `/login` route
* Where should the user be redirected after login?
   * User will be redirected to the `/` homepage without header
* What happens if the user doesn't exist yet?
   * Displays the message "Please enter a valid login"
* What happens if the user enters the wrong password?
   * Displays the message "Please enter a valid login"
* Should this story include allowing a user to reset their password?
   * Not yet, maybe, possibly if we have time
* Should logging in use session-based or use token-based authentication?
   * Token-based authentication

## Acceptance Criteria

## Story  -  Scott
### Creating a story

### Editing a story

### Get a story

### Delete a story


## Comments on a story  -  ??
### Creating comments on a story

### Editing comments on a story

### Getting comments on a story

### Deleting comments on a story


## Likes  -  Rhys
### Creating likes on a story

### Editing likes on a story
   * Max 50 claps, change amount

### Viewing likes on a story (GET)

### Deleting likes on a story


## User  -  Michael
### Creating a user profile

### Editing a user profile

### Getting a user profile

### Delete a user profile


## Followers/Following - Dale
### Becoming a follower (CREATE)
**As an authorized user, I want to be able to become a follower of people I like, so I can see their stories and interact with their page**

## Questions

- How will the user follow a person?
  - User will click on the Follow button which will turn into Following
- Where will the follow button appear?
  - Follow button will appear at the top of a users page
  - Follow button will also appear at the top of an article page
- What routes should we use for a user page?
  - User pages should use a `${user}.medium.com` route

## Acceptance criteria

- When I try to follow a person
  - Then the Follow button will change from Follow to Following
- When I look at the page
  - Then the Follow button will be at the top
  - It will also be at the top of each article next to the person's picture (optional)
- Given that I am a logged-in user
  - When I'm on the `${user}.medium.com` page
  - Then I will see their personal profile picture and recent stories

### Viewing followers (GET)
**As an authorized user, I want to be able to view my followers so I can see their stories and interact with their page**

## Questions

- How will the user view their followers?
  - Not sure this can be done, still trying to find out
- How will the user view other people's followers?
  - A user can see the number of followers of another user but not who is following

## Acceptance criteria

- When I try to view my followers
  - Then I'm not sure where I need to go
- When I try to view other people's followers
  - Then I can only see the amount of followers on the other user's page

### Viewing who I follow (GET)

- Following feed

**As an authorized user I want to be able to view who I am following so I can see their stories and have them appear in my homepage feed**

## Questions

- How will the user view who they're following?
  - The profile page has a number of following but not a who
  - A user can only view this once they reach more than 8 following and click on "All from following" below the pictures
  - The following are listed on a separate page with path `/me/following/people` where I can also follow and unfollow people
- How will I access more articles by who I'm following?
  - A user can go to the "Latest from Following" and click on a picture
  - Users with new stories will be placed at the top left corner of the following

## Acceptance criteria

- When I try to view who I'm following
  - Then I go to my profile page to see how many people I'm following, although not who
  - Then if I have more than 8 following I click on the "All from following" link below the "Latest from Following" section
  - Then I view everyone I'm following on a separate page with path `/me/following/people`
- When I try to access more articles from the users I am following
  - Then I go to my home page and look at "Latest from Following"
    - Then in this section the people with the newest articles appear in the top left corner

### Unfollowing (DELETE)

**As an authorized user, I want to be able to unfollow who I am following so I can view and interact with contact more in line with my current interests**

## Questions

- How will the user unfollow someone?
  - A user can unfollow someone at the top of a news article of someone they are following
  - The following are listed on a separate page with path `/me/following/people`
- What happens when a user unfollows someone?
  - The following count in their personal profile decreases
  - The user they are following dissapears from their "Latest from Following" and their "Customize your ineterests" section at `/me/following/people`

## Acceptance criteria

- When I try to unfollow someone
  - Then I go to my profile page and click unfollow or click unfollow at the top of one of their published stories
  - Then I go to my "Customize your interests" page and click unfollow
- When I unfollow someone
  - Then the count of following on my profile page decreases by one
  - Then they are removed from my "Latest from Following" on my home page
  - THen they are removed from my "Customize your interests" section




