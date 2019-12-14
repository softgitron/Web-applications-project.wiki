# Features overview
This page quickly mentions notable features of this application

## Authentication
Authentication is pretty secure if we don't count only partial https support. Passwords are encrypted and salted with unique salt in the database. Tokens are encrypted and can be revoked by administrator when needed.

## Search
Application has full text search that can search from users post titles and post text with same query and return and show those results.

## Easy deployment
Since application is fully Docker compatible it's pretty easy to deploy. 