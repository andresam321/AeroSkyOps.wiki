# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

2. ### Parking Spot
* Add Parking Spot
 * As a logged-in employee, I want to be able to add a parking spot to the database.
 * then I'm on the /add-parking-spot page:
   * I can enter details like spot number, location, and any notes.
    * So that I can keep track of available and occupied parking spots.
     * Update Parking Spot
      * As a logged-in employee, I want to be able to update the parking spot with a new aircraft.
       * When I'm on the /update-parking-spot/:id page:
        * I can change details like the assigned aircraft, spot number, location, and any notes.
         * So that I can manage and reassign parking spots as needed.
           * Delete Parking Spot
            * As a logged-in employee, I want to be able to delete a parking spot.
         * When I'm on the /parking-spots or /parking-spot/:id pages:
               * I can click "Delete" to remove a parking spot from the database.
        * So that I can keep the parking spot list up to date and remove outdated entries.
            * View Parking Spots
    * As a logged-in or logged-out user, I want to be able to view all parking spots.
        * When I'm on the /parking-spots page:
        * I can see a list of all parking spots with details like spot number, location, and assigned aircraft.
      * So that I can view the current state of parking spots.
3. ###  Aircraft
* Add Aircraft
   * As a logged-in employee, I want to be able to add an aircraft to a parking spot.
    * When I'm on the /add-aircraft page:
     * I can enter details like tail number, model, and assigned parking spot.
       * So that I can keep track of all aircraft in the system.
        * Update Aircraft
        *  As a logged-in employee, I want to be able to update the aircraft info.
          *  When I'm on the /update-aircraft/:id page:
           *  I can change details like the tail number, model, and assigned parking spot.
             * So that I can manage and update aircraft information as needed.
            * Delete Aircraft
        * As a logged-in employee, I want to be able to delete an aircraft.
    * When I'm on the /aircraft or /aircraft/:id pages:
        *  I can click "Delete" to remove an aircraft from the database.
            *  So that I can keep the aircraft list up to date and remove outdated entries.
             * View Aircraft
            * As a logged-in or logged-out user, I want to be able to view all aircraft.
        * When I'm on the /aircraft page:
             * I can see a list of all aircraft with details like tail number, model, and assigned parking spot.
         * So that I can view the current state of aircraft. 


4. ### Owner
    * Add Owner
    * As a logged-in employee, I want to be able to add an owner to an aircraft.
    * When I'm on the /add-owner page:
       * I can enter details like first name, last name, and any notes.
        * So that I can keep track of aircraft ownership.
          * Update Owner
            * As a logged-in employee, I want to be able to update owner info.
             * When I'm on the /update-owner/:id page:
               * I can change details like the first name, last name, and any notes.
                * So that I can manage and update owner information as needed.
                   * Delete Owner
                    * As a logged-in employee, I want to be able to delete an owner.
                       * When I'm on the /owners or /owner/:id pages:
                   * I can click "Delete" to remove an owner from the database.
                 * So that I can keep the owner list up to date and remove outdated entries.
                * View Owners
               * As a logged-in or logged-out user, I want to be able to view all owners associated with an aircraft.
             *  When I'm on the /owners page:
           *  I can see a list of all owners with details like first name, last name, and associated aircraft.
      *  So that I can view the current state of ownership.


5. ### Fuel Order
   * Add Fuel Order
    * As a logged-in employee, I want to be able to add a fuel order under a specific owner's name.
       * When I'm on the /add-fuel-order page:
          *  I can enter details like fuel amount, date, and owner's name.
            * So that I can keep track of fuel orders.
             *  Update Fuel Order
             *   As a logged-in employee, I want to be able to update the fuel order.
                *  When I'm on the /update-fuel-order/:id page:
                  *  I can change details like fuel amount, date, and owner's name.
                    * So that I can manage and update fuel order information as needed.
                       * Delete Fuel Order
                    *  As a logged-in employee, I want to be able to delete a fuel order.
                   *  When I'm on the /fuel-orders or /fuel-order/:id pages:
                  *  I can click "Delete" to remove a fuel order from the database.
                *  So that I can keep the fuel order list up to date and remove outdated entries.
                * View Fuel Orders
               * As a logged-in or logged-out user, I want to be able to view all fuel orders.
           * When I'm on the /fuel-orders page:
       * I can see a list of all fuel orders with details like fuel amount, date, and owner's name.
   * So that I can view the current state of fuel orders.