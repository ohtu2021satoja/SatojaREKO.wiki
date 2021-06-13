### [0. Producer's Welcome Page (Täällä taas!)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/9921b2e1-10fe-4eb9-8ff8-a62bb0112259/)

- **suggestion**: this page is only shown to those users, who have no markets assigned (new seller)

- includes a short welcoming message

- prompts user to start selling by choosing the markets they want to sell in

  - there is a link to [Producer's Profile Page (Tuottajan profiili)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/b362c90a-cce0-4cf2-aa09-f3a270cdec31/)


### [1. Producer's Profile Page (Tuottajan profiili)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/b362c90a-cce0-4cf2-aa09-f3a270cdec31/)

- user can add a photo and update their info

  - **question:** should we offer an option to add a photo from Facebook?

- when user selects their first market to sell in, we ask for additional info (company name, address, ZIP code, municipality, business ID, web site url and about section)

- client stores updated user object in a reducer (AuthedUser)

  - when that happens is still being looked at:

    a. option: after value of form input changes

    b. option: when user navigates away from the Profile Page

    c. option: some time after a change has been made

- client sends updated user object to the server (PUT, /api/users/:id, {user})

- **new feature suggestion**: user has an option to preview their own [Producer's Public Profile Page (Tuottajan Julkinen Profiili)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/63bbb74d-157d-462c-beb2-576f55a27e21/)


### [2. Orders Page 1 (Tilaukset 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/81977181-6f57-4761-a834-4c1fab0bf2a3/)

a. option: client gets user's **current orders** from the server (GET, /api/orders/seller/:id) 

  - if no orders are returned form the server, user is prompted to add products

  - if server returns orders, client stores them in a reducer (sellerOrders)

b. option: as above, but all user's orders (past and present, cancelled and deleted) are returned and stored in a reducer (sellerOrders)

- if orders exist, they are sorted by **current events** (ascending order)

- user can tap on an event to view current orders for that event

  - user gets directed to Orders Page 2 (Tilaukset 2)

- user can tap on Order History (Tilaushistoria-nappi) to view past orders

  - user gets directed to [Order History Page 1 (Tilaushistoria 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2e0dfd8d-b56f-44c7-83cb-3c8125be317a/)

- user can tap on Cancelled and Deleted Orders (Peruutetut tilaukset & tilauksista poistetut tuotteet -linkki)
    - user gets directed to [Cancelled and Deleted Orders Page (Peruutetut ja poistetut tilaukset)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/093b754d-c6f4-47c3-84ef-f6875242dc0d/)


### 3. Orders Page 2 (Tilaukset 2)

a. option: client fetches user's **current orders** from a reducer (sellerOrders)

  - if no orders are returned, client gets user's **current orders** from the server (GET, api/orders/seller/:id) and stores them in a reducer (sellerOrders)

b. option: user's **current orders** are passed as props from [Orders Page 1 (Tilaukset 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/81977181-6f57-4761-a834-4c1fab0bf2a3/) or [Producer's Public Profile Page (Tuottajan Julkinen Profiili)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/63bbb74d-157d-462c-beb2-576f55a27e21/)

c. option: client gets user's **current orders** from the server (GET, /api/orders/seller/:id) and stores them in a reducer (sellerOrders)

1. [Products Tab (Tuotteet-välilehti)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/b6cc7f55-a9ec-40a0-87c0-60e8e50e8deb/)

  - user is shown, which products have been ordered for the upcoming event and at what quantity

  - user can tap on one of the listed products

    - a list of buyers for that product will be shown (amount purchased, total price, name and order number)

    - **question:** should there be a down arrow icon indicating that product info can be extended?

  - user can tap on the right arrow icon on the right side of the buyer info

    -view changes to [Buyers Tab (Tilaajat-välilehti)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/d34bd634-9d77-48f0-a28c-fee7fc72233f/)

    - the order details of the chosen buyer are shown extended

2. [Buyers Tab (Tilaajat-välilehti)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/993b2557-2360-4d33-be2b-13402b4c4520/)

  - user is shown a list of buyers who have ordered products for the upcoming event 
    
  - user can tap on the down arrow icon on the right side of the buyer info

    - the buyer's order will be shown extended

    - icon changes to up arrow

  - user has a option to delete the buyer's order

  - user can return to [Orders Page 1 (Tilaukset 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/81977181-6f57-4761-a834-4c1fab0bf2a3/) by tapping on the back arrow icon (top left)


### [4. Order History Page 1 (Tilaushistoria 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2e0dfd8d-b56f-44c7-83cb-3c8125be317a/)

a. option: client fetches user's **past orders** from a reducer (sellerOrders)

  - if no orders are returned, client gets user's **past orders** from the server (GET, /api/orders/seller/:id)

    - if orders are returned, client stores them in a reducer (sellerOrders)

b. option: user's **past orders** are passed as props from [Orders Page 1 (Tilaukset 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/81977181-6f57-4761-a834-4c1fab0bf2a3/) or [Producer's Public Profile Page (Tuottajan Julkinen Profiili)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/63bbb74d-157d-462c-beb2-576f55a27e21/)

c. option: client gets seller's **past orders** from the server (GET, /api/orders/seller/:id) and stores them in a reducer (sellerOrders)

- if user has had orders in the past, they are shown a list of past events sorted by date (descending order)

  - user can tap on an event to view past orders for that event

    - user gets directed to Order History Page 2 (Tilaushistoria 2)

- if there are no past orders, user is notified


### 5. Order History Page 2 (Tilaushistoria 2) - akin to [Cancelled Orders Page (Peruutut tilaukset)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/9c05081e-d089-4991-8a26-ff65c5a29150/)

- user's **past orders** are passed as props from [Order History Page 1 (Tilaushistoria 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2e0dfd8d-b56f-44c7-83cb-3c8125be317a/)

- user can tap on the down arrow icon on the right side of the buyer info
 
 - the buyer's old order will be shown extended

 - icon changes to up arrow

- user can return to [Order History Page 1 (Tilaushistoria 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2e0dfd8d-b56f-44c7-83cb-3c8125be317a/) by tapping on the back arrow icon (top left)


### [6. Cancelled and Deleted Orders Page (Peruutetut ja poistetut tilaukset](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/093b754d-c6f4-47c3-84ef-f6875242dc0d/)

a. option: client fetches user's **cancelled and deleted orders** from a reducer (sellerOrders)

  - if no orders are returned, client gets user's **cancelled and deleted orders** from the server (GET, /api/orders/seller/:id)

    - if orders are returned, client stores them in a reducer (sellerOrders)

b. option: user's **cancelled and deleted orders** are passed as props from [Orders Page 1 (Tilaukset 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/81977181-6f57-4761-a834-4c1fab0bf2a3/)

c. option: client gets seller's **cancelled and deleted orders** from the server (GET, /api/orders/seller/:id) and stores them in a reducer (sellerOrders)

- if cancelled or deleted orders exist, they are shown a list of past events sorted by date (descending order)

  - user can tap on an event to view cancelled or deleted orders for that event

    - user gets directed to [Cancelled Orders Page (Peruutut Tilaukset)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/9c05081e-d089-4991-8a26-ff65c5a29150/)

- if there are no cancelled or deleted orders, user is notified


### [7. Cancelled Orders Page (Peruutut Tilaukset)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/9c05081e-d089-4991-8a26-ff65c5a29150/)

a. option: those buyers that have **cancelled orders or deleted products** posted by the user are passed as props from [Cancelled and Deleted Orders Page (Peruutetut ja poistetut tilaukset)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/093b754d-c6f4-47c3-84ef-f6875242dc0d/)

b. option 2: client gets those buyers that have **cancelled orders or deleted products** posted by the user from the server (GET, api/orders/seller/:id) and stores them in a reducer (sellerOrders)

- user can tap on the down arrow icon next to the buyer's name 

  - the [buyer's cancellations](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/9e8c62f3-846c-4698-b136-63d7e239f417/) will be shown extended

  - icon changes to up arrow

- user can return to [Cancelled and Deleted Orders Page (Peruutetut ja poistetut tilaukset)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/093b754d-c6f4-47c3-84ef-f6875242dc0d/) by tapping on the back arrow icon (top left)


### [8. New Product Post Page (Uusi ilmoitus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/243cde26-d28f-46b7-b481-f667efdf38c5/)

- user fills the form for new product listing (category, image, title, description, is it organic, how product is priced, tax, price, unit measure, quantity, time limit for orders and at which events product is listed)

- user can tap on Preview (Esikatselu-nappi) to preview the new product listing

  - user gets directed to [Preview Page (Esikatselu)]((https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/ef8c1313-3068-44f2-9e77-0b9386ae5429/))

    - the Preview Page has more than one version depending on the product category


### [9. Preview Page (Esikatselu)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/ef8c1313-3068-44f2-9e77-0b9386ae5429/)

- user is shown a preview of their new product listing
 
    - the preview may look different depending on the product category

- user can tap on the back arrow icon

  - user gets directed back to [New Product Post Page (Uusi ilmoitus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/243cde26-d28f-46b7-b481-f667efdf38c5/) and make changes to the listing

- user can tap on Publish (Julkaise-nappi) to publish the new product listing without changes 
 
  - user is [notified of success](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/ba5ce4d0-b28c-4172-9808-754a7cd4396c/) and prompted to add another product listing

  - if users opts for New Product Listing (Luo uusi ilmoitus)

    a. option: client stores the new product in a local state (products: [{product a}])

    b. option: client posts the new product object to the server (POST, /api/products/seller:id, {product}) and stores it in a reducer (sellerProducts)

     - user gets directed back to [New Product Post Page (Uusi ilmoitus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/243cde26-d28f-46b7-b481-f667efdf38c5/)

  - if user doesn't want to add more products

    a. option: client stores the local product list in a reducer (sellerProducts)

    b. the product has already been posted and stored

- **feature change suggestion**: user has an immediate option to publish the new product and add another

  - user taps on Publish and Add Another Listing (Julkaise ja luo uusi ilmoitus -nappi)

    - client stores the new product in a local state (products: [{product a}])

    - user is notified of success and gets directed back to [New Product Post Page (Uusi ilmoitus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/243cde26-d28f-46b7-b481-f667efdf38c5/)

  - user taps on Publish (Julkaise-nappi)

    - client posts the new product listing/s to the server (POST, /api/products/seller/:id, [{product a, product, b}]) and updates reducer's state (sellerProducts)

    - user is notified of success and gets directed to [Products Page (Tuotteet)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2a299c6e-f26e-42a0-97d5-a71e1069e0e8/)


### [10. Products Page (Tuotteet)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2a299c6e-f26e-42a0-97d5-a71e1069e0e8/)

- client gets seller's **currently listed products** from the server (GET, /api/products/seller/:id)

  a. option: information about **product sales** must be up to date

    - **question:** can server push data to the client as soon as sales numbers change? (Web Socket integration)   
 
      - **question:** can the changed data be stored automatically in a reducer? (sellerProducts)

        - if yes, client can listen to updates with useEffect hook
    
  b. option: client sends a request to get **currently listed products** from the server (GET, /api/products/seller/:id) ie. every 3 minutes while user stays on the page    
    
    - if order numbers have changed, client updates the reducer's state (sellerProducts)
    
  c. option: **new feature suggestion**: user can tap on Update Order Numbers (esim. Päivitä tilausmäärät -nappi) to refresh the view 

    - client gets seller's **currently listed products** from the server 

       - if order numbers have changed, client updates the reducer's state (sellerProducts)

         - user is notified about new sales

       - if numbers haven't changed, user is notified

- user can tap on a product to get more details 
 
  a. option: product listing expands to show the product listing details - akin to [Product Description Page (Kuvaus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/f59a2723-6350-4871-8c9c-a130ccd92c72/)

  b. option: user gets directed to [Product Description Page (Kuvaus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/f59a2723-6350-4871-8c9c-a130ccd92c72/)


### [11. Product Description Page (Kuvaus) or expanded product listing info](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/f59a2723-6350-4871-8c9c-a130ccd92c72/)

- user can view the listing and may wish to edit or delete it

- user can tap on Edit Listing (Muokkaa ilmoitusta) to edit product description

    - user gets directed to [Edit Product Post Page (Muokkaa ilmoitusta)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/8d89aaa5-ab95-4d7e-a7b5-fc72d42ac6e2/)

- user can tap on Delete Product (Poista tuote -nappi) to delete the listing
 
  - pop-up prompt appears asking to confirm or cancel

    - user can tap on Delete (Jatka / Poista)

      - client deletes the product from the server (DELETE, /api/products/seller/:id, "productID")

      - client updates reducer's state (sellerProducts)

      - user gets directed back to [Products Page (Tuotteet)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2a299c6e-f26e-42a0-97d5-a71e1069e0e8/)

    - user can tap on Cancel (Peruuta)

      a. option: user stays at [Products Page (Tuotteet)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2a299c6e-f26e-42a0-97d5-a71e1069e0e8/) and the product they were viewing is extended

      b. option: user stays at [Product Description Page (Kuvaus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/f59a2723-6350-4871-8c9c-a130ccd92c72/) of the product they decided not to delete

      c. option: user gets directed to [Products Page (Tuotteet)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2a299c6e-f26e-42a0-97d5-a71e1069e0e8/)

- user can switch events at which the product is listed

  - if changes are detected, client uses local state for updating the product object

      - client sends updated product object to the server (PUT, /api/products/seller/:id, {product}) and updates reducer's state (sellerProducts)

        a. option: when user navigates away from the page

        b. option: some time after a change has been made


### [12. Edit Product Post Page (Muokkaa ilmoitusta)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/8d89aaa5-ab95-4d7e-a7b5-fc72d42ac6e2/)

- user can edit an existing product listing form (image, title, description, tax, price, unit measure and quantity)

- user can tap on Save Changes (Tallenna muutokset -nappi)

  - client sends updated product object to the server (PUT, /api/products/seller/:id, {product}) and updates reducer's state (sellerProducts)

a. option: user gets directed to [Products Page (Tuotteet)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/2a299c6e-f26e-42a0-97d5-a71e1069e0e8/) and the product they were viewing is extended

b. option: user gets directed back to [Product Description Page (Kuvaus)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/f59a2723-6350-4871-8c9c-a130ccd92c72/) to view changes they have made


### [13. Upcoming Pickups Page (Tulevat noudot)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/71165a78-35c8-4629-9c02-19b43f118147/)

- client gets user's **current orders** from the server (GET, /api/orders/seller/:id)

  a. option: information about **current orders** must be up to date

    - **question:** can server push data to the client as soon as orders have changed? (Web Socket integration)   
 
      - **question:** can the changed data be stored automatically in a reducer? (sellerOrders)

        - if yes, client can listen to updates with useEffect hook
    
  b. option: client sends a request to get **current orders** from the server (GET, /api/orders/seller/:id) ie. every 3 minutes while user stays on the page    
    
    - if orders have changed, client updates reducer's state (sellerOrders)
    
  c. option: **new feature suggestion**: user can tap on Update Orders (esim. Päivitä tilaukset -nappi) to refresh the view 

    - client gets seller's **current orders** from the server 

       - if order numbers have changed, client updates reducer's state (sellerOrders)

         - user is notified about new sales

       - if numbers haven't changed, user is notified
 

### [14. Producer's Public Profile Page (Tuottajan julkinen profiili)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/63bbb74d-157d-462c-beb2-576f55a27e21/)

- producer can preview their own public profile

- contains profile photo, company name, address, ZIP code, phone, email, company name, address, ZIP code, business ID, web page and about section

- client fetches user object from a reducer (AuthedUser)

a. option: client gets user's **current orders** from the server (GET, /api/orders/seller/:id) 

  - if no orders are returned form the server, user is prompted to add REKO events and products

  - if server returns orders, client stores them in a reducer (sellerOrders)

b. option: as above, but all user's orders (past and present, cancelled and deleted) are returned and stored in a reducer (sellerOrders)

- if orders exist, they are sorted by **current events** (ascending order)

- user can tap on an event to view current orders for that event

  - user gets directed to [Orders Page 1 (Tilaukset 1)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/81977181-6f57-4761-a834-4c1fab0bf2a3/)
