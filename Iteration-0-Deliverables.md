Initial client-meeting video:
https://www.youtube.com/watch?v=S3H_EkHpwKE&feature=youtu.be

Pivotal tracker link:
https://www.pivotaltracker.com/n/projects/1282904

# LoFi Mockups
![](https://github.com/navroopsingh/HepBProject/blob/master/lo-fi-mockups/1.png)
![](https://github.com/navroopsingh/HepBProject/blob/master/lo-fi-mockups/2.png)
![](https://github.com/navroopsingh/HepBProject/blob/master/lo-fi-mockups/3.png)

# Initial user stories:
## Feature: Sign up as Volunteer
As a new volunteer
So that I can retrieve access to the portal
I want to be able to follow a sign-up link

#### Background: Volunteer has navigated to the portal homepage
Given I am on the hepb homepage
When I click on the portal link
Then I should see the portal access page
And when I click “Sign up”
Then I should see the sign-up page

#### Scenario: Successful Sign-up
Given that I do not already have an account registered
And I fill in the form with all valid entries
Then I should see a notification that says “You have been sent a confirmation email”
And I should be redirected to the portal homepage
And I should see “Welcome <user’s name>”!

#### Scenario: Password mismatch
When I sign up and I retype my password
And the retyped password does not match the first
Then it should redirect me to the login page with message “Passwords do not match.”
But all other fields should still contain the valid sign-up information.

#### Scenario: One or more of the fields are empty
Given I leave one or more of the form entries empty
Then I should see the message “the field(s) [...] of the form are empty”
And I should be on the sign-up page

#### Scenario: One of the field types is invalid (including invalid email format)
Given an invalid input for a field
Then I should see the message “The field [invalid field] is invalid.”

#### Scenario: Account already exists
Given that I have already made an account with this email
When I click submit
Then I should see the message “Account [email address] already exists.”




## Feature: Log in (2 pts)
As a current HPB clinic member
So that I can interact with the portal
I want to be able to follow a log-in link

#### Background: Navigating to the portal homepage
Given I am on the hepb homepage
When I click on the portal link
Then I should see the portal access page

#### Scenario: Successful log-in as Volunteer
Given that I already have an account registered
And I fill in the form with all valid entries
Then I should be redirected to the portal homepage
And I should see “Welcome <user’s name>!”

#### Scenario: Successful log-in as a Administrator
Given that I already have an account registered
And I am authorized as an Administrator
And I fill in the form with all valid entries
Then I should be redirected to the admin portal homepage
And I should see “Welcome <admin name>!”

#### Scenario: Wrong email or password
Given that I am on the login page
And I fill in the form with one or more invalid entries
Then I should receive an appropriate error message

#### Scenario: One or more of the fields are empty
Given that I am on the sign-up page
And I leave a category empty
Then I should receive an appropriate error message