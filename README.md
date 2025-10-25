# Node-js-project-
mkdir ecommerce-cart
cd ecommerce-cart
npm init -y
npm install express mongoose cors body-parser

const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');

const app = express();
app.use(cors());
app.use(express.json());

// MongoDB connection
mongoose.connect('mongodb://localhost:27017/ecommerce_cart', {
  useNewUrlParser: true,
  useUnifiedTopology: true
}).then(() => console.log("MongoDB connected"))
  .catch(err => console.log(err));

// Product Schema
const productSchema = new mongoose.Schema({
  name: String,
  price: Number,
  image: String
});
const Product = mongoose.model('Product', productSchema);

// Cart Schema
const cartItemSchema = new mongoose.Schema({
  productId: mongoose.Schema.Types.ObjectId,
  quantity: { type: Number, default: 1 }
});
const CartItem = mongoose.model('CartItem', cartItemSchema);

// ROUTES
// 1. Get all products
app.get('/products', async (req, res) => {
  const products = await Product.find();
  res.json(products);
});

// 2. Add item to cart
app.post('/cart', async (req, res) => {
  const { productId, quantity } = req.body;
  let item = await CartItem.findOne({ productId });
  if (item) {
    item.quantity += quantity;
    await item.save();
  } else {
    item = new CartItem({ productId, quantity });
    await item.save();
  }
  res.json(item);
});

// 3. Get all cart items
app.get('/cart', async (req, res) => {
  const items = await CartItem.find().populate('productId');
  res.json(items);
});

// 4. Remove item
app.delete('/cart/:id', async (req, res) => {
  await CartItem.findByIdAndDelete(req.params.id);
  res.json({ message: "Item removed" });
});

app.listen(5000, () => console.log("Server running on port 5000"));

<!DOCTYPE html>
<html>
<head>
  <title>E-commerce Cart</title>
</head>
<body>
  <h1>🛍️ Products</h1>
  <div id="products"></div>

  <h2>🛒 Cart</h2>
  <div id="cart"></div>

  <script>
    const API = 'http://localhost:5000';

    async function loadProducts() {
      const res = await fetch(`${API}/products`);
      const products = await res.json();
      const div = document.getElementById('products');
      div.innerHTML = products.map(p => `
        <div>
          <strong>${p.name}</strong> - $${p.price}
          <button onclick="addToCart('${p._id}')">Add to Cart</button>
        </div>
      `).join('');
    }

    async function loadCart() {
      const res = await fetch(`${API}/cart`);
      const items = await res.json();
      const div = document.getElementById('cart');
      div.innerHTML = items.map(i => `
        <div>
          ${i.productId.name} x ${i.quantity} 
          - $${i.productId.price * i.quantity}
          <button onclick="removeFromCart('${i._id}')">Remove</button>
        </div>
      `).join('');
    }

    async function addToCart(id) {
      await fetch(`${API}/cart`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ productId: id, quantity: 1 })
      });
      loadCart();
    }

    async function removeFromCart(id) {
      await fetch(`${API}/cart/${id}`, { method: 'DELETE' });
      loadCart();
    }

    loadProducts();
    loadCart();
  </script>
</body>
</html>

db.products.insertMany([
  { name: "Laptop", price: 999, image: "laptop.jpg" },
  { name: "Phone", price: 699, image: "phone.jpg" },
  { name: "Headphones", price: 199, image: "headphones.jpg" }
]);
