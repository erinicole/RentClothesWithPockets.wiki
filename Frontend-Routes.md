Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/products`
  + `Clothing`
    + `Dresses`
    + `Tops`
    + `Bottoms`
    + `Jumpsuits and Rompers`
+ `/shop/designer/itemname`
+ `/ShoppingCart`
+ `/users/:userId`
  + `ProfileComponent`
  + `ReviewIndex`
    + `ReviewIndexItem`
