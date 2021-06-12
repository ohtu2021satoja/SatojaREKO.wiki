## Registration and Login


### 1. [User registration (Tarkista ja täytä tiedot)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/7c30dc8b-35f9-46e5-ae73-7205288861dd/)

- user authorises registration with Facebook

- option 1: client sends user's Facebook id to the server (/api/register)
    - server fetches data from Facebook API (name, surname, email) and sends it to the client

- option 2: client fetches data from Facebook API (name, surname, email) with user's Facebook id

- user is asked to complete the registration form (phone, terms) before submitting

- user submits the registration form 

- client posts new user object to the server (POST, api/users)


### 2. [User login (Facebook kirjautuminen)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/screen/ecb85224-1594-44ef-934a-4223c2b76e9b/)

- user authorises login with Facebook

- client sends user's Facebook id to the server (/api/login)

- server returns user object to the client

- client stores user object in a reducer (AuthedUser)

- user gets directed to Home Page 


### 3. User has already logged in and navigates to the web app on their browser

- client fetches user object from a reducer (AuthedUser)

- option 1: user gets directed to Home Page 

- option 2: user gets directed to a page based on their status (seller / buyer)
    - if user is a seller, they get directed to Orders Page 1 (Tilaukset 1)
    - if user is a buyer, they get directed to Map Page (Kartta)
    - if user is a buyer and a seller, they get directed to Home Page (Etusivu)


### 4. [Home Page (Etusivu)](https://xd.adobe.com/view/266f9915-de6e-42aa-52b2-7ec583316367-505e/)

- if user taps on "Ostan lähiruokaa" on their first visit, they get directed to Welcome Page (Täällä taas!)
    - for this, login counter needs to be added to user object

- if user (who has previously used the app) taps on "Ostan lähiruokaa", they get directed to Map Page (Kartta)

- if user taps on "Myyn lähiruokaa", but has no markets assigned, they get directed to Welcome Page (Täällä taas!)

- if user (who has previously used the app) taps on "Myyn lähiruokaa" and has markets assigned, they get directed to Orders Page 1 (Tilaukset 1) 

- if user selects "Ota Yhteyttä", they get Directed to Contact Page


### 5. Contact Page (Ota Yhteyttä)

- user fills the contact form (email, message) and submits

- message is sent to site admin email (satojareko@gmail.com)

- if successfull, user is notified or receives confirmation email

- if delivery fails, user is notified

- option 1: user can navigate back to the previous page by tapping on a back arrow  

- option 2: user gets directed to the previous page after message has been sent