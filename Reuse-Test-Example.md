We can use different test cases in one case. That one step can be used as reusable and can have number of steps in it.

Steps for placing the COD order -

1. Initializing the application
2. Product selection on catalog page, get product info on catalog page
3. Add product to bag on PDP page, get product info on PDP and verify info from catalog to PDP page
4. Get product info on cart page, verify product info from PDP to cart page and move to checkout from cart page
5. Login on checkout page
6. Add an address on checkout page
7. Get product info on review page, verify info from cart to review page on checkout and proceed to bag on review page
8. Select COD payment mode on checkout 4 page and proceed to place the order
9. Order placed successfully on thank you page

Steps in Testlink are -

1. User @A initialize; the application
2. Move to PDP page by calling @R Reusable_Test_Cases:MOVE_TO_PDP_PAGE_FOR_FIRST_LOWEST_PRICE_PRODUCT_ON_CATALOG;
3. @R Reusable_Test_Cases : On PDP page, get product info, add product to cart and navigate to cart page.;
4. @R Reusable_Test_Cases:On Cart page, verify product info and move to checkout page.;
5. User enters login details by calling @R Reusable_Test_Cases : REGISTERED_USER_DETAILS_ON_CHECKOUT;
6. @R Reusable_Test_Cases : ADD_NEW_ADDRESS_FOR_REGISTERED_USER
7. @R Reusable_Test_Cases:GET_AND_MATCH_PRODUCT_INFO_ON_REVIEW_PAGE;
8. Place the order by calling @R Reusable_Test_Cases:CHECKOUT_ORDER_FLOW_FOR_COD;
9. Finally verify that order is placed successfully by calling @R Reusable_Test_Cases:ON_THANK_YOU_PAGE_VERIFY_ORDER_PLACED_SUCCESSFULLY;