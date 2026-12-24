# Storefleet – E-Commerce Backend

The backend of an online store, with user accounts, admin roles, products, reviews and orders. It sends emails for new accounts and password resets.

Built with Node.js, Express and MongoDB as a Coding Ninjas capstone project.

## Features

**Users**
- Sign up, log in and log out, with the login token saved in an HTTP-only cookie
- Welcome email, and password reset by email with a token that expires in 10 minutes
- View and update your profile, or change your password

**Products**
- Search by name, filter by category, price or rating, and view results page by page
- Rate and review products, with the average rating updated automatically
- Place orders with shipping and payment details

**Admins**
- Add, update and delete products
- View, update and delete users, and change their roles

## Tech Stack

| Area | Tools |
| --- | --- |
| Server | Node.js, Express |
| Database | MongoDB, Mongoose |
| Login | JSON Web Tokens, cookies, bcryptjs |
| Emails | Nodemailer |
| Checks | validator, Mongoose validation |

## Getting Started

You need [Node.js](https://nodejs.org/) and a MongoDB database (local or [Atlas](https://www.mongodb.com/atlas)).

**1. Clone the project and install packages**

```bash
git clone https://github.com/ParmodKumar28/Capstone-Storefleet-Backend.git
cd Capstone-Storefleet-Backend
npm install
```

**2. Add your settings**

Put your own values in `config/uat.env`, and create the file if it isn't there:

```env
PORT=3000
mongoURL=mongodb://127.0.0.1:27017/storefleet
JWT_Secret=any-long-random-text
JWT_Expire=1d
COOKIE_EXPIRES_IN=1
SMPT_SERVICE=gmail
STORFLEET_SMPT_MAIL=your-email@gmail.com
STORFLEET_SMPT_MAIL_PASSWORD=your-gmail-app-password
```

The last three are for sending emails. Everything else works without them.

**3. Start the server**

```bash
npm start
```

The API runs at **http://localhost:3000**. New accounts are normal users. To try the admin routes, change your user's `role` to `admin` in the database.

## Example

Find products in the Shoes category:

```bash
curl "http://localhost:3000/api/storefleet/product/products?page=1&category=Shoes"
```

```json
{
  "success": true,
  "products": [
    {
      "_id": "6b2d282fccc050cf24e1e971",
      "name": "Running Shoes",
      "description": "A good product for you",
      "price": 80,
      "rating": 0,
      "category": "Shoes",
      "stock": 5,
      "images": [],
      "reviews": []
    }
  ],
  "page": "1",
  "totalPages": 1
}
```

You can combine these filters. Always include `page`:

| Filter | Example |
| --- | --- |
| Page (8 products each) | `page=1` |
| Search by name | `keyword=shoes` |
| Category | `category=Shoes` |
| Price range | `price[gte]=50&price[lte]=100` |
| Rating range | `rating[gte]=4` |

## API Endpoints

🔒 needs login. 🛡️ needs an admin account.

**Users:** `/api/storefleet/user`

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/signup` | Create an account |
| POST | `/login` | Log in |
| GET | `/logout` 🔒 | Log out |
| GET | `/details` 🔒 | View your profile |
| PUT | `/profile/update` 🔒 | Update your name and email |
| PUT | `/password/update` 🔒 | Change your password |
| POST | `/password/forget` | Get a reset token by email |
| PUT | `/password/reset/:token` | Set a new password |
| GET | `/admin/allusers` 🛡️ | List all users |
| GET | `/admin/details/:id` 🛡️ | View one user |
| PUT | `/admin/update/:id` 🛡️ | Update a user or their role |
| DELETE | `/admin/delete/:id` 🛡️ | Delete a user |

**Products:** `/api/storefleet/product`

| Method | Route | What it does |
| --- | --- | --- |
| GET | `/products` | Search and filter products |
| GET | `/details/:id` | View one product |
| GET | `/reviews/:id` | View a product's reviews |
| PUT | `/rate/:id` 🔒 | Rate and review a product |
| POST | `/add` 🛡️ | Add a product |
| PUT | `/update/:id` 🛡️ | Update a product |
| DELETE | `/delete/:id` 🛡️ | Delete a product |

**Orders:** `/api/storefleet/order`

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/new` 🔒 | Place an order |

## Project Structure

```text
Capstone-Storefleet-Backend/
├── config/            # Settings and database connection
├── middlewares/       # Login and role checks, error handling
├── src/
│   ├── user/          # Accounts and admin tools
│   ├── product/       # Products and reviews
│   └── order/         # Orders
├── utils/             # Emails, tokens and error class
├── app.js             # App setup and routes
└── server.js          # Starts the server
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
