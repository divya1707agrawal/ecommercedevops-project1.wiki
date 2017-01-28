Homepage.jsp
Firstly i did this page as bootstrap page and give lots of links like about us,contact us,login,register,logout,edit category,edit supplier,edit product,payment confirmed mycart.
Links are shown according to role----
If customer loggedin then about us ,contact us,logout,mycart,products will active
If admin loggedin then about us ,contact us,logout,edit product,edit supplier,edit category,payment confirmation will active.
If user is newly then he/she register herself/himself.But user already have account then directly he/she can login.After login register link will disappear and logout link will active.
In this i did validation functionality like firstly checks that userid password is correct or not.If it is not correct then message will come that "invalid Credentials". But if userid password is correct then it will again check that loggedin user is customer or admin?
If it is customer then he/she see and buy products,search products,see her/him cart and edit link are not available for her/him.But if user is admin then he/she can edit product,edit supplier,edit category.And only Admin can do confirm payment.
After all this things I made carousel.

