## get category

//all category

link scheme:http://men3m.com/shops/categories/get_all_categories

//master category

link scheme:http://men3m.com/shops/categories/get_master_categories

//get all sub category of category

link scheme:http://men3m.com/shops/categories/getsub_categ_ofcategory/2

***
## add category

link:http://men3m.com/shops/categories/add_category

method:post

inputs:

categ_name


sub_categ_of


picture[not required]


***
## update category

link:http://men3m.com/shops/categories/update_category


method:get


inputs

categ_name


sub_categ_of


is_available

***
## disable & disable category


enable

link:http://men3m.com/shops/categories/enable_category/5

disable

link:http://men3m.com/shops/categories/disable_category/5


{id} of the category in the link

***
## get products by category
link:http://men3m.com/shops/categories/single_category/5

[*]need some optimization and some tests