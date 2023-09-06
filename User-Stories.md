## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page:
   * I would like to be able to enter my first and last name, email, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

## Log In
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the /login page:
   * I would like to be able to enter my email and password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the log-in form so that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages:
   * I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
As a logged in user, I want to log out via an easy-to-find log out button on the navigation bar.
* While on any page of the site:
   * I can log out of my account and be redirected to a page displaying recent FauxTweets so that I can easily log out to keep my information secure.


# Portfolio

### Create Portfolio
As a logged in user, I want to be able to create a portfolio.
   * My portfolio should be created upon account creation with no holdings.

### Read Portfolio
As a logged in user, I want to be able to view my portfolio.
* When I'm on the /portfolio page:
   * On the right hand side of the screen:
      * I can view my portfolio holdings. Each holding will show its ticker and allocation by dollar amount or percentage.
      * I can view my portfolio's sector allocation.
      * I can view my portfolio's transaction history. 
   * On the left side of my screen:
      * I can view a graph showing the fluctuations of my portfolio's total market value over specified time periods. I can toggle the time period between 1 Day, 1 Week, 1 Month, 1 Year, Month-to-Date (MTD), Year-to-Date (YTD), & Inception.
      * I can view my best & worst performers below the chart. These lists should be limited to 5.
### Update Portfolio
As a logged in user, I want to be able to update my portfolio composition.
* When I'm on any page, I can click the wallet button on the right side of my navigation bar to add more to my cash available.
* When I'm on a /stock_details page:
   * On the right hand side of the screen:
      * I can buy a stock to add to my portfolio and adjust the amount of shares/total price depending on the cash available.
### Delete Portfolio
As a logged in user, I want to be able to delete a holding in my portfolio.
* When I'm on a /stock_details page:
   * On the right hand side of the screen:
      * I can sell a stock from my portfolio and adjust the amount of shares/total price depending on the amount held within my portfolio.


# Stock Details

## Read Stock Details
As a logged in user, I want to be able to view stock details.
* When I'm on the /stock_details page:
   * On the left side of my screen:
      * I can view a graph showing the fluctuations of stock's price over specified time periods. I can toggle the time period between 1 Day, 1 Week, 1 Month, 1 Year, Month-to-Date (MTD), Year-to-Date (YTD), & Inception.
      * I can view an about section which provides an overview of the company.
      * I can view a few key statistics pertaining to the stock.


# Watchlist

### Create Watchlist
As a logged in user, I want to be able to create a watchlist:
* When I'm on a /stock_details page:
   * On the right side of a screen:
      * I can click the plus button to the right of the Watchlist dropdown toggle to create a new watchlist. This will open a modal which allows me to name the list
### Read Watchlist
As a logged in user, I want to be able to view my watchlist(s):
* When I'm on a /stock_details page:
   * On the right side of the screen:
      * I can click the Watchlist dropdown toggle to view all my current lists. Each list will also have its own dropdown toggle in order to view the stocks within that list. Each line item within the list will show the ticker, current price, and a trash icon.
### Update Watchlist
As a logged in user, I want to be able to update my watchlist(s):
* When I'm on a /stock_details page:
   * Above the right side of the chart:
      * I can easily add the specified stock to any list by clicking the plus button. If multiple lists are available, this should open a modal which allows me to choose which of my lists I want this stock added to.
### Delete Watchlist
As a logged in user, I want to be able to delete my watchlist(s):
* When I'm on a /stock_details page:
   * On the right side of the screen:
      * After clicking on the Watchlists dropdown toggle, I can click the trashcan icon to the right of the list dropdown toggle to delete the specified list. This will prompt a modal to confirm or cancel the deletion.

