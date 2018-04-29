## get all products without any pagination

link:http://men3m.com/shops/product/all_products_no_pagination

method:get 

parameters: no parameters required

***

## get all products with pagination

link:http://men3m.com/shops/product/all_products_with_pagination

method:get

parameters: page ==> page number *required 

products_per_page => number of products per page   *not required default 10


[ * ] attention you can use link:http://men3m.com/shops/product/count_all_products to use in paggination it return the number of all products to make pagination

***
## get one products

link:http://men3m.com/shops/product/single_product/5

method:get 

parameters: in the link (5)

***
## get products by shop id

link:http://men3m.com/shops/product/get_products_by_shop/5

method:get

parameter: at url

***
## create product

*must be logged in

link:http://men3m.com/shops/product/create 

method:post 


parameters: [p_name , p_details , categ_id , quantity , price , sale] [*]can be empty


use this lisk to test the function ==>> link:http://men3m.com/shops/product/upload 

***

## delete product temprary

link:http://men3m.com/shops/product/delete_product_temprary/5

method:get

parameters: in the url instead of (5)


*you must log in
***
## delete product permanentely - it will remove the row with picture

link:http://men3m.com/shops/product/delete_product_permanently/5


method:get 

parameters: in the url instead of (5)

*you must log in
***

## update the product

link:http://men3m.com/shops/product/update_product/5


method:post 

parameters:[p_name , p_details , categ_id , quantity , price , sale] *can be empty


*set product id in the url
***



## make product unavailable


_for admin_


link:http://men3m.com/shops/product/make_product_unavailable/5

*product id in the url

***

## delete product temprary
link:http://men3m.com/shops/product/delete_product_temprary/5


_for user_


*product id in the url
***

## delete product permanently

_for user_

_will delete with the product picture_

link:http://men3m.com/shops/product/delete_product_permanently/5


*product id in the url

