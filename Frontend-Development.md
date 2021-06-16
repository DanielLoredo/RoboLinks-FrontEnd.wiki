# Building the Page
The tools that were used for the development of the page were the following:
- [React](https://es.reactjs.org/): Javascript Library for building user interfaces
- [Redux](https://react-redux.js.org/): Library to manage the state
- [Material-UI](https://material-ui.com/): Components for React
- [Google-Login](https://www.npmjs.com/package/react-google-login): Login user
- [Cloudinary](https://cloudinary.com/): Image storage  

# Components 
The main components of the page are the Navbar, Dashboard, LinksCards, and LinkForm. The Navbar sends a request to the API to filter the Links that will show in the dashboard. Each LinkCard has the Edit and Copy functions, which allow the user to change a current Link and copy it to the clipboard. The LinkForm data changes according to create or edit options.
The Styling must be done in a .scss file or in a makeStyles(), both methods are used on the page as well as the responsiveness should be applied to every component

# Google-Login and Cloudinary
For Google Authentication the library Google-Login is used, for Login a Modal is shown including the accounts of the User. According to the email retrieved by Google, the user is set as "admin" or "user", determining the type of access to the page.

Cloudinary provides image storage. When a link is created or updated, an image is uploaded to Cloudinary and the URL to the image is retrieved and added to "image" in the database.

# API Calls
The API calls can be found in src/scripts/apiScripts.js, this file contains the GET|POST|DELETE|UPDATE methods to request data to the Laravel API. The responses are stored in the Redux store.

