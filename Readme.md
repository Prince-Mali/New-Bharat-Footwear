# New Bharat Footwear - E-commerce Website

**New Bharat Footwear** is an e-commerce platform designed for online footwear shopping. The platform supports seamless product browsing, cart management, wishlist functionality, online payment integration, and an admin dashboard for managing products, orders, and users.

Go and check out :- https://new-bharat-footwear.onrender.com/
---

## 🚀 Features

### User Features
- **Product Catalog:** Browse a wide variety of footwear categorized into Men, Women, and Kids sections.
- **Responsive Design:** Optimized for desktop, mobile, and tablet views.
- **Search and Filter:** Filter products based on size, color, price, and category.
- **Wishlist:** Save your favorite products for future purchases.
- **Cart Management:** Add, update quantities, or remove items from the cart.
- **Checkout & Payment:** Supports Cash on Delivery and online payments via PayU.
- **Review System:** Users can rate and review purchased products.

### Admin Features
- **Admin Dashboard:** View total sales, orders, income, and visitors in real-time.
- **Product Management:** Add, update, or delete products.
- **Order Management:** Track and update order statuses.
- **User Management:** View and manage user accounts.

---

## 🛠️ Technologies Used
- **Frontend:** HTML, CSS, JavaScript (Minified for performance)
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** Passport.js
- **Architecture;** MVC framework for clean code structure
- **Payment Gateway:** PayU
- **Session Management:** Express-Session
- **Deployment:** Render
- **Other Tools:** 
  - Terser for JS minification
  - cssnano for CSS minification

---

## 📈 Performance Insights
- **Desktop:** 
  - Performance: 59
  - Accessibility: 86
  - Best Practices: 100
  - SEO: 91
- **Mobile:** 
  - Performance: 29
  - Accessibility: 86
  - Best Practices: 100
  - SEO: 73

---

## 📝 Installation & Setup

### Prerequisites
- **Node.js 20 LTS or 22 LTS** (primary target: 22 LTS). An `.nvmrc` / `.node-version` file is included — run `nvm use` (or your version manager's equivalent) to pick up the right version automatically.
- **npm 10+** (ships with Node 20/22)
- MongoDB (local instance or a connection string such as MongoDB Atlas)

### Steps to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Prince-Mali/New-Bharat-Footwear.git
   ```

2. Navigate to the project directory:
   ```bash
   cd new-bharat-footwear
   ```

3. (Optional) Use the pinned Node version:
   ```bash
   nvm use
   ```

4. Install dependencies:
   ```bash
   npm install
   ```

5. Set up the .env file (copy `.env.example` to `.env` and fill in real values):
   ```bash
   cp .env.example .env
   ```
   Then edit `.env`:
   ```bash
   NODE_ENV=development
   PORT=8080
   BASE_URL=http://localhost:8080
   DB_URL=your-mongodb-uri
   SECRET=your-session-secret
   CLOUD_NAME=your-cloudinary-cloud-name
   CLOUD_API_KEY=your-cloudinary-api-key
   CLOUD_API_SECRET=your-cloudinary-api-secret
   PAYU_API_KEY=your-payu-key
   PAYU_SALT_256BIT=your-payu-256bit-salt
   PAYU_MODE=TEST
   MAP_TOKEN=your-tomtom-maps-api-key
   ```
   > `SECRET` is used to encrypt session data in MongoDB and must be at least 8 characters long and include at least 2 uppercase, 2 lowercase, 2 numeric, and 2 special characters (e.g. `Sample#Secret99!`), or session storage will fail to start.

6. Start the server:
   ```bash
   npm start
   ```

7. Open your browser and visit:
   ```
   http://localhost:8080
   ```

### Clean reinstall
If you ever hit dependency issues, wipe and reinstall from the committed lockfile:
```bash
rm -rf node_modules package-lock.json
npm install
```


# 🎯 Future Improvements
Integrate additional payment gateways (e.g., Razorpay, Stripe).
Implement advanced admin analytics dashboards.
Optimize performance for mobile views further.


# 🙌 Contributing
Contributions are welcome! Please fork the repository and create a pull request.


# 📞 Contact
For any inquiries, reach out at:

Email: maliprince909@gmail.com
GitHub: https://github.com/Prince-Mali

