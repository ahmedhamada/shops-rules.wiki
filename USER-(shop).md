## register

link:http://men3m.com/shops/users/register

method:post

parameters: (email pass your_name phone city)

*required (fb whatsapp shop_place shop_name shop_details shop_place_details)


***


## login


link:http://men3m.com/shops/users/login

method:post 

parameters: (user pass)

***

## logout

link:http://men3m.com/shops/users/logout 

method:get 

parameters:no parameters

***

## get all user info

link:http://men3m.com/shops/users 

method:get 

parameters: no parameters required -- * required login

*** 
## get shop details
link:http://men3m.com/shops/users/get_shop_details/5


method:get


[*] use this link + use get_products_by_shop to get all products at shop
to get all the shop

***

## fast login

link:http://men3m.com/shops/users/login_fast/7 

method:get 

parameters: no parameters required 

*instead of 7 put user id to login with


***

## list all users 
_admin only_

link:http://men3m.com/shops/users/list_users


***


## disable_user
_admin only_

link:http://men3m.com/shops/users/disable_user/5

instead of 5 put user id 


***


### enable_user
_admin only_

link:http://men3m.com/shops/users/enable_user/5

instead of 5 put user id