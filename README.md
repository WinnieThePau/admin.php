<?php
require 'db.php';
$message = '';
$edit_product = null;

// Handle Add Product
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'add') {
    $name = $conn->real_escape_string($_POST['name']);
    $price = floatval($_POST['price']);
    $description = $conn->real_escape_string($_POST['description']);
    $specs = $conn->real_escape_string($_POST['specs']);
    $stock = intval($_POST['stock']);

    $stmt = $conn->prepare("INSERT INTO products (name, price, description, specs, stock) VALUES (?, ?, ?, ?, ?)");
    $stmt->bind_param("sdssi", $name, $price, $description, $specs, $stock);
    
    if ($stmt->execute()) {
        $message = "Product added successfully!";
    } else {
        $message = "Error adding product: " . $stmt->error;
    }
    $stmt->close();
}

// Handle Delete Product
if (isset($_GET['delete'])) {
    $id = intval($_GET['delete']);
    $stmt = $conn->prepare("DELETE FROM products WHERE id = ?");
    $stmt->bind_param("i", $id);
    
    if ($stmt->execute()) {
        $message = "Product deleted successfully!";
    } else {
        $message = "Error deleting product: " . $stmt->error;
    }
    $stmt->close();
}

// Handle Update Product
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'update') {
    $id = intval($_POST['id']);
    $name = $conn->real_escape_string($_POST['name']);
    $price = floatval($_POST['price']);
    $description = $conn->real_escape_string($_POST['description']);
    $specs = $conn->real_escape_string($_POST['specs']);
    $stock = intval($_POST['stock']);

    $stmt = $conn->prepare("UPDATE products SET name=?, price=?, description=?, specs=?, stock=? WHERE id=?");
    $stmt->bind_param("sdssii", $name, $price, $description, $specs, $stock, $id);
    
    if ($stmt->execute()) {
        $message = "Product updated successfully!";
    } else {
        $message = "Error updating product: " . $stmt->error;
    }
    $stmt->close();
}

// feth product to edit
if (isset($_GET['edit'])) {
    $id = intval($_GET['edit']);
    $stmt = $conn->prepare("SELECT * FROM products WHERE id = ?");
    $stmt->bind_param("i", $id);
    $stmt->execute();
    $result = $stmt->get_result();
    $edit_product = $result->fetch_assoc();
    $stmt->close();
    
}

// disaplay
$result = $conn->query("SELECT * FROM products ORDER BY id DESC");
$products = [];
if ($result) {
    while ($row = $result->fetch_assoc()) {
        $products[] = $row;
    }
}
    
    ?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎾 Admin Panel - Product Managemen`t
    
</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f5f5f5;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background-color: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
            border-bottom: 3px solid #4CAF50;
            padding-bottom: 10px;
        }

        h2 {
            color: #444;
            margin-top: 30px;
            margin-bottom: 15px;
        }

        .message {
            padding: 12px;
            margin-bottom: 20px;
            border-radius: 4px;
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .message.error {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .form-section {
            background-color: #f9f9f9;
            padding: 20px;
            border-radius: 6px;
            margin-bottom: 30px;
            border-left: 4px solid #4CAF50;
        }

        .form-group {
            margin-bottom: 15px;
        }

              background-color: #4CAF50;
            color: white;
        }

        button.submit:hover {
            background-color: #45a049;
            transform: translateY(-2px);
            box-shadow: 0 2px 8px rgba(76, 175, 80, 0.3);
        }

        button.edit {
            background-color: #2196F3;
            color: white;
            padding: 6px 12px;
            font-size: 13px;
        }

        button.edit:hover {
            background-color: #0b7dda;
        }

        button.delete {
            background-color: #f44336;
            color: white;
            padding: 6px 12px;
            font-size: 13px;
        }

        button.delete:hover {
            background-color: #da190b;
        }

        button.cancel {
            background-color: #999;
            color: white;
            padding: 10px 20px;
        }

        button.cancel:hover {
            background-color: #777;
        }

        a button {
            text-decoration: none;
            display: inline-block;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        table th {
            background-color: #4CAF50;
            color: white;
            padding: 12px;
            text-align: left;
            font-weight: 600;
        }

        table td {
            padding: 12px;
            border-bottom: 1px solid #ddd;
        }

        table tr:hover {
            background-color: #f5f5f5;
        }

        .actions {
            display: flex;
            gap: 5px;
        }

        .form-buttons {
            display: flex;
            gap: 10px;
            margin-top: 15px;
        }

        .edit-header {
            background-color: #fff3cd;
            padding: 10px;
            border-left: 4px solid #ffc107;
            margin-bottom: 20px;
            border-radius: 4px;
        }

        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            
            table {
                font-size: 13px;
            }
            
            button {
                padding: 8px 12px;
                font-size: 13px;
            }

        form {
            margin-bottom: 30px;
            padding: 15px;
            border: 1px solid #ccc;
        }

        input,
        textarea {
            width: 100%;
            padding: 8px;
            margin: 5px 0;
        }
}
        </style>
        <div class="container">
        <h1>Admin </h1>
        
        <?php if ($message): ?>
            <div class="message"><?php echo $message; ?></div>
        <?php endif; ?>

        <?php if ($edit_product): ?>
            <div class="edit-header">
                <strong>Editing Product:</strong> <?php echo htmlspecialchars($edit_product['name']); ?>
            </div>
        <?php endif; ?>

        <div class="form-section">
            <h2><?php echo $edit_product ? ' Edit Product' : ' Add New Product'; ?></h2>
            <form method="POST">
                <input type="hidden" name="action" value="<?php echo $edit_product ? 'update' : 'add'; ?>">
                <?php if ($edit_product): ?>
                    <input type="hidden" name="id" value="<?php echo $edit_product['id']; ?>">
                <?php endif; ?>

                <div class="form-group">
                    <label for="name">Product Name:</label>
                    <input type="text" id="name" name="name" placeholder="Enter product name" 
                           value="<?php echo $edit_product ? htmlspecialchars($edit_product['name']) : ''; ?>" required>
                </div>

                <div class="form-group">
                    <label for="price">Price (₱):</label>
                    <input type="number" id="price" name="price" placeholder="Enter price" step="0.01" min="0"
                           value="<?php echo $edit_product ? $edit_product['price'] : ''; ?>" required>
                </div>

                <div class="form-group">
                    <label for="description">Description:</label>
                    <textarea id="description" name="description" placeholder="Enter product description" required><?php echo $edit_product ? htmlspecialchars($edit_product['description']) : ''; ?></textarea>
                </div>

                <div class="form-group">
                    <label for="specs">Specifications:</label>
                    <textarea id="specs" name="specs" placeholder="e.g., Weight: 80g | String Tension: 27-29 | Frame: Carbon Composite"><?php echo $edit_product ? htmlspecialchars($edit_product['specs']) : ''; ?></textarea>
                </div>

                <div class="form-group">
                    <label for="stock">Stock Quantity:</label>
                    <input type="number" id="stock" name="stock" placeholder="Enter stock quantity" min="0"
                           value="<?php echo $edit_product ? $edit_product['stock'] : '0'; ?>" required>
                </div>

                <div class="form-buttons">
                    <button type="submit" class="submit"><?php echo $edit_product ? 'Update Product' : ' Add Product'; ?></button>
                    <?php if ($edit_product): ?>
                        <a href="admin.php"><button type="button" class="cancel">Cancel</button></a>
                    <?php endif; ?>
                </div>
            </form>
        </div>

        <h2>List</h2>
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Name</th>
                    <th>Price (₱)</th>
                    <th>Stock</th>
                    <th>Description</th>
                    <th>Specifications</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody>
                <?php if (count($products) > 0): ?>
                    <?php foreach ($products as $product): ?>
                        <tr>
                            <td><?php echo $product['id']; ?></td>
                            <td><strong><?php echo htmlspecialchars($product['name']); ?></strong></td>
                            <td><?php echo number_format($product['price'], 2); ?></td>
                            <td><?php echo $product['stock']; ?></td>
                            <td><?php echo substr(htmlspecialchars($product['description']), 0, 50) . (strlen($product['description']) > 50 ? '...' : ''); ?></td>
                            <td><?php echo substr(htmlspecialchars($product['specs'] ?? 'N/A'), 0, 40) . (strlen($product['specs'] ?? '') > 40 ? '...' : ''); ?></td>
                            <td>
                                <div class="actions">
                                    <a href="?edit=<?php echo $product['id']; ?>"><button class="edit"> Edit</button></a>
                                    <a href="?delete=<?php echo $product['id']; ?>" onclick="return confirm('Are you sure you want to delete this product?');"><button class="delete"> Delete</button></a>
                                </div>
                            </td>
                        </tr>
                    <?php endforeach; ?>
                <?php else: ?>
                    <tr>
                        <td colspan="7" style="text-align: center; color: #999; padding: 20px;">No products found. Add your first product above.</td>
                    </tr>
                <?php endif; ?>
            </tbody>
        </table>
    </div>
</head>

<body>
    <h1>Admin Panel</h1>
    <?php if ($message): ?>
        <div class="message"><?php echo $message; ?></div>
    <?php endif; ?>

    <h2>Add New Product</h2>
    <form method="POST">
        <input type="hidden" name="action" value="add">
        <input type="text" name="name" placeholder="Product Name" required>
        <input type="number" name="price" placeholder="Price" step="0.01" required>
        <textarea name="description" placeholder="Description" required></textarea>
        <button type="submit">Add Product</button>
    </form>

    <h2>Manage Products</h2>
    <table>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Price</th>
            <th>Description</th>
            <th>Actions</th>
        </tr>
        <?php foreach ($products as $product): ?>
            <tr>
                <td><?php echo $product['id']; ?></td>
                <td><?php echo htmlspecialchars($product['name']); ?></td>
                <td><?php echo $product['price']; ?></td>
                <td><?php echo htmlspecialchars($product['description']); ?></td>
                <td>
                    <button onclick="editProduct(<?php echo $product['id']; ?>)">Edit</button>
                    <a href="?delete=<?php echo $product['id']; ?>"
                        onclick="return confirm('Delete this product?')"><button>Delete</button></a>
                </td>
            </tr>
        <?php endforeach; ?>
    </table>

    <script>
        function editProduct(id) {
            alert('Edit functionality to be implemented with modal/form');
        }
    </script>
</body>

</html>
