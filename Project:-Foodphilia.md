Title of our project, 'Foodphilia', is a combination of 'food' and 'philia', which means crazy fan of food! Under this name, food and restaurant are the core element in our project.

## Problem Statement
***


We love foods! And we need some web application to address nearby restaurants. Although Yelp did a mostly great job, there are still something to be improved.

The first thing is there are not professional food bloggers in Yelp while there are many in Instagram and we want to do the both in same web application.

The second is information of restaurants in yelp is not always represented in a very useful way.

The third is that the Google Map API used by Yelp is just a static image! Although it is easy to implement, it would be inconvenient for users to find the location.

Proposed Solution

For the first problem, we used Yelp API as basic and added professional blog as one of our main features to combine these two into one web service.

For the second, we use our own database, and hence we can make these information more helpful because we can use optimized information set.

For the third, we use Google Maps JS API (not the static one) to enable more operations (zoom in, zoom out and drag, etc.) on the map.

APIs

Yelp Fusion
Google Maps
Facebook Login
Domain Objects

Restaurant can be searched from Yelp API and can be created by 'owner' type of users. It contains restaurant informations like title, location, price, image and rating, etc.
Review can be added by customers under a restaurant. It contains a rating and a text content.
Blog can be created by a 'professional' type of user and other users can write text reviews under a blog. Blog contains images, rating and text contents.
FAQ can be created by all users including 'support' stuffs and except 'anonymous' type of users. A FAQ may have follow-up questions and answers.
Users

Admin: administrator
Owner: restaurant owner
Customer: usual customer
Professional: professional bloggers who can get paid and post some long blogs
Support: technical support stuffs who can answer technical problems
Anonymous: users who do not login
Users' Goals

Admin: control the website
Owner: control the restaurants ownered by them
Customer: seek restaurants and food blogs and then leave reviews
Professional: create professional food blogs
Support: answer frequently answered questions
Anonymous: view restaurants, blogs and faqs
User Relation with Users

Admin: control other users
Owner: own restaurants which can be viewed by other users
Customer: leave message under restaurants, faqs and blogs which can be viewed by other users
Professional: own blogs which can be viewed by other users
Support: manipulate faqs which can be viewed by other users
Anonymous: can view objects created by other users
User Relation with Domain Objects

All users (including anonymous)

​	1) can search restaurant and view search result

​	2) can view restaurant page

​	3) can view blog page

​	4) can view faqs

Admin can do most of the CRUD operations.

Owner

can create restaurant from scratch

can update/delete restaurants created by himself/herself

can create plain reviews under a blog

can create faqs

Customer

can create reviews object under restaurant

can create plain reviews under a blog

can create faqs

Professional bloggers

can manipulate professional blog which contains images, rating and text contents

can create plain reviews under a blog

can create faqs

Support staffs

can manipulate faq
Anonymous do not have special operations

Domain Relation with Domains

Restaurant have multiple reviews.
Review is created under restaurant.
Blog content can be related to certain restaurants.
FAQ content can be related to restaurants, reviews and blogs.