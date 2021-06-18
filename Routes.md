# Routes

### Front-end Route: `/`

This page is the homepage.
It will have splash links to go to product listings per category/era.

Corresponding back-end routes:
* `GET /`

## Search results

### Front-end Route: `/search/:search-term`

This page is the search results page, showing product listings corresponding to the search.

Corresponding back-end routes:
* `GET /search/:search-term`

## Login

### Front-end Route: `[modal]`

This modal is for logging in.

Corresponding back-end routes:
* `GET [login]`
* `POST [login]`

## Product Listing Page

### Front-end Route: `/:category/`
[Categories are from database, and are links in navbar: Antiquities, Medieval, Modern, Future]

This will display a page showing product listings belonging to that category.  

Corresponding back-end routes:
* `GET`

### Front-end Route: `/products/:productId`

This will display a page for a specific product.

Corresponding back-end routes:
* `GET`
* `PUT` (if owner)
* `DELETE` (if owner)

### Comments/Reviews: