<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Reusable ProductCard Component in React</title>
  <style>
    body { font-family: sans-serif; padding: 20px; }
    .product-card {
      border: 1px solid #ccc;
      padding: 12px;
      margin: 10px 0;
      border-radius: 4px;
    }
    .product-card img {
      max-width: 100px;
      display: block;
      margin-bottom: 10px;
    }
    .product-card .title {
      font-size: 1.2em;
      margin-bottom: 6px;
    }
    .product-card .price {
      color: green;
      margin-bottom: 8px;
    }
    .product-card .description {
      color: #555;
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <!-- React and ReactDOM via CDN for simplicity -->
  <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>

  <script>
    const { useState } = React;

    // Reusable component: displays product details based on props
    function ProductCard({ title, imageUrl, price, description }) {
      return (
        React.createElement("div", { className: "product-card" },
          React.createElement("img", { src: imageUrl, alt: title }),
          React.createElement("div", { className: "title" }, title),
          React.createElement("div", { className: "price" }, `$${price.toFixed(2)}`),
          React.createElement("div", { className: "description" }, description)
        )
      );
    }

    // Parent component that uses ProductCard with different props
    function App() {
      // Example list of products
      const products = [
        {
          id: 1,
          title: "Wireless Headphones",
          imageUrl: "https://via.placeholder.com/100?text=Headphones",
          price: 59.99,
          description: "High quality wireless headphones with noise cancellation."
        },
        {
          id: 2,
          title: "Smart Watch",
          imageUrl: "https://via.placeholder.com/100?text=Smart+Watch",
          price: 129.99,
          description: "Track your fitness, notifications and more."
        },
        {
          id: 3,
          title: "Bluetooth Speaker",
          imageUrl: "https://via.placeholder.com/100?text=Speaker",
          price: 39.99,
          description: "Portable speaker with rich sound and long battery life."
        }
      ];

      return (
        React.createElement("div", null,
          React.createElement("h1", null, "Product Catalog"),
          products.map(product =>
            React.createElement(ProductCard, {
              key: product.id,
              title: product.title,
              imageUrl: product.imageUrl,
              price: product.price,
              description: product.description
            })
          )
        )
      );
    }

    // Render the app
    ReactDOM.createRoot(document.getElementById('root')).render(
      React.createElement(App)
    );
  </script>
</body>
</html>
