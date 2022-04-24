## Core Feature 1 (User Profile)

As a user, I want to be able to create my profile

Test Steps:
1. Click on “Sign in” link on the navigation bar
2. Click on “Sign Up” link on the Sign in page
3. Fill in the sign up form with the info below:
    - First Name : Jordan, Last Name: Peterson,
    - Email: jpeterson@gmail.com, Password: 12341234, Phone no- 431-399-5710
4. Click “Sign Up” button to create an account
5. Click on “Sign in” link again 
6. Fill in the form with the above email and password

Expected Result:
- All the buttons that are mentioned should be on the application and navigate to the referred form/page when clicked
- Should be able login after signing up for an account 
- Should not be able to login with an unregistered email and password

## Core Feature 2 (Posting Ad Listings)

As a seller, I want to post an ad listing
Pre-conditions:
- Has a registered account

Test Steps: 
1. Click the “Sign In” button on the top right of the navigation bar
2. Fill in your registered email and password
3. Click the “Login” button
4. You’re now logged in with your account
5. Click “Post” link on the navigation bar
6. Fill in the Form as follows:
    - Type “New Couch” in the Title field
    - Select “New” in the Condition drop-down option
    - Select “Sofa” in the Category drop-down option
    - Type “Trendy, unique couch code:1234321” in the Description field
    - Type “Winnipeg” in the City field
    - Select “MB” in the Province drop-down option
    - Attach any file that ends in .png, .jpg as an image
    - Type 100 in the Price field
7. Click “Post” button

Expected Result:
- All the buttons that are mentioned should be on the application and navigate to the referred form/page when clicked
- A listing with the title “New Couch” and the description “Trendy, unique couch code:1234321” should be created
- Should see this listing on the Search page by clicking on the “Search” button on the top navigation bar.
- Should see this listing on the My Listings page by clicking on the “My Listings” button on the top navigation bar.

## Core Feature 3 (Listings filter/catalog)

As a user, I want to be able to filter and catalog ad listings

Pre-conditions:
- Multiple listings with Condition “Used” and Category “Bed” are already posted by Fujiji’s users
- Multiple listings with Condition “New” are already posted by Fujiji’s users
- Multiple listings with Category “Other” are already posted by Fujiji’s users

Test Steps:
1. Click the “Search” button on the navigation bar
2. You can now see all the listings posted by Fujiji’s users
3. On the search bar, click on the options icon beside the magnifying glass icon
4. Select “Used” in the Condition drop-down option
5. Select “Bed” in the Category drop-down option
6. Click the “Apply” button

Expected Result:
- All the buttons that are mentioned should be on the application and navigate to the referred form/page when clicked
- Only listings with Condition “Used” and Category “Bed” should be shown on the Search page
- Listings with Condition “New” should not be shown on the Search Page
- Listings with Category “Other” should not be shown on the Search Page

## Core Feature 4 (Boost an Ad)

As a seller, I want to boost my ad listing

Pre-conditions:
- Has a registered account
- Has multiple listings in “My Listings” page

Test Steps: 
1. Click the “Sign In” button on the top right of the navigation bar
2. Fill in your registered email and password
3. Click the “Login” button
4. You’re now logged in with your account
5. Click “My Listings” link on the navigation bar
6. Click on a specific listing to see the listing info and boost info
7. Click “Boost” button on the listing info page
8. Select “30 Days Boost” from Boost package option
9. Click “Buy” button after selecting the package
10. Fill in the payment form with the info below:
     - Email: abc@gmail.com
     - Card Number : 4242 4242 4242 4242
     - Expiry Date: 05/25, CVC: 123
     - Postal Code: R3T 3C1
11. Click “Pay” button
12. Click “Search” link on the navigation bar
13. The boosted listing should be showed at the top
14. Click “My Listings” link on the navigation bar
15. Boost another listing by following above steps from 6-11 and choose “15 Days Boost” instead as boost package
16. Boost another listing by following above steps from 6-11 and choose “3 Days Boost” instead as boost package

Expected Result:
- All the buttons that are mentioned should be on the application and navigate to the referred form/page when clicked
- Should see these boosted listings are in the descending order based on the duration of the boost on the Search page by clicking on the “Search” button on the top navigation bar.
- Should see the listings which are not boosted comes at the end of the boosted listings based on creation date
- Should see the info that the ad is boosted when you click on an boosted ad from the “My Listings” page

## Core Feature 5 (Comments)

As a Fujiji user, I want to leave comments on a listing 

Pre-conditions:
- Has a registered account
- Multiple listings are already posted by Fujiji’s users

Test steps:
1. Click the “Sign In” button on the top right of the navigation bar
2. Fill in your registered email and password
3. Click the “Login” button
4. You’re now logged in with your account
5. Click the “Search” button on the top navigation bar
6. You can now see all the listings posted by Fujiji’s users
7. Click on one of the listings
8. Fill out the comment form with “Is this limited edition?”
9. Click “Comment” button

Expected Result:
- All the buttons that are mentioned should be on the application and navigate to the referred form/page when clicked
- A comment “Is this limited edition?” with your name on it and the posted date should be created under the listing that you selected
- A notification that says “Successfully submit a comment!” should appear

 
