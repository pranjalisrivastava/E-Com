ecommerce-frontend/

├── public/
│   ├── images/
│   │   ├── banners/
│   │   ├── men/
│   │   └── women/
│   ├── icons/
│   ├── index.html
│   └── favicon.ico
│
├── src/
│   ├── index.js
│   ├── App.js
│
│   ├── pages/
│   │   ├── Login/
│   │   ├── SignUp/
│   │   ├── ForgotPassword/
│   │   ├── ResetPassword/
│   │   ├── Home/
│   │   ├── CategoryProducts/
│   │   ├── SearchResults/
│   │   ├── ProductDetails/
│   │   ├── Cart/
│   │   ├── Checkout/
│   │   ├── OrderDetails/
│   │   ├── OrderHistory/
│   │   ├── ProfileEdit/
│   │   ├── AddressEdit/
│   │   ├── Wishlist/
│   │   └── NotFound/
│
│   ├── components/
│   │   ├── Navbar/
│   │   │   ├── Navbar.js
│   │   │   ├── CategoryMenu.js
│   │   │   ├── SearchBar.js
│   │   │   └── MoreMenu.js
│   │   ├── HomeSections/
│   │   │   ├── HeroBanner.js
│   │   │   ├── GenderSection.js
│   │   │   ├── TrendingCategories.js
│   │   │   ├── NewArrivals.js
│   │   │   └── BestSellers.js
│   │   ├── ProductCard/
│   │   ├── CartItem/
│   │   ├── PaymentSummary/
│   │   ├── InputField/
│   │   ├── Footer/
│   │   └── ProtectedRoute.js
│
│   ├── context/
│   │   ├── AuthContext.js
│   │   ├── CartContext.js
│   │   └── WishlistContext.js
│
│   ├── services/
│   │   ├── api.js
│   │   ├── authService.js
│   │   ├── userService.js
│   │   ├── addressService.js
│   │   ├── productService.js
│   │   ├── cartService.js
│   │   ├── orderService.js
│   │   └── wishlistService.js
│
│   ├── utils/
│   │   ├── validators.js
│   │   └── constants.js
│
│   └── styles/
│       └── global.css
│
├── .env
└── package.json