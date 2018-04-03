# React Component Hierarchy with Wireframes

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`

## NavBar
* `NavBar`
  * Components:
    * `NavBarContainer` + `NavBar`
      * State: `session`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.session`
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522716055/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.40.23_PM.png)
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522716227/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.42.49_PM.png)

## Browse
* `BrowseContainer` + `Browse`
  * Route: `/#/`
  * State: `session`
  * Components:
    * `SearchFormContainer` + `SearchForm`
    * `FilterFormContainer` + `FilterForm`
    * `AuctionActiveIndex`
      * `AuctionActiveDetailContainer` + `AuctionActiveDetail`
    * `BidFormContainer` + `BidForm`
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522715860/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.35.44_PM.png)

## Profile
* `ProfileContainer` + `Profile`
  * Route: `/#/profile`
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522716598/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.49.05_PM.png)

## AuctionForm
* `AuctionFormContainer` + `AuctionForm`
  * Route: `/#/sell`
  * State: `session`, `entities`
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522716598/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.49.27_PM.png)

## MyBids
* `MyBidsContainer` + `MyBids`
  * Route: `/#/bids`
  * State: `entities`
  * Components:
    * `AuctionActiveIndex`
      * `AuctionActiveDetailContainer` + `AuctionActiveDetail`
    * `AuctionEndedIndex`
      * `AuctionEndedDetailContainer` + `AuctionEndedDetail`
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522716598/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.48.50_PM.png)

## MyAuctions
* `MyAuctionsContainer` + `MyAuctions`
  * Route: `/#/auctions`
  * State: `entities`
  * Components:
    * `AuctionActiveIndex`
      * `AuctionActiveDetailContainer` + `AuctionActiveDetail`
    * `AuctionEndedIndex`
      * `AuctionEndedDetailContainer` + `AuctionEndedDetail`
![](http://res.cloudinary.com/dcf4iyb6t/image/upload/v1522716598/auction%20house%20wiki/Screen_Shot_2018-04-02_at_5.48.35_PM.png)