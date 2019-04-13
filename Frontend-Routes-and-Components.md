# Frontend Routes and Components
Components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`
The following routes, defined in App, will render components between NavBar and Footer.
* `/` (not logged in)
  *`Splash`
*`/` (logged in)
  * `Chart`
  * `NewsIndex`
    * `NewsIndexItem`
  * `StockIndex`
    * `StockIndexItem`
  * `WatchlistIndex`
    * `WatchlistIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/account`
  * `ProfileComponent`
  * `StockIndex`
    * `StockIndexItem`
* `stocks/:ticker`
  * `Chart`
  * `OrderForm`
  * `NewsIndex`
    * `NewsIndexItem`