# Overwatch Heroes
A list of overwatch heroes

# Technologies
```
Frontend - `React` (16.8.4), `Twitter Bootstrap (4.3.1)`
Backend - `Ruby on Rails` ( Ruby:` 2.6.0`, Rails: `6.0.2.beta` )
```
# Setup
1. Clone the repository
```
git clone git@github.com:gajendrajena/overwatch_heroes.git
```
2. Install Postgresql
```
brew install postgresql
brew services start postgresql
```
3. Install Dependencies
```
cd overwatch_heroes
bundle install
```
4. Create Database
```
rake db:create
```
5. Setup seed data
```
rake db:setup
```
6. Run server
```
rails s
```
7. To run testcases
```
rails test
```
# Deployment

This application is currently deployed at https://overwatchheros.herokuapp.com/

** The application supports following features.

  1. Interface to display list of heroes

  2. Infinite scroll pagination

  3. Working deployment on https://overwatchheros.herokuapp.com/



# Credits
Gajendra Jena
